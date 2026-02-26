# 📊 Dashboard Architecture: Separating Business & System Intelligence

## 🎯 Introduction

Zamonaviy veb-ilovalarda admin panellar ko'pincha "hamma narsa bitta joyda" tamoyili asosida quriladi. Bu kichik loyihalar uchun qulay bo'lishi mumkin, ammo loyiha o'sishi bilan quyidagi muammolar yuzaga keladi:

1. **Information Overload:** Biznes egalari server CPU'si yoki Redis xotirasi haqida qayg'urishni xohlamaydilar.
2. **Security Risks:** Texnik bo'lmagan xodimlar tizimning kritik texnik holatini ko'rishi shart emas.
3. **Loss of Focus:** Muhim biznes ko'rsatkichlari (KPI) texnik datalar orasida yo'qolib qoladi.

Ushbu maqolada biz **Business Dashboard** va **System Dashboard** ni ajratishning afzalliklari va "Best Practice" yondashuvlarini ko'rib chiqamiz.

---

## 🏗 The Two-Dashboard Approach

Biz admin panelni ikki, bir-biridan mustaqil zonaga ajratishni taklif qilamiz:

### 1. 💼 Business Dashboard (The "CEO" View)

Bu dashboard faqat loyihaning biznes maqsadlariga xizmat qiladi. Uning maqsadi - qaror qabul qiluvchilarga aniq va tushunarli raqamlarni ko'rsatish.

**Asosiy Auditoriya:** Administratorlar, Menejerlar, Biznes egalari.

**Nimalarni o'z ichiga oladi?**
*   **KPI Cards:** Kunlik daromad, yangi mijozlar, to'lovlar, buyurtmalar soni.
*   **Growth Charts:** Sotuvlar dinamikasi, mijozlar o'sishi, xizmatlar ommabopligi.
*   **Operational Data:** Eng so'nggi to'lovlar, kutilayotgan uchrashuvlar, aktiv foydalanuvchilar.
*   **Actionable Insights:** "Bugungi reja bajarildi", "Xizmat ko'rsatish sifati tushdi".

**Texnik bo'lmagan til:** "CPU Load" o'rniga "Tizim tezligi", "500 Error Rate" o'rniga "Xatoliklar soni".

### 2. ⚙️ System Dashboard (The "DevOps" View)

Bu dashboard loyihaning "kapoti ostida" nimalar bo'layotganini ko'rsatadi. Uning maqsadi - serverni barqaror ushlab turish va muammolarni oldindan aniqlash.

**Asosiy Auditoriya:** Dasturchilar, DevOps injenerlari, Superuserlar.

**Nimalarni o'z ichiga oladi?**
*   **Server Health:** CPU Usage, RAM Utilization, Disk IO/Usage.
*   **Database Metrics:** Active connections, Query performance, Cache hit rates (Redis).
*   **Application Health:** Request/Response times, Error logs (Sentry integration), Queue status (Celery).
*   **Background Tasks:** Email yuborilishi, SMS integratsiyasi statusi.

---

## 🚀 Why This is a Best Practice?

### 1. Separation of Concerns (Vazifalarni Ajratish)
Dasturlashdagi asosiy tamoyillardan biri. Biznes mantiq va texnik operatsiyalar bir-biriga aralashmasligi kerak. Bu nafaqat kod uchun, balki UI/UX uchun ham amal qiladi.

### 2. Enhanced Security (Xavfsizlik)
**Principle of Least Privilege:** Foydalanuvchi o'z ishini bajarishi uchun kerak bo'lgan eng kam ma'lumotni ko'rishi kerak.
*   Sayt admini server IP manzili yoki database versiyasini bilishi shart emas.
*   Texnik dashboardga kirish faqat `is_superuser=True` bo'lganlarga ruxsat beriladi.

### 3. Better Performance (Tezlik)
Bitta sahifada ham biznes querylarni (murakkab `SUM`, `COUNT` SQL queries), ham tizim querylarini (`psutil`, Redis ping) ishlatish sahifani sekinlashtiradi.
Ajratish orqali:
*   Business dashboard faqat DB ga murojaat qiladi.
*   System dashboard faqat server metrics ni o'qiydi.
*   Har biri o'z cache strategiyasiga ega bo'ladi.

### 4. Focused User Experience (Foydalanuvchi Tajribasi)
*   **Menejer uchun:** "Men bugun qancha pul topganimizni ko'rmoqchiman". -> Business Dashboard toza va aniq javob beradi.
*   **Dasturchi uchun:** "Nega sayt sekin ishlayapti?". -> System Dashboard darhol CPU yoki DB muammosini ko'rsatadi.

---

## ⚖️ Alternatives: Build vs Buy (Qurish yoki Sotib Olish)

Sizda haqli savol tug'ilishi mumkin: **"Nega tayyor monitoring tizimlari (Grafana, Datadog) ishlatmayapmiz?"**

### 1. Integrated Dashboard (Biz tanlagan yo'l)
*   ✅ **Pros:** 
    *   Hamma narsa bitta joyda (`/admin/`).
    *   Qo'shimcha login/password kerak emas.
    *   Biznes mantiq bilan integratsiya qilingan (masalan, "Server yuki ortganda buyurtmalarni to'xtatish").
    *   **Narxi: $0** (Open Source).
*   ❌ **Cons:** 
    *   Cheklangan funksionallik (grafiklar oddiyroq).
    *   Kod yozish va qo'llab-quvvatlash kerak.

### 2. External Tools (Grafana, Prometheus, New Relic)
*   ✅ **Pros:** 
    *   Juda kuchli vizualizatsiya va alert tizimi.
    *   Tarixiy ma'lumotlarni yillab saqlash.
    *   Serverdan mustaqil ishlaydi (Server o'chsa ham, monitoring ishlaydi).
*   ❌ **Cons:** 
    *   **Murakkablik:** Alohida server sozlash kerak.
    *   **Narx:** SaaS versiyalari qimmat bo'lishi mumkin ($20-50/oy).
    *   **UX:** Admin panel ichida emas, alohida tabda ochiladi.

**Hukm:** Hozirgi bosqichda (Single Monolith App) **Integrated Dashboard** eng yaxshi yechim. Loyiha kattalashib, 5+ serverga chiqqanda Grafana ga o'tish tavsiya qilinadi.

---

## 🛠 Implementation Strategy (Django & Unfold)

Bizning loyihamizda (`yangizamon.uz`) buni quyidagicha amalga oshirishimiz mumkin:

### URL Structure
*   `/admin/dashboard/business/` -> Biznes metrikalar
*   `/admin/dashboard/system/` -> Texnik monitoring (Access: `superuser` only)

### Code Structure

```python
# dashboard/models.py
class BusinessMetrics(models.Model):
    class Meta:
        verbose_name = "Biznes Tahlili"
        # ... real model emas, proxy model sifatida ishlatilishi mumkin

class SystemHealth(models.Model):
    class Meta:
        verbose_name = "Tizim Holati"
        permissions = [("view_system_health", "Can view system health")]
```

### Dashboard View Permissions
Admin panelda `get_app_list` yoki `has_module_permission` metodlarini override qilish orqali menyularni yashirish mumkin:

```python
# SystemDashboardAdmin
def has_module_permission(self, request):
    # Faqat superuserlar yoki maxsus ruxsati borlar ko'ra oladi
    return request.user.is_superuser or request.user.has_perm('dashboard.view_system_health')
```

## 🎯 Xulosa

Dashboardlarni ajratish – bu shunchaki vizual o'zgarish emas, bu **professional arxitektura** belgisidir. Bu loyihani boshqarishni osonlashtiradi, xavfsizlikni oshiradi va har bir jamoa a'zosiga o'zi uchun muhim bo'lgan narsaga fokus qaratishga yordam beradi.

---

## 📡 Uptime Monitoring: Uptime Kuma kerakmi?

Sizda haqli savol tug'ilishi mumkin: **"Sayt ichida monitoring bor-ku, yana nimaga alohida Uptime Kuma kerak?"**

Javob: **Ha, kerak.** Sababi oddiy:

### The "Watcher" Paradox
Agar saytingiz serveri o'chib qolsa (down), sizning **System Dashboard** ham o'chadi. Siz dashboardga kirolmaysiz va nima bo'lganini bilolmaysiz.

### Tavsiya etilgan Arxitektura

1.  **Internal Monitoring (Biz qurgan System Dashboard):**
    *   **Maqsad:** "Sayt nega sekin ishlayapti?", "RAM yetayaptimi?", "Qaysi so'rovlar xato beryapti?".
    *   **Joylashuv:** Sayt ichida (`/admin/dashboard/system/`).
    *   **Holat:** Chuqur tahlil (Deep Analysis).

2.  **External Monitoring (Uptime Kuma):**
    *   **Maqsad:** "Sayt umuman ishlayaptimi?".
    *   **Joylashuv:** *Boshqa* serverda yoki xostingda (Sayt serveriga bog'liq bo'lmasligi kerak).
    *   **Vazifasi:** Har 1 daqiqada "ping" yuborish. Agar javob kelmasa -> Telegram/Email orqali habar berish.

**Xulosa:**
*   **System Dashboard** -> Profilaktika va Tahlil uchun.
*   **Uptime Kuma** -> Favqulodda xabar berish (Alerting) uchun.

Ikkalasi bir-birini to'ldiradi. Uptime Kuma ni kichik alohida VPS da yoki bepul monitoring xizmatlaridan (UptimeRobot) foydalanish tavsiya etiladi.
