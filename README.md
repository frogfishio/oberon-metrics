# Metrics

Bounded, single-owner counters, signed gauges and weighted histograms. Registry
copies fork the same lineage; independently initialized registries reject each
other's IDs. Recording performs no allocation. Registration copies names and
histogram boundaries; snapshots retain independent values. Callers choose count,
bytes or integer nanoseconds. Overflow rejects the entire update. Histogram
buckets are disjoint, with the last bucket above the final boundary.

```oberon
MODULE Main;
IMPORT M := Metrics;
PROCEDURE main(): INTEGER;
VAR name: ARRAY 14 OF BYTE; registry: M.Registry; snapshot: M.Sample; requests: M.Id; total: INTEGER;
BEGIN
  name[0] := 114; name[1] := 101; name[2] := 113; name[3] := 117; name[4] := 101; name[5] := 115; name[6] := 116; name[7] := 115; name[8] := 95; name[9] := 116; name[10] := 111; name[11] := 116; name[12] := 97; name[13] := 108; 
  ASSERT(M.Init(registry, 32) = M.Ok);
  ASSERT(M.Counter(registry, name, 14, M.Count, requests) = M.Ok);
  ASSERT(M.Add(registry, requests, 1) = M.Ok);
  ASSERT(M.Snapshot(registry, snapshot) = M.Ok);
  ASSERT(M.Value(snapshot, requests, total) = M.Ok);
  ASSERT(total = 1);
  RETURN 0
END main;
END Main.
```

Run `bosun check` to pack; use `bosun test compiler="$C" scratch="$W" stdlib="$L" suite=self profile=heap-free` with an existing empty scratch directory. Use `bosun mutate` with compiler, scratch, stdlib, profile and fault arguments for negative controls; it has no suite argument. The package requires `@oberon/stdlib =1.0.0`.

Install the package with:

```sh
gritpack add @oberon/metrics '=0.1.0'
```

Each registry holds at most 32 instruments; names are printable ASCII byte prefixes of length 1 to 64
and a histogram has at most 16 strictly increasing boundaries. Units are
`Count`, `Bytes`, and `Nanoseconds`. The caller selects a unit at registration;
reusing a name with a different kind, unit, or bounds is a conflict.

The registry and module-level ID serials require a single owner; callers must
serialize access. Every successful initialization starts a new lineage, and each
new instrument receives a distinct serial. Copying a registry forks its lineage
and preserves existing IDs; registrations made independently in the two forks
receive distinct IDs even when they occupy the same slot. Snapshots preserve the
IDs and values present at capture time.

`ObserveWeighted` requires a positive integer weight. It adds that weight to
one disjoint bucket and the observation count, and adds value times weight to
the sum. The weighted product itself must fit in INTEGER. Counters accept only nonnegative increments; gauges can be signed.
Overflow leaves the affected values unchanged.

For a local build, use separate existing empty scratch directories for each run:

```sh
bosun check
bosun test compiler="$C" scratch="$W" stdlib="$L" suite=self profile=heap-free
bosun mutate compiler="$C" scratch="$W" stdlib="$L" profile=debug fault=boundary
```

Other profiles are `debug` and `optimized`; use `suite=demo` for the example.
Mutation faults are `boundary`, `negative`, `serial`, `gauge`, `weighted-sum`, and the `wrong` oracle.
