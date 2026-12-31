# babes

babes exists because child metrics on YAML documents kept going wrong in our scripts.

babes - child metrics for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Running it

```sh
npx babes sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1, while a document can hold several streams separated by ---.

## Getting it

```sh
npm install github:fehoz/zo
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Tabs are not allowed for indentation, only spaces.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed documents are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
babes [pass] document #1: the Norway problem: unquoted NO, off and y become booleans u
babes [pass] document #2: a document can hold several streams separated by ---
babes [repair] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
babes [note] document #4: tabs are not allowed for indentation, only spaces
babes [note] document #5: anchors and aliases can expand exponentially (the billion la
babes [pass] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
babes [note] document #7: the Norway problem: unquoted NO, off and y become booleans u
babes [note] document #8: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
