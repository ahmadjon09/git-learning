# Git va Terminal Buyruqlari — To'liq Qo'llanma

Ushbu qo'llanma terminal va Git bilan ishlashni o'rganayotganlar uchun tayyorlangan. Har bir buyruq izohi va misoli bilan berilgan.

---

## 📁 Terminal (Fayl tizimi) buyruqlari

### `ls`
Joriy papkadagi fayl va papkalarni ko'rsatadi.
```bash
ls
```

### `mkdir`
Yangi papka (folder) yaratadi.
```bash
mkdir loyiham
```

### `touch`
Yangi fayl yaratadi.
```bash
touch index.js
```

### `cd`
Papka ichiga kirish uchun ishlatiladi.
```bash
cd loyiham
```

### `nano`
Fayl ichidagi matnni tahrirlash (o'zgartirish) uchun ishlatiladi.
```bash
nano index.js
```

---

## 🌀 Git — Asosiy buyruqlar

### `git status`
Fayllar qaysi holatda ekanini ko'rsatadi (o'zgartirilgan, saqlanmagan, tayyor va h.k.).
```bash
git status
```

### `git add`
Fayllarni commit qilishga tayyorlaydi (staging).
```bash
git add index.js
# yoki barcha fayllarni qo'shish uchun:
git add .
```

### `git commit -m`
O'zgarishlarga izoh (comment) qoldirib, saqlab qo'yadi.
```bash
git commit -m "Login sahifasi qo'shildi"
```

### `git log`
O'zgarishlar tarixini (qachon nima o'zgargani) ko'rsatadi.
```bash
git log
```

### `git reset (id)`
Berilgan commit ID'sigacha bo'lgan commitlarni o'chiradi/bekor qiladi.
```bash
git reset a1b2c3d
```

---

## 📦 Git Stash — Vaqtinchalik saqlash

### `git stash`
Hozirgi o'zgarishlarni asosiy (main) Git'ga qo'shmasdan, "orqa fonga" (background) yuboradi.
```bash
git stash
```

### `git stash pop`
Orqa fonda (stash'da) turgan o'zgarishlarni qaytarib oladi.
```bash
git stash pop
```

### `git stash clear`
Stash'dagi (orqa fondagi) barcha fayllarni butunlay tozalaydi.
```bash
git stash clear
```

---

## 🔗 Remote (Masofaviy repository) bilan ishlash

### `git remote add origin (link)`
Loyihani GitHub'dagi asosiy repository (hisobingiz) bilan bog'laydi.
```bash
git remote add origin https://github.com/ahmadjon09/loyiham.git
```

### `git remote -v`
Qaysi repository'ga ulanganingizni va unga nima qila olishingizni ko'rsatadi.
```bash
git remote -v
```

### `git pull origin master`
Repository'dagi kodlarni tezda o'zingizga (kompyuteringizga) yuklab oladi.
```bash
git pull origin master
```

### `git push`
O'zingizdagi o'zgarishlarni repository'ga (GitHub'ga) yuboradi.
```bash
git push origin master
```

### `git clone`
Loyihaning nusxasini (clone) yaratish, ya'ni tayyor kodlarni to'liq yuklab olish.
```bash
git clone https://github.com/foydalanuvchi/loyiham.git
```

---

## 🌿 Branch (Shoxcha) bilan ishlash

> **HEAD** — bu asosiy branch bo'lib, loyihaning to'liq va xavfsiz kodini saqlab turadi.

### `git branch (nomi)`
Yangi branch (shoxcha) yaratadi. Bu — xavfli/tajriba kodlarni asosiy branch'dan tashqarida, "quti" ichida saqlashga o'xshaydi.
```bash
git branch yangi-feature
```

### `git checkout (nomi)`
Yaratilgan branch ichiga o'tkazadi, shunda asosiy kodni buzmasdan xavfsiz ishlash mumkin.
```bash
git checkout yangi-feature
```

> 💡 **Eslatma:** `git checkout -b yangi-feature` — branch yaratish va unga o'tishni bitta buyruqda bajaradi.

### `git merge (nomi)`
Sizning branch'ingizni asosiy (main) branch bilan birlashtiradi. Bu odatda kod sinovdan o'tib, xatosiz ishlashiga ishonch hosil qilingandan keyin qilinadi.
```bash
git checkout main
git merge yangi-feature
```

---

## 🌍 Open Source loyihalarga hissa qo'shish (Contributing)

Open source loyihaga hissa qo'shish uchun quyidagi tartibda ish yuritiladi:

1. **Fork qilish** — repository'ga kirib, uni o'z hisobingizga nusxalab olasiz (fork).
2. **Clone qilish** — fork qilingan loyihani o'z kompyuteringizga yuklab olasiz:
   ```bash
   git clone https://github.com/sizning-hisobingiz/loyiham.git
   ```
3. **O'z branch'ingizni yaratish** — asosiy branch'ga ta'sir qilmaslik uchun:
   ```bash
   git branch mening-featurem
   git checkout mening-featurem
   ```
4. **O'zgarishlarni faqat o'z branch'ingizga push qilish** — chunki asosiy (main) branch'ga to'g'ridan-to'g'ri kirish huquqingiz yo'q:
   ```bash
   git push origin mening-featurem
   ```
5. **Pull Request (PR) yuborish** — kodingizni push qilgach, asl repository egasiga pull request yuborasiz. Egasi kodni tekshirib, tavsiya beradi yoki tasdiqlaydi (approve).

### `git pull upstream main`
Asl (original) loyihadagi eng yangi o'zgarishlarni o'zingizga tortib olish uchun ishlatiladi (yangilanib turish uchun).
```bash
git pull upstream main
```

---

## 💡 Tavsiyalar

> **Tavsiya 1:** Loyihaga hissa qo'shganda hammasini birdan qilishga urinmang — faqat bitta feature yoki muammoga (masalan, LeetCode masalasi) e'tibor qarating va faqat o'shani pull request qiling. 20 ta narsani birdan qilish kodni murakkablashtirib, xatoni topishni qiyinlashtiradi.

> **Tavsiya 2:** **Bir branch = bitta pull request** qoidasiga amal qiling. Bu 500 qatorlik kodni emas, atigi 10 qatorlik kodni tekshirishni osonlashtiradi.

---

## 🧹 Commitlarni tozalash

Ortiqcha commitlardan qutulib, faqat kerakli commitni qoldirish uchun:

```bash
git reset (kerakli commit id)
git stash clear
git push origin branch-nomi
```

> ⚠️ **Diqqat:** Buni faqat **o'z branch'ingizda** qiling, asosiy (main) branch'da emas — aks holda boshqalarning ishi yo'qolib qolishi mumkin.

---

## 🔀 Rebase — Commitlarni birlashtirish

### `git rebase -i (commit id)`
Bir nechta commitni birlashtirib, bitta commit qilish uchun ishlatiladi (interactive rebase).

```bash
git rebase -i HEAD~3
```

Ochilgan oynada har bir commit oldida quyidagi harflardan birini tanlaysiz:

| Belgi | Ma'nosi |
|-------|---------|
| `pick` | Commitni o'zgarishsiz qoldirish |
| `s` (squash) | Ushbu commitni undan oldingi commit bilan birlashtirish |

**Misol:**
```
pick a1b2c3d Birinchi commit
s      d4e5f6g Ikkinchi commit (birinchisiga qo'shiladi)
```
Natijada ikkala commit birlashib, bitta commit bo'lib qoladi.

---

## 📌 Qisqacha xulosa jadvali

| Buyruq | Vazifasi |
|--------|----------|
| `git init` | Yangi Git repository yaratish |
| `git add` | Fayllarni staging'ga qo'shish |
| `git commit -m` | O'zgarishlarni izoh bilan saqlash |
| `git push` | O'zgarishlarni GitHub'ga yuborish |
| `git pull` | GitHub'dagi yangiliklarni olish |
| `git branch` | Yangi branch yaratish |
| `git checkout` | Branch'lar orasida o'tish |
| `git merge` | Branch'larni birlashtirish |
| `git stash` | O'zgarishlarni vaqtincha saqlash |
| `git clone` | Loyihani nusxalab olish |
| `git log` | Commit tarixini ko'rish |
| `git reset` | Commitlarni bekor qilish/o'chirish |
| `git rebase -i` | Commitlarni birlashtirish |