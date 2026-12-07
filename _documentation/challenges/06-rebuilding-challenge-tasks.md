---
title: Rebuilding (Updating) Task Data
---

As a challenge owner, you may wish to occasionally rebuild the tasks in your challenge with more recent data to add new tasks, update existing ones, and clear out untouched stale ones that no longer need to be addressed.

**Each task feature must have an `id` on the feature itself, unique within the challenge, so that existing tasks can be matched up with updated feature data.** See [Line-by-Line GeoJSON Format](/documentation/line-by-line-geojson/) for the rules.

Challenge tasks generated from Overpass queries automatically contain ids (including exported GeoJSON files from Overpass Turbo), so nothing more is required. But for challenges with tasks generated from other GeoJSON data, you will need to ensure these ids are included.

For example, the following feature representing a museum has the `id` `relation/1553447`:

```json
 {
   "type": "Feature",
   "properties": {
     "@id": "relation/1553447",
     "addr:city": "Detroit",
     "addr:housenumber": "5200",
     "addr:postcode": "48202",
     "addr:street": "Woodward Avenue",
     "building": "yes",
     "name": "Detroit Institute of Arts",
     "opening_hours": "Tu-Th 09:00-16:00, Fr 09:00-22:00, Sa,Su 10:00-17:00",
     "tourism": "museum",
     "type": "multipolygon",
     "website": "http://www.dia.org/",
     "wikidata": "Q1201549",
     "wikipedia": "en:Detroit Institute of Arts"
   },
   "geometry": {
     ...
   },
   "id": "relation/1553447"                            <------- This is the id
}
```

**It's important that the same features in your original GeoJSON file and updated GeoJSON file use the same id values so they can be matched up, or the old tasks will be closed and new ones created, losing their statuses.**

For example, if an updated GeoJSON file contained new opening hours for the museum above, the feature in the updated GeoJSON file should contain an `id` with the value of `relation/1553447` so that it will be successfully matched with the existing task for the museum.

## Starting a rebuild

Click **Update tasks** on the challenge's management page, or in the challenge's menu in your challenge lists. For a challenge built from an Overpass query, the query opens in the [Overpass editor](/documentation/using-overpass-to-create-challenges/), where you can change it, run it again and click **Update tasks**. Any change to the query is saved. For other challenges, choose or drop a new GeoJSON file and click **Update tasks**. Updating takes a few seconds.

![The Update tasks page with a GeoJSON file chosen](/media/mr4-update-tasks-file.png){: .only-light}
![The Update tasks page with a GeoJSON file chosen](/media/mr4-update-tasks-file-dark.png){: .only-dark}

MapRoulette doesn't download tasks from a URL. If your challenge's tasks came from one, download that file and upload it on this page.

## What an update changes

- A feature with a new id creates a new task.
- A task whose feature changed gets the new geometry and properties, and keeps its status.
- An open task (created, skipped or too hard) whose id is missing from the update is closed.
- A closed task whose id is back in the update is opened again.

Tasks that mappers fixed, marked as not an issue or already fixed are left as they are. When the update finishes, MapRoulette shows how many tasks were created, updated, unchanged, reopened and closed.
