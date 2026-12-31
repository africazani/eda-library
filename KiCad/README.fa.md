[English](README.md) | [فارسی](README.fa.md)

<div dir="rtl">

# کتابخانهٔ EDA برای KiCad 9

[نمادها](EDA_Library.kicad_sym) · [فوت‌پرینت‌ها](EDA_Library.pretty/) · [مخزن اصلی](https://github.com/africazani/eda-library)

هر نماد به یک فوت‌پرینت مشخص وصل شده و مدل STEP نصب‌شده داخل همان فوت‌پرینت است. هر ۱۸ حالت قابل ویرایش‌اند. دو کتابخانه را کنار هم در یک پوشهٔ ثابت نگه دارید.

## اولین نصب

1. [فایل ZIP مخزن](https://github.com/africazani/eda-library/archive/refs/heads/main.zip) را بگیرید، از حالت فشرده خارج کنید و وارد پوشهٔ KiCad شوید. اگر بستهٔ کوچک مخصوص KiCad را دارید، همان را از حالت فشرده خارج کنید.
2. یک پروژه در KiCad 9 باز کنید. در ویرایشگر شماتیک به **Preferences → Manage Symbol Libraries** بروید. برای همین پروژه **Project Specific** یا برای همهٔ پروژه‌ها **Global** را انتخاب کنید. با دکمهٔ پوشه فایل **EDA_Library.kicad_sym** را اضافه کنید و OK بزنید.
3. در ویرایشگر برد به **Preferences → Manage Footprint Libraries** بروید. همان محدودهٔ قبلی را انتخاب کنید و کل پوشهٔ **EDA_Library.pretty** را اضافه کنید. نام مستعار یا Nickname را دقیقاً `EDA_Library` بگذارید تا اتصال‌ها کار کنند. OK را بزنید.
4. در شماتیک کلید **A** را بزنید، `R_Axial_P10.16mm_0.25W` را جست‌وجو کنید و روی صفحه بگذارید. نشانگر را روی آن ببرید و **E** را بزنید. در Value مقدار مقاومت، مثلاً `1k`، را بنویسید. در Footprint باید `EDA_Library:R_Axial_P10.16mm_0.25W` دیده شود.
5. با Annotate به هر قطعه شمارهٔ یکتا بدهید. شماتیک را ذخیره کنید و **Tools → Update PCB from Schematic** یا **F8** را بزنید. تغییرات را مرور کنید، برد را به‌روز کنید و قطعه را بگذارید. فاصلهٔ مرکز دو پد باید ۱۰٫۱۶ میلی‌متر باشد. در ویرایشگر PCB با **Alt+3** نمای سه‌بعدی را ببینید.

## انتخاب مدل

جای پایه‌های دو نماد Tiny RTC متفاوت است. برای دسترسی به باتری از بالا BatteryUp و برای قرارگیری قطعات در بالا ComponentsUp را انتخاب کنید. برای مقاومت ایستاده، فاصلهٔ پایه‌ها و ارتفاع جعبه را بررسی کنید. حرف P در نام مقاومت گام سوراخ‌ها به میلی‌متر است. توان از نام منبع آمده است. مقدار اهم را جداگانه وارد کنید.

|نام نماد برای جست‌وجو|فوت‌پرینت متصل|راهنمای قطعه|
|---|---|---|
|`TinyRTC_DS1307_ComponentsUp`|[TinyRTC_DS1307_ComponentsUp](EDA_Library.pretty/TinyRTC_DS1307_ComponentsUp.kicad_mod)|[جزئیات](../Components/Modules/DS1307_TinyRTC_Module/README.fa.md)|
|`TinyRTC_DS1307_BatteryUp`|[TinyRTC_DS1307_BatteryUp](EDA_Library.pretty/TinyRTC_DS1307_BatteryUp.kicad_mod)|[جزئیات](../Components/Modules/DS1307_TinyRTC_Module/README.fa.md)|
|`ESP32-DevKitC-38P`|[ESP32-DevKitC-38P_Header](EDA_Library.pretty/ESP32-DevKitC-38P_Header.kicad_mod)|[جزئیات](../Components/Modules/ESP32-WROOM-32U_DevKitC-38P/README.fa.md)|
|`LM2596S_DCDC_Module`|[LM2596S_HW411_Module](EDA_Library.pretty/LM2596S_HW411_Module.kicad_mod)|[جزئیات](../Components/Modules/LM2596S_DCDC_Module/README.fa.md)|
|`MicroSD_Card_Adapter`|[MicroSD_Adapter_6P_Header](EDA_Library.pretty/MicroSD_Adapter_6P_Header.kicad_mod)|[جزئیات](../Components/Modules/MicroSD_Card_Adapter/README.fa.md)|
|`PCM5102A_DAC_Module`|[PCM5102A_DAC_Module_Header](EDA_Library.pretty/PCM5102A_DAC_Module_Header.kicad_mod)|[جزئیات](../Components/Modules/PCM5102A_DAC_Module/README.fa.md)|
|`R_Axial_P10.16mm_0.25W`|[R_Axial_P10.16mm_0.25W](EDA_Library.pretty/R_Axial_P10.16mm_0.25W.kicad_mod)|[جزئیات](../Components/Resistors/R_Axial_P10.16mm_0.25W/README.fa.md)|
|`R_Axial_P12.70mm_0.5W`|[R_Axial_P12.70mm_0.5W](EDA_Library.pretty/R_Axial_P12.70mm_0.5W.kicad_mod)|[جزئیات](../Components/Resistors/R_Axial_P12.70mm_0.5W/README.fa.md)|
|`R_Axial_P17.78mm_1W`|[R_Axial_P17.78mm_1W](EDA_Library.pretty/R_Axial_P17.78mm_1W.kicad_mod)|[جزئیات](../Components/Resistors/R_Axial_P17.78mm_1W/README.fa.md)|
|`R_Axial_P27.94mm_5W`|[R_Axial_P27.94mm_5W](EDA_Library.pretty/R_Axial_P27.94mm_5W.kicad_mod)|[جزئیات](../Components/Resistors/R_Axial_P27.94mm_5W/README.fa.md)|
|`R_Axial_Vertical_P2.54mm_0.25W`|[R_Axial_Vertical_P2.54mm_0.25W](EDA_Library.pretty/R_Axial_Vertical_P2.54mm_0.25W.kicad_mod)|[جزئیات](../Components/Resistors/R_Axial_Vertical_P2.54mm_0.25W/README.fa.md)|
|`R_Axial_Vertical_P3.81mm_0.25W`|[R_Axial_Vertical_P3.81mm_0.25W](EDA_Library.pretty/R_Axial_Vertical_P3.81mm_0.25W.kicad_mod)|[جزئیات](../Components/Resistors/R_Axial_Vertical_P3.81mm_0.25W/README.fa.md)|
|`R_Axial_Vertical_P6.35mm_1W`|[R_Axial_Vertical_P6.35mm_1W](EDA_Library.pretty/R_Axial_Vertical_P6.35mm_1W.kicad_mod)|[جزئیات](../Components/Resistors/R_Axial_Vertical_P6.35mm_1W/README.fa.md)|
|`R_Axial_Vertical_P6.35mm_2W`|[R_Axial_Vertical_P6.35mm_2W](EDA_Library.pretty/R_Axial_Vertical_P6.35mm_2W.kicad_mod)|[جزئیات](../Components/Resistors/R_Axial_Vertical_P6.35mm_2W/README.fa.md)|
|`R_0805_2012Metric`|[R_0805_2012Metric](EDA_Library.pretty/R_0805_2012Metric.kicad_mod)|[جزئیات](../Components/Resistors/R_0805_2012Metric/README.fa.md)|
|`R_1206_3216Metric`|[R_1206_3216Metric](EDA_Library.pretty/R_1206_3216Metric.kicad_mod)|[جزئیات](../Components/Resistors/R_1206_3216Metric/README.fa.md)|
|`R_2010_5025Metric`|[R_2010_5025Metric](EDA_Library.pretty/R_2010_5025Metric.kicad_mod)|[جزئیات](../Components/Resistors/R_2010_5025Metric/README.fa.md)|
|`R_2512_6332Metric`|[R_2512_6332Metric](EDA_Library.pretty/R_2512_6332Metric.kicad_mod)|[جزئیات](../Components/Resistors/R_2512_6332Metric/README.fa.md)|

## رفع اشکال و بررسی نتیجه

- اگر فوت‌پرینت پیدا نشد، نام مستعار و مسیر پوشهٔ استخراج‌شدهٔ .pretty را کنترل کنید. اگر نماد دیده نمی‌شود، محدودهٔ نصب کتابخانه را بررسی کنید.
- اگر بدنهٔ سه‌بعدی دیده نشد، نمایش مدل‌ها را کنترل کنید و فوت‌پرینت اصلی KiCad 9 را به کار ببرید. افزودن دوبارهٔ STEP ممکن است دو بدنه روی هم بسازد. مدل‌های بدون هدر در پوشه‌های اصلی STEP هستند.
- مختصات راهنمای قطعه مربوط به Altium است. علامت Y در KiCad برعکس است. شماره و فاصلهٔ پدها را مقایسه کنید. برای microSD پایهٔ ۴ یعنی MISO را با برد خود بسنجید. نام مدل مقاومت خوابیدهٔ ۱ وات عبارت 1.2w دارد. پیش از سفارش ابعاد بدنه را کنترل کنید.
- در KiCad 9.0.3 هر ۱۱۱ پد، ۱۸ اتصال نماد به فوت‌پرینت و مدل‌های تعبیه‌شده بررسی شدند. بردهای آزمایشی بدون سیم‌کشی، بررسی قواعد طراحی (DRC) را گذراندند و در نمای سه‌بعدی نمایش داده شدند. در پروژهٔ خودتان نوع الکتریکی پایه‌ها، فضای مکانیکی، بررسی الکتریکی شماتیک (ERC) و DRC را کنترل کنید. انطباق فیزیکی و روش مونتاژ هنوز تأیید نشده است.

[راهنمای شماتیک KiCad](https://docs.kicad.org/9.0/en/eeschema/eeschema.html) · [راهنمای برد](https://docs.kicad.org/9.0/en/pcbnew/pcbnew.html)

برگرفته از کتابخانه‌های Altium پروژهٔ [africazani/eda-library](https://github.com/africazani/eda-library) با تغییر نمادها، اتصال مدل‌ها و لایه‌های مونتاژ برای KiCad. [مجوز CC BY 4.0](../LICENSE). نام پدیدآورندگان را حفظ کنید و تغییرات خود را بنویسید.

</div>
