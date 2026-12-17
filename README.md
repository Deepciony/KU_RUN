# KU RUN Check-in

Monorepo for the KU RUN check-in system: event registration, daily check-in, proof verification and monthly rewards for Kasetsart University running events.

Merged from [KU-RUN-Check-in-Frontend](https://github.com/Cyber-Geek-Club/KU-RUN-Check-in-Frontend) and [KU-RUN-Check-in-Backend](https://github.com/Cyber-Geek-Club/KU-RUN-Check-in-Backend) with `git subtree`, so the full history of both is kept.

## Layout

```
.
├── frontend/            SvelteKit 2 + Svelte 5 app (adapter-node), pnpm
│   ├── src/routes/      pages: auth/, student/, officer/, organizer/
│   ├── src/lib/         shared api client, utils, data
│   ├── static/          public assets
│   └── tests/e2e/       Playwright specs
├── backend/             FastAPI + SQLAlchemy (async, PostgreSQL)
│   ├── main.py          app entry point
│   ├── src/             api/ crud/ models/ schemas/ services/ utils/ database/ migrate/
│   ├── scripts/         DB helpers, one-off SQL, standalone check-in server
│   └── tests/           pytest
├── deploy/nginx/        nginx load-balancer config
├── docs/
│   ├── frontend/        user manual, feature guides
│   └── backend/         API, scheduler, Strava, fix notes
└── .github/workflows/   frontend-* and backend-* CI / deploy jobs (path-filtered)
```

## Run locally

Backend (Python 3.12, PostgreSQL):

```bash
cd backend
cp .env.example .env          # fill in DATABASE_URL, SMTP, API_KEY
python -m venv .venv && .venv/Scripts/activate   # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Frontend (Node 22, pnpm 9):

```bash
cd frontend
cp .env.example .env          # VITE_API_BASE_URL -> backend URL
pnpm install
pnpm dev                      # http://localhost:5173
```

Tests: `cd backend && pytest` · `cd frontend && pnpm check && pnpm test:e2e`

## CI / deploy

| Workflow | Trigger | Does |
|---|---|---|
| `frontend-ci` | any push/PR touching `frontend/` | typecheck + build |
| `frontend-e2e` | push/PR to `master` | build + Playwright |
| `backend-ci` | push to `staging`/`feature/*`, PR to `master`/`staging` | pytest on Postgres |
| `frontend-deploy`, `backend-deploy` | push to `master` | self-hosted Windows VPS |
| `*-deploy-staging` | push to `staging` | self-hosted Windows VPS (staging) |

Deploy jobs expect one clone of this repo on the VPS at `...\KU-run\KU-RUN-Check-in` (staging: `KU-RUN-Check-in-Staging`). The backend's `env\` venv and `KURunService*.exe` live inside its `backend\` folder.

`.env` files are not committed; copy from `.env.example`.
