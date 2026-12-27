# 5-commit-ni-interaktiv-rebase-bilan-tozalang
Quyida 5 ta commit'dan iborat branch tarixini `git rebase -i` yordamida **`fixup`** va **`reword`** buyruqlari bilan tozalash bo‘yicha bosqichma-bosqich yo‘riqnoma va namunaviy hisobot keltirilgan.

---

### 1. 5 ta commit'li branch yaratish (namuna ssenariy)

Mantiqiy commit'lar orasiga ikkita `"typo tuzatish"` va bitta xabari noto‘g‘ri yozilgan (`"Addd usre login"`) commit qo‘shamiz:

```bash
mkdir git-rebase-lab && cd git-rebase-lab
git init -b main
git config user.name "Developer"
git config user.email "dev@example.com"

# Boshlang'ich commit (rebase bazasi sifatida)
printf "# Loyiha\n" > README.md
git add README.md
git commit -m "Initial commit"

# Feature branch yaratish
git checkout -b feature/auth

# 1-commit: Mantiqiy funksional o'zgarish
printf "def login(user):\n    return True\n" > auth.py
git add auth.py
git commit -m "Add user login function"

# 2-commit: Birinchi typo tuzatish (1-commitga tegishli)
printf "def login(user):\n    return bool(user)\n" > auth.py
git add auth.py
git commit -m "typo tuzatish"

# 3-commit: Xabari noto'g'ri yozilgan mantiqiy commit (reword qilinadi)
printf "def logout(user):\n    return False\n" >> auth.py
git add auth.py
git commit -m "Addd usre logut"

# 4-commit: Ikkinchi typo tuzatish (3-commitga tegishli)
printf "def logout(user):\n    return True\n" > logout_fix.py
git add logout_fix.py
git commit -m "typo tuzatish: imlo xatosi"

# 5-commit: Alohida mantiqiy commit (hujjat)
printf "Auth moduli tayyor.\n" >> README.md
git add README.md
git commit -m "Update auth documentation"

```

---

### 2. Rebase'dan OLDINGI `git log --oneline` holati

`feature/auth` branch'ida `main` ustida 5 ta commit mavjud:

```bash
git log --oneline

```

```text
e5f6a7b (HEAD -> feature/auth) Update auth documentation
d4e5f6a typo tuzatish: imlo xatosi
c3d4e5f Addd usre logut
b2c3d4e typo tuzatish
a1b2c3d Add user login function
0987654 (main) Initial commit

```

---

### 3. `git rebase -i` bilan tarixni tozalash (`fixup` va `reword`)

`main` branch'dan keyingi oxirgi 5 ta commit'ni tahrirlash uchun interaktiv rebase'ni ishga tushiring:

```bash
git rebase -i main

```

Muharrirda commit'lar ro‘yxati **eng eskisidan eng yangisiga** qarab ochiladi. Ularni quyidagicha o‘zgartiring:

```text
pick a1b2c3d Add user login function
fixup b2c3d4e typo tuzatish
reword c3d4e5f Addd usre logut
fixup d4e5f6a typo tuzatish: imlo xatosi
pick e5f6a7b Update auth documentation

```

* **`fixup` (yoki `f`):** `b2c3d4e` va `d4e5f6a` commit'laridagi o‘zgarishlarni o‘zidan oldingi commit'ga birlashtiradi va ularning `"typo tuzatish..."` xabarlarini butunlay o‘chirib tashlaydi.
* **`reword` (yoki `r`):** `c3d4e5f` commit'iga yetib kelganda Git alohida oyna ochadi; undagi `"Addd usre logut"` matnini `"Add user logout function"` deb tuzatib saqlaysiz.

---

### 4. Rebase'dan KEYINGI `git log --oneline` holati

```bash
git log --oneline

```

```text
9f8e7d6 (HEAD -> feature/auth) Update auth documentation
8e7d6c5 Add user logout function
7d6c5b4 Add user login function
0987654 (main) Initial commit

```

---

### 5. Oldingi va keyingi holat taqqoslanishi hamda talablar tekshiruvi

| Mezon | Rebase'dan OLDIN | Rebase'dan KEYIN |
| --- | --- | --- |
| **`feature/auth` commit'lar soni** | 5 ta (`a1b2c3d` ... `e5f6a7b`) | **3 ta** toza mantiqiy commit (`7d6c5b4` ... `9f8e7d6`) |
| **Kichik tuzatishlar (`fixup`)** | 2 ta alohida `"typo tuzatish"` commit'i bor | Tegishli funksional commit'larga qo‘shib yuborilgan |
| **Xabari xato commit (`reword`)** | `Addd usre logut` | `Add user logout function` |
| **`typo` so‘zi mavjudligi** | 2 ta commit xabarida uchraydi | **0 ta** (`git log --grep="typo"` bo‘sh natija beradi) |

Yakuniy tarixda `"typo"` so‘zi qolmaganini buyruq bilan ham tekshirishingiz mumkin:

```bash
git log --oneline --grep="typo"

```

*(Chiqish bo‘sh — talab bajarilgan.)*
