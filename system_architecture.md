# Tizim Arxitekturasi: Hybrid (Next.js + Django Monolith)

Ushbu hujjat hozirgi loyiha tuzilishini va komponentlarning o'zaro ishlash tartibini tasvirlaydi.

## Umumiy Ko'rinish

Loyiha ikkita asosiy qismdan iborat bo'lib, ular parallel ravishda Docker konteynerlarida ishlaydi:
1.  **Frontend (Next.js)**: Foydalanuvchi interfeysi (UI).
2.  **Backend (Django Monolith)**: API, Admin panel va ma'lumotlar bazasi boshqaruvi.

Barcha so'rovlar **Nginx** orqali boshqariladi.

## Komponentlar va Portlar

| Komponent | Texnologiya | Docker Port | Host Port | Vazifasi |
| :--- | :--- | :--- | :--- | :--- |
| **Proxy** | Nginx | 80 | 80 | Barcha kiruvchi so'rovlarni yo'naltiruvchi "darvoza". |
| **Frontend** | Next.js (Node.js) | 3000 | 3000 | Foydalanuvchi ko'radigan sayt (tezkor va zamonaviy UI). |
| **Backend** | Django (Gunicorn) | 8000 | 8000 | API provayderi, Admin panel, business logic. |
| **Database** | PostgreSQL | 5432 | Yopiq | Ma'lumotlarni saqlash (faqat konteynerlar uchun ochiq). |
| **Cache** | Redis | 6379 | Yopiq | Keshlash va sessiyalarni boshqarish. |

## So'rovlar Oqimi (Request Flow)

Foydalanuvchi `http://localhost` manziliga kirganda quyidagi jarayon sodir bo'ladi:

```mermaid
graph TD
    User[Foydalanuvchi] -->|http://localhost| Nginx[Nginx (Port 80)]
    
    subgraph Docker Network
        Nginx -->|/ (Bosh sahifa)| NextJS[Next.js Frontend (Port 3000)]
        Nginx -->|/api/* (Ma'lumotlar)| Django[Django Backend (Port 8000)]
        Nginx -->|/yangizamon-admin/*| Django
        Nginx -->|/media/* (Rasmlar)| Django
        
        NextJS -.->|API Call (Server-side)| Django
        Django -->|SQL Queries| DB[(PostgreSQL)]
        Django -->|Cache| Redis[(Redis)]
    end
```

### 1. Nginx (Routing)
Nginx kelgan so'rov turiga qarab uni tegishli konteynerga yo'naltiradi:
- **`http://localhost/`**: Next.js ga yuboriladi. Foydalanuvchi saytni ko'radi.
- **`http://localhost/api/`**: Django ga yuboriladi. Next.js ma'lumotlarni shu yerdan oladi.
- **`http://localhost/yangizamon-admin/`**: Django ga yuboriladi. Admin panelga kirish uchun.
- **`http://localhost/media/`**: Django ga (yoki Nginx o'zi static fayl sifatida) xizmat ko'rsatadi.

### 2. Next.js (Frontend)
- **Vazifasi**: Saytning vizual qismini render qilish.
- **Ma'lumotlar**: O'zida ma'lumot saqlamaydi. Har safar sahifa yuklanganda yoki foydalanuvchi biror amal bajarganda, orqa fonda Django API ga murojaat qiladi.
- **Afzalligi**: Tez ishlash (SSR/SSG), SEO uchun qulaylik.

### 3. Django (Backend)
- **Vazifasi**: Ma'lumotlarni qayta ishlash va saqlash.
- **Ishlash rejimi**: 
    - **API Mode**: Next.js so'rovlariga JSON formatda javob qaytaradi.
    - **Monolith Mode**: Admin panel va eski shablonlarni HTML formatda render qiladi (agar to'g'ridan-to'g'ri 8000-portga murojaat qilinsa).

## Ma'lumotlar Bazasi va Ulanish (Single Source of Truth)

Ikkala sayt ham (Next.js va Django Monolith) **yagona** PostgreSQL ma'lumotlar bazasidan foydalanadi, lekin ulanish usuli farq qiladi:

1.  **Django (Backend)**:
    *   Bazaga **to'g'ridan-to'g'ri** ulanadi (`port 5432`).
    *   Barcha o'qish va yozish amallarini bajaradi.
    *   Admin panel orqali kiritilgan ma'lumotlar shu yerda saqlanadi.

2.  **Next.js (Frontend)**:
    *   Bazaga **umuman ulanmaydi**.
    *   Faqat Django API ga so'rov yuboradi.
    *   Django bazadan ma'lumotni olib, Next.js ga uzatadi.

Bu usul ma'lumotlarning **yagona va ishonchli manbada** bo'lishini ta'minlaydi. Admin panelda o'zgartirilgan har qanday ma'lumot bir vaqtning o'zida ikkala tizimda ham yangilanadi.

## Media va Static Fayllar

Fayllar bilan ishlashda ikki xil yondashuv mavjud:

### 1. Media Fayllar (Rasmlar, Video) — **UMUMIY (SHARED)**
Foydalanuvchilar yoki Admin tomonidan yuklangan fayllar (masalan, shifokor rasmi, blog rasmi) **umumiy** hisoblanadi.

*   **Django**: Faylni yuklaydi va `media_volume` ga yozadi.
*   **Nginx**: Bu fayllarni `media_volume` dan o'qib, brauzerga uzatadi (`/media/` manzili orqali).
*   **Next.js**: Bu fayllarga ega emas, lekin ularni Nginx orqali (`http://localhost/media/...`) yuklab ko'rsatadi.

### 2. Static va Style (CSS, JS) — **ALOHIDA (SEPARATE)**
Dizayn va kod fayllari har bir loyiha uchun alohida:

*   **Next.js (Frontend)**: O'zining **shaxsiy** CSS (Tailwind) va JS fayllariga ega. Ular Django ga bog'liq emas. Sayt dizayni to'liq shu yerda.
*   **Django (Backend)**: O'zining static fayllariga ega, lekin ular asosan **Admin Panel** va API ko'rinishi uchun ishlatiladi.

## Xulosa
Bu arxitektura "Eng yaxshisini olish" (Best of Both Worlds) tamoyiliga asoslangan:
- **Next.js** orqali zamonaviy, tezkor frontendga ega bo'lasiz.
- **Django** orqali kuchli, xavfsiz backend va admin panelni saqlab qolasiz.
- **Docker** esa bu ikki xil texnologiyani bitta muhitda muammosiz ishlashini ta'minlaydi.
