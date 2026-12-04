---
title: Runtime Configuration
---

The MapRoulette frontend is configured with `VITE_*` environment variables. They are read at runtime from an `env.json` file the browser loads before the app starts, so one built image can be reconfigured per deployment without rebuilding. In the Docker image, any `VITE_*` variables set on the container override the defaults from `.env.example` at start-up.

> Everything in `env.json` is downloaded by every visitor's browser, so don't put secrets in these variables.

| Variable | Purpose |
|:---------|:--------|
| `VITE_APP_NAME` | The name shown in the header and page titles |
| `VITE_APP_DESCRIPTION` | Used as the page's `description` meta tag |
| `VITE_API_BASE_URL` | Base URL of the MapRoulette backend. API v3 requests go to `/api/v3/` and the WebSocket to `/ws` on the same host |
| `VITE_ENABLE_WEBSOCKET` | Set to `true` for live updates over the WebSocket, such as task status changes and new notifications. Off by default |
| `VITE_OSM_SERVER` | Base URL of the OpenStreetMap website, used for links to OSM elements and profiles. Defaults to `https://www.openstreetmap.org` |
| `VITE_OSM_API_SERVER` | Base URL of the OpenStreetMap API. Defaults to `https://api.openstreetmap.org` |
| `VITE_NOMINATIM_BASE_URL` | Nominatim service used for location search. Defaults to `https://nominatim.openstreetmap.org` |
| `VITE_ID_EDITOR_SERVER_URL` | Where the external iD editor is opened. Defaults to `https://www.openstreetmap.org/edit` |
| `VITE_RAPID_EDITOR_SERVER_URL` | Where the Rapid editor is opened. Defaults to `https://rapideditor.org/edit` |
| `VITE_LEVEL0_EDITOR_SERVER_URL` | Where the Level0 editor is opened. Defaults to `https://level0.osmz.ru/index.php` |
| `VITE_SHORT_URL` | Base URL for short links in OSM changeset comments (e.g. `https://mpr.lt`). Short links are left out if unset |
| `VITE_DOCS_BASE_URL` | Root URL of the documentation site the app links to. Defaults to `https://learn.maproulette.org` |
| `VITE_ENABLE_PLUGINS` | Set to `true` to enable plugins. Off by default |
| `VITE_DEPLOYMENT_PLUGIN_URLS` | Comma-separated URLs of plugin bundles to load for every user |

There is no setting for the Overpass server. Overpass queries run in the browser against the server each user sets in **Account Settings**, which defaults to `https://overpass-api.de/api/interpreter`.

## API v3

Challenge building and rebuilding (`PUT /api/v3/challenges/:id/tasks`) and access tokens use API v3, which is served by a separate server in the backend repository's `api-v3/` directory, not by the Scala backend. Route `/api/v3/` on the `VITE_API_BASE_URL` host to it. Its `APPLICATION_SECRET` must match the Scala backend's, and its `ALLOWED_ORIGINS` must include the frontend's origin.

## Serving the build

The Docker image serves the build with nginx (`docker/nginx.conf`). If you serve `dist/` some other way, don't cache `index.html` or `env.json`, and return a 404 for missing files under `/assets/` rather than falling back to `index.html`. Files in `/assets/` have a hash in their name and can be cached indefinitely.

## Plugins

Plugins are separately built JavaScript bundles that MapRoulette loads at runtime. None ship with the frontend. Plugins are off unless `VITE_ENABLE_PLUGINS` is `true`; while off, no plugins load and the **Plugins** settings tab is hidden. Use `VITE_DEPLOYMENT_PLUGIN_URLS` to load plugins for everyone on your deployment. Individual users can also add a plugin from **Account Settings → Plugins** by pasting the URL of its bundle.
