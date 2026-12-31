# negiz

negiz checks TOML files for positive hygiene problems and prints a short, stable report you can diff in CI.

negiz - positive hygiene for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Motivation

It is easy to assume this is solved. It is not: local date-times carry no offset and are easy to misread as UTC, while dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m negiz sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings.

## Sample output

```
negiz [pass] table #1: local date-times carry no offset and are easy to misread as 
negiz [pass] table #2: dotted keys and table headers can define the same table in c
negiz [pass] table #3: inline tables cannot span multiple lines in TOML 1.0
negiz [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
negiz [pass] table #5: a table cannot be defined twice, even with the same keys
negiz [pass] table #6: integers are 64-bit, so larger values must be strings
negiz [repair] table #7: local date-times carry no offset and are easy to misread as 
negiz [repair] table #8: dotted keys and table headers can define the same table in c
negiz [note] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

negiz only handles positive hygiene for TOML files. Anything else is left to other tools.
