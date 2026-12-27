# Limits

The space for everything is part of the variable, so the library needs no heap and recording can never fail for want of memory. That is
why there are limits. An instrument takes 392 bytes, a registry with 32 of them 12.5 KB, and a snapshot copies all of it.

## most-instruments
- Value: 32 (`MaxInstruments`)
- Why: a registry and a snapshot stay small enough for local variables, and a snapshot takes half a microsecond (Apple M1, Oberon 1.2.0). Both
  grow with this number, also for who uses three instruments.
- At the limit: `Full`, and nothing is registered. A program may have several registries, for instance one for each of its parts.

## longest-name
- Value: 64 bytes (`MaxName`)
- Why: a long name with its unit, such as `http_server_request_duration_nanoseconds_total`, has 46. With 64 bytes the names take a sixth of the space.
- At the limit: `Invalid`.

## most-bounds
- Value: 16 (`MaxBounds`)
- Why: the buckets take most of the space, 16 bytes for each bound. The usual series 1, 2.5, 5, 10 covers four powers of ten with 16 bounds, and a
  series that doubles goes from 1 ms to 32 s.
- At the limit: `Invalid`.
