# pilec

I wrote pilec after the third time hashmark outline in TOML files broke a release; it is one Python file.

pilec - hashmark outline for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Running it

```sh
python -m pilec sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed tables are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
pilec [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
pilec [note] table #2: inline tables cannot span multiple lines in TOML 1.0
pilec [pass] table #3: a table cannot be defined twice, even with the same keys
pilec [repair] table #4: local date-times carry no offset and are easy to misread as 
pilec [repair] table #5: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

pilec only handles hashmark outline for TOML files. Anything else is left to other tools.
