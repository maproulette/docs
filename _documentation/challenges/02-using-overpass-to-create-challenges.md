---
title: Using Overpass to create Challenges
---

Overpass is a powerful query language for OSM. You can ask it things like "Show me all water fountains in Rome" or "Show me banks that are more than 1km away from a police station".

You can use Overpass queries directly in MapRoulette to generate tasks when you create a new Challenge. The query runs in your browser, so you see the tasks it makes before you create the challenge. This page is here to help you do this, and avoid common mistakes.

### A simple example

Imagine that you want to create a Challenge to have mappers look at bus stop nodes in a certain area. [This Overpass query](http://overpass-turbo.eu/s/Wh4) will give you all `highway=bus_stop` nodes in Salt Lake City:

```
area[name="Salt Lake City"]->.a;
node[highway=bus_stop](area.a);
out meta;
```

Explaining the full syntax of Overpass QL (the language this query is written in) is outside the scope of this article. Please look at the [language reference](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL), [examples](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_API_by_Example) and other Overpass related pages on the OSM wiki. OSM user Binette also has some [MapRoulette specific query examples](https://wiki.openstreetmap.org/wiki/User:Binnette/OverpassQueries) on their user page.

You can plug this query right into MapRoulette when you create a Challenge, and click **Run query**:

![The challenge form with an Overpass query entered](/media/mr4-create-challenge-overpass.png){: .only-light}
![The challenge form with an Overpass query entered](/media/mr4-create-challenge-overpass-dark.png){: .only-dark}

Each element in the results becomes a task. The results are drawn on the map, and any problems with them, such as elements without a location, are listed with them.

### Search area

Instead of naming an area in the query, you can add `{% raw %}{{area}}{% endraw %}` to a filter, like `{% raw %}nwr[shop]({{area}}){% endraw %}`. It stands for the search area: the map view, a box you draw with **Draw box**, or a place you pick with **Find a place**. `{% raw %}{{bbox}}{% endraw %}` is the bounding box of that area.

### Overpass server

Queries go to the Overpass server set under **Overpass server** on the **General** tab of your [Settings](https://maproulette.org/settings/general). It defaults to `https://overpass-api.de/api/interpreter`.

## Common Pitfalls

### Use `out geom` or `out center`

Ways and relations need a location to become tasks. `out geom` keeps their full geometry, and `out center` makes every task a point. The **Make every task a point** checkbox switches the query between the two. With a plain `out;` or `out meta;`, ways and relations are skipped.

### Settings statements

MapRoulette adds `[out:json]` to your query when it's missing. Don't ask for a different output format such as `[out:xml]`, as MapRoulette needs JSON.

### `{% raw %}{{bbox}}{% endraw %}`

MapRoulette replaces `{% raw %}{{bbox}}{% endraw %}` and `{% raw %}{{area}}{% endraw %}` with the [search area](#search-area). Other Overpass Turbo shortcuts, such as `{% raw %}{{geocodeArea:...}}{% endraw %}`, aren't supported. Use **Find a place** and `{% raw %}{{area}}{% endraw %}` instead.

### Beware of Recursions

Overpass lets you use recursion (`>`) to select all nodes belonging to a way, or all nodes and ways belonging to a relation. If you use recursion in a query to create Tasks in MapRoulette, you will often get more results than you expected. This is because tagged nodes of the way become Tasks too, as well as the Way itself, and MapRoulette warns about them. To avoid this, use `out geom`. So instead of...

```
way["highway"="path"](40.76,-111.90,40.81,-111.85);
out body;
>;
out skel qt;
```

... do this:

```
way["highway"="path"](40.76,-111.90,40.81,-111.85);
out geom;
```

### Timeouts

Complex queries or queries that span a large area can take a long time to complete. MapRoulette doesn't set a timeout of its own, so the Overpass server's default applies. If your query needs longer, use [Overpass's native `[timeout]` setting](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL#timeout:), or try a smaller area.

### A word on `out meta`

You don't need `out meta`. Tasks keep only each element's tags, not its version, changeset or last editor.

