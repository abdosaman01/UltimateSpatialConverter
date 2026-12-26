# Ultimate Spatial Converter

A lightweight, offline Windows desktop GIS converter built with Python & PyQt5 for fast conversion between **Excel (`.xlsx`)**, **KML (`.kml`)**, **KMZ (`.kmz`)**, and **Shapefile (`.shp`)**.

أداة خفيفة تعمل بدون إنترنت لتحويل الملفات المكانية بسرعة بين **Excel (`.xlsx`)** و**KML (`.kml`)** و**KMZ (`.kmz`)** و**Shapefile (`.shp`)**.

---

## Key Features | المزايا الرئيسية

- **Supported Formats | الصيغ المدعومة:** Excel (`.xlsx`), KML (`.kml`), KMZ (`.kmz`), Shapefile (`.shp`).
- **Coordinate Reference Systems | أنظمة الإحداثيات:**
  - **WGS84** (`EPSG:4326`)
  - **Egypt Belts:** Red (`EPSG:22992`), Purple (`EPSG:22993`), Blue (`EPSG:22991`)
  - **UTM** (Zones 1–60 N/S, fixed or per-row from a column)
- **Built-in Coordinate Converter | محول إحداثيات مدمج:** Convert between WGS84, Egypt Belts, and UTM with automatic UTM zone detection.
- **Drag & Drop Multi-File Import | استيراد متعدد بالسحب والإفلات:** Add and merge multiple files easily with case-insensitive field unification.
- **Smart KML/KMZ Tables | دعم ذكي لجداول KML/KMZ:**
  - Parses both **vertical (2-column)** and **horizontal (multi-column)** HTML description tables plus `<ExtendedData>`.
  - Shared polygon styling and option to skip empty fields on export.
  - Supports custom styling via `_internal/table_style.css`.
- **Shapefile Field Manager (≤10 bytes) | مدير حقول Shapefile:** Live UTF-8 10-byte length check, conflict highlighting, and automatic numbering to prevent ArcGIS/DBF errors.
- **Bilingual UI (Arabic / English) | واجهة ثنائية اللغة:** Instant RTL/LTR switching.
- **Update Checker | فحص التحديثات:** Check for the latest release directly from the Instructions dialog.
- **Lightweight & Portable | خفيف ومحمول:** No GDAL/pandas/geopandas bloat (~26.5 MB `.7z` / ~104 MB extracted).

---

## Usage Instructions | تعليمات التشغيل

### English
- **Excel files:** Row 1 must contain the column headers.
- **Coordinate columns:** Columns named `X, Y` or `X1, Y1, X2, Y2 ...` are reserved for coordinates only and are excluded from feature descriptions.
- **Valid rows:** Each Excel sheet must contain at least **one row** with valid numeric coordinates (1 point, or 3+ points to form a polygon).
- **Import & Drag-and-Drop:** Add multiple files via **Add Files** or drag & drop them directly into the window (unsupported files are ignored automatically).
- **Coordinate Systems:** Choose WGS84, Egypt Belts, or UTM (Zones 1–60, fixed or from a column) when importing Excel, with automatic initial detection.
- **Fields & Merging:** Hide or rename fields from the Fields Manager; giving two columns the same name automatically merges them on export.
- **Shapefile field limits:** Maximum **10 bytes** (**10 English** or **5 Arabic** characters), no spaces or special symbols except `_`, and no duplicate names after truncation. Short, clear English names are recommended.

### العربية
- **ملفات Excel:** يجب أن يكون **السطر الأول** هو سطر عناوين الحقول (Headers).
- **أعمدة الإحداثيات:** الأعمدة المسماة `X, Y` أو `X1, Y1, X2, Y2 ...` مخصّصة **فقط للإحداثيات** ولا تُضاف كحقول في وصف العناصر.
- **شرط الصفوف الصالحة:** لا بد أن يحتوي ملف Excel على **صف واحد على الأقل** به إحداثيات رقمية سليمة (نقطة واحدة، أو 3 نقاط فأكثر لتكوين مضلع).
- **الاستيراد والسحب والإفلات:** يمكنك إضافة عدة ملفات عبر زر **إضافة ملفات** أو سحبها وإفلاتها مباشرةً داخل نافذة البرنامج (يتم تجاهل أي ملفات غير مدعومة تلقائياً).
- **نظام الإحداثيات:** عند استيراد ملف Excel تظهر نافذة اختيار نظام الإحداثيات (**WGS84** أو **الأحزمة المصرية** أو **UTM**) مع تخمين أولي تلقائي.
- **إدارة وتوحيد الحقول:** يمكنك إخفاء الحقول أو إعادة تسميتها من زر اختيار وتعديل الحقول؛ وعند توحيد اسم عمودين يتم دمجهما معاً تلقائياً عند التصدير.
- **قيود أسماء الحقول عند التصدير إلى Shapefile:** الحد الأقصى لاسم الحقل هو **10 حروف إنجليزية** أو **5 حروف عربية** فقط (10 بايت)، ولا تُقبل **المسافات** أو **الرموز الخاصة** (ما عدا `_`) أو **الأسماء المتعارضة/المكررة** بعد الاختصار؛ لذلك يُفضّل استخدام أسماء إنجليزية قصيرة وواضحة.

---

## Download & Run | التحميل والتشغيل

1. Download the latest archive from [Releases](https://github.com/abdosaman01/UltimateSpatialConverter/releases/latest).
2. Extract the full folder (keep `_internal` next to `UltimateSpatialConverter.exe`).
3. Run **`UltimateSpatialConverter.exe`**.

1. حمّل أحدث نسخة من صفحة [الإصدارات](https://github.com/abdosaman01/UltimateSpatialConverter/releases/latest).
2. فك الضغط عن المجلد بالكامل (يجب بقاء مجلد `_internal` بجانب ملف `UltimateSpatialConverter.exe`).
3. شغّل **`UltimateSpatialConverter.exe`**.

> **Note:** On older Windows 7 systems, you may need **KB2999226 (Universal C Runtime)** and **Visual C++ Redistributable 2015–2019**.

---
تمت بفضل الله وعونه وما توفيقي الا بالله ثم بمساعده الذكاء الصناعي جوجل جميناي
