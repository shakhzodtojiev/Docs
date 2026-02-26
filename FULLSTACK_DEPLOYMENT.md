# YANGI ZAMON - Full Stack Deployment Guide

## Architecture

```
┌─────────────┐
│   Nginx     │ :80, :443
│ (Reverse    │
│  Proxy)     │
└──────┬──────┘
       │
       ├─────────────┐
       │             │
┌──────▼──────┐ ┌───▼────────┐
│  Next.js    │ │  Django    │
│  Frontend   │ │  Backend   │
│   :3000     │ │   :8000    │
└─────────────┘ └────┬───────┘
                     │
              ┌──────┴──────┐
              │             │
         ┌────▼───┐    ┌───▼────┐
         │ Postgre│    │ Redis  │
         │  SQL   │    │ Cache  │
         └────────┘    └────────┘
```

## Quick Start

### 1. Clone and Setup

```bash
cd /var/www/yangizamon.uz
git pull origin main
```

### 2. Configure Environment

```bash
cp .env.fullstack.example .env
nano .env  # Edit with your values
```

### 3. Build and Deploy

```bash
# Build all services
docker compose -f docker-compose.fullstack.yml build

# Start services
docker compose -f docker-compose.fullstack.yml up -d

# Check status
docker compose -f docker-compose.fullstack.yml ps
```

### 4. Initial Setup

```bash
# Create superuser
docker compose -f docker-compose.fullstack.yml exec backend python manage.py createsuperuser

# Check logs
docker compose -f docker-compose.fullstack.yml logs -f
```

## Services

- **Frontend**: http://localhost (Next.js)
- **Backend API**: http://localhost/api/v1/ (Django REST)
- **Admin**: http://localhost/yangizamon-admin/ (Django Admin)
- **Static**: http://localhost/static/
- **Media**: http://localhost/media/

## Development

### Backend Only

```bash
docker compose -f docker-compose.prod.yml up -d
```

### Frontend Only

```bash
cd frontend
npm install
npm run dev
```

### Full Stack

```bash
docker compose -f docker-compose.fullstack.yml up -d
```

## Deployment

### Production Checklist

- [ ] Update SECRET_KEY in .env
- [ ] Set DEBUG=False
- [ ] Configure ALLOWED_HOSTS
- [ ] Setup SSL certificates
- [ ] Configure backup system
- [ ] Setup monitoring

### SSL Setup

```bash
# Install certbot
apt-get install certbot python3-certbot-nginx

# Get certificate
certbot --nginx -d yangizamon.uz -d www.yangizamon.uz

# Auto-renewal
certbot renew --dry-run
```

## Monitoring

```bash
# View logs
docker compose -f docker-compose.fullstack.yml logs -f

# Check resource usage
docker stats

# Health check
curl http://localhost/health/
```

## Backup

```bash
# Database backup
docker compose -f docker-compose.fullstack.yml exec db pg_dump -U yangizamon_user yangizamon > backup.sql

# Restore
docker compose -f docker-compose.fullstack.yml exec -T db psql -U yangizamon_user yangizamon < backup.sql
```

## Troubleshooting

### Frontend not loading

```bash
docker compose -f docker-compose.fullstack.yml logs frontend
docker compose -f docker-compose.fullstack.yml restart frontend
```

### API errors

```bash
docker compose -f docker-compose.fullstack.yml logs backend
docker compose -f docker-compose.fullstack.yml exec backend python manage.py check
```

### Database issues

```bash
docker compose -f docker-compose.fullstack.yml logs db
docker compose -f docker-compose.fullstack.yml exec db psql -U yangizamon_user yangizamon
```

## Updates

```bash
# Pull latest code
git pull origin main

# Rebuild and restart
docker compose -f docker-compose.fullstack.yml build
docker compose -f docker-compose.fullstack.yml up -d

# Run migrations
docker compose -f docker-compose.fullstack.yml exec backend python manage.py migrate
```

## Performance

### Nginx Caching

Static files: 30 days
Media files: 7 days

### Redis Caching

Default: 5 minutes
API responses: Cached per endpoint

### Database

Indexes: 26+ optimized indexes
Connection pooling: Enabled

## Security

- HTTPS enforced
- CSRF protection
- Rate limiting (4-tier)
- Security headers
- Regular updates
