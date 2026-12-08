# PL 5-Aside — Programming Language 5-A-Side Tournament

> A community football tournament for four programming-language squads, with a fair, automatic roster allocator and a live tournament site.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688?logo=fastapi&logoColor=white)
![Frontend](https://img.shields.io/badge/Frontend-Vanilla%20JS%20%2B%20Tailwind-38BDF8?logo=javascript&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

## Overview

**PL 5-Aside** is the site for a 5-a-side soccer tournament contested by four squads named after programming languages. Players are assigned to squads automatically through a **balanced roster algorithm** that respects positions and guaranteed minimums, so every team ends up competitive.

The app pairs a static, Tailwind-styled frontend with a small FastAPI backend. A single process serves both the website and the JSON API, and roster data is persisted to a plain JSON file — no database required.

## Teams

| Squad | Language |
| ----- | -------- |
| Python FC | Python |
| Go United | Go |
| TypeScript City | TypeScript |
| Java Athletic | Java |

- 32 registered players across four squads
- Squad capacity: **8** players each
- Positions: **MF**, **DF**, **FW** (parsed from the player handle suffix, e.g. `lawal_ajose_mf`)

## Features

- ⚖️ **Balanced roster allocation** — deterministic, position-aware team selection with a random tie-break.
- 🧩 **Position floors** — a squad can only take its last slot once it holds a minimum number of every position.
- 🔌 **Live JSON API** — the FastAPI backend is the source of truth, served alongside the static site.
- 💾 **Offline fallback** — the frontend mirrors state in `localStorage` if the API is unreachable.
- 🖥️ **Multiple pages** — landing page, tournament schedule/standings, team list and registered players.
- ♻️ **Reset** — clear the roster back to empty from the UI or API.
- 🎨 **Custom design system** — Tailwind CDN with a football-inspired dark/light theme.

## Tech Stack

| Layer | Technology |
| ----- | ---------- |
| Backend | FastAPI, Uvicorn |
| Persistence | JSON files (`roster.json`, `players.json`) |
| Frontend | HTML, vanilla JavaScript, Tailwind CSS (CDN) |
| Config | `python-dotenv` |

## Project Structure

```
pl-5-aside-frt/
├── backend/
│   ├── main.py           # FastAPI app: roster logic + static file server
│   ├── players.json      # The 32 player handles
│   ├── roster.json       # Persisted assignments (created at runtime)
│   ├── requirements.txt
│   └── .gitignore
├── frontend/
│   ├── index.html        # Landing / roster allocator
│   ├── team-list.html    # Squad overview
│   ├── players.html      # Registered players
│   ├── tournament.html   # Schedule & standings
│   ├── teams.js          # Allocation logic + API client
│   ├── players.js
│   └── README.md
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or newer

### Run (single process serves API + site)

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload      # http://localhost:8000
```

Open <http://localhost:8000> for the site, or <http://localhost:8000/api/roster> for the raw API.

To run on the port baked into `main.py` (8080):

```bash
python main.py
```

## Configuration

Create `backend/.env` (already git-ignored) with any secrets you need:

```env
API_KEY=your-admin-key
SECRET_KEY=your-secret-key
```

`API_KEY` guards admin-only actions; the roster assignment and read endpoints are public.

## API Reference

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `GET` | `/api/roster` | Roster, player list, teams, capacity and counts |
| `GET` | `/api/health` | Health check with capacity and team list |
| `POST` | `/api/assign` | Assign a player to the most balanced squad (`{ "player": "name_df" }`) |
| `POST` | `/api/reset` | Clear the roster |

`POST /api/assign` is idempotent for an already-assigned player and returns `409 ROSTER_FULL` when all squads are full.

## How Allocation Works

Each new player is placed using five rules, mirrored in both `backend/main.py` and `frontend/teams.js`:

1. Consider only squads with a free slot.
2. Among those, keep the squads with the **fewest players in this position**.
3. Among those, keep the squads with the **fewest players overall**.
4. Drop any squad that would fill its last slot while still below the guaranteed minimum for a position.
5. Pick randomly among the remaining candidates.

This keeps every squad balanced by both position and size while staying unpredictable.

## Deployment

The backend serves the static frontend, so a single deployment target is enough (Render, Railway, Fly.io, a VPS, etc.):

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

Ensure `backend/` is the working directory so `players.json` and `roster.json` resolve correctly, and mount a persistent volume if you want rosters to survive restarts.

## License

Released under the [MIT License](LICENSE).

## Author

**Lawal Ajose** — Lagos, Nigeria
[GitHub](https://github.com/lawalajose) · [ajoselawal@gmail.com](mailto:ajoselawal@gmail.com)
