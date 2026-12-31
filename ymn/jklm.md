# difus

I wrote difus after the third time octet roster in version strings broke a release; it is one TypeScript file.

difus - octet roster for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Running it

```sh
npx difus sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. A leading v is common in tags but not part of the semver grammar. On top of that, leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:fehoz/zo
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Build metadata after + is ignored for precedence.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence.

## Sample output

```
difus [pass] version #1: a leading v is common in tags but not part of the semver gra
difus [repair] version #2: leading zeros in numeric fields are invalid
difus [note] version #3: numeric pre-release identifiers compare numerically, others 
difus [note] version #4: pre-release versions sort before the release with the same c
difus [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
difus [note] version #6: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

difus only handles octet roster for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
