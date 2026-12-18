---
title: Using the API
---

{% raw %}

Scripts and data pipelines can use the HTTP API at `https://maproulette.org/api/v3` to create challenges, keep their tasks up to date, and view activity of mappers who work on them.

This page covers common tasks; the OpenAPI document at [`/api/v3/openapi.json`](https://maproulette.org/api/v3/openapi.json) lists every endpoint, parameter and field.

> This API is new, and is still in development. See [this announcement](https://github.com/maproulette/maproulette-backend/issues/1320) for details about its status and stability.
{: .warning}

The older `/api/v2` API is being retired. Its API keys were disabled in October 2026.

## Personal access tokens

Scripts authenticate to the API with a personal access token. To create one, open **Settings** from the menu under your avatar, go to **Access tokens**, and click **New token**. Give it a name, an expiry and its scopes: e.g. `challenges:read` lets it read your challenges and their activity feeds, and `challenges:write` also lets it create, edit, update, archive and delete them.

The token is shown only once, so copy it somewhere safe. Anyone who has it can act as you. To use the token, send it as a bearer token in the `Authorization` header of each HTTP request your script makes:

```sh
export MR_TOKEN=mrt_...
curl -H "Authorization: Bearer $MR_TOKEN" https://maproulette.org/api/v3/me
```

Tokens stop working after 90 days without use, and you can revoke one at any time from the settings page. You can have up to 20.

## Creating a challenge

`POST /challenges` creates a challenge. `name`, `description`, `instruction`, `difficulty` (`easy`, `normal` or `expert`) and `changeset_comment` are required:

```sh
curl -X POST https://maproulette.org/api/v3/challenges \
  -H "Authorization: Bearer $MR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Review named motorway junctions in the USA",
    "description": "Motorway junction nodes are rarely named...",
    "instruction": "This junction has the name **{{name}}**...",
    "difficulty": "normal",
    "changeset_comment": "Removed destination names from motorway junctions",
    "imagery": "EsriWorldImagery"
  }'
```

The response is the new challenge, including its `id`. As on the website, it's owned by you and starts out unlisted, with no tasks. See [Creating a challenge](/documentation/creating-a-challenge/) and [Writing instructions](/documentation/writing-instructions/) for more details on the fields.

You can optionally provide a `metadata` object on the challenge JSON which holds arbitrary keys and values (up to 50 keys and 64 KB). MapRoulette doesn't do anything with this data, but you can use it to store annotations on your challenges that you can read back later. Don't store secrets here: anyone can view this metadata when fetching your challenge from the API.

## Uploading tasks

`PUT /challenges/{id}/tasks` adds tasks to a challenge, or replaces a challenge's tasks if it already had some. The body is NDJSON, one GeoJSON Feature per line, in the format described in [Task files](/documentation/task-files/), and can be gzipped:

```sh
jq -c '.features[]' tasks.geojson | gzip > tasks.ndjson.gz

curl -X PUT https://maproulette.org/api/v3/challenges/12345/tasks \
  -H "Authorization: Bearer $MR_TOKEN" \
  -H "Content-Type: application/x-ndjson" \
  -H "Content-Encoding: gzip" \
  --data-binary @tasks.ndjson.gz
```

The features are matched to the challenge's existing tasks by key (see [Updating a challenge's tasks](/documentation/updating-tasks/)). The upload is atomic (applied in full or not at all) and synchronous (a success or error response is sent right away; no need to poll for status afterwards). On success, the response object describes how many tasks were created or edited by the upload.

```json
{"created": 12, "updated": 3, "unchanged": 980, "reopened": 0, "closed": 5, "open_tasks": 412}
```

If the upload is invalid, the API will respond with a `422` and a list of errors (up to 100). Each error includes the line number, task key, and a JSON pointer to the part of the task that is the source of the problem.

If you run a QA tool or pipeline that continuously detects problems in OpenStreetMap (using the planet.openstreetmap.org replication files for exaple), you can safely upload the entire list of issues you detect to the challenge each time; just be sure to use the OSM element's `type/id` as the task key. New tasks will be created for new problems in the upload, existing tasks will be updated but their status kept, and tasks that have disappeared will be removed, so the resulting challenge exactly matches the set of detected issues.

## Editing a challenge

You can use `PATCH /challenges/{id}` to edit a challenge. It accepts the same JSON shape as the challenge creation endpoint, but all fields are optional, and it only edits the fields you send. Set a field to `null` explicitly to clear it. For example, to make an unlisted challenge public:

```sh
curl -X PATCH https://maproulette.org/api/v3/challenges/12345 \
  -H "Authorization: Bearer $MR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"visibility": "public"}'
```

## Reading challenges

`GET /challenges/{id}` returns a challenge. This includes the name, description, and other settings, as well as progress stats (counts of tasks in each state and resolution).

`GET /challenges?role=write` lists the challenges you can write to.

## Lists and pages

A list endpoint, such as `GET /challenges`, returns a JSON array. If there are more results, the response has a `Link` header with the URL of the next page. Request that URL (relative to `https://maproulette.org`) to get the next page. If the response has no `Link` header or returns no items, it means you've reached the end of the list.

## Following activity

`GET /events` is a feed of what happens on your challenges: tasks resolved, skipped, commented on, reopened or closed, and changes to the challenges themselves, such as uploads and visibility changes. In order to see a challenge's events, you need a role on it and a token with the `challenges:read` scope.

By default the feed covers every challenge you have a role on. `?challenge_id=123,456` limits it to specific challenges, and `type=resolved,commented` to specific event types. Each response is an array of events; the `Link` header can be used to fetch the next page.

```sh
curl -H "Authorization: Bearer $MR_TOKEN" \
  "https://maproulette.org/api/v3/events?challenge_id=12345&limit=1000"
```

Save the URL from the `Link` header, and fetch it at a future time to get only the events since your last request. Unlike other lists, the feed has no last page: every response has a `Link` header. When you've caught up, the response has fewer events than `limit` (possibly none); wait a while before following the next link again. To skip the history and start from now, pass `cursor=now` on your first request. Following the links never skips an event, but the newest events can take a little while to appear.

Please call this endpoint at a reasonable interval (like every hour) if possible; rate limits may be added later if it becomes necessary.

## Errors

The API returns errors in the [problem details](https://datatracker.ietf.org/doc/html/rfc9457) JSON format, with a `title`, a `detail`, and a `request_id` to include if you report a problem. `401` means the token is missing or expired, and `403` means the token's scope or your account's access isn't enough for the request. Other errors generally mean something is wrong with your request or that the action you requested can't be completed.

{% endraw %}
