---
title: Moving from MapRoulette 3 to MapRoulette 4
---

MapRoulette 4 is a new frontend on the same server, so your account, projects, challenges and tasks carry over unchanged. Anything not listed here works the same way as before.

## For mappers

| In MR3 | In MR4 |
|:-------|:-------|
| Imagery from the OSM editor layer index | A fixed set of base layers, plus your own XYZ or WMS layers. See [Setting your Map Base Layer](/documentation/setting-your-map-base-layer/) |
| Mapillary, KartaView and OSM data overlays | Not on the task map. Use the overlays in the iD editor instead |
| Embedded Rapid editor | The embedded editor is iD. Rapid opens externally. See [Editing inside MapRoulette](/documentation/id-editor/) |
| Saving, importing and exporting widget layouts | Not available |
| Tag Fix tasks approved with a Yes/No panel | The suggested tags are applied in iD for you to review and save. See [Editing inside MapRoulette](/documentation/id-editor/) |
| MapRoulette Tags | Not available |
| Following other users | Not available |
| Public user profile pages | Not available. Your own stats are on your dashboard |
| Reviewing tasks | Only available if your deployment enables plugins and loads a review plugin |
| Global, challenge and project leaderboards | Not available |
| API key in user settings | Access tokens under **Account Settings → Access tokens**. They only work with `/api/v3/` endpoints |
| `m/`, `n/` and `p/` search commands | `p/` is now `p:`. `n/` place search moved to [Explore Challenges](/documentation/discovering-challenges/). `m/` coordinate jumps are gone. See [Searchbox Short Commands](/documentation/searchbox-short-commands/) |

## For challenge managers

| In MR3 | In MR4 |
|:-------|:-------|
| Styling task features by property | Not available. Simplestyle properties in the GeoJSON still work. See [Styling Task Features](/documentation/styling-task-features/) |
| Preferred and restricted MR Tags | Not available |
| Change-file (`.osc`) cooperative tasks | Can only be opened in JOSM |
| Overpass queries run by the server | Run in your browser against the Overpass server set in **Account Settings**, with a preview of the tasks before the challenge is created. See [Using Overpass to create Challenges](/documentation/using-overpass-to-create-challenges/) |
| Remote GeoJSON (a URL MapRoulette fetches tasks from) | Not available. Download the file and upload it instead |
| Challenge snapshots | Not available |
| Virtual challenges and virtual projects | Not available in the app, but still in the API |

## For server administrators

- The frontend requires maproulette-backend v4.13.0 or newer, plus the API v3 server routed at `/api/v3/`. See [Runtime Configuration](/documentation/runtime-configuration/#api-v3).
- Settings are renamed from `REACT_APP_*` to `VITE_*`, for example `REACT_APP_MAP_ROULETTE_SERVER_URL` is now `VITE_API_BASE_URL` and `REACT_APP_TITLE` is now `VITE_APP_NAME`. See [Runtime Configuration](/documentation/runtime-configuration/).
- Base layers are bundled with the frontend instead of coming from the editor layer index. `REACT_APP_ADDITIONAL_INDEX_LAYERS`, `REACT_APP_DEFAULT_MAP_LAYERS`, `REACT_APP_DEFAULT_MAP_LAYER_ID`, `REACT_APP_MAP_LAYER_API_KEYS` and `src/customLayers.json` are gone. See [Map Layer Management](/documentation/map-layer-management/).
- `REACT_APP_IMAGERY_OPENSTREETCAM`, `REACT_APP_MAPILLARY_CLIENT_TOKEN` and `REACT_APP_OSM_DATA_OVERLAY` are gone along with the overlays.
- `REACT_APP_MAP_ROULETTE_SERVER_WEBSOCKET_URL` is gone. The WebSocket address comes from `VITE_API_BASE_URL`, and WebSocket features are off unless `VITE_ENABLE_WEBSOCKET` is `true`.
- Plugins are off unless `VITE_ENABLE_PLUGINS` is `true`.
- `REACT_APP_SERVER_API_KEY` is gone. The backend no longer accepts API keys.
- `REACT_APP_EMAIL_ENFORCEMENT` is gone, so challenge owners are no longer required to give an email address.
