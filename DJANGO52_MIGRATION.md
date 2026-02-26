# Django 5.2 Migration - Deployment Qo'llanmasi

## 📋 Umumiy Ma'lumot

Bu qo'llanma Yangizamon.uz loyihasini Django 5.0 dan Django 5.2 ga yangilash jarayonini batafsil tushuntiradi.

---

## ⚠️ Muhim Eslatmalar

- **Backup:** Har doim migration dan oldin to'liq backup oling
- **Testing:** Development muhitda test qiling
- **Timing:** Low-traffic vaqtda deploy qiling
- **Rollback:** Rollback rejasi tayyor bo'lishi kerak

---

## 🔄 Migration Jarayoni

### Option 1: Avtomatik Script (Tavsiya Etiladi) ⭐

```bash
# Migration scriptni ishga tushirish
./scripts/migrate_to_django52.sh
```

Script avtomatik ravishda:
1. ✅ Database va media backup yaratadi
2. ✅ Servislarni to'xtatadi
3. ✅ Yangi kodni pull qiladi
4. ✅ Docker images build qiladi
5. ✅ Migrations ishga tushiradi
6. ✅ Static files yig'adi
7. ✅ Translations compile qiladi
8. ✅ Servislarni qayta ishga tushiradi
9. ✅ Health check bajaradi

---

### Option 2: Manual Migration

#### 1. Backup Yaratish

```bash
# Database backup
mkdir -p backups/migration_$(date +%Y%m%d_%H%M%S)
docker compose -f docker-compose.prod.yml exec -T db pg_dump -U yangizamon_user yangizamon > backups/migration_$(date +%Y%m%d_%H%M%S)/database_backup.sql

# Media files backup
cp -r media backups/migration_$(date +%Y%m%d_%H%M%S)/media_backup
```

#### 2. Servislarni To'xtatish

```bash
docker compose -f docker-compose.prod.yml down
```

#### 3. Yangi Kodni Olish

```bash
git pull origin main
```

#### 4. Docker Images Build Qilish

```bash
docker compose -f docker-compose.prod.yml build --no-cache
```

#### 5. Database Ishga Tushirish

```bash
docker compose -f docker-compose.prod.yml up -d db
sleep 10  # Database tayyor bo'lishini kutish
```

#### 6. Migrations Ishga Tushirish

```bash
docker compose -f docker-compose.prod.yml run --rm web python manage.py migrate
```

#### 7. Static Files Yig'ish

```bash
docker compose -f docker-compose.prod.yml run --rm web python manage.py collectstatic --noinput
```

#### 8. Translations Compile Qilish

```bash
docker compose -f docker-compose.prod.yml run --rm web python manage.py compilemessages
```

#### 9. Barcha Servislarni Ishga Tushirish

```bash
docker compose -f docker-compose.prod.yml up -d
```

#### 10. Health Check

```bash
# Django check
docker compose -f docker-compose.prod.yml exec web python manage.py check

# Deployment check
docker compose -f docker-compose.prod.yml exec web python manage.py check --deploy

# Logs ko'rish
docker compose -f docker-compose.prod.yml logs -f web
```

---

## 🧪 Testing Checklist

Migration dan keyin quyidagilarni test qiling:

### Backend Testing
- [ ] Admin panel (`/yangizamon-admin/`)
- [ ] API endpoints (`/api/v1/`)
- [ ] Swagger UI (`/api/v1/swagger/`)
- [ ] User authentication
- [ ] Appointment creation
- [ ] Email notifications
- [ ] SMS notifications (agar yoqilgan bo'lsa)

### Frontend Testing
- [ ] Home page
- [ ] Doctors list
- [ ] Departments
- [ ] Blog posts
- [ ] Contact form
- [ ] Language switching (uz/en/ru)

### Database Testing
- [ ] Migrations applied successfully
- [ ] No data loss
- [ ] Indexes working
- [ ] Foreign keys intact

### Performance Testing
- [ ] Page load times
- [ ] API response times
- [ ] Database query performance
- [ ] Static files loading

---

## 🔙 Rollback Rejasi

Agar muammo yuzaga kelsa:

### 1. Servislarni To'xtatish

```bash
docker compose -f docker-compose.prod.yml down
```

### 2. Oldingi Versiyaga Qaytish

```bash
# Oldingi commit ga qaytish
git log --oneline -5  # Oxirgi 5 ta commit
git checkout <previous-commit-hash>
```

### 3. Database Restore

```bash
# Database ni restore qilish
docker compose -f docker-compose.prod.yml up -d db
sleep 10
docker compose -f docker-compose.prod.yml exec -T db psql -U yangizamon_user yangizamon < backups/migration_YYYYMMDD_HHMMSS/database_backup.sql
```

### 4. Media Files Restore

```bash
rm -rf media
cp -r backups/migration_YYYYMMDD_HHMMSS/media_backup media
```

### 5. Rebuild va Restart

```bash
docker compose -f docker-compose.prod.yml up -d --build
```

---

## 📊 Monitoring

Migration dan keyin monitoring:

### Logs

```bash
# Web logs
docker compose -f docker-compose.prod.yml logs -f web

# Celery logs
docker compose -f docker-compose.prod.yml logs -f celery

# Database logs
docker compose -f docker-compose.prod.yml logs -f db

# Nginx logs
docker compose -f docker-compose.prod.yml logs -f nginx
```

### Services Status

```bash
# Barcha servislar
docker compose -f docker-compose.prod.yml ps

# Health checks
docker compose -f docker-compose.prod.yml exec web python manage.py check
```

### Database

```bash
# Database connection
docker compose -f docker-compose.prod.yml exec db psql -U yangizamon_user yangizamon

# Migrations status
docker compose -f docker-compose.prod.yml exec web python manage.py showmigrations
```

---

## 🎯 Post-Migration Tasks

Migration muvaffaqiyatli bo'lgandan keyin:

1. **Monitoring Setup**
   - Uptime Kuma tekshirish
   - Sentry error tracking tekshirish
   - Server metrics monitoring

2. **Performance Optimization**
   - Cache warming
   - Database query optimization
   - Static files CDN (agar kerak bo'lsa)

3. **Documentation**
   - Migration notes yozish
   - Issues va solutions hujjatlash
   - Team bilan ulashish

4. **Cleanup**
   - Eski Docker images o'chirish: `docker image prune -a`
   - Eski backups arxivlash
   - Logs rotation tekshirish

---

## 📞 Muammo Yechish

### Muammo: Migrations Failed

**Yechim:**
```bash
# Fake migrations (agar model o'zgarmagan bo'lsa)
docker compose exec web python manage.py migrate --fake

# Migrations reset (ehtiyotkorlik bilan!)
docker compose exec web python manage.py migrate <app_name> zero
docker compose exec web python manage.py migrate <app_name>
```

### Muammo: Static Files Not Loading

**Yechim:**
```bash
# Static files qayta yig'ish
docker compose exec web python manage.py collectstatic --clear --noinput

# Nginx restart
docker compose restart nginx
```

### Muammo: Database Connection Error

**Yechim:**
```bash
# Database health check
docker compose exec db pg_isready -U yangizamon_user -d yangizamon

# Database restart
docker compose restart db
sleep 10
docker compose restart web
```

### Muammo: Celery Not Working

**Yechim:**
```bash
# Redis tekshirish
docker compose exec redis redis-cli ping

# Celery restart
docker compose restart celery
docker compose logs -f celery
```

---

## ✅ Success Criteria

Migration muvaffaqiyatli hisoblanadi agar:

- ✅ Barcha servislar running holatda
- ✅ Health checks pass bo'ladi
- ✅ Admin panel ishlaydi
- ✅ API endpoints javob beradi
- ✅ Frontend to'g'ri render bo'ladi
- ✅ Email/SMS notifications ishlaydi
- ✅ No errors in logs
- ✅ Performance acceptable

---

## 📝 Migration Notes

### O'zgarishlar

1. **Django 5.0 → 5.2**
   - LTS versiya
   - Security improvements
   - Performance enhancements

2. **Dependencies Updated**
   - 30+ kutubxona yangilandi
   - DRF 3.15
   - Pillow 11.0
   - Gunicorn 23.0

3. **Code Changes**
   - USE_L10N deprecated sozlamasi o'chirildi
   - Email API keyword arguments ishlatadi

### Breaking Changes

- ❌ USE_L10N sozlamasi ignore qilinadi
- ✅ Backward compatible

### New Features Available

- Background tasks framework
- Improved migrations
- Better error messages
- Performance improvements

---

## 🔗 Foydali Havolalar

- [Django 5.2 Release Notes](https://docs.djangoproject.com/en/5.2/releases/5.2/)
- [Migration Guide](https://docs.djangoproject.com/en/5.2/howto/upgrade-version/)
- [Deployment Checklist](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/)

---

**Muvaffaqiyatli migration!** 🚀
