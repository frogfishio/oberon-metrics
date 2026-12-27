# @oberon/metrics

Counts what your program does: how many requests, how many open connections, how long things take. In a fixed amount of memory, without a
heap. It sends the numbers nowhere: you take a snapshot and write it where you need it.

```oberon
(* Count requests and see how long they take. *)
MODULE Main;
IMPORT Metrics, Console := IO.Console, Text;

PROCEDURE main(): INTEGER;
VAR registry: Metrics.Registry; requests, times: Metrics.Id; bounds: ARRAY 2 OF INTEGER;
    now: Metrics.Sample; total: Metrics.Total; count: INTEGER;
BEGIN
  ASSERT(Metrics.Init(registry, 32) = Metrics.Ok);
  ASSERT(Metrics.Counter(registry, "requests_total"::bytes, Metrics.Count, requests) = Metrics.Ok);
  bounds[0] := 1000000; bounds[1] := 10000000;   (* up to 1 ms, up to 10 ms, longer *)
  ASSERT(Metrics.Histogram(registry, "request_time"::bytes, Metrics.Nanoseconds, bounds, 2, times) = Metrics.Ok);

  (* While the program works: *)
  ASSERT(Metrics.Add(registry, requests, 1) = Metrics.Ok);
  ASSERT(Metrics.Observe(registry, times, 2500000) = Metrics.Ok);

  (* When somebody wants to know: *)
  ASSERT(Metrics.Snapshot(registry, now) = Metrics.Ok);
  ASSERT(Metrics.Value(now, requests, count) = Metrics.Ok);
  ASSERT(Metrics.Totals(now, times, total) = Metrics.Ok);
  ASSERT(Console.PrintLine(Text.FromInt(count) + " request, " + Text.FromInt(total.sum DIV total.count) + " ns on average") = 0)
RETURN 0
END main;
END Main.
```

It prints `1 request, 2500000 ns on average`.

## Getting started

Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to accept it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new counting
cd counting
gritpack add @oberon/metrics 1.0.0
gritpack add @oberon/stdlib 1.0.0
```

Put the program above in `src/main.ob` and start it with `oberon run`. It needs Oberon 1.2.0 or later. It was tested on Linux x86-64 and
on a Mac with Apple silicon.

## Three kinds

| Kind | For | Record with | Read with |
|---|---|---|---|
| `Counter` | a number that only grows: requests, errors, bytes sent | `Add` | `Value` |
| `Gauge` | a number that goes up and down: open connections, free space | `Change`, `Set` | `Value` |
| `Histogram` | how values are spread: times, sizes | `Observe` | `Totals`, `Bucket` |

- Register each once, at the start. A name that is already registered in the same way gives the same `Id` again.
- All values are integers. Give times in nanoseconds, so nothing is lost.
- A histogram has a bucket for each bound and one for everything above. A value that is equal to a bound belongs to that bound. The buckets
  do not include each other.
- `ObserveWeighted(registry, id, value, weight)` records one value many times. Nothing notices if you exchange the last two.
- A registry is for one thread. Each of several worker processes needs its own.

## Names that the program makes

`Register` takes everything in one record, so the name can be put together first:

```oberon
answer.kind := Metrics.CounterKind; answer.unit := Metrics.Count;
name := Text.Encode("status_" + Text.FromInt(code)); answer.nameLength := LEN(name);
FOR i := 0 TO LEN(name) - 1 DO answer.name[i] := name[i] END;
ASSERT(Metrics.Register(registry, answer, id) = Metrics.Ok)
```

Here `answer` is a `Metrics.Instrument` and `name` is `BYTES`. The name has room for 64 bytes, so shorten a longer one. [examples/names](examples/names/src/Main.ob) is the whole program. Do this only with names from a small
set. A name made from what users send, such as a path or an address, soon fills the registry, and then `Register` says `Full`.

## What the calls return

| Status | Means |
|---|---|
| `Ok` | Done. With any other status, nothing was changed. |
| `Invalid` | The registry was not prepared with `Init`. The `Id` is from another registry or sample, or from before the last `Init`, or is of another kind. The name is empty, longer than 64 bytes or not printable ASCII. The unit is none. The bounds do not grow, or `count` does not fit them. A counter should go down. A weight is below 1. `Init`: a capacity outside 0 to 32. `At`: an index outside 0 to `Instruments` - 1. `Bucket`: the histogram has no such bucket. |
| `Full` | The registry has as many instruments as `Init` allowed. |
| `Conflict` | The name is registered already, with another kind, unit or other bounds. |
| `Overflow` | The number would not fit into an `INTEGER`. |

## Writing everything out

A snapshot knows what it holds: `Instruments` says how many, and `At` gives the name, kind, unit and bounds of each. `Register` takes what it gives, for instance for a second registry.

```oberon
FOR i := 0 TO Metrics.Instruments(now) - 1 DO
  ASSERT(Metrics.At(now, i, instrument) = Metrics.Ok);
  (* instrument.name, instrument.kind, and Metrics.Value(now, instrument.id, value) *)
END
```

[examples/prometheus](examples/prometheus/src/Main.ob) writes the text that Prometheus reads. A name may be any printable ASCII text here, but
Prometheus allows only letters, digits, `_` and `:`, and no digit at the start. The example leaves other names out and says so in a comment line.

## Speed and size

On an Apple M1 at work with other things: `Add` takes 20 ns, `Observe` 50 to 140 ns depending on the bucket, `Snapshot` 0.5 microseconds. A registry holds 32
instruments and takes 12.5 KB, a snapshot the same. [LIMITS.md](LIMITS.md) gives the reasons for the numbers.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-metrics.git
cd oberon-metrics
gritpack sync
oberon run --member tests
```

Exit status 0 means that every test passed. A failure names the line that failed.

## Licence

MIT, see [LICENSE](LICENSE).
