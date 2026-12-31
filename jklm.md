# molil

molil exists because context metrics on Dockerfiles kept going wrong in our scripts.

molil - context metrics for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m molil sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
molil [pass] instruction #1: the latest tag is mutable and breaks reproducible builds
molil [note] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
molil [pass] instruction #3: build arguments declared before FROM are only visible to FRO
molil [pass] instruction #4: ADD auto-extracts local tar archives while COPY does not
molil [note] instruction #5: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

molil only handles context metrics for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
