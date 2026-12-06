# Decisions

The choices behind the viewer, one line each. Numbers and assumptions are in [INSIGHTS.md](INSIGHTS.md).

## Data

- **Pandas and PyArrow over DuckDB**, because it was simpler to wire into the Python API and quick to transform. DuckDB would suit much bigger data.
- **Load everything into memory at start-up**, because the five days are about 89,000 rows. Each request then only filters a dataframe.
- **Human or bot from the ID format**, because the data has no flag: a UUID user ID is a human, anything else is a bot.
- **"Extracted" inferred, not read**, because there is no extraction event. A player whose last event is a position update, with no death after, is treated as having survived.
- **Loot and kill events as the stand-in for "busy areas"**, because the data has no traffic or density field.
- **February 14 marked as a partial day**, because it holds far fewer files than the others.

## Maps

- **One world-to-pixel function, used everywhere**, because every map needs the same origin, scale and flipped y-axis to line up with its image.
- **Per-map scale and origin kept in one table** (`MAP_CONFIGS`), because the three maps differ and a mistake would shift every dot.

## Architecture

- **FastAPI between data and browser, over static files in the frontend**, because heavy processing and coordinate maths stay off the client.
- **React over Streamlit**, because filters, replay controls and map overlays need more control than a quick dashboard gives.
- **Recharts for the telemetry charts and an image-plus-overlay for the maps**, over a custom WebGL renderer, because it gave interactive views without building a rendering layer.
- **Vercel for the frontend, Railway for the backend**, because both deploy from a repo with almost no setup and give a shareable link.
- **API address from one env variable**, because the same build runs locally and in production.
