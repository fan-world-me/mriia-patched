[![Telegram](https://img.shields.io/badge/Telegram-@fan__world__me-2CA5E0?style=flat-square&logo=telegram)](https://t.me/fan_world_me)   [![Discord](https://img.shields.io/badge/Discord-fan__world__me-5865F2?style=flat-square&logo=discord)](https://discord.com/users/fan_world_me)   [![GitHub](https://img.shields.io/badge/GitHub-fan--world--me-181717?style=flat-square&logo=github)](https://github.com/fan-world-me)   [![Portfolio](https://img.shields.io/badge/Portfolio-fan--world--me.github.io-00e5ff?style=flat-square&logo=githubpages&logoColor=white)](https://fan-world-me.github.io/)

```
███╗   ███╗██████╗ ██╗██╗ █████╗     ██████╗  █████╗ ████████╗ ██████╗██╗  ██╗
████╗ ████║██╔══██╗██║██║██╔══██╗    ██╔══██╗██╔══██╗╚══██╔══╝██╔════╝██║  ██║
██╔████╔██║██████╔╝██║██║███████║    ██████╔╝███████║   ██║   ██║     ███████║
██║╚██╔╝██║██╔══██╗██║██║██╔══██║    ██╔═══╝ ██╔══██║   ██║   ██║     ██╔══██║
██║ ╚═╝ ██║██║  ██║██║██║██║  ██║    ██║     ██║  ██║   ██║   ╚██████╗██║  ██║
╚═╝     ╚═╝╚═╝  ╚═╝╚═╝╚═╝╚═╝  ╚═╝   ╚═╝     ╚═╝  ╚═╝   ╚═╝    ╚═════╝╚═╝  ╚═╝
  Мрія — патч електронного щоденника МОН України · курсова з reverse engineering
```

Reverse engineering дослідження APK `ua.gov.mriia.prod` — електронний щоденник «Мрія» МОН України. Декомпіляція, аналіз архітектури та три smali-патчі без root і Xposed.

[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://www.android.com/) [![minSdk](https://img.shields.io/badge/minSdk-32-orange?style=flat-square)](https://developer.android.com/about/versions/12) [![Version](https://img.shields.io/badge/version-2.4.1--google-blue?style=flat-square)](https://github.com/fan-world-me/mriia-patched/releases) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

> **⚠️ DISCLAIMER:** Цей проект створено виключно в академічних цілях для курсової роботи з reverse engineering. Оригінальний застосунок є власністю МОН України. Автор не афілійований з МОН і не несе відповідальності за використання патченого APK. Використання — на власний ризик.

## Що зроблено

- **Декомпіляція** — `apktool` (smali) + `jadx` (Java-псевдокод), аналіз 3814 Java-файлів.
- **Аналіз архітектури** — модулі auth, trivia, challenges, dashboard; flow тесту від `TriviaDetails` до `Summary`.
- **Три smali-патчі** — прямо в байткоді, без змін структури регістрів.

## Патчі

### 1. Правильні відповіді в тестах

**Файл:** `smali_classes4/z7n.smali`

Сервер повертає поле `isCorrect` разом з варіантами відповідей у кожному питанні, але UI його ігнорував — завжди виставляв стан `DEFAULT`. Патч зчитує `a8n.c` (`isCorrect`) під час побудови UI-стейту і встановлює `u7n.d` (`CORRECT_ANSWER`) для правильних варіантів.

Підтримувані типи питань:
- **SINGLE** — один правильний варіант, підсвічується зеленим
- **MULTIPLE** — кілька правильних варіантів, кожен підсвічується
- **TEXT** — список відповідей порожній, цикл не виконується, патч не зачіпає

### 2. Знятий FLAG\_SECURE

**Файл:** `smali_classes4/ej1.smali` · рядок 2393

`FLAG_SECURE` блокував скриншоти та трансляцію екрану в усьому застосунку. Замінено `const/16 v1, 0x2000` → `const/16 v1, 0x0`, після чого `setFlags(0, 0)` не виставляє жодного біта. Перевірено всі інші місця в smali де міг виставлятись цей прапор — жодного не залишилось.

### 3. Дозволена вставка тексту

**Файл:** `smali_classes4/a0g.smali` · рядок ~110

`PasteInputTransformationImpl` відстежував довжину тексту і при вставці більше 1 символу відкочував зміни та показував тост «Відповідь треба ввести вручну». Порог замінено з `const/4 v3, 0x1` → `const v3, 0x7fffffff`, тому умова `if-gt` ніколи не спрацьовує.

## Download

Завантажити готовий APK — **[GitHub Releases](https://github.com/fan-world-me/mriia-patched/releases)**.

APK зібраний з усіх split-файлів XAPK в один fat APK, вирівняний `zipalign` і підписаний власним ключем. Встановлюється як звичайний APK — жодних додаткових split-файлів не потрібно.

## Встановлення

> Оригінальний застосунок потрібно видалити перед встановленням — підписи відрізняються.

### Через ADB (рекомендовано)

```bash
# Видалити оригінал
adb uninstall ua.gov.mriia.prod

# Встановити патчений APK
adb install ua.gov.mriia.patched.apk
```

### Вручну

1. Увімкнути **«Невідомі джерела»** у налаштуваннях Android.
2. Видалити оригінальний застосунок «Мрія».
3. Відкрити APK-файл і підтвердити встановлення.

## Як відтворити патч

### Інструменти

- [apktool](https://apktool.org/) ≥ 3.0.3
- [jadx](https://github.com/skylot/jadx) — для аналізу Java-псевдокоду
- [APKEditor](https://github.com/REAndroid/APKEditor) — merge split APK → fat APK
- Android SDK build-tools (`zipalign`, `apksigner`)
- `keytool` / JDK

### Кроки

```bash
# 1. Декомпіляція
apktool d ua.gov.mriia.prod.apk -o apktool/ -j 8
jadx ua.gov.mriia.prod.apk -d jadx/

# 2. Редагування smali (три файли описані вище)

# 3. Збірка
apktool b apktool/ -o patched_unsigned.apk -j 8

# 4. Merge split APK в один (якщо XAPK)
java -jar APKEditor.jar m -i Mriya_xapk/ -o merged.apk

# 5. Вирівнювання
zipalign -p -f 4 merged.apk aligned.apk

# 6. Підпис
apksigner sign --ks your.jks --ks-pass pass:PASSWORD \
  --ks-key-alias ALIAS --key-pass pass:PASSWORD \
  --out final.apk aligned.apk
```

## Структура репозиторію

```text
.
├── ua.gov.mriia.patched.apk   # Готовий fat APK з усіма патчами
├── LICENSE
└── README.md
```

## Disclaimer

Цей репозиторій створено виключно в академічних цілях у рамках курсової роботи з реверс-інжинірингу Android-застосунків.

- Оригінальний застосунок «Мрія» (`ua.gov.mriia.prod`) є власністю Міністерства освіти і науки України.
- Автор не афілійований з МОН України та не претендує на авторські права на оригінальний код.
- Патчений APK містить модифікований байткод оригінального застосунку і розповсюджується виключно з навчальною метою.
- Автор не несе відповідальності за будь-які наслідки використання патченого APK: втрату даних, блокування акаунту, порушення Terms of Service, несумісність з офіційними оновленнями тощо.
- Не рекомендується використовувати патчений APK для реальних навчальних завдань у системі «Мрія».
- Використання — на власний ризик.

---

Made with 🩵 in Ukraine 🇺🇦

[![Telegram](https://img.shields.io/badge/Telegram-@fan__world__me-2CA5E0?style=flat-square&logo=telegram)](https://t.me/fan_world_me)   [![Discord](https://img.shields.io/badge/Discord-fan__world__me-5865F2?style=flat-square&logo=discord)](https://discord.com/users/fan_world_me)   [![Portfolio](https://img.shields.io/badge/Portfolio-fan--world--me.github.io-00e5ff?style=flat-square&logo=githubpages&logoColor=white)](https://fan-world-me.github.io/)
