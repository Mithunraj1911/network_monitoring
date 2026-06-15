# NOC Network Monitor

Enterprise-grade Network Operations Center (NOC) monitoring platform with real-time ICMP ping monitoring, alerting, topology visualization, and comprehensive reporting.

![NOC Dashboard](https://img.shields.io/badge/Status-Production%20Ready-green)
![Stack](https://img.shields.io/badge/Stack-React%20%7C%20FastAPI%20%7C%20PostgreSQL-blue)

## Features

- **Real-time Monitoring** — ICMP ping every 30 seconds with retry logic
- **Excel Import** — Bulk upload servers with validation and duplicate detection
- **Live Dashboard** — KPI cards, 6 chart types, health score gauge
- **Alert Management** — Offline, recovery, high latency alerts with acknowledge/resolve
- **Network Topology** — Interactive SVG graph with zoom/pan
- **Network Discovery** — Subnet scanning with MAC/hostname detection
- **Reports** — Daily/weekly/monthly in Excel, CSV, PDF
- **Notifications** — Email, Microsoft Teams, Telegram (WhatsApp-ready)
- **RBAC** — Admin, Operator, Viewer roles with JWT auth
- **WebSocket** — Real-time dashboard updates without page refresh
- **Scalable** — Batch processing, connection pooling, virtualized tables (10,000+ servers)

## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌──────────────┐
│   React     │────▶│   FastAPI   │────▶│  PostgreSQL  │
│  Frontend   │◀───▶│   Backend   │     └──────────────┘
└─────────────┘     └──────┬──────┘
       │                   │
       │ WebSocket         ├── Celery Worker (Ping Engine)
       │                   ├── Celery Beat (Scheduler)
       └───────────────────├── Redis (Broker/Cache)
```

## Quick Start (Docker)

```bash
cd network-monitor
cp .env.example .env
docker compose up -d --build
```

Open **http://localhost:3000** and login:

| Username | Password | Role |
|----------|----------|------|
| admin | admin123 | Admin |
| operator | operator123 | Operator |
| viewer | viewer123 | Viewer |

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Tailwind CSS, Recharts, React Query |
| Backend | FastAPI, SQLAlchemy, Pydantic |
| Database | PostgreSQL 16 |
| Jobs | Celery + Redis |
| Realtime | Socket.IO |
| Reports | OpenPyXL, Pandas, ReportLab |
| Deploy | Docker Compose |

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login` | Authenticate |
| GET | `/api/dashboard/kpis` | Dashboard KPIs |
| GET | `/api/dashboard/charts` | Chart data |
| GET | `/api/servers` | List servers (paginated) |
| POST | `/api/servers/import` | Excel import |
| GET | `/api/alerts` | List alerts |
| GET | `/api/reports/{period}` | Generate report |
| POST | `/api/discovery/scan` | Network scan |
| PUT | `/api/settings` | Update settings |

## Monitoring Rules

| Status | Condition |
|--------|-----------|
| **Online** | Ping successful, latency ≤ threshold |
| **High Latency** | Ping successful, latency > 200ms |
| **Offline** | 4 consecutive ping failures |

## Project Structure

```
network-monitor/
├── backend/           # FastAPI application
│   ├── app/
│   │   ├── api/       # REST endpoints
│   │   ├── models/    # SQLAlchemy models
│   │   ├── services/  # Business logic
│   │   ├── tasks/     # Celery tasks
│   │   └── websocket/ # Socket.IO
│   └── Dockerfile
├── frontend/          # React application
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── services/
│   └── Dockerfile
├── database/          # SQL schema
├── docker-compose.yml
└── README.md
```

## Sample Data

Import the included sample Excel file:

```bash
python scripts/create_sample_excel.py
# Upload sample_servers.xlsx via Servers → Import Excel
```

## Documentation

- [Installation Guide](INSTALLATION.md)
- [Deployment Guide](DEPLOYMENT.md)

## License

MIT
