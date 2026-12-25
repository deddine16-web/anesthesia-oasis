# عداد التخدير — عيادة الواحات (PWA)
# Compteur d'Anesthésie — Clinique des Oasis (PWA)

## محتويات الحزمة / Contenu du dossier
- `index.html` — التطبيق الكامل (عربي / فرنسي، ألوان مستقلة، 4 عدادات منفصلة: مبرمجة، طوارئ، فيبرو، الأشعة)
- `manifest.json` — إعدادات التثبيت على الهاتف
- `sw.js` — العمل دون إنترنت (Offline)
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — شعار عيادة الواحات بأبعاد الهاتف

## خطوات التثبيت على الهاتف (مجاناً في دقيقتين)

### 1. رفع الحزمة على رابط HTTPS مجاني
- **أسهل طريقة (Netlify Drop):**
  1. افتح https://app.netlify.com/drop من الحاسوب أو الهاتف.
  2. اسحب مجلد `clinique-oasis-pwa` بالكامل (أو ارفعه) كما هو.
  3. ستحصل فوراً على رابط `https://...netlify.app`.
- **بديل (GitHub Pages):**
  1. أنشئ مستودعاً (Repository) على GitHub وارفع جميع الملفات بداخله.
  2. فعّل `Settings → Pages → Branch: main`.

### 2. التثبيت مع التطبيقات
- **Android (Chrome):** افتح الرابط ← اضغط **تثبيت التطبيق** داخل التطبيق أو من القائمة (**⋮ → Installer l'application**).
- **iPhone (Safari):** افتح الرابط ← اضغط زر **المشاركة (Share)** ← **إضافة إلى الشاشة الرئيسية (Sur l'écran d'accueil)**.
- بعد أول فتح، يعمل التطبيق **100% بدون إنترنت** ويظهر بشعار **عيادة الواحات** بين تطبيقاتك!

### 3. (اختياري) استخراج ملف APK لأندرويد
بعد الحصول على رابط `https://...`:
افتح https://www.pwabuilder.com ← ضع رابط التطبيق ← اضغط **Package for stores → Android → Download** للحصول على ملف **APK**.
