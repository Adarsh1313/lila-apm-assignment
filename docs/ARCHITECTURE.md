# Architecture

Raw parquet telemetry in, interactive minimap views out.

```
backend/player_data/*.nakama-0 (parquet)
        |  pyarrow + pandas, loaded once at start-up
        v
FastAPI (backend/main.py)  ->  JSON (and Plotly figures on some endpoints)
        |  fetch
        v
React + Vite (src/app)  ->  minimap viewport, heatmaps, replay, Recharts charts
```

## Code map

| Path | What it does |
|---|---|
| `backend/main.py` | The API: health, map config, heatmap points, matches, replay, player profiles, telemetry charts. |
| `backend/data_loader.py` | Reads every `.nakama-0` parquet file in the five day folders and tags each row with its day. |
| `backend/data_processor.py` | Cleans the combined table and adds the fields the API needs. |
| `backend/store.py` | Holds the processed data in memory for the life of the server. |
| `backend/utils.py` | Event names, per-map scale and origin, human/bot detection, `world_to_pixel`. |
| `backend/visualizations.py` | Builds Plotly figures served by the `/api/...` figure endpoints. |
| `src/app/pages/` | Landing, map analysis (heatmaps), telemetry, match replay, player profiles. |
| `src/app/components/MapViewport.tsx` | Zoomable minimap container used by the map pages. |
| `src/app/context/AppDataContext.tsx`, `src/app/lib/data.ts` | Shared state and the API client. |

## Key flows

**Heatmap.** The map page asks `/api/heatmap-points` with the map, day and match filters. The server returns pixel positions per event type and the page paints them over the minimap.

**Replay.** `/api/replay-match` returns every player's positions and events for one match, already in pixel space. The page steps a clock through them and draws trails, markers and the kill feed.

**Coordinates.** Each map has an origin and a scale. A world point becomes `u = (x - origin_x) / scale`, `v = (z - origin_z) / scale`, then `pixel_x = u * image_size` and `pixel_y = (1 - v) * image_size`. The y flip is because images start at the top-left.

## Safety nets

- `utils.py` asserts a known world point lands on its known pixel when the module loads.
- Unreadable parquet files are logged and skipped rather than stopping start-up.
- A missing day folder is skipped with a warning; start-up fails only if no data loads at all.
- CORS origins come from `CORS_ORIGINS`, so a deployed frontend is allowed explicitly.
