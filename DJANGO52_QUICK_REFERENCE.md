# Django 5.2 Migration - Quick Reference

## 🚀 Quick Start

```bash
# Avtomatik migration
./scripts/migrate_to_django52.sh
```

## 📦 O'zgarishlar

### Yangilangan Fayllar
- `requirements.txt` - 30+ kutubxona
- `config/settings/base.py` - USE_L10N o'chirildi
- `scripts/migrate_to_django52.sh` - migration script
- `docs/DJANGO52_MIGRATION.md` - to'liq qo'llanma

### Asosiy Yangilanishlar
- Django 5.0 → 5.2 (LTS)
- DRF 3.14 → 3.15
- Pillow 10 → 11
- Gunicorn 21 → 23
- Celery 5.3 → 5.4
- Sentry 1.40 → 2.0

## ⚡ Manual Commands

```bash
# Backup
mkdir -p backups/migration_$(date +%Y%m%d_%H%M%S)
docker compose -f docker-compose.prod.yml exec -T db pg_dump -U yangizamon_user yangizamon > backups/migration_$(date +%Y%m%d_%H%M%S)/db.sql

# Deploy
docker compose -f docker-compose.prod.yml down
git pull origin main
docker compose -f docker-compose.prod.yml build --no-cache
docker compose -f docker-compose.prod.yml up -d
docker compose -f docker-compose.prod.yml exec web python manage.py migrate
docker compose -f docker-compose.prod.yml exec web python manage.py collectstatic --noinput
docker compose -f docker-compose.prod.yml exec web python manage.py compilemessages

# Rollback
git checkout <previous-commit>
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml exec -T db psql -U yangizamon_user yangizamon < backups/migration_YYYYMMDD_HHMMSS/db.sql
```

## ✅ Testing Checklist

- [ ] Admin panel
- [ ] API endpoints
- [ ] User authentication
- [ ] Email notifications
- [ ] Language switching
- [ ] Performance

## 📚 Batafsil Ma'lumot

Ko'proq ma'lumot uchun: [DJANGO52_MIGRATION.md](DJANGO52_MIGRATION.md)
