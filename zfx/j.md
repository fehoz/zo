# wowuq

I wrote wowuq after the third time uptime verdict in dates and durations broke a release; it is one TypeScript file.

wowuq - uptime verdict for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx wowuq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:fehoz/zo
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
wowuq [note] timestamp #1: time zone abbreviations like CST are ambiguous across region
wowuq [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
wowuq [note] timestamp #3: adding a month to January 31 has no single right answer
wowuq [note] timestamp #4: the IANA time zone database changes several times a year
wowuq [pass] timestamp #5: leap seconds exist in UTC but most systems ignore them
wowuq [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
wowuq [note] timestamp #7: time zone abbreviations like CST are ambiguous across region
wowuq [repair] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
wowuq [pass] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

wowuq only handles uptime verdict for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
