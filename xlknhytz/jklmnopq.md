# rupaw

rupaw checks version strings for calver leak problems and prints a short, stable report you can diff in CI.

rupaw - calver leak for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Getting it

```sh
npm install github:fehoz/zo
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rupaw sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, pre-release versions sort before the release with the same core version.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid.

## Sample output

```
rupaw [repair] version #1: numeric pre-release identifiers compare numerically, others 
rupaw [note] version #2: pre-release versions sort before the release with the same c
rupaw [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
rupaw [pass] version #4: a leading v is common in tags but not part of the semver gra
rupaw [pass] version #5: build metadata after + is ignored for precedence
rupaw [note] version #6: leading zeros in numeric fields are invalid
rupaw [pass] version #7: numeric pre-release identifiers compare numerically, others 
rupaw [repair] version #8: pre-release versions sort before the release with the same c
rupaw [note] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
