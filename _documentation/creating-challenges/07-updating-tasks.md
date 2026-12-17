---
title: Updating a Challenge's Tasks
redirect_from:
  - /documentation/rebuilding-challenge-tasks/
---

After you create a challenge, OpenStreetMap keeps changing. Tasks in your challenge might get fixed outside of MapRoulette, and other new problems might get created. Updating a challenge's tasks lets you bring them in line with the current OSM data, while preserving the work that MapRoulette users have already done on the challenge.

To update a challenge's tasks, open it under **Manage** and click **Update tasks**. Upload a new version of the [task file](/documentation/task-files/), or for a challenge built from an [Overpass query](/documentation/overpass/), run the saved query again (changing it first if you need to) and upload the results.

## How uploads are matched to existing tasks

An upload is a complete list of tasks that the challenge _should_ have. MapRoulette automatically matches the features in the upload to the challenge's existing tasks by [key](/documentation/task-files/#keys).

- New tasks (those that appear in the upload but not in the challenge) get created
- Existing tasks have their definitions updated. If a mapper has resolved the task (i.e. marked as Fixed, Already Fixed, Not an Issue, or Can't Complete), that resolution is kept.
- Tasks which no longer appear in the upload are closed.
- Tasks that were previously closed and appear in the upload are reopened.

After this process, the set of tasks (active and resolved) in the MapRoulette challenge is exactly the same as the set provided in the uploaded data. Tasks which were resolved by mappers stay that way, even if the task definition was modified by the upload.

If something goes wrong and the upload can't be applied correctly, nothing is changed, and MapRoulette shows an error describing the problem(s) (see [Task files](/documentation/task-files/#errors)). It's safe to fix the errors in the file and retry the upload.

## Updating from a script

To update a challenge's tasks on a schedule, for example from a data pipeline, use the [API](/documentation/api/), which handles uploads the same way.
