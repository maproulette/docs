---
title: Building Tasks with Overpass
redirect_from:
  - /documentation/using-overpass-to-create-challenges/
---

{% raw %}

[Overpass](https://wiki.openstreetmap.org/wiki/Overpass_API) is a system for querying OpenStreetMap data. It lets you find elements with specific combinations of tags, or matching other critera. When you build a MapRoulette challenge from an Overpass query, each element the query returns becomes a task. MapRoulette runs the query in your browser against the public Overpass server, and saves it with the challenge so it can run again when you [update the tasks](/documentation/updating-tasks/).

More info about the Overpass Query Language can be found on the OSM Wiki:
- [Overpass QL reference](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL)
- [Overpass by example](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_API_by_Example)

## Example query

This query finds cafes without opening hours:

```
nwr[amenity=cafe][!opening_hours]({{area}});
out center;
```

`nwr` searches nodes, ways and relations at once. `{{area}}` is special syntax supported by MapRoulette which limits the search to the area you choose on the map. `out center` returns a point for each result, rather than the full geometry for ways and relations.

## Using Overpass in MapRoulette

When you create a challenge in MapRoulette using an Overpass query, MapRoulette opens the **Overpass Workbench**.

![screenshot of the Overpass workbench page, showing a query on the left and results on the map to the right](/media/overpass-workbench.png)

You can type your query in the panel on the left, then click "Run" to see the results on the map to the right. The workbench uses [overpass-api.de](https://overpass-api.de/) by default, but you can choose an alternate Overpass server in your MapRoulette settings page.

### Choosing the search area

MapRoulette supports a custom `{{area}}` placeholder which you can use in your queries. By default, the area is the rectangle that is in view on the map to the right. You can also pick a specific named area (like a city, province, or country) using the `**Find a place**` search bar on the map, or click `**Draw box**` to draw a rectangular region by hand.

You can use the `{{area}}` placeholder in Overpass expressions by adding it in parentheses to a query expression:

- `node[amenity=cafe];` returns all cafe nodes in the world
- `node[amenity=cafe]({{area}});` returns only those in the selected area

Some Overpass QL expressions don't support arbitrary areas; for those you can use the `{{bbox}}` placeholder, which works like area except it's always a bounding box (for named areas, it's the `bbox` of the chosen polygon).

Note that [Overpass Turbo](https://overpass-turbo.eu/) has its own placeholders, like `{{geocodeArea:...}}`, which are not supported by MapRoulette. Use "Find a place" and the `{{area}}` placeholder instead.

## Choosing between points or full geometry

MapRoulette tasks can either be points, or full geometries (lines or polygons), and whatever geometry you choose is shown to mappers as a preview when they select the task. Points are a good default choice, but lines/polygons can be useful for tasks involving roads, rivers, or large areas. The Overpass Workbench lets you pick which you want by checking or unchecking **Make every task a point**. This edits the Overpass query to use either `out center;` or `out geom;` depending on your choice.

Regardless of which option you choose, tasks will still be selected automatically when mappers open them in their editor. The geometry only affects task previews.

## Checking the results

After the query runs, MapRoulette shows the results on the map and lists any problems you may need to fix. Some warnings or errors you might encounter are:

- **Nodes in ways.** The results include nodes that are part of ways, which would each become a task of their own. This usually comes from a `>;` in the query that fetches each way's nodes.
- **Elements with no location** or **incomplete geometry.** The query didn't return enough data create task geometries for some elements. Check if you used `out;` instead of `out center;` or `out geom;`
- **Too many tasks.** A challenge can have at most 100,000 tasks. Try searching in a smaller area, or making the query more specific.
- **No results.** The query didn't find anything.

## Updating the tasks later

You can rerun the query again later to update the challenge with current OSM data (removing stale tasks and adding any new ones). Click "Update tasks" from the Manage page and the Overpass Workbench will reopen with the saved query and area. You can edit either one if you wish, then rerun the query and upload the results to refresh the challenge's tasks. Tasks that were completed already will not be overwritten. See [Updating a challenge's tasks](/documentation/updating-tasks/) for more details.

{% endraw %}
