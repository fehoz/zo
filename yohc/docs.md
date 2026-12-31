# tubix

tubix is a TypeScript utility that inspects measured quantities for fathom rollup issues and returns a precise exit code.

tubix - fathom rollup for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Getting it

```sh
npm install github:fehoz/zo
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tubix sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, floating-point rounding makes repeated unit conversion drift.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
tubix [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
tubix [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
tubix [pass] quantity #3: the abbreviation m can mean metre or minute depending on con
tubix [note] quantity #4: US customary and imperial gallons differ by about 20 percent
tubix [note] quantity #5: dimensionless ratios still need a stated base to compare
tubix [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
tubix [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
tubix [note] quantity #8: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
