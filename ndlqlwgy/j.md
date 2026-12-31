# kupug

kupug checks measured quantities for factor roster problems and prints a short, stable report you can diff in CI.

kupug - factor roster for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Motivation

The short version: US customary and imperial gallons differ by about 20 percent. Also, the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx kupug sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:fehoz/zo
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
kupug [note] quantity #1: US customary and imperial gallons differ by about 20 percent
kupug [pass] quantity #2: the abbreviation m can mean metre or minute depending on con
kupug [pass] quantity #3: floating-point rounding makes repeated unit conversion drift
kupug [pass] quantity #4: dimensionless ratios still need a stated base to compare
kupug [repair] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
kupug [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
kupug [note] quantity #7: US customary and imperial gallons differ by about 20 percent
kupug [repair] quantity #8: the abbreviation m can mean metre or minute depending on con
kupug [pass] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

kupug only handles factor roster for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
