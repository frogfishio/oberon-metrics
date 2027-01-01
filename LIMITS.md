# Limits

## legacy-capacities
- Value: 32, 64, 16
- Why: The original Registry and Sample embed space for 32 instruments, each with a 64-byte name and 16 histogram bounds. These are retained for compatibility with the original API; caller-owned State uses the supplied arrays instead.
- At the limit: Legacy registration returns Full when all requested instrument slots are used and Invalid for a name or bound list that exceeds its fixed storage. Caller-owned registration returns Full if any supplied storage is insufficient.

Metric names are nonempty printable ASCII byte strings, excluding controls and
non-ASCII bytes so identifiers remain stable across consumers. A name containing
any other byte is Invalid and does not publish an instrument or ID.
