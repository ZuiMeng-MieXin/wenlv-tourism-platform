# Wenlv Tourism Platform

> **Wenlv Tourism Platform** is an AI-powered full-stack tourism platform dedicated to **scenic areas in China**, covering scenic-area discovery, itinerary planning, and hotel recommendations. Built with **Vue 3** and **Spring Boot 3**, it ships with **14,910 real scenic areas in China** (5A / 4A / 3A across 392 cities) and **12,750 hotels across China** (432 cities, all linking directly to Ctrip detail pages), and supports both local-script and Docker deployment.

[![Vue](https://img.shields.io/badge/Vue-3.5-42b883?logo=vue.js&logoColor=white)](#tech-stack)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.6-6DB33F?logo=springboot&logoColor=white)](#tech-stack)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)](#tech-stack)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Features

| Module | Status |
| --- | --- |
| User registration / login / JWT authentication / logout | Done |
| User profile, roles, and login audit logs | Done |
| Scenic-area pagination, filtering, detail, create, edit, logical delete | Done |
| Scenic-area image upload (local storage, optional OBS) | Done |
| AI companion chat with SSE streaming and session persistence | Done (graceful degradation without an API key) |
| Voice guide with GPS geo-fencing and speech input/output | Done (browser Geolocation + Web Speech API) |
| Site-wide voice input | Done |
| Multi-theme UI (10 themes + custom colors, card styles, backgrounds, and radius) | Done (light / dark / cartoon / mecha / neon / pixel) |
| Dashboard statistics, city distribution chart, 24-hour crowd heatmap | Done (ECharts, theme-aware) |
| Crowd-threshold alerts (utilization >= 80% or crowded / full) | Done |
| AI itinerary assistant (origin / destination / days -> day-by-day plan -> map markers -> save route) | Done |
| Trip reminders and notification center | Done |
| Travel expense splitting (AA accounting and settlement) | Done |
| Footprints (attraction check-ins and reviews) | Done |
| Hotel detail page (30-day price calendar, reviews, direct Ctrip booking link) | Done |
| Real-time weather integration | Done |
| User management, password change, account deletion | Done |
| RBAC (ADMIN / VISITOR) | Done |
| Huawei Cloud integration placeholders (RDS / OBS / DCS / MaaS / LTS) | Configuration and interfaces only; no paid resources required |

## Tech Stack

- **Backend:** Spring Boot 3.5.6, Java 17, MyBatis-Plus 3.5.9, dynamic-datasource 4.3.1, Spring Security + JWT, springdoc 2.8.6 + Knife4j 4.5.0
- **Frontend:** Vue 3.5, Vite 6, TypeScript 5.7, Element Plus 2.9, Pinia, Vue Router, Axios, ECharts, vue-i18n
- **Database:** MySQL 8.0 (`utf8mb4`)
- **Deployment:** Maven, npm, Docker Compose (MySQL + Spring Boot + Nginx)

## Project Structure

```
.
├─ backend/      Spring Boot backend (API, security, AI, storage, scheduling)
├─ frontend/     Vue 3 frontend (views, components, theme engine, i18n)
├─ sql/          Database schema and seed scripts, executed in filename order
├─ dataset/      Open datasets and data-source notes
├─ docker/       Docker Compose deployment (MySQL + backend + Nginx)
└─ scripts/      Setup, deployment, data-import, and maintenance scripts
```

## Quick Start

### Prerequisites

| Software | Version | Download |
| --- | --- | --- |
| JDK | 17 or later | <https://adoptium.net/temurin/releases/?version=17> |
| Node.js | 18+ (20 LTS recommended) | <https://nodejs.org/en/download> |
| MySQL | 8.0 | <https://dev.mysql.com/downloads/mysql/> |

Make sure `java -version`, `node -v`, and `mysql --version` all work. Remember the MySQL `root` password — the setup script asks for it once.

### Option 1: One-click local deployment (Windows)

Double-click **`deploy-local.cmd`** in the project root, or run:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\deploy-local.ps1
```

The script performs six steps:

1. Checks JDK / Node versions and reports anything missing.
2. Generates `scripts\.env.local` and `backend\config\application-local.yml` (both are git-ignored).
3. Creates the databases and imports every SQL script under `sql\`.
4. Builds the backend JAR (downloads Maven automatically when needed).
5. Starts the backend on port `8080` and the frontend on port `5173`, then waits for `/api/v1/health` to report `database:UP`.
6. Opens <http://localhost:5173/> in the browser.

Default account for local demo: `admin / 123456`.

### Option 2: Docker Compose

```powershell
# First run only: store the database password in docker\.env (git-ignored)
"DB_PASSWORD=your_mysql_password" | Out-File -Encoding ascii docker\.env

# Build and start MySQL + backend + frontend
docker compose -f docker/docker-compose.yml up --build -d
```

| Service | URL |
| --- | --- |
| Frontend | <http://localhost:8081> |
| Backend | <http://localhost:8080> |
| API docs (Knife4j) | <http://localhost:8080/doc.html> |
| MySQL | `localhost:3306` |

On first startup the MySQL container automatically imports all SQL files in `sql/` in filename order. The backend waits for the MySQL health check before starting.

### Option 3: Manual setup

```powershell
copy scripts\.env.local.example scripts\.env.local   # fill in DB_PASSWORD
powershell -ExecutionPolicy Bypass -File scripts\init-db.ps1
cd backend
mvn -s maven-settings.xml -DskipTests package
cd ..
powershell -ExecutionPolicy Bypass -File scripts\start-local.ps1

cd frontend
npm install --registry=https://registry.npmmirror.com
npm run dev
```

## Configuration

All secrets are supplied through environment variables or local files that are excluded from Git.

| Variable | Required | Purpose |
| --- | --- | --- |
| `DB_PASSWORD` | Yes | MySQL `root` password |
| `LLM_API_KEY` / `LLM_BASE_URL` / `LLM_MODEL` | No | OpenAI-compatible LLM endpoint for AI chat and itinerary planning |
| `AMAP_KEY` | No | Amap Web Service key, used only by batch hotel-data scripts |
| `MEITUAN_TOKEN` | No | Meituan travel token, used only by the daily reference-price refresh script |
| `OBS_ENDPOINT` / `OBS_BUCKET` / `OBS_AK` / `OBS_SK` | No | Huawei Cloud OBS storage; local disk is used when unset |
| `JWT_SECRET` | No | JWT signing secret; always override in production |

Files that must never be committed: `scripts/.env.local`, `scripts/.env.cloud.local`, `backend/config/`, `docker/.env`, and `backend/src/main/resources/application-local.yml`. All of them are covered by `.gitignore`.

When no LLM key is configured, AI endpoints return a graceful fallback message instead of HTTP 500.

## Database

| Connection | Database | Tables |
| --- | --- | --- |
| User information | `wenlv_user_info` | 4 (users, roles, user-role relations, login logs) |
| Tourism data | `wenlv_tourism` | 25 (attractions, hotels, hotel reviews and price calendar, crowd data, trips, reminders, expenses, attraction reviews and visits, AI sessions and messages, etc.) |

Data scale (as of the 2026-12 dataset snapshot, covering scenic areas and hotels in China):

- **14,910 scenic areas in China** across 392 cities: 384 × 5A, 5,091 × 4A, 9,435 × 3A.
- **12,750 hotels across China** (432 cities), all with direct Ctrip detail-page links.

All SQL scripts are idempotent and are executed in filename order. The initial seed contains 24 scenic areas; the full dataset is loaded by the import scripts under `sql/`.

## Data Sources and Attribution

- **5A scenic-area dataset:** [tuansuwu/china-5a-scenic-areas](https://github.com/tuansuwu/china-5a-scenic-areas), licensed under **CC BY-SA 4.0**. See `dataset/china-5a/LICENSE` and `dataset/china-5a/SOURCE.md`.
- **4A / 3A scenic-area dataset:** derived from Wikipedia's "National 4A-level Tourist Attractions" list and the public SOYOBUS directory, organized by [lhai20262/china-scenic-mini-program](https://github.com/lhai20262/china-scenic-mini-program) under the **MIT License**. See `dataset/china-5a/SOURCE-4a-3a.md`.
- **Hotel data:** public Amap POI snapshots; Ctrip detail links were resolved through Ctrip's public suggestion API. No private or paid data is included.
- **Cover images:** collected from public web sources for demonstration only. Review the applicable licenses before using them in a production deployment.

If you reuse or redistribute the datasets, keep the attribution files and preserve the original licenses.

## API Documentation

- Swagger UI: <http://localhost:8080/swagger-ui.html>
- Knife4j UI: <http://localhost:8080/doc.html>
- Health check: `GET /api/v1/health`

API documentation is disabled for anonymous access by default (`app.api-docs.public=false`). Set it to `true` temporarily during local development if needed.

## Security Notes

- Never commit real API keys, cloud credentials, or database passwords. Use environment variables or a secret manager in production.
- The default `JWT_SECRET` and `admin / 123456` account are for local demos only; change both before exposing the service.
- Huawei Cloud credentials in production should be managed by IAM and DEW with least-privilege policies.

## Contributing

1. Fork the repository and create a feature branch.
2. Keep secrets out of commits and follow the existing code style.
3. Add or update documentation when behavior changes.
4. Open a pull request describing the change and how it was tested.

## License

Released under the [MIT License](LICENSE).

Copyright (c) 2026 ZuiMeng-MieXin.

## Disclaimer

This project is intended for learning, demonstration, and research. Some derived fields (for example, estimated ticket prices for 4A/3A attractions) are approximations and should be verified against official sources before production use. All third-party trademarks and data remain the property of their respective owners.
