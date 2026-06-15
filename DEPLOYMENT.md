# Deployment Guide

## Production Deployment with Docker Compose

### 1. Server Requirements

| Resource | Minimum | Recommended (10K servers) |
|----------|---------|---------------------------|
| CPU | 2 cores | 8+ cores |
| RAM | 4 GB | 16+ GB |
| Disk | 20 GB SSD | 100+ GB SSD |
| OS | Linux (Ubuntu 22.04+) | Ubuntu 22.04 LTS |

### 2. Pre-Deployment Checklist

- [ ] Change `SECRET_KEY` in `.env` to a strong random value
- [ ] Change default user passwords
- [ ] Configure SMTP/Teams/Telegram notification settings
- [ ] Set up SSL/TLS termination (nginx or Traefik)
- [ ] Configure firewall (allow 80/443 only)
- [ ] Set up database backups
- [ ] Configure log rotation

### 3. Environment Configuration

```env
SECRET_KEY=<generate-with-openssl-rand-hex-32>
DEBUG=false

DATABASE_URL=postgresql+asyncpg://noc_user:<strong-password>@postgres:5432/noc_monitor
DATABASE_URL_SYNC=postgresql://noc_user:<strong-password>@postgres:5432/noc_monitor

REDIS_URL=redis://redis:6379/0
CELERY_BROKER_URL=redis://redis:6379/0
CELERY_RESULT_BACKEND=redis://redis:6379/1

SMTP_HOST=smtp.company.com
SMTP_PORT=587
SMTP_USER=alerts@company.com
SMTP_PASSWORD=<smtp-password>
SMTP_FROM=noc-monitor@company.com

TEAMS_WEBHOOK_URL=https://outlook.office.com/webhook/...
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=

CORS_ORIGINS=https://noc.company.com
```

### 4. Deploy

```bash
docker compose -f docker-compose.yml up -d --build
docker compose ps
docker compose logs -f backend
```

### 5. SSL with Nginx Reverse Proxy

```nginx
server {
    listen 443 ssl http2;
    server_name noc.company.com;

    ssl_certificate /etc/letsencrypt/live/noc.company.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/noc.company.com/privkey.pem;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api/ {
        proxy_pass http://localhost:8000/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /socket.io/ {
        proxy_pass http://localhost:8000/socket.io/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```

### 6. Scaling for 10,000+ Servers

#### Increase Celery Workers

```yaml
# docker-compose.yml
celery_worker:
  deploy:
    replicas: 4
  command: celery -A app.tasks.celery_app worker --loglevel=info --concurrency=8
```

#### PostgreSQL Tuning

```sql
ALTER SYSTEM SET shared_buffers = '2GB';
ALTER SYSTEM SET effective_cache_size = '6GB';
ALTER SYSTEM SET work_mem = '64MB';
ALTER SYSTEM SET maintenance_work_mem = '512MB';
SELECT pg_reload_conf();
```

#### Connection Pooling

Backend is configured with `pool_size=20, max_overflow=40`. Adjust in `backend/app/database.py` for higher loads.

#### Redis Persistence

```yaml
redis:
  command: redis-server --appendonly yes --maxmemory 512mb --maxmemory-policy allkeys-lru
```

### 7. Backup Strategy

```bash
# Database backup (daily cron)
docker compose exec postgres pg_dump -U noc_user noc_monitor | gzip > backup_$(date +%Y%m%d).sql.gz

# Restore
gunzip -c backup_20260611.sql.gz | docker compose exec -T postgres psql -U noc_user noc_monitor
```

### 8. Monitoring the Monitor

- Health endpoint: `GET /health`
- Celery flower (optional): Add flower service to docker-compose
- Log aggregation: Configure Docker logging driver or ship to ELK/Loki

### 9. Security Hardening

1. **Network isolation** — Use internal Docker network; expose only frontend
2. **JWT expiry** — Set `ACCESS_TOKEN_EXPIRE_MINUTES` appropriately
3. **Rate limiting** — Add nginx `limit_req` or FastAPI middleware
4. **Secrets** — Use Docker secrets or vault for credentials
5. **Updates** — Regularly update base images and dependencies

### 10. Upgrade Procedure

```bash
git pull
docker compose build
docker compose up -d
docker compose exec backend alembic upgrade head  # if migrations exist
```
