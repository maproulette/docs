---
title: 'Setting external task IDs (e.g. OSM IDs)'
---

Every task feature you upload needs an `id` on the GeoJSON feature itself (not in its properties). MapRoulette uses it to match features to tasks when you [update a challenge's tasks](/documentation/rebuilding-challenge-tasks/), so a feature that keeps its `id` keeps its task and status.

> Note: an `id` can be a string or an integer, and must be unique within the challenge (ignoring case)

It's common to use OSM ids for this purpose for features that have one, in the form `elementType/numericId`, e.g. `way/123456`. MapRoulette then also sets the feature's `@id` property, which lets editors like iD and JOSM preselect the feature during editing. Tasks built from an [Overpass query](/documentation/using-overpass-to-create-challenges/) get ids of this form automatically.

> Note: A Tag Fix consists of one independent (or parent) operation which includes one or more embedded dependent (or child) operations. Any OSM ids referenced in an operation must be of the form of `elementType/numericId`, e.g. `node/123456789`

## Tips for using Non-OSM External Ids

While most MapRoulette tasks use OSM ids when specifying external ids, it's possible to provide your own (non-OSM) unique ids instead. Here are some recommendations if you do so:

* Make sure your ids don't look like OSM ids. MapRoulette does not provide a way to distinguish OSM ids from non-OSM ids except by their formatting. If your ids look like OSM ids, then they may be treated as OSM ids in some situations.
* Keep each feature's id the same every time you upload your data. A feature whose id changes gets a new task, and its old task is closed.
* If you want your id to show up in the task properties when someone clicks on a task feature, also put it inside the feature properties in your GeoJSON.
