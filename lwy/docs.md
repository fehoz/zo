# beleg

I wrote beleg after the third time network triage in Dockerfiles broke a release; it is one Python file.

beleg - network triage for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m beleg sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.
- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
beleg [pass] instruction #1: the latest tag is mutable and breaks reproducible builds
beleg [note] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
beleg [note] instruction #3: ADD auto-extracts local tar archives while COPY does not
beleg [pass] instruction #4: a .dockerignore file controls what reaches the build context
beleg [repair] instruction #5: build arguments declared before FROM are only visible to FRO
beleg [note] instruction #6: each RUN line creates a layer, so cleanup in a later line do
beleg [pass] instruction #7: the latest tag is mutable and breaks reproducible builds
beleg [repair] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
