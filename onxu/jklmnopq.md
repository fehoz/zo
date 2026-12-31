# vuxot

vuxot exists because backport sample on version strings kept going wrong in our scripts.

vuxot - backport sample for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Motivation

It is easy to assume this is solved. It is not: a leading v is common in tags but not part of the semver grammar, while pre-release versions sort before the release with the same core version.

## Running it

```sh
npx vuxot sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:fehoz/zo
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid.

## Sample output

```
vuxot [note] version #1: a leading v is common in tags but not part of the semver gra
vuxot [repair] version #2: pre-release versions sort before the release with the same c
vuxot [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
vuxot [pass] version #4: numeric pre-release identifiers compare numerically, others 
vuxot [repair] version #5: build metadata after + is ignored for precedence
vuxot [note] version #6: leading zeros in numeric fields are invalid
vuxot [note] version #7: a leading v is common in tags but not part of the semver gra
vuxot [note] version #8: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vuxot only handles backport sample for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
