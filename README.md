# Dogwalker

A mobile web app for independent dog walkers: record a walk, log what happened, and (soon) text the owner a link to a
polished report.

**Status:** work in progress. A walker can sign in, manage dogs, and run a walk from start to finish. The shareable
report, the app's main point, is the next thing to build. See [TODO.md](TODO.md).

<img src="docs/live-walk.png" alt="A walk in progress, with one-tap buttons for logging events" width="300">

## What works today

- **Dogs:** add and edit dogs with owner names and notes.
- **Walks:** start a walk, log pee, poop, water, food and notes with one tap, and finish it. The dashboard shows the
  walk in progress, and past walks are listed.
- **Local-first recording:** the active walk is saved on the phone and synced when it can be, so a refresh or a lost
  connection doesn't lose it.
- **Installable app (PWA)** with push notifications. If live GPS recording stops, for example because the phone locked,
  the walker gets an alert.

Accounts are created from the command line; there is no public sign-up.

## Planned

- A public report page for each walk, with an unguessable link and no login
- Route maps, recorded live or uploaded as a `.gpx` file from a watch or Strava. A web app can't track in the
  background on iOS ([test results](docs/gps-findings.md)).
- Photos and a written summary
- A public walker profile with client reviews

The full plan is in [docs/PRD.md](docs/PRD.md).

## Run it locally

With Docker:

```sh
git clone https://github.com/aidanlenahan/dogwalker.git && cd dogwalker
cp .env.example .env          # set POSTGRES_PASSWORD
docker compose up
```

Once it's running, create a walker account in another terminal, then sign in at <http://localhost:5173>:

```sh
docker compose exec backend python -m app.cli create-user yourname --display-name "Your Name"
```

Without Docker you need Python 3.12+, [uv](https://docs.astral.sh/uv/), Node.js 22+ and PostgreSQL. Set the
`DOGWALKER_*` values in `.env`, then run each half in its own terminal:

```sh
cd backend && uv sync && uv run alembic upgrade head && uv run uvicorn app.main:app --reload
```

```sh
cd frontend && npm ci && npm run dev
```

## Tests

```sh
cd frontend && npm test && npm run lint
```

```sh
cd backend && uv run pytest      # needs the database URLs from .env; the test database is wiped on every run
```

## Layout

| Path | What's there |
|---|---|
| `frontend/` | React, TypeScript and Vite app, with the service worker in `src/sw` |
| `backend/` | FastAPI, SQLAlchemy and Alembic, with PostgreSQL |
| `deploy/`, `cloudflared/` | systemd units, deploy script and Cloudflare Tunnel config |
| `docs/` | Product plan and GPS findings |

## License

[MIT](LICENSE)
