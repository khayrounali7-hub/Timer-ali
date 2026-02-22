# Elite 4K Clock — v1.0

ساعة رقمية فاخرة تعمل كموقع ويب وتطبيق على الهاتف.

---

## خطوات النشر على GitHub Pages

### الخطوة 1 — أنشئ حساباً وRepository

1. اذهب إلى **github.com** وسجّل دخولك
2. اضغط **New** أو زر **+** ثم **New repository**
3. اسمه: `elite-clock`
4. اجعله **Public**
5. اضغط **Create repository**

### الخطوة 2 — ارفع الملفات

1. في صفحة الـ repository اضغط **uploading an existing file**
2. **اسحب جميع الملفات** من داخل هذا المجلد وارفعها دفعة واحدة
3. اضغط **Commit changes**

### الخطوة 3 — فعّل GitHub Pages

1. اذهب إلى **Settings**
2. من القائمة الجانبية اختر **Pages**
3. تحت **Source** اختر **Deploy from a branch**
4. Branch: **main** ← Folder: **/ (root)**
5. اضغط **Save**
6. انتظر دقيقة ← موقعك جاهز على:

```
https://USERNAME.github.io/elite-clock
```

> استبدل `USERNAME` باسم حسابك على GitHub

---

### الخطوة 4 — حدّث الملفات بعد النشر

بعد معرفة رابطك، افتح هذين الملفين وغيّر `USERNAME.github.io` برابطك الفعلي:
- `sitemap.xml`
- `robots.txt`

ثم ارفعهما مجدداً على GitHub.

---

## تثبيت التطبيق على هاتفك

**Android (Chrome):**
افتح الرابط ← اضغط ⋮ ← **إضافة إلى الشاشة الرئيسية**

**iPhone / iPad (Safari):**
افتح الرابط ← اضغط ⎙ ← **إضافة إلى الشاشة الرئيسية**

---

## الظهور في نتائج Google (مجاناً)

1. اذهب إلى [search.google.com/search-console](https://search.google.com/search-console)
2. اضغط **Add property** ← **URL prefix**
3. أدخل رابط موقعك
4. اضغط **Request Indexing**

---

## محتويات الحزمة

| الملف | الوظيفة |
|---|---|
| `index.html` | التطبيق الكامل |
| `manifest.json` | يجعله تطبيقاً قابلاً للتثبيت |
| `sw.js` | يعمل بدون إنترنت |
| `icon-192.png` | أيقونة الهاتف |
| `icon-512.png` | أيقونة عالية الدقة |
| `icon.svg` | أيقونة المتصفح |
| `sitemap.xml` | لظهوره في Google |
| `robots.txt` | لمحركات البحث |

---

## المميزات

- ساعة / مؤقت / عداد احترافي مع تسجيل اللفات
- 10 أنماط بصرية: Noir, Gold, Ocean, Emerald, Velvet, Slate, Bronze, Mystic, Desert, Carbon
- 11 نغمة هادئة ومريحة للمنبه والمؤقت
- نظام منبه متعدد مع Snooze 5 و10 دقائق
- 4 لغات: العربية / English / 中文 / Русский
- 7 خطوط، دوران تلقائي للأنماط
- PWA — يعمل بدون إنترنت بعد أول تحميل
- SEO جاهز — يظهر في نتائج Google

---

## License
MIT © 2025
