<h1 align="center">Unique AntiCheat — FiveM / VMP Anti-Cheat &amp; Admin Panel</h1>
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

### 🔓 از ورود به سایت تا دانلود

**۱. ورود به سایت**
آدرس [arshiahub.ir/anticheat.php](https://arshiahub.ir/anticheat.php) را باز کنید. در پنجره‌ی خوش‌آمد «شروع دانلود» را بزنید. اگر پنجره بسته است، دکمه‌ی «دانلود قفل است» را بزنید.

**۲. ورود با GitHub**
«ورود با GitHub» را بزنید. رمز فقط در خود GitHub وارد می‌شود. اگر حساب ندارید، [اینجا بسازید](https://github.com/signup).

**۳. Follow کردن (الزامی)**
هر دو صفحه را Follow کنید: [ArshiaRahnama](https://github.com/ArshiaRahnama) و [UniqueProject-X](https://github.com/UniqueProject-X).

**۴. Star دادن (الزامی)**
به **هر سه** پروژه‌ای که در پنجره‌ی قفل نمایش داده می‌شود Star بدهید. دکمه باید به `Starred` تغییر کند.

**۵. باز کردن قفل**
به سایت برگردید و «بررسی و باز کردن» را بزنید. مرحله‌های انجام‌شده سبز می‌شوند.

**۶. دانلود**
«دریافت آخرین نسخه» را بزنید. فایل `Unique_AntiCheat-2.3.1.zip` دانلود می‌شود. بعد طبق بخش «نصب» ادامه دهید.

<details><summary><b>قفل باز نشد؟</b></summary>

- یک دقیقه صبر کنید و دوباره «بررسی» را بزنید.
- مطمئن شوید با همان حساب GitHub وارد شده‌اید که با آن Follow و Star کرده‌اید.
- هر سه Star و هر دو Follow را چک کنید.
- اگر نوشت GitHub پاسخ نمی‌دهد، کمی بعد دوباره امتحان کنید.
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

### پرسش‌های متداول

**آیا کد منبع آنتی‌چیت در این مخزن منتشر شده؟**

خیر. این مخزن راهنمای نصب و تصاویر پنل را در اختیار شما می‌گذارد. برای دریافت بسته از [صفحهٔ رسمی دانلود](https://arshiahub.ir/anticheat.php) استفاده کنید. شرایط استفاده در [مجوز](LICENSE) آمده است.

**اگر پنل باز نشد، از کجا شروع کنم؟**

ابتدا با `uniqueac_doctor` نصب را بررسی کنید. سپس مطمئن شوید حساب شما دسترسی ادمین دارد و دستور `/uniqueacmenu` را در بازی اجرا کنید.

**پروژه‌های مرتبط** · [بررسی فایل‌های سرور](https://github.com/ArshiaRahnama/Unique_Scanner) · [رسیدگی به گزارش بازیکنان](https://github.com/ArshiaRahnama/Unique_Reports)

### 📜 لایسنس
© 2026 **Arshia Rahnama** — تمام حقوق محفوظ است. استفاده فقط برای سرور خودتان. بازنشر، آپلود مجدد و فروش **ممنوع** است. متن کامل: [LICENSE](LICENSE)
