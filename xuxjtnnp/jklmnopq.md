# sedor

I wrote sedor after the third time sunset rubric in dates and durations broke a release; it is one TypeScript file.

sedor - sunset rubric for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx sedor sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:fehoz/zo
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
sedor [repair] timestamp #1: adding a month to January 31 has no single right answer
sedor [repair] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
sedor [note] timestamp #3: the IANA time zone database changes several times a year
sedor [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
sedor [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
sedor [note] timestamp #6: time zone abbreviations like CST are ambiguous across region
sedor [repair] timestamp #7: adding a month to January 31 has no single right answer
sedor [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
sedor [pass] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sedor only handles sunset rubric for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
