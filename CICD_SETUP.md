# 🚀 GitHub Actions CI/CD Sozlash

Sizning loyihangizda **avtomatik deploy** (CI/CD) ishga tushishi uchun GitHub dagi repositoryangizga server ma'lumotlarini (Secrets) kiritishingiz kerak.

---

## 1-qadam: GitHub Secrets Bo'limiga O'tish

1.  GitHub da loyihangizni oching (`yangizamon.uz` repository).
2.  Yuqoridagi menyudan **Settings** ni tanlang.
3.  Chap menyudan **Secrets and variables** -> **Actions** ni bosing.
4.  **New repository secret** tugmasini bosing.

---

## 2-qadam: Quyidagi "Secret"larni Qo'shing

Har biri uchun yangi secret yarating:

| Name (Nomi) | Secret (Qiymati) | Izoh |
| :--- | :--- | :--- |
| **SERVER_HOST** | `173.249.41.65` | Server IP manzili |
| **SERVER_USER** | `root` | Server foydalanuvchisi |
| **SERVER_PASSWORD** | `Pa2s4C0ntab0VPS` | Server paroli |

---

## 3-qadam: Tekshirish

Secretlar qo'shilgandan so'ng:
1.  Loyihangizda biror o'zgarish qiling (masalan, `README.md` ni o'zgartiring).
2.  `git push` qiling.
3.  GitHub da **Actions** tabiga o'ting.
4.  **"Deploy to Contabo VPS"** jarayoni avtomatik boshlanadi va serveringiz yangilanadi.

---
**Eslatma:** `.env` fayli serverda (`/var/www/yangizamon.uz/.env`) allaqachon mavjud va u GitHub ga yuklanmaydi. Bu xavfsizlik uchun to'g'ri.
