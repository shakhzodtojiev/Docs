# Security Best Practices (Xavfsizlik Bo'yicha Tavsiyalar)

Ushbu qo'llanma serveringizni va ilovangizni tashqi hujumlardan himoya qilish uchun eng muhim amaliyotlarni o'z ichiga oladi.

## 1. Operatsion Tizim (Host) Xavfsizligi

Serverning o'zi xavfsiz bo'lmasa, Docker ham yordam bera olmaydi.

### SSH Hardening
*   **Parolsiz kirish:** Faqat SSH Key orqali kirishni sozlang va parolni o'chirib qo'ying (`PasswordAuthentication no`).
*   **Portni o'zgartirish:** Standart 22-portni boshqa tasodifiy portga o'zgartirish ko'plab bot hujumlarini to'xtatadi.

### Firewall (UFW)
Faqat kerakli portlarni ochiq qoldiring:
```bash
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow <sizning_ssh_portingiz>/tcp
ufw enable
```

### Fail2Ban
Ketma-ket noto'g'ri parol kiritgan IP manzillarni avtomatik bloklash uchun `fail2ban` o'rnating:
```bash
apt install fail2ban
```

## 2. Docker Xavfsizligi

*   **Root bo'lmagan foydalanuvchi:** Bizning `Dockerfile` allaqachon `app` foydalanuvchisidan foydalanadi. Bu eng muhim qadamdir.
*   **Docker Socket:** Konteynerlarga `/var/run/docker.sock` fayliga ruxsat bermang (agar juda zarur bo'lmasa).
*   **Skanerlash:** Docker image-laringizni vaqti-vaqti bilan zaifliklar (vulnerabilities) uchun skanerlab turing.

## 3. Django Xavfsizlik Sozlamalari

`config/settings/prod.py` faylida quyidagilar bo'lishi shart (bizda allaqachon sozlangan):
*   `DEBUG = False` (Hech qachon productionda True bo'lmasligi kerak).
*   `SECURE_SSL_REDIRECT = True` (Barcha ulanishlarni HTTPS ga o'tkazish).
*   `SECURE_HSTS_SECONDS = 31536000` (Brauzerga faqat HTTPS ishlatishni buyurish).
*   `SESSION_COOKIE_SECURE = True` (Sessiyalarni faqat xavfsiz kanalda yuborish).

## 4. Ma'lumotlar Bazasi (PostgreSQL)
*   **Tashqi ulanish:** Ma'lumotlar bazasi portini (5432) tashqi dunyoga ochmang. Unga faqat `web` konteyneri ichki tarmoq orqali ulansin.
*   **Parol:** Har doim kuchli va murakkab parollardan foydalaning (bizni `.env` faylda saqlangan).

---

> [!IMPORTANT]
> Xavfsizlik — bu tugamaydigan jarayon. Vaqti-vaqti bilan serverni yangilab turish (`apt update && apt upgrade`) xavfsizlikning fundamental qoidasidir.
