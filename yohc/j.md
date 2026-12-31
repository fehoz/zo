# vujuh

I wrote vujuh after the third time validity health in TLS certificates broke a release; it is one Python file.

vujuh - validity health for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vujuh sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, public certificate lifetimes are capped and keep getting shorter.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
vujuh [note] certificate #1: clock skew on a client makes a fresh certificate look not-ye
vujuh [repair] certificate #2: public certificate lifetimes are capped and keep getting sho
vujuh [note] certificate #3: intermediate certificates must be sent by the server; client
vujuh [repair] certificate #4: wildcards cover exactly one label, not sub-subdomains
vujuh [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
vujuh [note] certificate #6: PEM bundles can hold certificates in any order, but servers 
vujuh [pass] certificate #7: clock skew on a client makes a fresh certificate look not-ye
vujuh [repair] certificate #8: public certificate lifetimes are capped and keep getting sho
vujuh [repair] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
