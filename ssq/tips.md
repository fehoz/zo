# kirok

I wrote kirok after the third time rfc3339 verdict in dates and durations broke a release; it is one TypeScript file.

kirok - rfc3339 verdict for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx kirok sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.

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
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
kirok [pass] timestamp #1: the IANA time zone database changes several times a year
kirok [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
kirok [note] timestamp #3: leap seconds exist in UTC but most systems ignore them
kirok [repair] timestamp #4: adding a month to January 31 has no single right answer
kirok [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

kirok only handles rfc3339 verdict for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
