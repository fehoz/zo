# geveb

geveb is a TypeScript utility that inspects dates and durations for zoneinfo scorecard issues and returns a precise exit code.

geveb - zoneinfo scorecard for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Running it

```sh
npx geveb sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/zo
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year.

## Sample output

```
geveb [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
geveb [repair] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
geveb [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
geveb [note] timestamp #4: adding a month to January 31 has no single right answer
geveb [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
geveb [pass] timestamp #6: the IANA time zone database changes several times a year
geveb [repair] timestamp #7: time zone abbreviations like CST are ambiguous across region
geveb [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
geveb [repair] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
