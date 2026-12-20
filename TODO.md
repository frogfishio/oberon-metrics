# Historical proposal: Metrics · bounded counters, gauges and histograms

Historical Phase 7 proposal; the implemented byte-name API differs from the illustrative signatures below. Depend on stdlib only. Use an explicit single-owner
registry with fixed cardinality. Producers never allocate a new timeseries
as a side effect of recording a value.

## First use

```oberon
ASSERT(Metrics.Init(registry, 32) = Metrics.Ok);
ASSERT(Metrics.Counter(registry, "requests_total", requests) = Metrics.Ok);
ASSERT(Metrics.Add(registry, requests, 1) = Metrics.Ok);
ASSERT(Metrics.Snapshot(registry, snapshot) = Metrics.Ok);
ASSERT(Metrics.Value(snapshot, requests, total) = Metrics.Ok)
```

Choose count, bytes or integer nanoseconds as the unit when registering.
Time.InNanoseconds converts durations without discarding sub-millisecond
values. Use separate registries for process workers and merge explicitly.

## Proposed operations

```oberon
PROCEDURE Gauge*(VAR r: Registry; name: STRING; VAR id: Id): INTEGER;
PROCEDURE Set*(VAR r: Registry; id: Id; value: INTEGER): INTEGER;
PROCEDURE Histogram*(VAR r: Registry; name: STRING; bounds: ARRAY OF INTEGER;
                     count: INTEGER; VAR id: Id): INTEGER;
PROCEDURE Observe*(VAR r: Registry; id: Id; value: INTEGER): INTEGER;
PROCEDURE Bucket*(s: Sample; id: Id; index: INTEGER; VAR count: INTEGER): INTEGER;
```

- Define finite limits for instruments, name bytes, boundaries per histogram
  and label tuples. Start with unlabeled metrics. Later labels require
  caller-enumerated dimension sets. Reject request IDs and unbounded names
  as automatic dimensions. Copy registration keys and boundaries once.
- Identity includes owner generation and slot. Reject stale IDs, wrong kinds
  and conflicting registrations. Counters accept nonnegative increments only.
  Gauges are signed. Require strictly increasing histogram boundaries.
- For bounds [1, 5], store disjoint counts for x ≤ 1, 1 < x ≤ 5 and x > 5.
  Include exact observation count and sum. Check all arithmetic with Math
  before publishing any change. Overflow leaves every affected value intact.
- Snapshot copies bounded data into a caller-owned Sample. No implicit
  reset. Returned samples survive further updates. Provide explicit reset or
  merge only with matching units, labels and boundaries. Keep export formats
  in adapters. No background thread, clocks or network dependency.

## Build and acceptance

- [ ] Register then update a counter and signed gauge. Refuse a negative
  increment, a stale ID and an over-capacity registration without mutation.
- [ ] Observe 0, 1, 2, 5, 6 with the above bounds. Require buckets [2,2,1],
  count 5 and sum 14. Overwrite the caller's boundaries after registration.
- [ ] Take two identical snapshots, update the registry and verify the first
  snapshot remains unchanged. Force count and sum overflow independently.
- [ ] Measure hot updates in a heap-disabled numeric client. Keep names
  outside the hot path and audit snapshot size at maximum cardinality.

## Candidate status

The staged implementation and public clients are present. Qualification remains pending the gated compiler, mutation, installed consumer and heap-free checks. Exact registry and snapshot byte sizes require measurement on the selected compiler.
