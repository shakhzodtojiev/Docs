# Django Tarjima Standartlari va Qo'llanma (Translation Guide)

Ushbu qo'llanma loyihada tarjimalar bilan ishlashda xatoliklarning oldini olish va "Jahon Standartlari"ga mos kod yozish uchun ishlab chiqildi.

## 1. Asosiy Muammolar va Ularning Yechimi

Siz duch kelgan xatoliklarning asosiy sabablari:
1.  **Kodning bo'linib qolishi (Split Tags):** HTML formatlagichlar (Prettier, VS Code formatter) uzun qatorlarni avtomatik ravishda yangi qatorga tushirib yuboradi. Django buni tushunmaydi.
2.  **Bo'sh joylar (Whitespace):** Kodni chiroyli qilish uchun qo'shilgan bo'sh joylar (probel, tab) tarjima matnining bir qismi deb hisoblanadi.

### Yechim: `blocktrans trimmed`

Har qanday uzun matn uchun **har doim** `trimmed` opsiyasidan foydalaning.

**XATO:**
```html
<p>
    {% blocktrans %}
        Bu juda uzun matn va u
        yangi qatorga tushib qolgan.
    {% endblocktrans %}
</p>
```
*Muammo:* Tarjima faylida bu matn juda ko'p bo'sh joylar va `\n` belgilari bilan saqlanadi. Agar siz HTML da birgina joyni o'zgartirsangiz, tarjima o'chib ketadi.

**TO'G'RI (STANDART):**
```html
<p>
    {% blocktrans trimmed %}
        Bu juda uzun matn va u
        yangi qatorga tushib qolgan.
        Lekin "trimmed" hammasini tozalaydi.
    {% endblocktrans %}
</p>
```
*Natija:* Tarjima faylida bu toza, bir qatorli matn bo'lib tushadi: "Bu juda uzun matn...". HTML dagi o'zgarishlar unga ta'sir qilmaydi.

## 2. Qisqa Matnlar uchun Qoidalar (`{% trans %}`)

Qisqa matnlar (`{% trans "Matn" %}`) **har doim bitta qatorda** bo'lishi shart.

**XATO (Juda og'ir xato):**
```html
{% trans "Bizning
manzilimiz" %}
```
*Oqibat:* Saytda kodning o'zi ko'rinib qoladi (`{% trans ... %}`) yoki xatolik beradi.

**TO'G'RI:**
```html
{% trans "Bizning manzilimiz" %}
```

## 3. O'zgaruvchilar bilan ishlash

Matn ichida o'zgaruvchi (masalan, telefon raqam yoki nom) bo'lsa, `{{ value }}` ishlatmang. `blocktrans` ichida maxsus placeholder ishlating.

**XATO:**
```html
{% trans "Salom" %} {{ user.username }}
```

**TO'G'RI:**
```html
{% blocktrans trimmed with name=user.username %}
    Salom, {{ name }}!
{% endblocktrans %}
```

## 4. Ish jarayoni (Workflow)

Tarjima qo'shgandan so'ng bajarilishi shart bo'lgan qadamlar:

1.  **Matnni o'zgartirish:** HTML faylda matnni o'zgartirasiz.
2.  **Aniqlash (Make Messages):** Django loyihasi bo'ylab yangi matnlarni qidiradi.
    ```bash
    python manage.py makemessages -l ru -l en
    ```
3.  **Tarjima qilish:** `locale/ru/LC_MESSAGES/django.po` faylini ochib, bo'sh `msgstr ""` larni to'ldirasiz.
    > **Diqqat!** Agar tarjima tepasida `#, fuzzy` yozuvi paydo bo'lsa, uni albatta o'chirib tashlang! Bu "taxminiy tarjima" degani va u saytda ko'rinmaydi.
4.  **Komilyatsiya (Compile):** Tarjimalarni mashina tiliga o'girasiz.
    ```bash
    python manage.py compilemessages
    ```
5.  **Restart:** O'zgarishlar ko'rinishi uchun serverni o'chirib yoqasiz.

## 5. Muhim Tavsiyalar

*   **Formatlagichlarni to'g'irlash:** VS Code yoki boshqa editorlarda "Auto Format" ishlatganda ehtiyot bo'ling. Ular Django teglarini buzib qo'yishi mumkin.
*   **Doim `trimmed` ishlating:** Matn 3-4 so'zdan oshdimi? Ikkilanmay `{% blocktrans trimmed %}` ishlating.
*   **Fuzzy-ni tekshiring:** Tarjimam chiqmayapti desangiz, birinchi bo'lib `.po` fayldan `fuzzy` so'zini qidiring.
