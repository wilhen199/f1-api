# F1 Stats API

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Python](https://img.shields.io/badge/Python-3.13-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-async-009688.svg)](https://fastapi.tiangolo.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E.svg?logo=javascript&logoColor=yellow)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Docker](https://img.shields.io/badge/Docker-container-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com/)
[![Docker Compose](https://img.shields.io/badge/Docker_Compose-v2-2496ED.svg?logo=docker&logoColor=white)](https://docs.docker.com/compose/)

[![CI - Build and Test](https://github.com/wilhen199/f1-api/actions/workflows/ci.yml/badge.svg)](https://github.com/wilhen199/f1-api/actions/workflows/ci.yml)

[![Deploy - Build image and apply Terraform](https://github.com/wilhen199/f1-api/actions/workflows/deploy.yml/badge.svg)](https://github.com/wilhen199/f1-api/actions/workflows/deploy.yml)

[![Status](https://img.shields.io/badge/status-completed-green.svg)](#-status)

A full-stack web application that aggregates Formula 1 historical and current season data — standings, race results, qualifying, sprint races, pit stops, and per-race awards — served through a FastAPI backend and a vanilla JS frontend.

---

## 📅 Status

This project is a personal learning build.

| Area | Status |
| --- | --- |
| Backend (async fetch, caching, routers) | ✅ Done |
| Frontend (routing, standings, results, awards) | ✅ Done |
| Testing (pytest, no real network calls) | ✅ Done |
| CI/CD (GitHub Actions) | ✅ Done |
| Containerization (Docker) | ✅ Done |
| Manual AWS deployment (ECS Fargate) | ✅ Done |
| Automated AWS deployment (Terraform) | ✅ Done |

> Deployments to AWS are done as hands-on practice/lab exercises and are **not kept running permanently**.

---

## 🏗️ Architecture Diagram

```text
┌─────────────────────────────────────────────────────────────────────┐
│                        GitHub Repository                            │
│                                                                     │
│  PR → ci.yml                     push main → deploy.yml             │
│  ├── docker compose build         ├── OIDC → AWS IAM Role           │
│  ├── health check                 ├── terraform apply (ECR)         │
│  └── pytest (inside container)    ├── docker build & push → ECR     │
│                                   └── terraform apply (full infra)  │
└───────────────────────────┬─────────────────────────────────────────┘
                            │ Terraform (IaC)
                            ▼
┌───────────────────────────────────────────────────────────────────────┐
│                          AWS (us-east-1)                              │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────────┐     │
│  │                    VPC  10.0.0.0/16                          │     │
│  │                                                              │     │
│  │   Public Subnets (us-east-1a / us-east-1b)                   │     │
│  │   ┌─────────────────────────────────────────────────────┐    │     │
│  │   │  Application Load Balancer  :80 (HTTP)              │    │     │
│  │   └──────────────────────┬──────────────────────────────┘    │     │
│  │                          │                                   │     │
│  │   Private Subnets (us-east-1a / us-east-1b)                  │     │
│  │   ┌───────────────────────────────────────────────────┐      │     │
│  │   │  ECS Fargate (1 task)  :8000                      │      │     │
│  │   │  ┌─────────────────────────────────────────────┐  │      │     │
│  │   │  │  Docker Container (python:3.13-slim)        │  │      │     │
│  │   │  │  uvicorn → FastAPI                          │  │      │     │
│  │   │  │  ├── /api/seasons                           │  │      │     │
│  │   │  │  ├── routers/standings.py                   │  │      │     │
│  │   │  │  ├── routers/results.py                     │  │      │     │
│  │   │  │  ├── routers/awards.py                      │  │      │     │
│  │   │  │  └── StaticFiles → frontend/ (HTML/CSS/JS)  │  │      │     │
│  │   │  └─────────────────────────────────────────────┘  │      │     │
│  │   └───────────────────────────────────────────────────┘      │     │
│  │          │ NAT GW                    │ SSM Parameter Store   │     │
│  └──────────┼───────────────────────────┼───────────────────────┘     │
│             │                           │                             │
│   ┌─────────┴───────┐        ┌───────────┴────────────┐               │
│   │  ECR Repository │        │  SSM Parameters        │               │
│   │  (Docker image) │        │  /f1-api/F1COM_APIKEY  │               │
│   └─────────────────┘        │  /f1-api/F1COM_BASE_URL│               │
│                              └────────────────────────┘               │
│   S3 (tfstate) + DynamoDB (state lock)   CloudWatch Logs (/ecs/f1-api)│
└───────────────────────────────────────────────────────────────────────┘
          │ outbound (via NAT GW)
          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       External APIs                                 │
│  Jolpica/Ergast API  ←→  f1_api._fetch() (TTL cache + async lock)   │
│  Official F1 API     ←→  dotd / fastest pit stops (API key)         │
│  Wikipedia REST API  ←→  images.PhotoService (disk cache)           │
│  flagcdn.com         ←→  country flags                              │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 📸 What it looks like

![F1 Stats App Standings Drivers](./docs/f1-standings-drivers.png)

![F1 Stats App Standing Teams](./docs/f1-standings-teams.png)

![F1 Stats App Results Races](./docs/f1-results-races.png)

![F1 Stats App Results Awards](./docs/f1-results-awards.png)

![F1 Stats App Standings Hall of Fame](./docs/f1-standings-hof.png)

![F1 Stats App Results Sprint](./docs/f1-results-sprint.png)

![F1 Stats App Results Quali](./docs/f1-results-qualifying.png)

---

## 📋 What it does

- **Driver & Constructor Standings** — championship tables for any season from 1950 to present.
- **Hall of Fame** - standings for drivers and constructors championships, including points, wins, and podiums.
- **Race Results** — full race, qualifying, and sprint results per round, with lap counts and finishing status.
- **Race Detail** — single-round view combining results, qualifying grid, sprint, pole position, Driver of the Day, and fastest pit stop.
- **Awards Summary** — per-race awards table: winner, pole, sprint winner, DOTD, and fastest pit stop for every round of a season.
- **Driver & Team Detail** — season breakdown for a specific driver or constructor, including race-by-race points and positions.
- **Photos & Flags** — official F1 portrait/logo images for current-season drivers and teams; Wikipedia photos as fallback for historical entries; country flags via flagcdn.com.

Data is sourced from two external APIs:

- [Jolpica/Ergast](https://api.jolpi.ca/ergast/f1) — historical and current F1 data (free, public).
- Official F1 website API — Driver of the Day votes and DHL fastest pit stop awards (requires API key).

---

## ⏱️ Quick Start

### 🐍 Prerequisites 🐋

- Python 3.13+
- Docker & Docker Compose (optional, but recommended)
- An API key for the official F1 website API (for Driver of the Day / fastest pit stop data)

### 🐋 Option A — Run with Docker (recommended)

```bash
git clone https://github.com/wilhen199/f1-api.git
cd f1-api

cp .env.example .env
# then edit .env and fill in your F1COM_APIKEY

docker-compose up --build
```

The app will be available at `http://localhost:8000`.

### 🌐 Option B — Run locally without Docker

```bash
git clone https://github.com/wilhen199/f1-api.git
cd f1-api/backend

python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

pip install -r requirements.txt

cp ../.env.example ../.env
# then edit ../.env and fill in your F1COM_APIKEY

uvicorn main:app --port 8000 --reload
```

The app will be available at `http://localhost:8000`.

### Running tests

```bash
cd backend
pytest tests/test_f1_api.py -v
```

---

## ⚙️ Environment Variables

Copy `.env.example` to `.env` and fill in the values below.

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `F1COM_APIKEY` | ✅ Yes | — | API key for the official F1 website API (Driver of the Day, fastest pit stops). |
| `F1COM_BASE_URL` | No | `https://api.formula1.com` | Base URL for the official F1 API. Override only if needed. |

> how to get your F1COM_APIKEY:
>
> 1. Go to <https://www.formula1.com/>
> 2. Open Browser's DevTools (F12)
> 3. Go to Network Tab and filter by api.formula1.com
> 4. Refresh the page and look for the Request Headers section
> 5. In the Request Headers section, find the `Apikey` header and copy its value (e.g., `ANaNNCYP5X5LfTP5y2S6iEzKz6kZufMy`).

---

## 📄 API Documentation

Since the backend is built with FastAPI, interactive API docs are generated automatically — no extra setup needed. Once the app is running:

- **Swagger UI** → `http://localhost:8000/docs`
- **ReDoc** → `http://localhost:8000/redoc`

Use these to explore and test every endpoint (standings, results, awards, driver/team detail) directly from the browser.

---

## 📂 How it works

```text
Browser
  │
  │  GET /  (static files)
  ▼
┌─────────────────────────────────────────────────────┐
│                   FastAPI App                        │
│  main.py                                             │
│  ├── StaticFiles  →  frontend/ (HTML, CSS, JS)       │
│  │                                                   │
│  ├── /api/seasons                                    │
│  │                                                   │
│  ├── routers/standings.py                            │
│  │   ├── GET /api/standings/drivers                  │
│  │   └── GET /api/standings/teams                    │
│  │                                                   │
│  ├── routers/results.py                              │
│  │   ├── GET /api/races                              │
│  │   ├── GET /api/results                            │
│  │   ├── GET /api/results/season                     │
│  │   ├── GET /api/results/qualifying                 │
│  │   ├── GET /api/results/sprint                     │
│  │   ├── GET /api/results/race/{round}               │
│  │   ├── GET /api/driver/{driver_id}                 │
│  │   └── GET /api/team/{team_id}                     │
│  │                                                   │
│  └── routers/awards.py                               │
│      ├── GET /api/awards                             │
│      ├── GET /api/fastestlap                         │
│      ├── GET /api/fastestpitstops                    │
│      ├── GET /api/dotd                               │
│      └── GET /api/pitstop                            │
└──────────────────┬──────────────────────────────────┘
                   │
          helpers.py  ←  images.py
          (normalize & enrich data with photos/flags)
                   │
       ┌───────────┴────────────┐
       ▼                        ▼
  f1_api.py               f1_api.py
  _fetch() with           fastest_pit_stops()
  in-memory TTL cache     driver_of_the_day()
  + per-URL async lock    (Official F1 API)
       │
       ▼
  Jolpica/Ergast API          Wikipedia REST API
  (races, results,            (fallback photos for
   standings, etc.)            historical drivers/teams)
```

## Caching strategy

`f1_api._fetch()` implements a **double-checked locking** pattern:

1. Fast path — return immediately if the URL is already cached and fresh (TTL: 1 hour).
2. Acquire a per-URL `asyncio.Lock` to prevent duplicate concurrent requests for the same resource.
3. Re-check the cache inside the lock before hitting the network.

`images.PhotoService` applies the same pattern for Wikipedia photo lookups, with an additional **disk cache** (`cache/photos.json`) that survives process restarts.

---

## 🚀 Best practices covered

| Area | What's implemented |
| --- | --- |
| **Async I/O** | All network calls use `httpx.AsyncClient`; concurrent fetches use `asyncio.gather` |
| **Caching** | In-memory TTL cache with double-checked locking; disk-persisted photo cache |
| **Rate-limit handling** | 429 responses from Ergast propagate a proper `Retry-After` header to the client |
| **Separation of concerns** | Data fetching (`f1_api`), normalization (`helpers`), media resolution (`images`), routing (routers) are fully decoupled |
| **Configuration** | Single `config.py` for shared values; secrets via `.env` / `python-dotenv` |
| **Containerization** | Multi-stage-friendly `Dockerfile` with `python:3.13-slim`; `docker-compose.yml` for local orchestration |
| **CI/CD** | GitHub Actions pipeline: build image → start container → health-check → run tests → teardown |
| **Testing** | Unit tests with monkey-patched `_fetch` — no real network calls; covers pagination, edge cases, and empty responses |
| **HTTP best practices** | Custom `User-Agent` header on all outbound requests; `follow_redirects=True` |
| **API design** | Versioned prefix (`/api`), tagged routes, query-param defaults, proper 404 responses |

---

## ☁️ Deployment notes

Both AWS deployment paths were completed as hands-on lab exercises:

- ✅ **Manual deployment** — container image pushed to ECR and run on ECS Fargate behind an Application Load Balancer.
- ✅ **Automated deployment** — the `deploy.yml` workflow authenticates to AWS via OIDC and uses Terraform to provision the full stack (VPC, ECS, ALB, SSM Parameter Store, IAM) on every push to `main`.

> The infrastructure is **not kept running permanently** to avoid unnecessary costs. To redeploy, push a commit to `main`.

### 🔭 Possible future improvements

- HTTPS on the ALB with an ACM certificate and a custom domain.
- Auto scaling for the ECS service.

---

## Show your support by adding a ⭐ to this repo
