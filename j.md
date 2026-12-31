# bulod

bulod checks YAML documents for coercion hotspot problems and prints a short, stable report you can diff in CI.

bulod - coercion hotspot for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Motivation

Background. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. On top of that, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:fehoz/zo
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bulod sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.

## Questions

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---.

## Sample output

```
bulod [note] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
bulod [note] document #2: the Norway problem: unquoted NO, off and y become booleans u
bulod [pass] document #3: anchors and aliases can expand exponentially (the billion la
bulod [pass] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
bulod [note] document #5: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
