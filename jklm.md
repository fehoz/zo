# xaxeh

I wrote xaxeh after the third time iri hotspot in URLs broke a release; it is one Python file.

xaxeh - iri hotspot for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xaxeh sample.url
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
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |

## Motivation

Background. Internationalized domain names are compared in punycode form. On top of that, a path of /a/../b normalizes to /b, which some proxies skip.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Default ports (80, 443) are usually dropped in canonical form.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
xaxeh [pass] URL #1: internationalized domain names are compared in punycode form
xaxeh [pass] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
xaxeh [pass] URL #3: query parameter order is not significant to most servers but
xaxeh [note] URL #4: percent-encoding is case-insensitive in hex digits but many 
xaxeh [pass] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
xaxeh [pass] URL #6: default ports (80, 443) are usually dropped in canonical for
xaxeh [note] URL #7: internationalized domain names are compared in punycode form
xaxeh [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

xaxeh only handles iri hotspot for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
