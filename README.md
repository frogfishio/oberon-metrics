# Metrics for Oberon

Metrics provides unlabeled counters, gauges and weighted histograms with
caller-owned storage and independent snapshots. It performs no I/O, background
work or heap allocation. A registry and the module-wide generation and serial
counters are single-owner: serialize all operations, including initialization
and registration across different registries.

## Getting started

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new demo
cd demo
gritpack add @oberon/metrics '=0.1.0'
gritpack add @oberon/stdlib '=1.0.0'
```

Put this in `src/main.ob`:

```oberon
(* SPDX-FileCopyrightText: Copyright (C) Alexander R. Croft *)
(* SPDX-License-Identifier: MIT *)
MODULE Main;
IMPORT M := Metrics, IO, Console := IO.Console, Text;
PROCEDURE main(): INTEGER;
VAR r: M.State; sample: M.SnapshotState; id: M.Id;
    entries, copy: ARRAY 1 OF M.Instrument; names, key: ARRAY 14 OF BYTE;
    limits, buckets, copyBuckets: ARRAY 1 OF INTEGER;
    name: ARRAY 15 OF CHAR; i, total: INTEGER;
BEGIN
  name := "requests_total";
  FOR i := 0 TO 13 DO key[i] := ORD(name[i]) END;
  ASSERT(M.InitWith(r, entries, names, limits, buckets) = M.Ok);
  ASSERT(M.CounterWith(r, entries, names, limits, buckets, key, 14, M.Count, id) = M.Ok);
  ASSERT(M.AddWith(r, entries, id, 1) = M.Ok);
  ASSERT(M.SnapshotWith(r, entries, buckets, sample, copy, copyBuckets) = M.Ok);
  ASSERT(M.ValueWith(sample, copy, id, total) = M.Ok);
  ASSERT(Console.PrintLine(Text.FromInt(total)) = IO.Ok)
RETURN 0 END main;
END Main.
```

`oberon run` prints:

```text
1
```

## Caller-owned storage

`State`, `Instrument`, `SnapshotState` and `Id` are opaque records.
`InitWith(state, entries, names, limits, buckets)` binds arrays of instruments,
name bytes, histogram bounds and bucket counts. Their lengths set the available
capacity. Retain the same arrays and contents while the state is in use; a
same-sized replacement cannot be detected. Keep the storage arrays, input
names and bounds, and output snapshot arrays disjoint. Do not mutate opaque
entries or backing storage except through the library. Reinitializing assigns a
new generation and invalidates old IDs. A zero-sized array is allowed, but may
leave no capacity for registration.

`CounterWith` and `GaugeWith` take the state, the four arrays, a name byte
array, its length, a unit and a destination ID. `HistogramWith` additionally
takes an array of strictly increasing integer bounds and its count before the
ID. A name must be nonempty printable ASCII. `Count`, `Bytes` and `Nanoseconds`
are the supported units. Repeating an identical registration returns the same
ID; different kind, unit or bounds for a name returns `Conflict`. `Full` means
an array lacks capacity, `Invalid` indicates invalid input or mismatched array
lengths, and `Overflow` indicates exhausted generation or serial identity.
Failure preserves the ID and the registry. The supplied name and bounds are
copied; they may be reused after registration.

`AddWith(state, entries, id, amount)` adds a nonnegative counter increment;
`SetWith` sets a signed gauge. `ObserveWith(state, entries, limits, buckets, id,
value)` adds one histogram observation; `ObserveWeightedWith` takes an additional
positive weight. Bounds describe disjoint inclusive buckets: with bounds 1 and
5 they are values at most 1, values greater than 1 and at most 5, and values
greater than 5. Count, sum, products and buckets use checked signed arithmetic;
`Overflow` leaves all affected values unchanged. Wrong-kind, stale, or divergent
fork IDs and mismatched backing lengths return `Invalid`.

`SnapshotWith(state, entries, buckets, snapshot, snapshotEntries,
snapshotBuckets)` copies the used entries and bucket counts. If either output
array is short it returns `Full` and changes neither output nor snapshot. The
arrays must remain disjoint and stable for the snapshot's lifetime. `ValueWith`,
`BucketWith` and `TotalsWith` read the copy; a failed read leaves its output
unchanged. Later registry updates do not change an existing snapshot.

Copying a State and all four backing arrays creates a fork in the same lineage;
existing IDs apply to both copies. Registrations on divergent forks get distinct
module-wide serials, so a new ID from one fork is rejected by the other. A
state copy sharing writable arrays is not an independent fork.

## Compatibility API and limits

`Registry`, `Sample`, `Init`, `Counter`, `Gauge`, `Histogram`, `Add`, `Set`,
`Observe`, `ObserveWeighted`, `Snapshot`, `Value`, `Bucket` and `Totals` retain
the original fixed-storage API. `MaxInstruments`, `MaxName` and `MaxBounds`
are 32 instruments, 64 name bytes and 16 bounds, respectively. `CounterKind`,
`GaugeKind` and `HistogramKind` identify instrument types internally. See
[LIMITS.md](LIMITS.md) for retained interface and name restrictions. Registration
scans existing names and snapshot copies used entries and buckets.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-metrics
cd oberon-metrics
gritpack sync
oberon run --member tests
```

Success exits zero without output. `examples/Main.ob` is an additional silent
heap-free compatibility client.

## Learn more

[oberonlang.org](https://oberonlang.org) documents the language.

## Licence

MIT, copyright Alexander R. Croft, published by Frogfish LLC. See [LICENSE](LICENSE).
