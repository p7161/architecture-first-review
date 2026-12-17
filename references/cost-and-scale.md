# Cost and scale

Find what grows. Compare one item with a realistic page, one subscriber with many, a warm cache
with a cold one, and a fast destination with a stalled one. Use the actual limits in the code.
Prefer a useful bound to an invented benchmark.

## Repeated reads and late deduplication

**N+1 queries.** A page fetches 50 orders in one query. A serializer lazily loads the lines for each
order. With distinct orders, no relation cache, and one query per access, this path issues 51 queries.
Check eager loading and instrumentation before asserting that count in a real review. A loop over
already loaded children has a different cost.

Fetch a page of parent IDs first, then batch the child lookup and preserve the original order.
A join before pagination can consume the page limit with one order's lines. Check tenant boundaries
and consistency requirements across the two reads. See [Django's relation prefetching](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#prefetch-related).

**An expensive equality check.** A dashboard serializes a report, hashes the bytes, and then skips
sending identical reports. Network traffic falls, but serialization still runs for every notification.
Check whether an existing revision covers all result inputs, including permissions and locale.
A revision that misses an input can keep showing stale data. For small, rarely requested reports,
recomputing can be the clearest correct choice.

## Reuse work at the right boundary

**Incremental computation.** A single price update rebuilds an entire portfolio total. If the code
retains the old contribution, it may subtract the old value and add the new one. Trace deletion,
a duplicate update, a missing revision, and currency conversion. Keep a full rebuild path for gaps
or changes that affect every contribution. Prefer recomputation for short, bounded collections
or results that depend on the complete ordering.

**Memoization.** A search result depends on the query, dataset revision, filters, and account.
Caching by query alone can reuse another account's data. Trace where each input changes and where
the entry expires. Bound retained data. If every request produces a unique key, a cache only adds
work. For UI calculations check input identity and the actual cost, as in [React's useMemo guidance](https://react.dev/reference/react/useMemo).

**Lazy initialization.** A startup path constructs an export engine even for users who never export.
Move creation to first use if the first export can absorb the delay. Check concurrent first callers,
failure recovery, and who releases the engine. A required resource with a strict first-interaction
deadline may justify eager preparation.

## Bound work before queuing it

A file importer starts one task per record. Each task waits on an eight-slot semaphore. Eight writes
are active, but a million records can still create a million waiting tasks.

```text
unbounded      readAll → createOneTaskPerRow → acquireSlot → write
bounded        readNextBatchWhenCapacityExists → fixedWorkers → write → releaseCapacity
```

With a queue of Q batches, W workers, one producer holding one additional batch, and B records per
batch, this stage retains at most (Q + W + 1) × B records if no other stage buffers them. Check for
hidden buffering in the input reader, result aggregation, retries, and order restoration. Large records
may require a byte limit. A full queue needs an explicit policy. Dropping superseded progress updates
can be fine. Dropping accepted writes changes the contract. See [backpressure in Node.js streams](https://nodejs.org/learn/modules/backpressuring-in-streams).

## Look for the cheapest structure that fits the workload

| Candidate | Concrete signal | Guard against |
|---|---|---|
| [Object Pool](https://github.com/munificent/game-programming-patterns/blob/master/book/object-pool.markdown) | Repeated creation of expensive fixed-size decode buffers during scrolling | Retained peak memory, stale data, and reuse while a consumer still owns the buffer. Check native reuse first. |
| [Spatial Partition](https://github.com/munificent/game-programming-patterns/blob/master/book/spatial-partition.markdown) | Every map pan checks all markers for overlap with a small viewport | Index maintenance on frequent moves, missed boundary matches, and extra complexity for small sets. A sorted interval can suffice for a one-dimensional list. |

## State what the evidence can support

"Each redraw rebuilds a set from the same 200 IDs" is a source-level claim if the call chain and
input size are verified. "It misses frames" needs timing evidence. Compare allocations and time
per frame for the same interaction and data with the redundant path enabled and skipped, when
profiling is in scope. If the code is already bounded and the impact is unknown, rank accordingly.
