# Backup System - To'liq Qo'llanma

## 📋 Umumiy Ma'lumot

YANGI ZAMON loyihasida **Celery-based avtomatik backup tizimi** mavjud. Bu tizim database va media fayllarni muntazam ravishda zaxiralaydi.

> [!NOTE]
> Backup tizimi **faqat Production muhitda** (`DEBUG=False` bo'lganda) avtomatik ishlaydi. Local developmentda sukut bo'yicha o'chirilgan.

---

## 🎯 Backup Tizimi Arxitekturasi

### Texnologiyalar
- **Celery Beat** - Scheduled tasks
- **PostgreSQL pg_dump** - Database backup
- **tar + gzip** - Media files compression
- **Python** - Backup logic

### Fayllar
```
yangizamon.uz/
├── base/tasks.py           # Backup tasks (110 qator)
├── config/celery.py        # Schedule configuration
└── backups/                # Backup files (runtime)
    ├── db_backup_*.sql
    └── weekly/
        ├── db_full_*.sql
        └── media_*.tar.gz
```

---

## 📅 Backup Schedule

### 1. Kunlik Database Backup
**Vaqt:** Har kuni soat 02:00  
**Nima:** PostgreSQL database to'liq export  
**Format:** `db_backup_YYYYMMDD_HHMMSS.sql`  
**Saqlash:** 7 kun (avtomatik o'chiriladi)  
**Hajm:** ~10-50 MB

**Misol:**
```
/app/backups/
├── db_backup_20260207_020000.sql  (bugun)
├── db_backup_20260206_020000.sql  (kecha)
├── db_backup_20260205_020000.sql  (2 kun oldin)
├── db_backup_20260204_020000.sql  (3 kun oldin)
├── db_backup_20260203_020000.sql  (4 kun oldin)
├── db_backup_20260202_020000.sql  (5 kun oldin)
└── db_backup_20260201_020000.sql  (6 kun oldin)
```

### 2. Haftalik To'liq Backup
**Vaqt:** Har yakshanba soat 03:00  
**Nima:** Database + Media files  
**Format:** `db_full_*.sql` + `media_*.tar.gz`  
**Saqlash:** Manual o'chirish kerak  
**Hajm:** ~100-500 MB

**Misol:**
```
/app/backups/weekly/
├── db_full_20260204_030000.sql      (o'tgan yakshanba)
├── media_20260204_030000.tar.gz     (rasmlar, fayllar)
├── db_full_20260128_030000.sql      (2 hafta oldin)
└── media_20260128_030000.tar.gz
```

---

## 🔧 Kod Tushuntirish

### Celery Schedule (config/celery.py)

```python
from celery.schedules import crontab

app.conf.beat_schedule = {
    'daily-database-backup': {
        'task': 'base.tasks.daily_database_backup',
        'schedule': crontab(hour=2, minute=0),
    },
    'weekly-full-backup': {
        'task': 'base.tasks.weekly_full_backup',
        'schedule': crontab(hour=3, minute=0, day_of_week=0),
    },
}
```

**Tushuntirish:**
- `hour=2, minute=0` → Har kuni 02:00
- `day_of_week=0` → Yakshanba (0=yakshanba, 6=shanba)

---

### Kunlik Backup Task (base/tasks.py)

```python
@shared_task
def daily_database_backup():
    # 1. Backup papka yaratish
    backup_dir = Path('/app/backups')
    backup_dir.mkdir(exist_ok=True)
    
    # 2. Fayl nomi generatsiya
    timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
    filename = backup_dir / f'db_backup_{timestamp}.sql'
    
    # 3. pg_dump bilan database export
    subprocess.run([
        'pg_dump',
        '-h', 'db',              # Docker container
        '-U', 'postgres',        # User
        '-d', 'yangizamon',      # Database
        '-f', str(filename)      # Output file
    ], timeout=300)
    
    # 4. Eski backuplarni o'chirish (7 kundan eski)
    cleanup_old_backups(backup_dir, days=7)
```

**Qadamlar:**
1. `/app/backups` papka yaratadi (agar yo'q bo'lsa)
2. Timestamp bilan fayl nomi yaratadi
3. `pg_dump` orqali database'ni export qiladi
4. 7 kundan eski backuplarni avtomatik o'chiradi

---

### Haftalik Backup Task (base/tasks.py)

```python
@shared_task
def weekly_full_backup():
    backup_dir = Path('/app/backups/weekly')
    backup_dir.mkdir(parents=True, exist_ok=True)
    
    # Database backup
    db_file = backup_dir / f'db_full_{timestamp}.sql'
    subprocess.run([
        'pg_dump', '-h', 'db', '-U', 'postgres',
        '-d', 'yangizamon', '-f', str(db_file)
    ])
    
    # Media files backup
    media_file = backup_dir / f'media_{timestamp}.tar.gz'
    subprocess.run([
        'tar', '-czf', str(media_file), '/app/media'
    ])
```

**Qadamlar:**
1. Database backup (pg_dump)
2. Media files compress (tar + gzip)
3. `/app/backups/weekly` ga saqlash

---

## 🚀 Ishga Tushirish

### Production
```bash
# docker-compose.prod.yml da avtomatik
docker compose -f docker-compose.prod.yml up -d

# Celery beat container ishlayotganini tekshirish
docker compose -f docker-compose.prod.yml ps celery-beat
```

### Development
```bash
# Celery worker
docker compose -f docker-compose.dev.yml up celery

# Celery beat (alohida terminal)
docker compose -f docker-compose.dev.yml exec web celery -A config beat -l info
```

---

## 🔧 Manual Backup

### Python Shell Orqali
```bash
docker compose exec web python manage.py shell
```

```python
from base.tasks import daily_database_backup, weekly_full_backup

# Async (background)
result = daily_database_backup.delay()
print(result.id)  # Task ID

# Sync (wait for completion)
result = daily_database_backup.apply()
print(result.get())  # Result
```

### Direct Command
```bash
# Database backup
docker compose exec db pg_dump -U postgres yangizamon > backup_$(date +%Y%m%d).sql

# Media backup
tar -czf media_backup_$(date +%Y%m%d).tar.gz media/
```

---

## 📥 Restore (Tiklash)

### Database Restore
```bash
# 1. Backup faylni tanlang
ls /app/backups/

# 2. Database'ni restore qiling
docker compose exec -T db psql -U postgres yangizamon < /app/backups/db_backup_20260207_020000.sql

# Yoki production'da:
docker compose -f docker-compose.prod.yml exec -T db psql -U postgres yangizamon < /app/backups/db_backup_20260207_020000.sql
```

**Muhim:** Restore qilishdan oldin database'ni backup qiling!

### Media Files Restore
```bash
# 1. Extract
tar -xzf /app/backups/weekly/media_20260204_030000.tar.gz

# 2. Copy
cp -r app/media/* media/

# Yoki Docker'da:
docker compose exec web tar -xzf /app/backups/weekly/media_20260204_030000.tar.gz -C /
```

---

## 📊 Monitoring

### Backup Loglarini Ko'rish
```bash
# Celery logs
docker compose logs -f celery

# Specific task
docker compose exec web python manage.py shell
>>> from celery.result import AsyncResult
>>> result = AsyncResult('task-id-here')
>>> print(result.state)
>>> print(result.info)
```

### Backup Fayllarni Tekshirish
```bash
# Development
ls -lh backups/
du -sh backups/

# Production
docker compose exec web ls -lh /app/backups/
docker compose exec web du -sh /app/backups/
```

### Disk Space
```bash
# Container ichida
docker compose exec web df -h

# Backup hajmi
docker compose exec web du -sh /app/backups/
```

---

## ⚙️ Docker Volume Sozlash

### docker-compose.prod.yml
```yaml
services:
  web:
    volumes:
      - backup_volume:/app/backups

volumes:
  backup_volume:
    driver: local
```

**Nima Uchun Kerak?**
- Backup fayllar container o'chirilganda yo'qolmaydi
- Host machine'da saqlanadi
- Oson backup va restore

---

## 🔐 Security Best Practices

### 1. Backup Encryption
```bash
# Encrypt
gpg --encrypt --recipient admin@yangizamon.uz backup.sql

# Decrypt
gpg --decrypt backup.sql.gpg > backup.sql
```

### 2. Off-site Backup
```bash
# AWS S3
aws s3 cp /app/backups/ s3://yangizamon-backups/ --recursive

# Google Cloud
gsutil cp -r /app/backups/ gs://yangizamon-backups/

# Rsync to remote server
rsync -avz /app/backups/ user@backup-server:/backups/yangizamon/
```

### 3. Access Control
```bash
# Faqat root access
chmod 600 /app/backups/*.sql
chown root:root /app/backups/
```

---

## 🐛 Troubleshooting

### Backup Ishlamayotgan Bo'lsa

**1. Celery Beat Tekshirish:**
```bash
docker compose ps celery-beat
# STATUS: Up bo'lishi kerak
```

**2. Logs Ko'rish:**
```bash
docker compose logs celery-beat | grep -i backup
# "Scheduler: Sending due task" ko'rinishi kerak
```

**3. Manual Test:**
```bash
docker compose exec web python manage.py shell
>>> from base.tasks import daily_database_backup
>>> result = daily_database_backup.delay()
>>> result.get(timeout=60)
```

**4. Permissions:**
```bash
docker compose exec web ls -la /app/backups
# Agar yo'q bo'lsa:
docker compose exec web mkdir -p /app/backups
docker compose exec web chmod 755 /app/backups
```

---

## 📝 Maintenance Checklist

### Kundalik
- [ ] Backup logs tekshirish
- [ ] Disk space monitoring

### Haftalik
- [ ] Haftalik backup mavjudligini tekshirish
- [ ] Backup file integrity test

### Oylik
- [ ] Test restore qilish
- [ ] Eski haftalik backuplarni o'chirish
- [ ] Off-site backup verify

### Yillik
- [ ] Backup strategy review
- [ ] Disaster recovery test

---

## 🔄 Migration: Eski Tizimdan Yangi Tizimga

### Eski Tizim (backup/ papka)
```
backup/
├── Dockerfile       # Alpine + Cron
└── backup.sh        # Shell script
```

**Xususiyatlari:**
- Cron-based (03:00 daily)
- Faqat database
- Shell script
- Alohida container

### Yangi Tizim (base/tasks.py)
```
base/tasks.py        # Celery tasks
config/celery.py     # Schedule
```

**Xususiyatlari:**
- Celery Beat-based
- Database + Media
- Python
- Django ichida

### Migration Qadamlari

**1. Eski Tizimni To'xtatish:**
```bash
# Agar ishlab turgan bo'lsa
docker compose stop backup
docker compose rm backup
```

**2. Eski Fayllarni O'chirish:**
```bash
rm -rf backup/
```

**3. Yangi Tizimni Ishga Tushirish:**
```bash
docker compose up -d celery-beat
```

**4. Test:**
```bash
# Manual backup
docker compose exec web python manage.py shell
>>> from base.tasks import daily_database_backup
>>> daily_database_backup.delay()
```

---

## 📈 Performance Tips

### 1. Compression
```python
# .sql.gz o'rniga .sql ishlatamiz (tezroq)
# Agar disk space muammo bo'lsa, gzip qo'shing:
subprocess.run(['gzip', str(filename)])
```

### 2. Parallel Backup
```python
# Database va media parallel backup
from celery import group
job = group(
    daily_database_backup.s(),
    backup_media_files.s()
)
result = job.apply_async()
```

### 3. Incremental Backup
```python
# Faqat o'zgargan fayllarni backup qilish
# rsync yoki git-based approach
```

---

## 🎯 Xulosa

**Sizda professional backup tizimi mavjud:**

✅ **Avtomatik:**
- Kunlik database backup (02:00)
- Haftalik to'liq backup (yakshanba 03:00)

✅ **Xavfsiz:**
- 7 kunlik retention
- Avtomatik cleanup
- Logging va monitoring

✅ **Oson:**
- Manual backup imkoniyati
- Restore qo'llanma
- Docker volume integration

**Keyingi qadamlar:**
1. Production'da Docker volume sozlash
2. Off-site backup sozlash (S3, Google Cloud)
3. Test restore qilish
4. Monitoring alerts sozlash

---

**Yaratilgan:** 2026-02-07  
**Versiya:** 2.0 (Celery-based)  
**Status:** ✅ Production-ready
