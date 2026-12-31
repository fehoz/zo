# hupix

I wrote hupix after the third time localtime sample in TOML files broke a release; it is one Python file.

hupix - localtime sample for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Motivation

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m hupix sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
hupix [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
hupix [pass] table #2: integers are 64-bit, so larger values must be strings
hupix [note] table #3: dotted keys and table headers can define the same table in c
hupix [pass] table #4: a table cannot be defined twice, even with the same keys
hupix [note] table #5: inline tables cannot span multiple lines in TOML 1.0
hupix [repair] table #6: local date-times carry no offset and are easy to misread as 
hupix [pass] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
hupix [repair] table #8: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hupix only handles localtime sample for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
