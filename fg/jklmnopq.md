# hehef

hehef checks geographic coordinates for mgrs rubric problems and prints a short, stable report you can diff in CI.

hehef - mgrs rubric for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Running it

```sh
python -m hehef sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: WGS84 and web mercator coordinates look alike but are not interchangeable. Also, polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Ring winding order matters in GeoJSON RFC 7946.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed points are flagged, not repaired.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
hehef [note] point #1: WGS84 and web mercator coordinates look alike but are not in
hehef [pass] point #2: polygons that cross the antimeridian need special handling
hehef [pass] point #3: degrees-minutes-seconds strings use several symbol conventio
hehef [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
hehef [note] point #5: distance on a sphere is not Euclidean; haversine is the usua
hehef [repair] point #6: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
