# GitHub Actions CI/CD Sozlash Qo'llanmasi

Ushbu qo'llanma orqali siz yopiq (private) repozitoriyingizdagi kodni serverga avtomatik yuklaydigan qilib sozlashingiz mumkin.

## 1-qadam: Serverda SSH Kalit yaratish (Deploy Key)

Bu kalit serveringizga **GitHub dan kodni o'qish (pull)** huquqini beradi.

1.  **Serverga kiring (SSH orqali):**
    ```bash
    ssh user@ip_address
    ```
2.  **Yangi kalit yarating:**
    ```bash
    ssh-keygen -t ed25519 -C "github-deploy-key"
    ```
    (Barcha savollarga shunchaki `Enter` bosib o'tib keting. Parol qo'ymang!)
3.  **Kalitni oling:**
    ```bash
    cat ~/.ssh/id_ed25519.pub
    ```
    Ekranga chiqqan uzun kodni (`ssh-ed25519 AAAA...` deb boshlanadi) nusxalab oling.

4.  **GitHub ga qo'shish:**
    *   GitHub repozitoriyingizga kiring.
    *   **Settings** -> **Deploy keys** -> **Add deploy key** tugmasini bosing.
    *   **Title:** `Server Deploy Key`
    *   **Key:** (Nusxalangan kodni tashlang)
    *   **Allow write access:** BELGILAMANG (shart emas).
    *   **Add key** tugmasini bosing.

Endi serveringiz repozitoriyingizdan kodni tortib olishi mumkin. `git clone` yoki `git pull` qilib bir marta tekshirib ko'ring.

---

## 2-qadam: GitHub Actions uchun Ruxsat (Secrets)

Bu qadamda biz **GitHub ga serveringizga kirish** huquqini beramiz (shunda u kirib, `git pull` buyrug'ini bera oladi).

1.  **Serverdagi shaxsiy kalitni olish:**
    Serverda turib, quyidagi buyruqni bering (ehtiyot bo'ling, bu maxfiy!):
    ```bash
    cat ~/.ssh/id_ed25519
    ```
    (`-----BEGIN OPENSSH PRIVATE KEY-----` dan boshlanib, `-----END...` gacha bo'lgan hamma narsani nusxalang).
    *Eslatma: Xavfsizlik uchun alohida SSH kalit yaratgan ma'qul, lekin soddalik uchun hozircha shuni ishlatsangiz bo'ladi.*

2.  **GitHub ga Secrets qo'shish:**
    *   GitHub repozitoriyingizga kiring.
    *   **Settings** -> **Secrets and variables** -> **Actions** -> **New repository secret** tugmasini bosing.
    *   Quyidagi 3 ta Secret ni ketma-ket qo'shing:

    | Name (Nomi) | Value (Qiymati) | Izoh |
    | :--- | :--- | :--- |
    | `SERVER_HOST` | `123.45.67.89` | Serveringiz IP manzili |
    | `SERVER_USER` | `root` (yoki `ubuntu`) | Serverga kiradigan foydalanuvchi nomi |
    | `SSH_PRIVATE_KEY` | `-----BEGIN...` | Boya nusxalangan shaxsiy kalit |

## 3-qadam: Tasdiqlash

Endi shunchaki kompyuteringizda kodni o'zgartirib, `git push origin main` qilsangiz kifoya.
1.  GitHub da **Actions** tabiga o'ting.
2.  "Deploy to Production" jarayoni boshlanganini ko'rasiz.
3.  U yashil bo'lib tugasa, demak serveringiz yangilandi!

---
**Diqqat:** `.github/workflows/deploy.yml` faylida `cd /var/www/yangizamon.uz` qatori bor. Agar serveringizda loyiha boshqa papkada joylashgan bo'lsa, o'sha qatorni o'zgartirib qo'yishni unutmang!
