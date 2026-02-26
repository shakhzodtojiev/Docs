# Performance Optimization (Samaradorlikni Oshirish)

Saytingiz tez va barqaror ishlashi uchun quyidagi optimizatsiyalar tavsiya etiladi.

## 1. Nginx Caching

Nginx statik fayllarni (rasm, CSS, JS) keshlab, serverga tushayotgan yukni kamaytirishi mumkin.
*   Media fayllar uchun `expires 30d;` sozlamasini qo'llang.
*   Nginx orqali `gzip` siqishni yoqish uzatilayotgan ma'lumot hajmini 70% gacha kamaytiradi.

## 2. Django va Ma'lumotlar Bazasi

*   **Database Indexing:** Tez-tez ishlatiladigan ustunlar (masalan, `slug` yoki `pub_date`) uchun index-lar yarating.
*   **Select Related / Prefetch Related:** Django ORM da "N+1 query" muammosidan qoching. Bu bazaga tushadigan so'rovlar sonini keskin kamaytiradi.

## 3. Asinxron Vazifalar (Celery & Redis)

Agar saytingizda uzoq vaqt oladigan ishlar bo'lsa (masalan, Email yuborish, Rasmni qayta ishlash), ularni foydalanuvchiga kuttirmasdan orqa fonda (background) bajaring. Buning uchun Celery va Redis eng yaxshi yechimdir.

## 4. Gunicorn Workers

Serveringizda 6 ta yadro (CPU) borligini hisobga olsak, Gunicorn ishchilar (workers) sonini optimallashtirish mumkin:
*   Formula: `(2 x yadrolar soni) + 1`
*   Sizning holatingizda `workers 13` gacha qo'yish mumkin (hozircha 3 ta worker yetarli).

---

> [!NOTE]
> Optimizatsiya qilishdan oldin har doim o'lchov (benchmark) qiling. Nima sekin ishlayotganini bilmasdan turib chora ko'rmang.
