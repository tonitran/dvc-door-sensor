# DVC Door Sensor

This repository is a **monorepo** for the full door-status stack: the backend and frontend live under one tree and one Git history (they are not submodules). Clone this repo once; work in `dvc-embedded/` and `dvc-landing-page/` as normal directories.

- `dvc-embedded/`: backend service that runs on a Raspberry Pi, reads door sensor state, logs history, and exposes REST endpoints.
- `dvc-landing-page/`: frontend pages served by Apache on the same Pi, showing current door status and historical logs.

## How It Works

1. The Raspberry Pi backend (`dvc-embedded/sensor.py`) reads GPIO input for door state.
2. The backend logs readings to SQLite and serves API endpoints such as `/door` and `/logs`.
3. The frontend (`dvc-landing-page`) calls those endpoints via `/device/*` proxy routes and renders:
   - current open/closed status (`index.html`)
   - historical chart view (`logs.html`)

## Repository Layout

```text
dvc-door-sensor/
├── dvc-embedded/      # Flask + Twisted + wiringPi backend
└── dvc-landing-page/  # Static frontend (HTML/CSS/JS)
```

## Backend (`dvc-embedded`)

- Main app: `sensor.py`
- Environment config: `runConfigs.py` (`PROD`, `LOCAL`, `NOPI`)
- Start locally (from `dvc-embedded/`):
  - `make run` (uses `flask run --host=0.0.0.0`)
- Basic test command:
  - `make test`

### API Endpoints

- `GET /door` - returns current door state with timestamp
- `GET /logs/<year>/<month>/<day>` - logs for a specific date
- `GET /logs?from=<ISO>&to=<ISO>` - logs within a time range

## Frontend (`dvc-landing-page`)

- Main status page: `index.html`
- Log chart page: `logs.html`
- Endpoint config: `configs.js` (`origin`)

The frontend expects Apache to proxy `/device` to the backend Flask host, for example:

- `/device/door` -> backend `/door`
- `/device/logs` -> backend `/logs`

## Deployment Notes

This project is intended for a Raspberry Pi + Apache setup:

- Serve `dvc-landing-page` as the web root for the public hostname.
- Run `dvc-embedded` via WSGI/Flask on the Pi.
- Configure Apache proxy rules so frontend calls to `/device/*` reach the backend service.

For detailed legacy deployment instructions, see:

- `dvc-embedded/README.md`
- `dvc-landing-page/README.md`
