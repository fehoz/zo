# pogis

I wrote pogis after the third time dns inventory in Dockerfiles broke a release; it is one Python file.

pogis - dns inventory for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pogis sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Questions

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context.

## Sample output

```
pogis [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
pogis [repair] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
pogis [repair] instruction #3: ADD auto-extracts local tar archives while COPY does not
pogis [pass] instruction #4: build arguments declared before FROM are only visible to FRO
pogis [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
pogis [pass] instruction #6: a .dockerignore file controls what reaches the build context
pogis [note] instruction #7: the latest tag is mutable and breaks reproducible builds
pogis [repair] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
pogis [note] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
