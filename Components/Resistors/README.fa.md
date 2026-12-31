[English](README.md) | [فارسی](README.fa.md)

<div dir="rtl">

# مقاومت‌ها

[KiCad 9](../../KiCad/README.fa.md)

[نماد عمومی و اتصال پایه‌ها](Shared/README.fa.md) · [دانلود SchLib](Shared/Schematic/Resistor.SchLib) · [داده‌های قابل جست‌وجو](catalog.json)

## مقاومت‌های نصب سطحی

**مونتاژ دستی (HandSolder)** — چهار الگوی زیر طبق توضیح گردآورنده و مقایسهٔ طول پدهای هر سایز با نمونهٔ ریفلو Vishay دسته‌بندی شده‌اند. فاصلهٔ خالی بین پدها به‌تنهایی روش مونتاژ را مشخص نمی‌کند.

روی کد اندازه بزنید تا نقشهٔ مس، تفاوت با نمونهٔ ریفلو و راهنمای نصب را ببینید. همهٔ اندازه‌ها میلی‌متر هستند. برای قطعات سوراخ‌دار به بخش محوری در پایین بروید.

|اندازه|کد متریک|یک پد|فاصلهٔ مرکزها|فاصلهٔ داخلی|گسترهٔ بیرونی|
|---|---|---:|---:|---:|---:|
|[0805](R_0805_2012Metric/README.fa.md)|RR2012M|1.0 × 1.5|2.2|1.2|3.2|
|[1206](R_1206_3216Metric/README.fa.md)|RR3216M|1.2 × 1.8|3.2|2.0|4.4|
|[2010](R_2010_5025Metric/README.fa.md)|RR5025M|1.8 × 2.7|4.826|3.026|6.626|
|[2512](R_2512_6332Metric/README.fa.md)|RR6332M|2.5 × 3.4|6.096|3.596|8.596|

## مقاومت‌های محوری پایه‌دار

گام، فاصلهٔ مرکز دو سوراخ روی برد است. شعاع خم از محور سیم اندازه‌گیری می‌شود. تمام ابعاد جدول‌ها میلی‌متر هستند. برچسب توان از نام منبع آمده است. مدل‌ها شناسهٔ داخلی کتابخانه دارند و شمارهٔ سفارش سازنده مشخص نیست.

## کدام مدل جا می‌شود؟

1. اگر بدنه موازی برد است مدل خوابیده را انتخاب کنید. اگر بدنه عمودی است و یک پایه از بالا برمی‌گردد، مدل ایستاده را ببینید و ارتفاع جعبه را کنترل کنید.
2. فاصلهٔ مرکز دو پایه را در محل ورود به برد اندازه بگیرید. مثلاً برای مقاومت ربع‌وات خوابیده با فاصلهٔ ۱۰٫۱۶ میلی‌متر روی توان ردیف اول بزنید.
3. قطر سیم و سوراخ را با قطعه و تلرانس ساخت برد مقایسه کنید. [آموزش نصب](../../Library-Info/README.fa.md) را برای اتصال نماد به فوت‌پرینت ببینید.

## خوابیده

|توان و راهنما|گام|شعاع خم|قطر سیم|قطر سوراخ|عرض پد|فایل‌ها|
|---|---:|---:|---:|---:|---:|---|
|[0.25W](R_Axial_P10.16mm_0.25W/README.fa.md)|10.16|0.5|0.6|1.016|2.032|[PCB](R_Axial_P10.16mm_0.25W/Footprint/R_Axial_P10.16mm_0.25W.PcbLib) · [STEP](R_Axial_P10.16mm_0.25W/STEP/R_Axial_P10.16mm_0.25W.step)|
|[0.5W](R_Axial_P12.70mm_0.5W/README.fa.md)|12.7|1|0.75|1.2|2.54|[PCB](R_Axial_P12.70mm_0.5W/Footprint/R_Axial_P12.70mm_0.5W.PcbLib) · [STEP](R_Axial_P12.70mm_0.5W/STEP/R_Axial_P12.70mm_0.5W.step)|
|[1W](R_Axial_P17.78mm_1W/README.fa.md)|17.78|0.9|0.8|1.2|2.54|[PCB](R_Axial_P17.78mm_1W/Footprint/R_Axial_P17.78mm_1W.PcbLib) · [STEP](R_Axial_P17.78mm_1W/STEP/R_Axial_P17.78mm_1W.step)|
|[5W](R_Axial_P27.94mm_5W/README.fa.md)|27.94|1.5|0.75|1.016|2.54|[PCB](R_Axial_P27.94mm_5W/Footprint/R_Axial_P27.94mm_5W.PcbLib) · [STEP](R_Axial_P27.94mm_5W/STEP/R_Axial_P27.94mm_5W.step)|

## ایستاده

**هشدار انتخاب** هر دو مدل ربع وات در Altium نام `RES_STAND` دارند. فقط فایل گام مورد نظر را فعال کنید. مدل‌های ۱ و ۲ وات نیز گام مشترک دارند ولی طول بدنهٔ درج‌شده در نام مدل به‌ترتیب ۱۱ و ۱۵ میلی‌متر است.

|توان و راهنما|گام|شعاع خم|قطر سیم|قطر سوراخ|عرض پد|فایل‌ها|
|---|---:|---:|---:|---:|---:|---|
|[0.25W](R_Axial_Vertical_P2.54mm_0.25W/README.fa.md)|2.54|0.5|0.5|0.762|1.524|[PCB](R_Axial_Vertical_P2.54mm_0.25W/Footprint/R_Axial_Vertical_P2.54mm_0.25W.PcbLib) · [STEP](R_Axial_Vertical_P2.54mm_0.25W/STEP/R_Axial_Vertical_P2.54mm_0.25W.step)|
|[0.25W](R_Axial_Vertical_P3.81mm_0.25W/README.fa.md)|3.81|0.9|0.6|1.016|2.032|[PCB](R_Axial_Vertical_P3.81mm_0.25W/Footprint/R_Axial_Vertical_P3.81mm_0.25W.PcbLib) · [STEP](R_Axial_Vertical_P3.81mm_0.25W/STEP/R_Axial_Vertical_P3.81mm_0.25W.step)|
|[1W](R_Axial_Vertical_P6.35mm_1W/README.fa.md)|6.35|1.2|0.8|1.524|3.048|[PCB](R_Axial_Vertical_P6.35mm_1W/Footprint/R_Axial_Vertical_P6.35mm_1W.PcbLib) · [STEP](R_Axial_Vertical_P6.35mm_1W/STEP/R_Axial_Vertical_P6.35mm_1W.step)|
|[2W](R_Axial_Vertical_P6.35mm_2W/README.fa.md)|6.35|1.2|0.8|1.524|3.048|[PCB](R_Axial_Vertical_P6.35mm_2W/Footprint/R_Axial_Vertical_P6.35mm_2W.PcbLib) · [STEP](R_Axial_Vertical_P6.35mm_2W/STEP/R_Axial_Vertical_P6.35mm_2W.step)|

**پیش از انتخاب** فایل STEP خوابیدهٔ ۱ وات در نام اصلی عبارت 1.2w دارد. تنها گام آن با فوت‌پرینت تطبیق داده شده است. برای هیچ‌یک از این مدل‌ها اختصاص به مونتاژ دستی یا دستگاه جای‌گذاری تأیید نشده است.

</div>
