<h1 align="center">🛡️ Unique AntiCheat</h1>
<p align="center"><b><a href="https://arshiahub.ir/anticheat.php">وب‌سایت و دانلود رسمی</a> • نسخه 2.3.1 • FiveM / VMP</b></p>

### 🚀 Unique AntiCheat چیست؟
آنتی‌چیت مستقل و مرکز مدیریت ادمین، ساخته‌ی **Arshia Rahnama**. دانلود رایگان است.

### 🖥️ پنل ادمین
![Admin Panel](docs/opt-home.webp)

### ⚙️ پیش‌نیازها
- [oxmysql](https://github.com/overextended/oxmysql/releases) برای دیتابیس
- [screenshot-basic](https://github.com/citizenfx/screenshot-basic) برای گرفتن اسکرین‌شات

### 🛡️ امکانات
<details><summary><b>پنل مدیریت</b></summary>

- داشبورد، بازیکنان، بن‌ها، ادمین‌ها و وایت‌لیست
- Godmode، Invisible، NoClip، تلپورت و مدیریت خودرو
- پاک‌سازی آبجکت‌ها
</details>
<details><summary><b>محافظت و بررسی</b></summary>

- Trust Score و Risk Score
- حالت یادگیری، قرنطینه و سیستم اعتراض
- محافظت از Eventها (`GuardEvent`)
</details>
<details><summary><b>گزارش‌ها</b></summary>

- تایم‌لاین ۶۰ ثانیه، نقشه‌ی مسیر و گزارش هفتگی در Discord

![Timeline](docs/timeline.webp)
</details>

### 📦 نصب
1. فایل را از [سایت رسمی](https://arshiahub.ir/anticheat.php) دانلود و در `resources` اکسترکت کنید. نام پوشه باید `Unique_AntiCheat` باشد.
2. فایل `sql/install.sql` را در دیتابیس Import کنید.
3. در `server.cfg` بنویسید (ترتیب مهم است):
```cfg
ensure oxmysql
ensure screenshot-basic
ensure Unique_AntiCheat
```
4. تنظیمات نمونه (مثل Webhookها) را از `server.cfg.example` بردارید.
5. سرور را ری‌استارت کنید.

### 👑 افزودن ادمین
در کنسول سرور `addadmin [ID]` را بزنید. پنل با دستور `/uniqueacmenu` باز می‌شود.

### 📝 دستورها
| دستور | کاربرد |
|---|---|
| `addadmin [ID]` | افزودن ادمین |
| `addwhitelist [ID]` | افزودن به وایت‌لیست |
| `addunban [ID]` | دادن دسترسی آن‌بن |
| `uniqueacban` | بن کردن بازیکن |
| `uniqueacunban` / `funban` | برداشتن بن |
| `uniqueac_doctor` | عیب‌یابی نصب |

### 📊 Exports
```lua
exports['Unique_AntiCheat']:BanPlayer(...)
exports['Unique_AntiCheat']:UnbanPlayer(...)
exports['Unique_AntiCheat']:isAdmin(...)
```
راهنمای کامل توسعه‌دهنده در فایل `SDK.md` داخل بسته است.

### 📜 لایسنس
© 2026 **Arshia Rahnama** — تمام حقوق محفوظ است. استفاده فقط برای سرور خودتان. بازنشر، آپلود مجدد و فروش **ممنوع** است. متن کامل: [LICENSE](LICENSE)
