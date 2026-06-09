<div align="center">

# ◼ EnderOS — Interactive Portfolio

**An operating-system-style personal portfolio, built entirely in the browser.**

برنامه‌نویسی · امنیت شبکه · هوش مصنوعی

[**🖥️ Live Demo**](https://enderm4n-dev.github.io/Ender-Portfolio-MacOS/) · [فارسی](#فارسی) · [English](#english)

</div>

---

## English

EnderOS is a personal portfolio reimagined as a desktop operating system. Instead of a scrolling page, visitors explore a bootable, interactive desktop where every section of the résumé is an app: draggable windows, a dock, a real interactive terminal, and a few playful extras.

### ✨ Features

- **Boot sequence + language select** — boots into EnderOS, then lets visitors choose Persian or English (fully bilingual, RTL/LTR aware).
- **Desktop environment** — top menu bar (live clock, Wi-Fi, battery), desktop file icons, and a dock.
- **Draggable windows** — open, close, minimize, and drag app windows like a real OS.
- **Apps** — About, Skills, Projects, Credentials, Contact, and a printable résumé.
- **Interactive terminal** — type real commands: `whoami`, `ls`, `projects`, `skills`, `neofetch`, `lang en`, and more.
- **GitHub Explorer** — browse repositories in a file-manager-style window.
- **Network Monitor** — a live, animated network-traffic visualization (decorative).
- **Endy** — a cute Enderman mini-game whose head follows your cursor; catch him before he teleports!
- **Theming** — four built-in themes with a live switcher; the brand logo adapts to the accent color.
- **Responsive** — a dedicated mobile layout for phones, separate from the desktop experience.
- **404 page** — a terminal-style error page with a motion-typing animation.

### 🛠 Tech Stack

- **HTML, CSS, JavaScript** — no build step, no backend. 100% static.
- **React 18** (via CDN) with in-browser Babel for JSX components.
- Custom CSS (OKLCH colors, backdrop-filter glass, CSS grid/flex).
- Fonts: Vazirmatn, Space Grotesk, JetBrains Mono.

### 🚀 Run locally

Because the project uses JSX modules loaded over HTTP, open it through a local server (not `file://`):

```bash
# Python 3
python -m http.server 8000

# or Node
npx serve
```

Then visit `http://localhost:8000`.

### 🌐 Deploy to GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, choose the `main` branch and `/ (root)` folder.
4. Save — your site will be live at `https://<username>.github.io/<repo-name>/`.

### 📁 Structure

```
index.html          → the entire app, self-contained in one file
404.html            → terminal-style 404 page
README.md
LICENSE
```

Everything (HTML, CSS, JS, images, résumé PDF) is bundled into a single `index.html` so it works anywhere with zero setup — just open it or drop it on any static host.

### ✏️ Customize

The app is built from modular source files (apps, themes, data, i18n). The published `index.html` is a compiled bundle of those sources.

---

## فارسی

**EnderOS** یک رزومهٔ شخصیه که به‌شکل یک سیستم‌عامل دسکتاپ بازطراحی شده. به‌جای یک صفحهٔ معمولی، بازدیدکننده وارد یک محیط تعاملی می‌شه که هر بخش رزومه یک «اپ» داخلشه: پنجره‌های قابل‌جابه‌جایی، داک، ترمینال تعاملی واقعی، و چند سرگرمی.

### ✨ امکانات

- **بوت + انتخاب زبان** — سیستم بالا میاد و بعد بین فارسی و انگلیسی انتخاب می‌کنی (کاملاً دوزبانه، با پشتیبانی راست‌چین/چپ‌چین).
- **محیط دسکتاپ** — نوار منوی بالا (ساعت زنده، وای‌فای، باتری)، آیکون فایل‌ها، و داک پایین.
- **پنجره‌های قابل‌جابه‌جایی** — باز کردن، بستن، کوچک‌کردن و کشیدن پنجره‌ها مثل یک سیستم‌عامل واقعی.
- **اپ‌ها** — دربارهٔ من، مهارت‌ها، پروژه‌ها، مدارک، تماس و رزومهٔ قابل‌چاپ.
- **ترمینال تعاملی** — دستورهای واقعی: `whoami`، `ls`، `projects`، `neofetch`، `lang en` و بیشتر.
- **GitHub Explorer** — مرور ریپوها به‌شکل فایل‌منیجر.
- **مانیتور شبکه** — نمایش زندهٔ ترافیک شبکه (تزئینی).
- **Endy** — مینی‌گیم اِندرمن که کله‌اش دنبال موس می‌چرخه؛ قبل از تله‌پورت بگیرش!
- **تم‌ها** — چهار تم آماده با سوییچر زنده؛ لوگو با رنگ تم هماهنگ می‌شه.
- **واکنش‌گرا** — حالت موبایل مجزا برای گوشی‌ها.
- **صفحهٔ ۴۰۴** — صفحهٔ خطا به سبک ترمینال با انیمیشن تایپ.

### 🚀 اجرای محلی

چون پروژه در یک فایل `index.html` ادغام شده، با یک سرور محلی یا حتی مستقیم بازش کن:

```bash
python -m http.server 8000
```

بعد برو به `http://localhost:8000`.

### ✏️ شخصی‌سازی

بیشتر محتوا توی فایل **`Enderos/data.js`** هست — اسم، عنوان شغلی، مهارت‌ها، پروژه‌ها و راه‌های ارتباطی رو اونجا ویرایش کن. متن‌های رابط کاربری هم توی **`Enderos/i18n.js`** هستن.

---

<div align="center">

Made with ☕ by **Mohammad Hossein Nouri** ([@EnderM4n-Dev](https://github.com/EnderM4n-Dev))

</div>
