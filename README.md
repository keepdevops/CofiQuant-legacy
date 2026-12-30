# CofiQuant-legacy

**Legacy codebase** for **CofiQuant** (formerly **TradePulse**). CofiQuant itself is private and is not linked from this repository.

Owner: **Bret Kuhne, Coficube LLC**.

This repo is a Panel-based trading / market-analysis UI with optional FastAPI integration, auth helpers, DuckDB/SQLite data paths, and ZeroMQ message-bus utilities. Internally, many modules and docs still use the TradePulse name and `tradepulse` conda environment.

## What this project does

Verified against the current tree:

- **Modular Panel UI** — tabbed panels for Data, Models, Portfolio, AI, Charts, Alerts, and System (`modular_panels/`, `modular_panel_ui_main_refactored.py`)
- **Data handling** — file browsing/upload, DuckDB/SQLite paths via `config.json`, and data managers under `ui_components/`
- **ML / AI UI** — model panels and AI strategy UI including ADM, CIPO, and BICIPO options (`modular_panels/models*`, `modular_panels/ai/`)
- **Auth** — JWT / encryption / RBAC helpers under `auth/` (secrets from environment variables)
- **API** — FastAPI app and endpoint modules under `api/`
- **Message bus** — ZeroMQ server/client (`message_bus_server.py`, `utils/message_bus_client.py`)
- **Docker** — multiple `docker-compose*.yml` / `Dockerfile*` variants for stacks and services

There is **no** root `main.py`, and the old `data_grid/`, `models_grid/`, and `ai_module/` packages are **not** present as Python modules in this tree (Docker service names may still reference them as stubs).

## Quick start

### Prerequisites

- Python **3.10** (as pinned in `environment.yml`; other 3.x versions may work with pip)
- Conda or Mamba (recommended)
- Optional: Docker / Docker Compose for containerized stacks

### Installation

1. Clone the repository and stay at the **repository root** (do **not** `cd TradePulse` — that subdirectory only contains a placeholder README):

```bash
git clone https://github.com/keepdevops/CofiQuant-legacy.git
cd CofiQuant-legacy
```

2. Create the conda environment from `environment.yml` (env name: `tradepulse`):

```bash
mamba env create -f environment.yml
conda activate tradepulse
```

3. Optionally install or refresh pip requirements:

```bash
pip install -r requirements.txt
```

4. Configure secrets (never commit `.env`):

```bash
cp .env.example .env
# Edit .env with real secret values
# Optionally edit config.json for non-secret settings
```

Required environment variables (names only; see `.env.example` for related optional vars):

| Variable | Purpose |
|----------|---------|
| `POSTGRES_PASSWORD` | PostgreSQL password for Docker Compose |
| `GF_SECURITY_ADMIN_PASSWORD` | Grafana admin password (modular / v10.9 stacks) |
| `JWT_SECRET` | Signing key for JWT auth tokens |
| `ENCRYPTION_KEY` | Fernet key for encrypting sensitive fields |
| `ADMIN_PASSWORD` | Password for bootstrap admin user |

## Launchers

There is no root `main.py`. Use one of these entry points from the repository root (after activating `tradepulse` and installing dependencies such as `panel`, `pandas`, `duckdb`, and `yfinance`).

| Script | Role | Verified status |
|--------|------|-----------------|
| `run_tradepulse_app.py` | Modular Panel UI on port **5006** via `create_refactored_modular_ui()` | **Works** when deps are installed — builds Data/Models/Portfolio/AI/Charts/Alerts/System panels |
| `launch_modular_ui.py` | Same modular UI (dependency checks, then `create_refactored_modular_ui()`) | **Works** (same stack as above) |
| `simple_launcher.py` | Lightweight placeholder tab UI on port **5006** | **Works** — creates a simple Tabs layout |
| `launch_unified_server.py` | FastAPI + Panel unified server on port **8000** (`uvicorn`) | **Partially works** — FastAPI app imports and exposes `/`, `/health`, `/api/health`, `/panel`, `/status`; full API router include currently hits a missing `api.endpoints.file_upload_endpoints` circular/import issue |
| `launch_integrated_ui.py` | Integrated Panel UI (`integrated_panels.integrated_panel_ui`) | **Does not start** — imports `integrated_panels.system_monitoring.health_monitor`, which is missing from the tree |

Related helpers (not the primary launchers above): `launch_fastapi_server.py` (API-only via `api.fastapi_server`), `launch_demo_ui.py`, `launch_panel_ui.py`, `launch_file_browser.py`, `message_bus_server.py`.

Example:

```bash
python run_tradepulse_app.py
# or
python launch_modular_ui.py
# or
python simple_launcher.py
# or
python launch_unified_server.py
```

## Repository layout

Top-level application directories that exist today:

```
.
├── api/                 # FastAPI server, client helpers, endpoints
├── auth/                # Auth, sessions, RBAC, security utilities
├── data/                # Local DuckDB / SQLite data files
├── demo_panels/         # Demo / showcase Panel UI pieces
├── good/                # Collection of smaller “under 200 lines” file copies
├── integrated_panels/   # Integrated UI orchestration (partially incomplete)
├── modular_panels/      # Modular Data/Models/Portfolio/AI/Charts/Alerts/System panels
├── ui_components/       # Shared Panel components and data managers
├── ui_panels/           # Alternate / legacy panel UI building blocks
├── utils/               # Message bus client and shared helpers
├── TradePulse/          # Placeholder only (README stub — not the app root)
├── environment.yml      # Conda env `tradepulse` (Python 3.10)
├── config.json          # Non-secret configuration
├── .env.example         # Secret variable template
└── docker-compose*.yml  # Container orchestration variants
```

Archival / non-primary trees also present: `old/`, `old_tests/`, `quarantine_large_files/`.

## Configuration

- **`config.json`** — database paths (DuckDB/SQLite/PostgreSQL host settings), broker/demo mode, model list, visualization, alerts, portfolio, AI strategies, message bus host/port, logging
- **`.env` / `.env.example`** — passwords and cryptographic secrets (see table above)
- Do not put secrets in `config.json` or commit `.env`

## Docker

Multiple Compose files exist (`docker-compose.yml`, `docker-compose.modular.yml`, `docker-compose.v10.9.yml`, `docker-compose.fastapi.yml`, and others). Service names may still mention `data_grid` / `models_grid` / etc.; corresponding Dockerfiles in this tree are largely stub services, and those packages are not present as importable Python modules.

```bash
docker compose up
# or a specific variant, e.g.
docker compose -f docker-compose.fastapi.yml up
```

Ensure required Compose secrets are set in `.env` first.

## Message bus

Optional ZeroMQ bus:

```bash
python message_bus_server.py
```

Default port is configured in `config.json` under `message_bus` (typically `5555`). Client helpers live in `utils/`.

## Tests

There is no top-level `tests/` package. Some scripts live at the repo root (`test_*.py`) and under `old_tests/`.

## License

Licensed under the [Apache License 2.0](LICENSE). Copyright 2026 Bret Kuhne, Coficube LLC.
