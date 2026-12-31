# nivar

nivar checks email addresses and headers for xmailer survey problems and prints a short, stable report you can diff in CI.

nivar - xmailer survey for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nivar sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Header lines must be folded under 998 characters. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
nivar [pass] address #1: header lines must be folded under 998 characters
nivar [pass] address #2: plus addressing (user+tag) is supported by many providers bu
nivar [repair] address #3: the local part is case-sensitive by spec but almost never in
nivar [pass] address #4: display names with commas must be quoted
nivar [pass] address #5: internationalized addresses need SMTPUTF8 support end to end
nivar [repair] address #6: a valid syntax says nothing about whether the mailbox exists
nivar [pass] address #7: header lines must be folded under 998 characters
nivar [repair] address #8: plus addressing (user+tag) is supported by many providers bu
nivar [pass] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
