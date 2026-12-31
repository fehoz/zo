# joxiw

I wrote joxiw after the third time mercator tally in geographic coordinates broke a release; it is one Python file.

joxiw - mercator tally for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Motivation

Background. Degrees-minutes-seconds strings use several symbol conventions. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m joxiw sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling.

## Sample output

```
joxiw [repair] point #1: degrees-minutes-seconds strings use several symbol conventio
joxiw [pass] point #2: WGS84 and web mercator coordinates look alike but are not in
joxiw [repair] point #3: ring winding order matters in GeoJSON RFC 7946
joxiw [note] point #4: GeoJSON puts longitude before latitude, the reverse of most 
joxiw [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
joxiw [pass] point #6: polygons that cross the antimeridian need special handling
joxiw [note] point #7: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

joxiw only handles mercator tally for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
