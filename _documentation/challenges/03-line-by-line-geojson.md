---
title: Line-by-Line GeoJSON Format
---

MapRoulette task files use a "line-by-line" format, also called newline-delimited GeoJSON (NDJSON): each task appears on its own line in the file, represented by a standalone GeoJSON [Feature](https://tools.ietf.org/html/rfc7946#section-3.2). You can also upload an ordinary GeoJSON FeatureCollection, and MapRoulette splits it into one line per feature before uploading it.

With a line-by-line format, only one line of the file need be pulled into memory and parsed at a time, making it possible to support very large files.

Every feature needs an `id`, a string or an integer that is unique within the file. MapRoulette matches tasks by this id when you [update the tasks](/documentation/rebuilding-challenge-tasks/). If a feature is an OSM element, its id must name it in full, such as `node/123456789` or `way/12345678` (not `n123456789`), and MapRoulette sets the feature's `@id` property to it.

Lines that are FeatureCollections, or that start with a record separator character, are rejected.

### Example of how to implement a node:

```json
{"type":"Feature","id":"st-gabriel-church","geometry":{"type":"Point","coordinates":[-83.129097,42.3111]},"properties":{"address":"8118 West Vernor","latitude":"42.3111","longitude":"-83.129097","business_name":"St. Gabriel Church"}}
```

### Example of how to implement a way:

```json
{"type":"Feature","id":"lions-to-great-lakes","geometry":{"type":"LineString","coordinates":[[-82.9908295,42.435009],[-82.94074,42.42207]]},"properties":{"address_start":"13001 East Seven Mile","latitude_start":"42.435009","longitude_start":"-82.9908295","business_name_start":"Lions Auto Sales","address_end":"10709 Morang","latitude_end":"42.42207","longitude_end":"-82.94074","business_name_end":"Great Lakes Investment"}}
```

### Example of how to implement a relation:

```json
{"type":"Feature","id":"great-lakes-investment","geometry":{"type":"GeometryCollection","geometries":[{"type":"Point","coordinates":[-82.94074,42.42207]},{"type":"LineString","coordinates":[[-82.94074,42.42207],[-82.9908295,42.435009]]}]},"properties":{"address":"10709 Morang","latitude":"42.42207","longitude":"-82.94074","business_name":"Great Lakes Investment"}}
```

A feature may also carry a `cooperativeWork` member, for [Tag Fix challenges](/documentation/tag-fix-challenges/).

MapRoulette automatically detects the line-by-line format when processing GeoJSON files, so there is no need to use a special file extension or otherwise indicate that a file uses line-by-line formatting.
