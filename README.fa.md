[English](README.md) | [فارسی](README.fa.md)

<div dir="rtl">

# کتابخانه EDA

[آموزش و دانلود کتابخانهٔ KiCad 9](KiCad/README.fa.md)

[از اینجا شروع کنید — اولین قطعه در Altium](Library-Info/README.fa.md)

برای تمرین، یک مقاومت را از شماتیک به برد منتقل کنید. برای انتخاب ماژول، تعداد پایه‌ها و جهت نصب را بررسی کنید. فعلاً برای این دو دسته فایل‌های Altium، کتابخانهٔ بومی KiCad 9 و مدل‌های STEP موجود است. سایر دسته‌ها به‌تدریج تکمیل می‌شوند.

[راهنمای انتخاب مقاومت‌های محوری و نصب سطحی](Components/Resistors/README.fa.md) · [شماتیک و حالت‌های نصب ماژول‌ها](Components/Modules/README.fa.md)

---

## دسته‌بندی‌ها

| پوشه | محتوا |
|---|---|
| [`Resistors`](Components/Resistors/README.fa.md) | مقاومت‌ها |
| [`Capacitors`](Components/Capacitors/) | خازن‌ها |
| [`Inductors-Relays-Chokes`](Components/Inductors-Relays-Chokes/) | سلف، رله و چوک |
| [`Diodes-LEDs`](Components/Diodes-LEDs/) | دیود و LED |
| [`Transistors`](Components/Transistors/) | ترانزیستور و ماسفت |
| [`ICs`](Components/ICs/) | آی‌سی‌ها |
| [`MCUs`](Components/MCUs/) | میکروکنترلرها |
| [`Modules`](Components/Modules/README.fa.md) | ماژول‌ها (ESP32-WROOM-32U و ...) |
| [`Connectors`](Components/Connectors/) | کانکتورها |
| [`Sensors`](Components/Sensors/) | سنسورها |
| [`Crystals-Oscillators`](Components/Crystals-Oscillators/) | کریستال و اسیلاتور |
| [`Switches-Buttons`](Components/Switches-Buttons/) | کلید و دکمه |
| [`Displays`](Components/Displays/) | نمایشگرها |
| [`Protection`](Components/Protection/) | فیوز، TVS، وریستور و قطعات حفاظتی |
| [`Mechanical`](Components/Mechanical/) | قطعات مکانیکی (سوراخ، پایه، قاب) |
| [`Misc`](Components/Misc/) | سایر قطعات |

## ساختار ریپو

</div>

```
/
├── Components/     همه‌ی قطعات، دسته‌بندی‌شده (هر قطعه یک پوشه)
├── Library-Info/   راهنمای استفاده، نکات و تغییرات
├── LICENSE
├── README.md
└── README.fa.md
```

<div dir="rtl">

- دنبال یک قطعه‌ی مشخص هستید؟ پوشه‌ی [`Components`](Components/) را باز کنید و دسته‌ی آن را انتخاب کنید.
- می‌خواهید بدانید کتابخانه چطور نصب و استفاده می‌شود؟ به [`Library-Info`](Library-Info/README.fa.md) بروید.

هر قطعه داخل دسته‌ی خودش یک پوشه‌ی جدا دارد:

</div>

```
Components/<Category>/<Part-Name>/
├── Schematic/ (.SchLib)
├── Footprint/ (.PcbLib)
├── STEP/      (.step – works in any CAD/EDA tool)
└── preview.png
```

<div dir="rtl">

## دانلود

برای دریافت آخرین فایل‌ها در صفحهٔ اصلی مخزن **Code → Download ZIP** را انتخاب کنید و فایل را از حالت فشرده خارج کنید. برای یک قطعه، صفحهٔ آن را باز کنید و روی پیوند فایل و سپس **Download raw file** بزنید. نماد مشترک مقاومت‌ها را هم بگیرید.

فقط پوشه‌هایی که فایل مرتبط دارند در هر قطعه دیده می‌شوند. [آموزش نصب و رفع اشکال](Library-Info/README.fa.md)

## لایسنس

این اثر تحت لایسنس [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) منتشر شده است.
استفاده، تغییر و انتشار این فایل‌ها (حتی تجاری) آزاد است، به شرط ذکر نام سازنده:

> کتابخانه‌های Altium/KiCad و مدل‌های سه‌بعدی توسط **africazani** – https://github.com/africazani/eda-library

روش ذکر نام کتابخانه در پروژه‌ی خودتان: [Library-Info](Library-Info/README.fa.md) را ببینید.

## ارتباط

اشتباهی دیدید یا قطعه‌ی جدیدی می‌خواهید؟ Issue بسازید یا در تلگرام پیام بدهید: **@africazani**

</div>
