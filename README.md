# LILA BLACK Player Journey Viewer

*See where players actually go, fight and loot on your map.*

> A level designer places loot in a new compound and hopes players will cross the river to reach it.
> Two weeks later, all she has is a spreadsheet of 89,000 event rows.

This is a web tool that draws five days of real match telemetry onto the game's minimaps: player paths, kills, deaths, loot and storm deaths, with heatmaps and a replay.

![A loot heatmap on Ambrose Valley, then a Lockdown match replaying with player trails](docs/assets/tour.gif)

## Why I built it

Telemetry is easy to collect and hard to read. A level designer doesn't think in rows. She thinks in places: *the river crossing*, *the warehouse*, *the south road*.

So I put the data back on the map. Every event is converted to the exact pixel on the minimap, so a heatmap blob sits on the building that caused it.

I built it as a take-home for LILA Games. The brief was one question: what would a level designer want to see?

## What it does

- **Heatmaps per map.** Loot, kills, deaths and storm deaths, with an opacity slider and a measure tool.
- **Match replay.** Pick any of 796 matches and scrub or play it back, with trails, a kill feed and a timeline.
- **Humans and bots told apart.** Every player is tagged, because bots behave very differently from people.
- **Filters that match how designers think.** By map, day and match, across Ambrose Valley, Grand Rift and Lockdown.

What the data said is in [INSIGHTS.md](INSIGHTS.md): loot is a purely human behaviour, human-vs-human fights are almost absent, and deaths pile up in the centre of the map.

## How it's built

React and Vite on the front, FastAPI and pandas on the back.

- **Server does the maths.** The API loads the parquet files once, converts coordinates and returns small JSON, so the browser stays light.
- **One coordinate transform** maps world positions to minimap pixels, with the y-axis flipped.
- **Humans vs bots from the player ID:** a UUID is a human, a short number is a bot.

Why each choice: [DECISIONS.md](DECISIONS.md). The code in more depth: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Run it yourself

The sample data is included in `backend/player_data`.

```bash
python -m venv backend/.venv
```

```bash
backend/.venv/Scripts/pip install -r backend/requirements.txt
```

```bash
backend/.venv/Scripts/python -m uvicorn backend.main:app --host 127.0.0.1 --port 8010
```

In a second terminal:

```bash
npm install
```

```bash
VITE_API_BASE_URL=http://127.0.0.1:8010 npm run dev -- --host 127.0.0.1 --port 5174
```

Open http://127.0.0.1:5174. On macOS or Linux use `backend/.venv/bin/` instead of `Scripts/`; in PowerShell set `$env:VITE_API_BASE_URL` first.

Live demo: https://lila-apm-assignment.vercel.app/

<details>
<summary><b>Settings, data layout and deploying</b></summary>

| Variable | Where | What it does |
|---|---|---|
| `VITE_API_BASE_URL` | frontend | Address of the API. Without it the app points at the hosted backend. |
| `DATA_PATH` | backend | Folder holding the day folders and `minimaps/`. Default `backend/player_data`. |
| `CORS_ORIGINS` | backend | Comma-separated allowed origins. Default is localhost on 5173 and 5174. |

Data layout: `February_10` to `February_14` (`.nakama-0` parquet files, one per player per match) and `minimaps/` with the three map images. February 14 is a partial day.

Deploy: the backend runs on Railway (`pip install -r backend/requirements.txt`, then `python -m uvicorn backend.main:app --host 0.0.0.0 --port $PORT`). The frontend runs on Vercel (Vite preset, `npm run build`, output `dist`) with `VITE_API_BASE_URL` set to the backend URL.

</details>

## Where it's going

- Clustering of common player routes.
- Side-by-side match comparison.
- Faster loading for very large matches.

---

A map is only good if the people on it go where you meant them to. Now you can check.
