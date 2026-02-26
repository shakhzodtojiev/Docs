# Monitoring and Logging Best Practices (Kuzatuv va Loglar)

Loyiha qanday ishlayotganini bilish va xatolarni tezda topish uchun kuzatuv tizimi muhimdir.

## 1. Loglarni ko'rish va boshqarish

Docker konteynerlarida loglar standart terminalga chiqishi kerak.

*   **Jonli kuzatuv:** 
    ```bash
    docker compose logs -f --tail 100 web
    ```
*   **Loglarni aylantirish (Logrotate):** Docker loglari haddan tashqari ko'payib diskni to'ldirib yubormasligi uchun `/etc/docker/daemon.json` faylida limit qo'yish tavsiya etiladi.

## 2. Xatolarni markazlashgan holda yig'ish (Sentry)

Production muhitida xatolarni terminalda qarab o'tirish samarali emas. **Sentry** kabi xizmatlardan foydalaning. U:
*   Xato yuz berganda sizga Telegram/Email orqali xabar yuboradi.
*   Xato aynan qaysi foydalanuvchida va qaysi qatorda bo'lganini ko'rsatadi.

## 3. Uptime-Kuma (Sayt holati)

Sizda allaqachon **Uptime-kuma** o'rnatilgan (`status.yangizamon.uz`). U orqali:
*   Sayt o'chib qolsa, xabar olishingiz mumkin.
*   SSL sertifikatining tugash muddatini kuzatib borasiz.

## 4. Resurslarni nazorat qilish

Serverning resurslarini doimiy nazorat qilish uchun kichik bot yoki monitoring asbobidan foydalaning:
*   `htop` — RAM va CPU ning real vaqtdagi holati.
*   `docker stats` — Qaysi konteyner qancha resurs yeyotganini ko'rsatadi.

---

> [!TIP]
> Agar saytingizda 500 xatosi paydo bo'lsa, birinchi bo'lib `docker compose logs web` buyrug'ini bering. Xato sababi o'sha yerda bo'ladi.
