---
title: Creating a Challenge
redirect_from:
  - /documentation/setting-basemap-for-challenge/
---

To create a challenge, open **Manage** from the menu under your avatar, go to **Challenges**, and click **Create Challenge**. If you haven't made a challenge before, read [What makes a good challenge](/documentation/good-challenges/) first.

## 1. Choose where the tasks come from

You can provide tasks for your challenge in two ways:

- **an Overpass query**, which finds OpenStreetMap elements that match some criteria you choose, such as cafés without opening hours. Each matching element becomes a task.
- **a GeoJSON file** that you've prepared; each feature becomes a task. You can prepare this data however you want: another (OSM-compatible) dataset, a validator program, or your own analysis.

## 2. Build the tasks

For an Overpass query, write the query, choose the area to search, and run it. You'll be able to preview the resulting tasks on a map and adjust your query before moving on. See [Building tasks with Overpass](/documentation/overpass/) for more details.

For a file, choose the file to upload or drag-and-drop it onto the upload form. Every feature in the file needs to have an `id` that is unique within the challenge, and stays the same when you update the file later. See [Task files](/documentation/task-files/) for more info.

Nothing is actually uploaded to the server until you create the challenge at the end of step 3.

## 3. Fill in the details

**Name:** A few words that say what the challenge fixes and where, such as "Redraw basketball court nodes as areas in the US". Names don't have to be unique.

**Description:** A short description of what problem the challenge is intended to fix and why. This is shown to mappers when browsing challenges. Markdown formatting is allowed here.

**Instructions:** Detailed instructions for mappers on how to complete each task. These are shown in the sidebar when mappers are viewing or editing a specific task in the challenge. Markdown formatting is allowed here too, as well as template syntax to insert values from the tasks' properties. See [Writing instructions](/documentation/writing-instructions/) for more details on the syntax, and advice on how to write good instructions.

**Difficulty:** Easy, Normal or Expert. This helps mappers pick challenges to work on that are suitable for their level of experience with OSM editing.

**Changeset comment:** The default changeset comment to use when completing a task. This will be auto-filled in the changeset comment field in iD, JOSM, and most other editors. Mappers can still tweak or override the string when uploading a fix. MapRoulette automatically adds a `#maproulette` hashtag and a link back to the task too.

**Changeset source:** The default value for the `source` tag on the changeset. Like the comment, this is auto-filled by most editors but can be overridden by the mapper. You can list multiple sources separated by semicolons.

**Imagery:** You can suggest a particular imagery layer for mappers to use when completing the task, either by picking from the Editor Layer Index catalog or providing a custom raster tileset URL. If you don't pick anything, mappers will see the default imagery selected by their editor.

**Project:** You can add the challenge to a project in order to share control of it with that project's managers. This is optional; if you don't add it to a project, only you will be able to manage it.

## Next steps

The new challenge starts out unlisted: anyone with its link can find it and work on it, but it isn't shown when mappers browse or search. Before making it public, try a few of the tasks out yourself and fix anything that's unclear in the instructions. See [Publishing, pausing and archiving](/documentation/publishing-and-archiving/) for more about managing your challenge's lifecycle.

You can edit the challenge's instructions or other details later if you want, and you can also [update its tasks](/documentation/updating-tasks/) to remove stale ones or add new ones.
