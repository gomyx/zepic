# zepic

The zepic CLI is a GPS track validator that scans latitude/longitude files and lists any problems it detects.

zepic: a waypoint path checker for lat/lon data

## Why it exists

The problem looks settled, but it is not: WGS84 and web mercator values resemble each other without being swappable, and shapes spanning the 180th meridian call for extra care.

## Setup

```sh
pip install git+https://github.com/gomyx/zepic
```
One stdlib-only file for Python 3.10+.

## How to invoke

```sh
python -m zepic sample.geo
```
As a library:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```
Return codes: 0 all good, 1 problems, 2 input not readable.

## Command options

| Switch | Behaviour |
|---|---|
| `--format ndjson` | one JSON record per problem |
| `--limit N` | examine no more than N points |
| `--fail-fast` | halt on the earliest problem |

## Checks performed

- Unlike the majority of maps, GeoJSON lists longitude first and latitude second.
- There is more than one symbol style for writing degrees, minutes and seconds.
- Measuring across a globe differs from flat-plane geometry, so haversine is normally used as the estimate.
- Under RFC 7946, the direction a GeoJSON ring is wound is significant.

## Common queries

**Does it alter my source data?**
It does not. With `--write`, output goes to a new file and the source stays untouched.

**Is report order repeatable?**
Results are sorted by location first and rule name second.

**Can it sit in a shell pipeline?**
That is its primary purpose. Test the return code or read the ndjson records.


## Limitations

Accuracy and repeatability come ahead of raw speed.

## Contributing

A fix that ships with sample input is simple to accept.

## Background on coordinate data

WGS84 and web mercator values resemble each other, yet one cannot stand in for the other. Shapes spanning the 180th meridian call for extra care. Unlike the majority of maps, GeoJSON lists longitude first. There is more than one symbol style for degrees, minutes and seconds. Measuring across a globe differs from flat-plane geometry, so haversine is normally used. Under RFC 7946, GeoJSON ring direction is significant.

## Example output

```
zepic [pass] point #1: WGS84 and web mercator coordinates look alike but are not in
zepic [repair] point #2: polygons that cross the antimeridian need special handling
zepic [pass] point #3: GeoJSON puts longitude before latitude, the reverse of most 
zepic [pass] point #4: degrees-minutes-seconds strings use several symbol conventio
zepic [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
zepic [note] point #6: ring winding order matters in GeoJSON RFC 7946
zepic [repair] point #7: WGS84 and web mercator coordinates look alike but are not in
zepic [pass] point #8: polygons that cross the antimeridian need special handling
zepic [repair] point #9: GeoJSON puts longitude before latitude, the reverse of most 
```
## How it is tested

In tests/, each check has a sample and expected report, compared exactly. Every repaired defect adds one.

## Design decisions

Checking is rigorous unless you relax it with switches. Results come out sorted and repeatable. Unclear cases are surfaced instead of guessed at.

## Release history

- v0.1.0: first tagged version.

## Further reading

- [How to use it](./USAGE.md): switches and return codes
- [How it is built](./DESIGN.md): scope and report format
- [Questions people ask](./FAQ.md): answers about point tracing
- [Release notes](./CHANGELOG.md): per-version differences
- [Worked samples](./EXAMPLES.md): inputs with their output
- [Downloads](https://github.com/gomyx/zepic/releases) plus the [project wiki](https://github.com/gomyx/zepic/wiki)
