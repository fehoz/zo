# xaqam

I wrote xaqam after the third time buffer inventory in geographic coordinates broke a release; it is one Python file.

xaqam - buffer inventory for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Motivation

It is easy to assume this is solved. It is not: GeoJSON puts longitude before latitude, the reverse of most maps, while polygons that cross the antimeridian need special handling.

## Running it

```sh
python -m xaqam sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/fehoz/zo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
xaqam [repair] point #1: GeoJSON puts longitude before latitude, the reverse of most 
xaqam [pass] point #2: polygons that cross the antimeridian need special handling
xaqam [pass] point #3: WGS84 and web mercator coordinates look alike but are not in
xaqam [pass] point #4: degrees-minutes-seconds strings use several symbol conventio
xaqam [pass] point #5: ring winding order matters in GeoJSON RFC 7946
xaqam [repair] point #6: distance on a sphere is not Euclidean; haversine is the usua
xaqam [repair] point #7: GeoJSON puts longitude before latitude, the reverse of most 
xaqam [note] point #8: polygons that cross the antimeridian need special handling
xaqam [repair] point #9: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xaqam only handles buffer inventory for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
