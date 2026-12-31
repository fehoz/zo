# repuv

I wrote repuv after the third time netloc ranking in URLs broke a release; it is one Python file.

repuv - netloc ranking for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Motivation

Background. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. On top of that, default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m repuv sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form.

## Sample output

```
repuv [repair] URL #1: percent-encoding is case-insensitive in hex digits but many 
repuv [note] URL #2: default ports (80, 443) are usually dropped in canonical for
repuv [pass] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
repuv [note] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
repuv [repair] URL #5: query parameter order is not significant to most servers but
repuv [repair] URL #6: internationalized domain names are compared in punycode form
repuv [repair] URL #7: percent-encoding is case-insensitive in hex digits but many 
repuv [repair] URL #8: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
