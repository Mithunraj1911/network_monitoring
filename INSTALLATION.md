# Installation Guide

## Prerequisites

- Docker 24+ and Docker Compose v2
- OR: Python 3.12+, Node.js 20+, PostgreSQL 16, Redis 7

## Option 1: Docker (Recommended)

### Step 1: Clone and Configure

```bash
cd network-monitor
cp .env.example .env
# Edit .env — change SECRET_KEY for production
```

### Step 2: Start All Services

```bash
docker compose up -d --build
```

This starts:
- **postgres** — Port 5432
- **redis** — Port 6379
- **backend** — Port 8000
- **celery_worker** — Ping monitoring engine
- **celery_beat** — 30-second scheduler
- **frontend** — Port 3000

### Step 3: Verify

```bash
curl http://localhost:8000/health
# {"status":"healthy","service":"NOC Network Monitor"}
```

Open http://localhost:3000 and login with `admin` / `admin123`.

### Step 4: Import Servers

1. Generate sample data: `python scripts/create_sample_excel.py`
2. Navigate to **Servers → Import Excel**
3. Upload `sample_servers.xlsx`

---

## Option 2: Local Development

### Backend Setup

```bash
cd backend
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

pip install -r requirements.txt
```

Create PostgreSQL database:

```sql
CREATE USER noc_user WITH PASSWORD 'noc_password';
CREATE DATABASE noc_monitor OWNER noc_user;
```

Set environment variables (or create `.env` in project root):

```env
DATABASE_URL=postgresql+asyncpg://noc_user:noc_password@localhost:5432/noc_monitor
DATABASE_URL_SYNC=postgresql://noc_user:noc_password@localhost:5432/noc_monitor
REDIS_URL=redis://localhost:6379/0
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/1
SECRET_KEY=dev-secret-key
CORS_ORIGINS=http://localhost:5173
```

Start backend:

```bash
cd backend
uvicorn app.main:socket_app --reload --host 0.0.0.0 --port 8000
```

Start Celery (separate terminals):

```bash
cd backend
celery -A app.tasks.celery_app worker --loglevel=info
celery -A app.tasks.celery_app beat --loglevel=info
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

---

## Database Migrations

Tables are auto-created on first startup. For manual migration:

```bash
cd backend
alembic upgrade head
```

Or apply the reference schema:

```bash
psql -U noc_user -d noc_monitor -f database/schema.sql
```

---

## Default Users

Created automatically on first startup:

| Username | Password | Role | Permissions |
|----------|----------|------|-------------|
| admin | admin123 | admin | Full access |
| operator | operator123 | operator | Manage servers, alerts |
| viewer | viewer123 | viewer | Read-only |

**Change passwords immediately in production.**

---

## Troubleshooting

### Ping not working in Docker

The backend and Celery containers need `NET_RAW` capability (included in docker-compose.yml). On Linux, you may also need:

```bash
sudo sysctl -w net.ipv4.ping_group_range="0 2147483647"
```

### WebSocket connection failed

Ensure CORS_ORIGINS includes your frontend URL. Check that port 8000 is accessible.

### Celery not pinging

```bash
docker compose logs celery_worker
docker compose logs celery_beat
```

Verify Redis is running: `docker compose exec redis redis-cli ping`
