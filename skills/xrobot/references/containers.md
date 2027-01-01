When to read this: Use when selecting a LibXR data structure for moving data between tasks, threads, and interrupts, and when diagnosing unexpected FULL or EMPTY results.

# Data structure selection

The concurrency-oriented containers live in `src/structure/` and are aggregated by `libxr.hpp`; `SPSCQueue` is also reachable through `queue/queue.hpp`. Every operation returns immediately with an `ErrorCode` (or a boolean), so producers and consumers decide per call whether to drop, retry later, or restructure — the containers themselves hold no waiting logic.

## Main table

| Structure | Use when | Look elsewhere when | Key contract | Header |
| --- | --- | --- | --- | --- |
| `LatestSnapshot` | one producer publishes state, one consumer polls for the newest value (sensor to control loop) | every message must be consumed; more than one producer or consumer | `Store()` publishes, `LoadLatest(out)` reports whether a new value arrived; intermediate values are skipped; the value being copied stays intact | `src/structure/latest_snapshot.hpp` |
| `SPSCQueue` | FIFO between exactly one producer and one consumer (ISR to task streams) | several producers or consumers; payload alignment above `std::max_align_t` or non-trivially copyable payloads | lock-free; fixed-size trivially copyable payloads; batch submits are all-or-nothing | `src/structure/queue/spsc_queue.hpp` |
| `SlotPool` | a small pool of message slots shared by tasks and interrupts, with per-message drop or retry decisions | large pools (`Acquire`/`Take` scan the pool); NMI context | per-slot state machine `SLOT_FREE`, `SLOT_WRITING`, `SLOT_READY`, `SLOT_READING` driven by CAS; take order follows publish sequence; `Release` has no failure return | `src/structure/slot_pool.hpp` |
| `ObjectPool` | one writer produces a large object that several readers consume at their own pace (camera frames, large packets) | overlapping `Acquire` calls on the same pool; construction or destruction inside an ISR | reference-counted slots; `Handle` is move-only writable, `ConstHandle` copyable read-only; the last release returns the slot | `src/structure/object_pool.hpp` |

Other containers in `src/structure/`: `DoubleBuffer` (active and standby buffers for DMA or USB streaming), `LockFreeList` (intrusive lock-free singly linked list), and `RBTree` (`src/structure/rbt.hpp`, intrusive ordered key lookup — unsynchronized with no internal mutex; callers synchronize externally when sharing across threads or ISRs). Legacy pre-v2.0.2 containers `Queue` (`basic_queue.hpp`), `MPMCQueue`, `List`, and `Stack` were removed in LibXR v2.0.2.

## LatestSnapshot

Capacity semantics: three slots of `T`, all seeded by the constructor `LatestSnapshot(const T& initial)`. The producer owns the back slot, the consumer the front slot, and one atomic handover moves the middle slot between them.

Context requirements: exactly one producer calls `Store(const T&)` and exactly one serialized consumer calls `LoadLatest(T& out)`; the calls may overlap across cores, threads, or interrupts. `T` must be copy constructible and copy assignable. The handover relies on a lock-free `std::atomic<uint32_t>`.

Behavior under preemption: consecutive `Store()` calls may overwrite the middle value the consumer has yet to take, while the slot being copied stays reserved — a load observes one complete value. `LoadLatest` returns true when a value arrived since the previous load; otherwise it returns false and `out` receives the previous value.

Typical misuse: two producers (for example two ISRs) calling `Store` — the three-slot handover assumes a single writer, and concurrent writers can tear a value and corrupt slot ownership; relying on every message arriving — skipping is the feature.

Reference: [LatestSnapshot](https://xrobot.work/docs/basic_coding/structure/latest_snapshot).

## SPSCQueue

Capacity semantics: constructed with a capacity `N`, the internal ring actually provides `N + 1` slots — one sentinel slot distinguishes full from empty.

Payloads and API: fixed size, trivially copyable, with `alignof(Data) <= alignof(std::max_align_t)` enforced by `static_assert`. `Push`/`Pop`/`Peek` move single elements; the batch variants report `FULL` or `EMPTY` and submit nothing on a shortfall; `PushWithWriter`/`PopWithReader` fill or drain through callbacks and commit only the confirmed prefix; `ProduceWithWriter`/`ConsumeWithReader` expose up to two FIFO segments covering a ring wrap; `Reset` (consumer side) discards the queued payloads.

Context requirements: one producer and one consumer, in any contexts including interrupts; the lock-free handover makes progress under preemption.

Typical misuse: a second producer or consumer racing on the ring indexes; expecting the queue to manage payload lifetimes — it moves bytes into a fixed ring.

Reference: [SPSCQueue](https://xrobot.work/docs/basic_coding/structure/spsc_queue).

## SlotPool

Capacity semantics: a fixed number of preallocated slots; `Acquire` and `Take` scan the pool, so the structure targets a few to a few dozen slots (`<= 16-32`).

API flow: `Acquire(index)` claims a free slot (`SLOT_FREE` to `SLOT_WRITING`, `ErrorCode::FULL` when the pool has none), the writer fills `At(index)` and calls `Publish(index)` (`SLOT_WRITING` to `SLOT_READY`, assigning a global publish sequence), `Take(index)` claims the `SLOT_READY` slot with the smallest sequence (`SLOT_READY` to `SLOT_READING`, `ErrorCode::EMPTY` when none is ready), and the reader calls `Release(index)` after reading. Releasing a slot claimed by `Acquire` and abandoned before `Publish` is a legal allocator pattern. `Put(value)` and `Get(out)` compress the flow into one call each for trivially copyable `T`.

Context requirements: producers and consumers in tasks and interrupts. A preempted operation holds only its own slot: other contexts keep claiming the remaining free slots, and a returned `FULL`/`EMPTY` reflects the pool state at that moment. The pool stays out of NMI context.

Ordering: per-publisher FIFO by publish sequence; a global FIFO across publishers is outside the contract.

Typical misuse: large pools (the O(N) scan dominates); treating take order as arrival order when several ISRs publish.

Reference: [SlotPool](https://xrobot.work/docs/basic_coding/structure/slot_pool).

## ObjectPool

Capacity semantics: a fixed number of slots holding fully constructed `T` objects for the pool's lifetime; storage is internal or caller-provided, and no allocation happens at runtime. The per-slot reference count is bounded by `UINT32_MAX`.

API flow: `Acquire()` returns a move-only `Handle` with exclusive write access; moving it into a copyable, read-only `ConstHandle` publishes the object to readers. The last released reference returns the slot to the free stack (LIFO reuse). Release leaves the object contents in place — the next acquirer writes them.

Context requirements: one acquirer at a time per pool — overlapping or reentrant `Acquire` calls violate the contract (checked by `ASSERT` under `LIBXR_DEBUG_BUILD`). Final releases run concurrently from any thread or ISR and have no failure return; pool construction and destruction run outside interrupt context; ISR use assumes a 32-bit CAS platform.

Typical misuse: two threads calling `Acquire` concurrently — both can end up owning the same slot (ABA double ownership); holding a `ConstHandle` after its slot was fully released and handed to the next acquirer.

Reference: [ObjectPool](https://xrobot.work/docs/basic_coding/structure/object_pool).

## Scenario quick reference

- "A CAN RX interrupt receives frames; the control thread only needs the newest frame." — `LatestSnapshot`: the ISR calls `Store`, the control thread calls `LoadLatest`. When every frame must be processed, the ISR becomes the single producer of an `SPSCQueue`.
- "Tasks and interrupts both enqueue frames into a small TX pool." — `SlotPool` (keep capacity small, e.g. `<= 16-32` slots): an interrupted operation holds only its own slot, so `FULL`/`EMPTY` seen from an ISR reflects the actual pool state.
- "Several tasks hand commands to one worker thread." — `SlotPool` for small message pools shared across producers, or guard a task-only structure with `LibXR::Mutex` when all producers and consumers run in thread context.
- "One task produces large frames that several tasks read independently." — `ObjectPool` to share one buffer behind reference-counted handles.
- "A history of readings from one producer consumed by a single logger task." — `SPSCQueue` for lock-free streaming.

## What a wrong choice costs

- `LatestSnapshot` with two producers: `Store` calls race on the three-slot handover: a value can tear and slot ownership can be corrupted, beyond a lost update, because the structure assumes a single writer.
- `SPSCQueue` with a second producer or consumer: concurrent callers race on the head or tail index, and frames are overwritten, read twice, or skipped.
- `ObjectPool` with overlapping `Acquire`: two owners claim one slot; `LIBXR_DEBUG_BUILD` flags it through `ASSERT`, release builds hand out double ownership.
- `RBTree` shared across tasks or with an ISR without external synchronization: tree rotations and pointer updates race because `RBTree` carries no internal lock.

Reference: [Data structures](https://xrobot.work/docs/basic_coding/structure) — index with selection notes for every structure; [ISR, callback, and thread boundaries](https://xrobot.work/docs/adv_coding/core/adv-coding-core-isr-thread-boundary) for the context rules behind the table.
