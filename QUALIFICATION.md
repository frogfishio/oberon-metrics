# Metrics qualification

**Technically accepted · 2026-12-20 UTC · Awaiting human review.**

The candidate supplies a bounded single-owner unlabeled registry with counters,
signed gauges, weighted histograms and value snapshots. Names are caller-supplied
printable ASCII byte prefixes. IDs include lineage and per-instrument serials;
registry copies fork the lineage, while independent initialization invalidates
old IDs. Updates check overflow before committing changes. See the
[public client](tests/src/Main.ob) for registration, distinct and copied
registries, independent snapshots, checked failures and histogram cases.

The [candidate capsule](evidence/stream/accepted/metrics.capsule) has SHA-256
`1cc0e593db9b06961bb2122468699f1b63dae4d40fd90886c1252bf0525f1855`.
The [evidence index](evidence/stream/README.md) includes frozen input hashes,
the consumer lock, commands, gate records and logs. The compiler was published
Oberon 1.0.0 SHA-256
`1ad0fb64d32d69ad56d1055f87935aae6462aa99c4d7b04912b751e0f1f65c1f`.
Debug, optimized and heap-free are profiles of this one compiler.

All 27 core runs passed or detected their intended fault: 15 of 15 product
mutations and 3 of 3 wrong-oracle controls reached the expected assertion.
The clean and restored binaries and work trees were identical. Heap-free self
and demo runs passed. The debug and optimized self runs each reported two
allocations and zero live records; this observation is separate from the
heap-free result. Four further records cover task discovery, packing, install
and frozen restore.

| Fault | Expected assertion in tests/src/Main.ob |
| --- | --- |
| negative | 24:34 |
| boundary | 32:42 |
| weighted-sum | 37:65 |
| gauge | 41:36 |
| serial | 81:3 |
| wrong oracle | 37:65 |

For the assumed 8-byte INTEGER and 1-byte BYTE layout, an entry has eight
INTEGER scalars (64 bytes), 64 name bytes and 33 INTEGER array elements
(264 bytes): 392 bytes. A 32-entry Sample plus two INTEGER fields is 12,560
bytes before any additional record padding. This is a calculation, not a
compiler measurement.

## Pattern disposition

The public client preserves caller-owned snapshots after registry updates,
reusing the keep-on-escape pattern for a library-specific value copy. No new
handbook entry is proposed.

## Independent verdict

**Astra · 20 December 2026 · Ready for architect review**

Terra implemented the library, tests and corrections. I inspected the sources,
verified each isolated mutation and its assertion, compared restored binaries
and checked the installed files and dependency lock. The [Observer record](evidence/stream/observer.json)
passes package, behaviour, faults and installation for this exact capsule.
The [amounts client](../oberon-examples/amounts/README.md) passed with the heap
disabled and rejected a deliberately wrong expected count at line 121.
The human review remains open. Publication requires separate authorization.
