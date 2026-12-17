---
title: Task Files
redirect_from:
  - /documentation/line-by-line-geojson/
  - /documentation/setting-external-task-identifiers/
  - /documentation/styling-task-features/
  - /documentation/task-priority-rules/
---

A task file is a GeoJSON file in which each feature is one task. You upload one when you [create a challenge](/documentation/creating-a-challenge/) from a file, and again each time you [update its tasks](/documentation/updating-tasks/). Challenges built from an [Overpass query](/documentation/overpass/) use the same format, but MapRoulette generates it for you.

## The format

The file can be a GeoJSON [FeatureCollection](https://datatracker.ietf.org/doc/html/rfc7946#section-3.3), or newline-delimited GeoJSON (NDJSON) with one Feature on each line. The web UI accepts both. The [API](/documentation/api/) accepts only NDJSON; to convert a FeatureCollection, run `jq -c '.features[]' tasks.geojson > tasks.ndjson`.

A file can have at most 100,000 features and be at most 100 MB, and each line of an NDJSON file can be at most 2 MB. Here's an example of a single feature (pretty-printed for readability; in an NDJSON file it would be on a single line):

```json
{
  "type": "Feature",
  "id": "node/123456",
  "properties": {
    "amenity": "cafe",
    "name": "Joe's Espresso Bar"
  },
  "geometry": {
    "type": "Point",
    "coordinates": [-122.3868, 47.5819]
  }
}
```

A feature can't have any top-level members besides `type`, `id`, `properties`, `geometry`, `cooperativeWork` and `bbox`.

## Keys

Every GeoJSON feature in the file is required to have an `id`, which becomes the task's **key**. A key is a string of 1 to 255 characters, or an integer. Keys must be unique within the file (strings are compared ignoring case, so `Way/1` and `way/1` are the same key).

When you upload a new version of the file, a feature whose key matches an existing task updates that task, and the task keeps its status. If a key changes, MapRoulette treats it as a new task: it creates one under the new key and closes the old one if it was still open. Keep each feature's key the same from one upload to the next. [Updating a challenge's tasks](/documentation/updating-tasks/) has the full rules.

### Keys for OSM elements

If a task is about an OSM element, use the element's type and id as the key: `node/123`, `way/123` or `relation/123`. Short forms like `w123` aren't accepted. The task is then linked to that element in the UI, and editors will select the element automatically when opened.

You can optionally include the element's version number after the ID, such as `way/123@7`. This works the same as above, but it allows you to create a new task if a problem recurs in the same OSM element in the future (since the element's version number will have changed), instead of reopening the same task. This pattern is recommended only for long-lived challenges that are refreshed periodically from QA pipelines. For typical challenges, the plain `way/123` form will work fine.

### Other keys

Data that doesn't come from OSM can use any key that stays the same when you regenerate the file, such as an ID number from an external dataset or a row number from your own spreadsheet.

## Geometry

Every feature needs a geometry. It can be any GeoJSON geometry type: `Point`, `LineString`, `Polygon`, `MultiPoint`, `MultiLineString`, `MultiPolygon`, or `GeometryCollection`.

`Point` geometries are the most common choice; they are enough to identify the place where the problem exists, and are smaller and more efficient to upload, store, and fetch. Most of the time, tasks are only shown as pins on a map anyways, so the geometry type doesn't matter. The geometry is only shown when selecting or viewing a specific task. `LineString` or `Polygon` geometries can still be useful in situations where you want to highlight a line or area on the map when a mapper views the task.

## Properties

A feature's properties are shown to mappers with the task, and you can use them in template expressions in your [instructions](/documentation/writing-instructions/#templates). Properties can be at most 64 KB per feature. Names starting with `mr:` are reserved for MapRoulette.

### Priority

You can mark some tasks as higher priority than others by providing an `mr:priority` property of `high`, `medium` or `low`. Priority must be set on every task, or on none of them. Mappers can see the priority of tasks when viewing the challenge, and the **Next Task** button assigns higher priority tasks first.

### Styling

When a task is selected in the MapRoulette UI, its geometry is shown on the map. You can use the [simplestyle specification](https://github.com/mapbox/simplestyle-spec/tree/master/1.1.0) properties to customize how that geometry is drawn.

## Cooperative work

A feature can carry a `cooperativeWork` member with a proposed edit for the mapper to check, which makes the challenge a [cooperative challenge](/documentation/creating-cooperative-challenges/). Every feature in a file must carry the same type of work, and a challenge's type of work can't change once it has tasks.

## Errors

Uploading tasks to a challenge is all-or-nothing: either the entire upload succeeds, or it's rejected and the challenge is unchanged. MapRoulette will list problems with the file in the error response so you can fix them.
## Changes from older versions

Files made for earlier versions of MapRoulette (MapRoulette UI version 3, or API v2) will need changes before uploading them:

- Each line of an old file often started with an invisible record separator character. The new format uses NDJSON which uses only simple newlines for separators.
- Old files sometimes used FeatureCollections for each task; new files must contain only Features at the top level.
- In the old format, IDs were optional, and MapRoulette would guess an appropriate ID from properties like `@id`, `osm_id` or `name`, or assign random ones if they were missing. The new format requires an explicit ID for every task.
- Task attachments are no longer supported.
