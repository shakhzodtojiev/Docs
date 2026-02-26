# Yangizamon.uz - Server Manual & Maintenance Guide

Ushbu hujjat serverning tuzilishi, zaxiralash (backup) tizimi va texnik xizmat ko'rsatish bo'yicha ko'rsatmalarni o'z ichiga oladi.

## 1. Loyiha Arxitekturasi (Serverda)

Serverdagi loyiha `/var/www/yangizamon.uz` papkasida joylashgan.

### Papka tuzilishi:
*   `base/`, `blog/`, `users/` va h.k. — Django ilovalari (Apps).
*   `config/` — Loyiha sozlamalari (`settings/prod.py`).
*   `static/` & `media/` — Statik va foydalanuvchi yuklagan fayllar.
*   `backup/` — Zaxiralash skriptlari va Dockerfile.
*   `backups/` — Avtomatik olingan ma'lumotlar bazasi nusxalari (`.sql.gz`).
*   `nginx/` — Nginx konfiguratsiyasi (`default.conf`).
*   `data/certbot/` — SSL sertifikatlari (HTTPS).

## 2. Avtomatlashtirilgan Backup Tizimi

Loyiha har kuni ma'lumotlar bazasini avtomatik zaxiralaydi.

*   **Vaqti:** Har kuni soat **03:00 da**.
*   **Mantiq:** `backup/backup.sh` skripti orqali amalga oshiriladi.
*   **Saqlash muddati:** Oxirgi **7 kunlik** nusxalar saqlanadi, undan eskilar o'chirib yuboriladi.
*   **Fayllar joyi:** Serverdagi `/var/www/yangizamon.uz/backups/` papkasida.

## 3. Foydali Buyruqlar (Terminal uchun)

Serverga SSH orqali kirgandan so'ng quyidagi buyruqlardan foydalanishingiz mumkin:

### Konteynerlar holatini ko'rish:
```bash
cd /var/www/yangizamon.uz
docker compose -f docker-compose.prod.yml ps
```

### Xatolarni (Log) ko'rish:
```bash
# Web server loglari
docker compose -f docker-compose.prod.yml logs web --tail 50 -f

# Nginx loglari
docker compose -f docker-compose.prod.yml logs nginx --tail 50
```

### Majburiy qayta yuklash (Restart):
Agar saytda 502 xatosi chiqsa yoki yangilanishlar ko'rinmasa:
```bash
docker compose -f docker-compose.prod.yml restart web nginx
```

## 4. Deploy (Yangilash)

Deploy jarayoni GitHub Actions orqali to'liq avtomatlashtirilgan.
1. Mahalliy kompyuterda kodni o'zgartiring.
2. `git push origin main` buyrug'ini bering.
3. GitHub Actions avtomatik ravishda serverni yangilaydi (`git reset --hard` usuli bilan).

Batafsil ma'lumot uchun [CD_SETUP_GUIDE.md](file:///Users/shakhzodtojiev/Downloads/Programming/yangizamon.uz/docs/CD_SETUP_GUIDE.md) fayliga qarang.

## 5. Server Texnik Holatini Tekshirish

Serverning resurslari (RAM, CPU, Disk) haqida ma'lumot olish uchun quyidagi buyruqlardan foydalaning:

### Protsessor (CPU) ma'lumotlari:
```bash
lscpu
```

### Operativ xotira (RAM) holati:
```bash
free -h
```

### Diskdagi bo'sh joy:
```bash
df -h /
```

### Serverning qancha vaqtdan beri ishlayotgani (Uptime):
```bash
uptime
```

### Operatsion tizim (OS) ma'lumotlari:
```bash
# OS versiyasi va nomi
lsb_release -a

# Kernel versiyasi va tizim arxitekturasi
uname -a
```

## 6. O'rnatilgan Dasturlar va Asboblar

Serverda o'rnatilgan asosiy texnologiyalar va ularning versiyalari:

| Dastur | Versiya | Vazifasi |
| :--- | :--- | :--- |
| **Docker** | 29.2.0 | Konteynerlarni yurgizish (Core engine) |
| **Docker Compose** | v5.0.2 | Bir nechta konteynerlarni boshqarish |
| **Git** | 2.43.0 | Kodlarni GitHub'dan yuklab olish |
| **Python** | 3.12.3 | Tizim darajasidagi skriptlar uchun |
| **Ubuntu** | 24.04.3 LTS | Operatsion tizim (Noble Numbat) |

## 7. Qo'shimcha Best Practice Qo'llanmalar

Loyiha va serverning xavfsizligi hamda samaradorligini oshirish uchun quyidagi puxta o'ylangan qo'llanmalar bilan tanishib chiqing:

*   **[Security Best Practices](file:///Users/shakhzodtojiev/Downloads/Programming/yangizamon.uz/docs/SECURITY_BEST_PRACTICES.md)** — Serverni va foydalanuvchi ma'lumotlarini himoya qilish.
*   **[Monitoring & Logging](file:///Users/shakhzodtojiev/Downloads/Programming/yangizamon.uz/docs/MONITORING_BEST_PRACTICES.md)** — Xatolarni kuzatib borish va tizim holatini nazorat qilish.
*   **[Performance Optimization](file:///Users/shakhzodtojiev/Downloads/Programming/yangizamon.uz/docs/PERFORMANCE_BEST_PRACTICES.md)** — Sayt tezligini va server unumdorligini oshirish.
*   **[Nega Docker?](file:///Users/shakhzodtojiev/Downloads/Programming/yangizamon.uz/docs/WHY_DOCKER.md)** — Konteynerga asoslangan arxitekturaning afzalliklari.
*   **[System Python](file:///Users/shakhzodtojiev/Downloads/Programming/yangizamon.uz/docs/SYSTEM_PYTHON.md)** — OS va Docker o'rtasidagi Python farqlari.


