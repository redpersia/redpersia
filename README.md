<div align="center">
  <img src="https://static.cfx.re/vcs-repository-logo.svg" alt="R* | Cfx" width="300"><br /><br />

  مبتنی بر کدباز [Cfx.re / citizenfx](https://github.com/citizenfx/fivem)
</div>

# RedPersia

این مخزن کد پروژه **RedPersia** است. RedPersia یک فورک از پروژه Cfx (بخش RedM) برای بازی **Red Dead Redemption 2** است که با برند و لانچر جداگانه RedPersia ساخته می‌شود.

این مخزن شامل کد کامل کلاینت/کامپوننت‌های Cfx است؛ تمرکز تغییرهای RedPersia روی بیلد **RDR3 (RedM)** و لانچر آن است.

## تغییرهای اصلی RedPersia (نسبت به upstream)

- برندینگ لانچر RedM به نام **RedPersia** (نام محصول/پنجره/متن‌ها).
- نام فایل اجرای لانچر: `RedPersia.exe`.
- پوشه داده برنامه: `RedPersia.app` (با سازگاری مهاجرت از پوشه قدیمی در کد).
- آیکن و لوگوی لانچر RedPersia (`code/client/launcher/redm.ico` و لوگوی رابط آپدیت).
- نسخه بوت‌استرپ لانچر با `BASE_EXE_VERSION` در `code/shared/citversion.h` کنترل می‌شود (برای خودآپدیت لانچر).

## ساخت (Windows / RDR3)

پیش‌نیازها و جزئیات کامل در [docs/building.md](docs/building.md) آمده است.

خلاصه دستورات (در `cmd.exe`):

```bat
git clone https://github.com/redpersia/redpersia-dev.git -c core.symlinks=true
cd redpersia-dev
git submodule update --jobs=16 --init

pip install setuptools
fxd get-chrome
prebuild

fxd gen -game rdr3
fxd vs -game rdr3
```

پس از تولید سولوشن، پروژه مربوط به لانچر/کلاینت RDR3 را در Visual Studio 2022 بیلد کنید.

## ساختار مخزن

- [`code/`](code/) کد اصلی native پروژه
- [`data/`](data/) داده‌های runtime
- [`ext/`](ext/) پروژه‌های کمکی
- [`vendor/`](vendor/) وابستگی‌ها (submodule)
- [`docs/`](docs/) مستندات توسعه

مستندات بیشتر:
- [Build](docs/building.md)
- [Source layout](docs/layout.md)

## امنیت

گزارش آسیب‌پذیری امنیتی را عمومی منتشر نکنید. راهنمای گزارش در [SECURITY.md](SECURITY.md) است.

## لایسنس

استفاده از این نرم‌افزار تابع [Rockstar Games Creator Platform License Agreement](https://fivem.net/terms) است، به‌جز فایل‌هایی که تحت مجوز GNU LGPL هستند.

جزئیات کامل در [LICENSE](LICENSE) و کامپوننت‌های شخص ثالث در [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) آمده است.
