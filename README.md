<div align="center">

<img src=".github/assets/banner.svg" alt="ASTRA — Advanced Space Terrain and Radiation Analytics" width="100%" />

<h3>Advanced Space Terrain &amp; Radiation Analytics</h3>
<p><em>AI-driven space-weather intelligence and radiation risk forecasting for geostationary satellites</em></p>

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.136-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=0A0E1A)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.2-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![TimescaleDB](https://img.shields.io/badge/TimescaleDB-PG16-FDB515?style=for-the-badge&logo=postgresql&logoColor=0A0E1A)](https://www.timescale.com/)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-Unspecified-lightgrey?style=for-the-badge)](#-license)

<p>
<a href="#-overview">Overview</a> ·
<a href="#-architecture">Architecture</a> ·
<a href="#-tech-stack">Tech Stack</a> ·
<a href="#-getting-started">Getting Started</a> ·
<a href="#-api-reference">API</a> ·
<a href="#-contributing">Contributing</a>
</p>

</div>

<br/>

## 📋 Table of Contents

- [🌌 Overview](#overview)
- [✨ Features](#features)
- [🏗️ Architecture](#architecture)
- [🛠️ Tech Stack](#tech-stack)
- [📁 Project Structure](#project-structure)
- [🧠 Machine Learning](#machine-learning)
- [📡 Data Sources](#data-sources)
- [📚 API Reference](#api-reference)
- [⚡ Getting Started](#getting-started)
- [🔐 Environment Variables](#environment-variables)
- [☁️ Deployment](#deployment)
- [🤝 Contributing](#contributing)
- [📄 License](#license)
- [🙏 Acknowledgments](#acknowledgments)

<br/>

<a name="overview"></a>

## 🌌 Overview

ASTRA — **Advanced Space Terrain & Radiation Analytics** — describes itself, in its own API metadata, as an *"AI-based space radiation forecasting system for ISRO geostationary satellites."* It continuously ingests real-time space-weather telemetry, runs it through a multi-task deep learning model, and turns raw particle-flux and geomagnetic readings into a live, actionable risk level.

Geostationary satellites sit in one of the harshest radiation environments Earth orbit has to offer. Solar flares and coronal mass ejections (CMEs) can upset onboard electronics, degrade solar arrays, and force operators into defensive safe-mode. ASTRA's job is to shorten the gap between *"a storm is coming"* and *"the satellite already knows."*

|  |  |
|---|---|
| **Services** | 4 — backend API · data pipeline · ML pipeline · frontend |
| **Data sources** | NOAA SWPC · GOES-16 · NASA DONKI |
| **Forecast model** | Multi-task PyTorch LSTM (flare class + CME arrival + in-flight gate) |
| **Storage** | TimescaleDB (PostgreSQL 16) + Redis |
| **Live channel** | REST API + WebSocket (`/ws/live`) |

> **Note:** ASTRA is a forecasting and research platform, not a certified operational space-weather warning system. For mission-critical decisions, always cross-reference official NOAA SWPC and ISRO advisories.

<br/>

<a name="features"></a>

## ✨ Features

- 🛰️ **Continuous telemetry ingestion** from NOAA SWPC, GOES-16, and NASA DONKI, normalized and quality-checked before storage
- 🧠 **Multi-task forecasting model** — a single LSTM trunk jointly predicts solar flare class, CME arrival time, and CME in-flight probability
- ⏱️ **Time-series storage** on TimescaleDB with a Redis caching layer for low-latency reads
- 🔌 **REST API + live WebSocket stream** (`/ws/live`) built on FastAPI, with auto-generated Swagger/OpenAPI docs
- 💻 **Cinematic dashboard** — React 19 + TypeScript SPA with a Three.js 3D satellite hero, Recharts telemetry timelines, and GSAP/Lenis-driven smooth-scroll animation
- 🤖 **Gemini-powered insights panel** via the `@google/genai` SDK
- 🐳 **One-command local stack** with Docker Compose (Postgres, Redis, backend, data pipeline)
- ☁️ **Cloud-ready deployment manifest** for Render.com — web service, background worker, managed Redis and Postgres
- ✅ **CI on every push/PR** — backend syntax linting (flake8) and frontend type-checking (`tsc --noEmit`)

**Risk severity scale** (as returned by `risk_level` across the API):

| Level | Indicator |
|---|:---:|
| `LOW` | 🟢 |
| `MEDIUM` | 🟡 |
| `HIGH` | 🟠 |
| `CRITICAL` | 🔴 |

<br/>

<a name="architecture"></a>

## 🏗️ Architecture

ASTRA is a four-service pipeline: external telemetry is **ingested**, **stored**, **forecast**, and **served** — end to end, from raw solar-wind readings to a risk badge on a dashboard.

```mermaid
flowchart TB
    NOAA["NOAA SWPC<br/>Solar wind · Bz/Bt · Kp"]:::source
    GOES["GOES-16<br/>Proton / electron flux"]:::source
    DONKI["NASA DONKI<br/>CME &amp; flare events"]:::source

    SCHED["Scheduler<br/>(APScheduler)"]:::pipeline
    QUAL["Data Quality Checks"]:::pipeline
    FEAT["Feature Engineering"]:::pipeline

    DB[("TimescaleDB")]:::storage
    CACHE[("Redis Cache")]:::storage

    LSTM["CMEFlareLSTM<br/>multi-task model"]:::ml
    LOOP["Forecast Loop"]:::ml

    API["FastAPI REST"]:::backend
    WS["WebSocket /ws/live"]:::backend

    UI["React Dashboard<br/>Vite · TanStack Query · Three.js"]:::frontend

    NOAA --> SCHED
    GOES --> SCHED
    DONKI --> SCHED
    SCHED --> QUAL --> FEAT --> DB
    FEAT -.-> CACHE
    DB --> LSTM --> LOOP --> DB
    DB --> API
    CACHE --> API
    API --> WS
    API --> UI
    WS --> UI

    classDef source fill:#161B33,stroke:#4FD1E8,color:#E8ECF4,stroke-width:1px
    classDef pipeline fill:#1B2340,stroke:#4FD1E8,color:#E8ECF4,stroke-width:1px
    classDef storage fill:#0A0E1A,stroke:#F5A623,color:#E8ECF4,stroke-width:2px
    classDef ml fill:#2A1B33,stroke:#F5A623,color:#E8ECF4,stroke-width:1px
    classDef backend fill:#0F2A2E,stroke:#34D399,color:#E8ECF4,stroke-width:1px
    classDef frontend fill:#141A2E,stroke:#E8ECF4,color:#E8ECF4,stroke-width:2px
```

### Component Breakdown

| Service | Responsibility | Key Tech | Entry Point |
|---|---|---|---|
| **`astra-backend`** | REST API + WebSocket broadcaster | FastAPI, async SQLAlchemy, Redis | `main.py` |
| **`data_pipeline`** | Scheduled ingestion, validation, feature engineering | httpx, asyncpg, APScheduler, loguru | `scheduler.py` |
| **`astra_ml_pipeline`** | Model training &amp; forecast generation | PyTorch, pandas, scikit-learn | `train.py`, `run_forecast.py` |
| **`astra_frontend`** | Dashboard SPA | React 19, Vite, Three.js, TanStack Query | `src/App.tsx` |

For a deeper dive, see [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

<br/>

<a name="tech-stack"></a>

## 🛠️ Tech Stack

<table>
<tr><td valign="top">

**Backend**
- FastAPI 0.136 · Uvicorn
- SQLAlchemy 2.0 (async) · Alembic
- asyncpg · Redis (redis-py)
- Pydantic v2 / pydantic-settings
- python-jose · passlib[bcrypt] (JWT auth)
- httpx

</td><td valign="top">

**Machine Learning**
- PyTorch 2.2
- NumPy · Pandas
- scikit-learn
- PyArrow · joblib

</td></tr>
<tr><td valign="top">

**Frontend**
- React 19 · TypeScript 5.8
- Vite 6 · Express (`server.ts`)
- TanStack Query 5 · react-router-dom 7
- Recharts · Three.js
- GSAP · Lenis · Tailwind CSS 4
- `@google/genai` (Gemini API)

</td><td valign="top">

**Data &amp; Infrastructure**
- PostgreSQL 16 + TimescaleDB
- Redis 7
- APScheduler · loguru
- Docker &amp; Docker Compose · Nginx
- GitHub Actions (CI)
- Render.com (deployment)

</td></tr>
</table>

<br/>

<a name="project-structure"></a>

## 📁 Project Structure

<details>
<summary><strong>Click to expand the monorepo layout</strong></summary>

```
Astra-main/
├── astra-backend/              # FastAPI REST + WebSocket service
│   ├── routers/                 # forecast · history · risk · status
│   ├── main.py                  # app entrypoint & router registration
│   ├── database.py              # async SQLAlchemy engine/session
│   ├── models.py / schemas.py   # ORM models & Pydantic schemas
│   ├── websocket.py             # /ws/live broadcaster
│   ├── config.py                # env-driven Settings
│   └── Dockerfile
│
├── data_pipeline/               # Scheduled ingestion worker
│   ├── fetch_noaa.py            # solar wind · Bz/Bt · Kp
│   ├── fetch_goes.py            # GOES-16 proton/electron flux
│   ├── fetch_donki.py           # NASA DONKI CME & flare events
│   ├── feature_engineering.py
│   ├── data_quality.py
│   ├── scheduler.py             # APScheduler job orchestration
│   └── schema.sql
│
├── astra_ml_pipeline/           # Forecast modeling service
│   ├── model.py                 # CMEFlareLSTM architecture
│   ├── train.py / preprocessing.py
│   ├── inference.py / run_forecast.py
│   └── artifacts/                # saved model weights
│
├── astra_frontend/              # React 19 + TypeScript SPA
│   ├── src/components/           # Landing · Login · Dashboard · charts · 3D canvases
│   ├── src/App.tsx / main.tsx
│   ├── server.ts                 # Express dev/serve entry (port 3000)
│   └── Dockerfile                # multi-stage → nginx production build
│
├── docs/                         # ARCHITECTURE.md · API.md
├── .github/
│   ├── workflows/ci.yml          # lint + typecheck on push/PR
│   └── assets/banner.svg
├── docker-compose.yml            # postgres · redis · backend · data pipeline
└── render.yaml                   # Render.com deployment manifest
```

</details>

<br/>

<a name="machine-learning"></a>

## 🧠 Machine Learning

The forecasting core is **`CMEFlareLSTM`** — a single shared-trunk, multi-head network that jointly learns solar flare classification and CME arrival prediction from the same rolling window of solar-wind and X-ray features, mirroring how real operational forecasting systems share signal across related tasks.

```
Input (batch, 24 timesteps, 12 features)
        │
   LSTM(128) → Dropout(0.2)
        │
   LSTM(64)  → Dropout(0.2)
        │
   Dense(32) + ReLU        ← shared trunk
        │
        ├── Dense(1)              → CME arrival time (hours)
        ├── Dense(5) + Softmax    → flare class: None / B / C / M / X
        └── Dense(1) + Sigmoid    → CME "in-flight" gate
```

- **Regression head** predicts hours-to-arrival for an in-transit CME
- **Classification head** predicts flare intensity class, including a *"no flare expected"* class so the model isn't forced to always pick one
- **Auxiliary gate head** flags whether a CME is currently in flight at all — used to mask the regression loss, since arrival-time only makes sense mid-transit

Training (`train.py`) and inference (`inference.py`, `run_forecast.py`) both live in `astra_ml_pipeline/`; the serving loop periodically pulls fresh features from TimescaleDB and writes forecasts (tagged with a `model_version`, e.g. `cme_flare_lstm_v1`) back to the database for the API to serve.

<br/>

<a name="data-sources"></a>

## 📡 Data Sources

| Source | Provider | Data | Fetched By |
|---|---|---|---|
| **NOAA SWPC** | NOAA | Solar wind plasma, IMF Bz/Bt, Kp index | `fetch_noaa.py` |
| **GOES-16** | NOAA / NASA | Integral proton &amp; electron flux (10/50/100 MeV) | `fetch_goes.py` |
| **DONKI** | NASA | CME events &amp; solar flare catalog | `fetch_donki.py` |

A free `NASA_API_KEY` (instant signup, no card required) is available at [api.nasa.gov](https://api.nasa.gov) for DONKI access.

<br/>

<a name="api-reference"></a>

## 📚 API Reference

Base URL (local): `http://localhost:8000` · Interactive docs: `http://localhost:8000/docs`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/status` | Service info &amp; uptime |
| `GET` | `/api/v1/health` | Database &amp; cache connectivity check |
| `GET` | `/api/v1/forecast/latest` | Latest radiation / space-weather forecast |
| `GET` | `/api/v1/forecast/summary` | Forecasts at 60 / 180 / 1440-minute horizons |
| `GET` | `/api/v1/history?limit=` | Raw stored telemetry observations |
| `GET` | `/api/v1/risk/alerts` | Active geostationary radiation risk alerts |
| `WS`  | `/ws/live` | Real-time push stream of risk updates |

Full request/response shapes are documented in [`docs/API.md`](docs/API.md).

<br/>

<a name="getting-started"></a>

## ⚡ Getting Started

### Prerequisites

- [Docker](https://www.docker.com/) &amp; Docker Compose — for the backend stack
- [Node.js 20+](https://nodejs.org/) — for the frontend
- [Python 3.11+](https://www.python.org/) — for the ML pipeline (if running outside Docker)
- A free NASA API key from [api.nasa.gov](https://api.nasa.gov) (optional — `DEMO_KEY` works for light use)

### 1 · Backend stack (Docker Compose)

`docker-compose.yml` brings up Postgres (TimescaleDB), Redis, the backend API, and the data pipeline worker together:

```bash
git clone <your-fork-url>
cd Astra-main
cp .env.example .env      # fill in NASA_API_KEY, JWT_SECRET_KEY, etc.
docker compose up --build
```

### 2 · Frontend (run separately)

```bash
cd astra_frontend
npm install
npm run dev
```

### 3 · ML forecasting loop (optional, run separately)

```bash
cd astra_ml_pipeline
pip install -r requirements.txt --break-system-packages
python run_forecast.py
```

### Local URLs

| Service | URL |
|---|---|
| Backend API | http://localhost:8000 |
| Swagger / OpenAPI docs | http://localhost:8000/docs |
| Frontend (dev) | http://localhost:3000 |

<br/>

<a name="environment-variables"></a>

## 🔐 Environment Variables

Copy `.env.example` → `.env` at the repo root for Docker Compose, and/or per-service `.env` files for standalone runs.

| Variable | Example | Used By |
|---|---|---|
| `DATABASE_URL` | `postgresql+asyncpg://astra_user:astra_pass@postgres:5432/astra_db` | backend, ML pipeline |
| `DATABASE_URL_SYNC` | `postgresql://astra_user:astra_pass@postgres:5432/astra_db` | data pipeline |
| `REDIS_URL` | `redis://redis:6379` | backend, data pipeline |
| `JWT_SECRET_KEY` / `JWT_ALGORITHM` / `JWT_EXPIRY` | — | backend auth |
| `NASA_API_KEY` | `DEMO_KEY` | data pipeline (DONKI) |
| `VITE_API_BASE` / `VITE_API_URL` | `http://localhost:8000` | frontend |
| `GEMINI_API_KEY` | — | frontend AI insights panel |

<br/>

<a name="deployment"></a>

## ☁️ Deployment

`render.yaml` defines a production topology on [Render](https://render.com/):

- **`astra-backend`** — Dockerized web service (Singapore region), health-checked on `/api/v1/health`
- **`astra-data-pipeline`** — background worker, same Docker context as local
- **`astra-redis`** — managed Redis instance
- **`astra-db`** — managed PostgreSQL database

The frontend's environment file points to a deployed backend at `astra-backend-u2uf.onrender.com` by default and includes hooks (`APP_URL`, `GEMINI_API_KEY`) for hosting the SPA on Google AI Studio / Cloud Run.

**CI:** every push/PR to `main` runs `.github/workflows/ci.yml` — flake8 syntax checks on the backend and a TypeScript type-check (`tsc --noEmit`) on the frontend.

<br/>

<a name="contributing"></a>

## 🤝 Contributing

1. Fork the repo and create a feature branch: `git checkout -b feature/your-feature`
2. Make your changes, keeping services in their existing folders
3. Make sure CI checks pass locally before pushing:
   - Backend: `flake8 astra-backend --select=E9,F63,F7,F82`
   - Frontend: `cd astra_frontend && npm run lint`
4. Open a pull request against `main` with a clear description of the change

There's no automated test suite yet — contributions that add one (`pytest` for the Python services, `vitest`/`playwright` for the frontend) are especially welcome.

<br/>

<a name="license"></a>

## 📄 License

No `LICENSE` file is currently included in this repository, which by default means all rights are reserved. If you intend for ASTRA to be used, modified, or distributed by others, add a `LICENSE` file — [MIT](https://choosealicense.com/licenses/mit/) and [Apache-2.0](https://choosealicense.com/licenses/apache-2.0/) are common permissive choices for projects like this.

<br/>

<a name="acknowledgments"></a>

## 🙏 Acknowledgments

- [NOAA Space Weather Prediction Center](https://www.swpc.noaa.gov/) — solar wind, Kp index, and GOES data
- [NASA DONKI](https://ccmc.gsfc.nasa.gov/tools/DONKI/) — CME and solar flare event catalog
- Built for geostationary satellite radiation-risk monitoring in the context of ISRO missions
- The open-source projects this is built on: FastAPI, PyTorch, React, TimescaleDB, and the rest of the stack listed above

<br/>

<div align="center">

<sub>Built for a future where solar storms don't catch satellites off guard.</sub>

<br/>

[⬆ Back to top](#readme-top)

</div>
