# zihiv

zihiv is a Python utility that inspects URLs for tld roster issues and returns a precise exit code.

zihiv - tld roster for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zihiv sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |

## Motivation

Background. A path of /a/../b normalizes to /b, which some proxies skip. On top of that, default ports (80, 443) are usually dropped in canonical form.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
zihiv [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
zihiv [note] URL #2: default ports (80, 443) are usually dropped in canonical for
zihiv [pass] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zihiv [pass] URL #4: query parameter order is not significant to most servers but
zihiv [note] URL #5: internationalized domain names are compared in punycode form
zihiv [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
zihiv [pass] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
zihiv [pass] URL #8: default ports (80, 443) are usually dropped in canonical for
zihiv [note] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
