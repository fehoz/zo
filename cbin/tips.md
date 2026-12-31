# bozid

bozid exists because aead outline on TLS certificates kept going wrong in our scripts.

bozid - aead outline for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Motivation

It is easy to assume this is solved. It is not: clock skew on a client makes a fresh certificate look not-yet-valid, while wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m bozid sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
bozid [note] certificate #1: clock skew on a client makes a fresh certificate look not-ye
bozid [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
bozid [repair] certificate #3: public certificate lifetimes are capped and keep getting sho
bozid [repair] certificate #4: the subject CN is ignored by modern clients when a SAN exten
bozid [pass] certificate #5: PEM bundles can hold certificates in any order, but servers 
bozid [repair] certificate #6: intermediate certificates must be sent by the server; client
bozid [repair] certificate #7: clock skew on a client makes a fresh certificate look not-ye
bozid [pass] certificate #8: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
