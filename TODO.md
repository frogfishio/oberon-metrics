# What remains

- Labels, such as one counter for each kind of request. Until then, register one instrument for each. They need a limit to the number of
  combinations: a label with free text would fill any memory.
- Adding the snapshots of several worker processes together. Bounds and units would have to be the same.
- `ObserveWeighted` takes value and weight side by side, and nothing notices an exchange.
