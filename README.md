<div align="center">

<img src="https://img.shields.io/badge/C%2B%2B-17-blue?style=for-the-badge&logo=c%2B%2B&logoColor=white" />
<img src="https://img.shields.io/badge/CMake-Build-green?style=for-the-badge&logo=cmake&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/OpenSSL-Encrypted-red?style=for-the-badge&logo=openssl&logoColor=white" />
<img src="https://img.shields.io/badge/SQLite-SQLCipher-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />
<img src="https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />

<br /><br />

# ✈️ SkyGate

### Aeronautical Operations Engine — METAR · TAF · SIGMET · NOTAM · GAMET · AIRMET

*A production-grade, real-time aviation weather intelligence platform.*

</div>

---

## 📖 Overview

SkyGate is a purpose-built modern **C++17 native** aeronautical operations engine capable of decoding and parsing **METAR, TAF, SIGMET, NOTAM, GAMET, and AIRMET** aviation weather products in real-time and performing sophisticated data analysis against them.

Developed with a fully custom backend **REST API** featuring API-key authorization, RBAC permissions, and **SQLCipher encryption** of its SQLite database, SkyGate is distributed entirely as a **single static binary with zero dependencies at runtime**.

It comes with a frontend **Operations Deck** built with HTML5/CSS3 and JavaScript, complete with an interactive **GIS-compatible map**, live telemetry, and an **AI advisory panel**.

---

## 🚀 Key Features

### 🛠️ Core Engine (C++17)
- **Full aviation weather decoding:** METAR, TAF, SIGMET, NOTAM, GAMET, AIRMET
- **Zero-dependency static binary** — ships as a single compiled executable
- **Multi-threaded architecture** with daemon mode for continuous airport scanning
- **Batch parsing jobs** for high-throughput data pipelines
- **i18n language support** for internationalized deployments

### 🔐 Security & Data Layer
- **SQLCipher-encrypted** SQLite database (AES-256)
- **API-key authentication** with role-based access control (RBAC)
- **Bearer token** and `X-API-Key` header support
- **OpenSSL cryptography** throughout
- Admin, client, and public permission tiers

### 🌐 REST API
- Fully custom HTTP server built in C++
- Endpoints for live METAR/TAF/SIGMET/NOTAM, batch parsing, AI advice, and airport search
- **Swagger UI** documentation included
- Rate limiting and `X-Forwarded-For` proxy-aware request logging

### 🖥️ Frontend Operations Deck
- Built with **HTML5, CSS3, JavaScript**
- **Interactive GIS map** with live aviation station markers
- **Live telemetry dashboard** with real-time updates
- **AI-powered advisory panel** for weather interpretation
- Admin audit and client management UIs

### 🐳 Production Infrastructure
- **Multi-stage Docker build** (Debian slim — minimal attack surface)
- **Caddy reverse proxy** with automatic TLS (Let's Encrypt), Brotli/Gzip/Zstd compression, and security headers
- **Prometheus + Grafana** observability stack (opt-in)
- **Automated encrypted database backups** via a dedicated sidecar container
- Full **Docker Compose** orchestration with resource limits and health checks

### ⚙️ DevOps & CI/CD
- **CMake build system** with presets for MinGW (Windows) and Linux
- **GitHub Actions CI/CD** — automated build, test, and lint pipelines on both Windows and Linux
- **CMake Presets** (`mingw-release`, `mingw-audit`, `linux-release`)
- Integrated test suite (`--test` flag) with PowerShell test runner

---

## 🏗️ Architecture

```
Client
  │
  ▼
Caddy (TLS · Compression · Security Headers)
  │
  ▼
SkyGate Engine (C++17 API Server)
  │         │
  │         ▼
  │     SQLCipher DB (Encrypted SQLite)
  │
  ▼
Live Data Feeds (METAR / TAF / SIGMET / NOTAM)
```

**Docker Compose Services:**
| Service | Role |
|---|---|
| `skygate-backend` | Core C++ engine + API server |
| `skygate-caddy` | Reverse proxy, TLS, compression |
| `skygate-backup` | Automated daily encrypted DB backups |
| `prometheus` | Metrics scraping (opt-in) |
| `grafana` | Operations dashboard (opt-in) |

---

## 📡 API Overview

| Category | Endpoints |
|---|---|
| **Public** | `GET /`, `GET /health`, `GET /capabilities` |
| **Auth** | `GET /auth/me`, `POST /auth/issue`, `POST /auth/revoke` |
| **Live Data** | `GET /live/metar`, `GET /live/taf` |
| **Parsing** | `POST /parse/metar`, `/parse/taf`, `/parse/sigmet`, `/parse/notam`, `/parse/gamet`, `/parse/airmet`, `/parse` |
| **Intelligence** | `POST /advice`, `POST /batch`, `GET /airport/search` |
| **Admin** | `GET /admin/clients`, `GET /admin/requests` |

---

## 🧰 Technology Stack

| Layer | Technologies |
|---|---|
| **Core Engine** | C++17, CMake, OpenSSL, libcurl |
| **Database** | SQLite + SQLCipher (AES-256 encryption) |
| **Compression** | miniz (Brotli/Gzip/Zstd via Caddy) |
| **Frontend** | HTML5, CSS3, JavaScript (Vanilla) |
| **Infrastructure** | Docker, Caddy, Prometheus, Grafana |
| **CI/CD** | GitHub Actions (Windows + Linux) |

---

## 📄 License

This project is proprietary software. All rights reserved.

The source code is not publicly available. This repository serves as a public showcase of the SkyGate platform's capabilities and architecture.

---

<div align="center">
  <sub>Built with precision for the aviation domain. ✈️</sub>
</div>
