# Metrics scope

The library supplies unlabeled counters, gauges and weighted histograms. Defer
labels, explicit merge and export formats to separately scoped work.

## Oberon Patterns review

Caller-owned arrays make registry and snapshot capacity explicit. IDs carry
generation and serial identity across forks; the module remains single-owner.
Snapshots copy values and buckets so later registry updates do not change them.
Registration, weighted updates and snapshots preflight before publishing changes.
