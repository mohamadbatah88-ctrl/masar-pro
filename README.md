# مسار برو — دليل التشغيل والتسليم

## تجربة سريعة
افتح `index.html` في المتصفح. الرقم السري: **1234** (غيّره من الإعدادات).
التثبيت كتطبيق (PWA) يعمل فقط بعد الرفع على رابط https.

## 1) الرفع المجاني (Netlify)
1. فك الضغط عن المجلد.
2. ادخل https://app.netlify.com/drop واسحب المجلد كله.
3. هتاخد رابط https جاهز.

(أو GitHub Pages: ارفع الملفات في repository ثم Settings ← Pages ← Deploy from a branch)

## 2) ربط Firebase
1. https://console.firebase.google.com ← Add project.
2. Build ← Authentication ← Sign-in method ← فعّل Email/Password.
3. من تبويب Users أضف حساب الشركة (إيميل وكلمة مرور).
4. من Authentication ← Settings ← User actions أوقف إنشاء الحسابات (sign-up).
5. Build ← Firestore Database ← Create database.
6. تبويب Rules: الصق محتوى `firestore.rules` ثم Publish. **لا تترك القاعدة في وضع test mode.**
7. Project settings ← Your apps ← Web (</>) ← انسخ القيم داخل `firebaseConfig` في `js/config.js`.
8. Authentication ← Settings ← Authorized domains ← أضف دومين موقعك.
9. ارفع الملفات من جديد وغيّر رقم `CACHE` في `service-worker.js`.

## التثبيت على الأجهزة
- Android / Windows: من Chrome أو Edge ← Install app.
- iPhone: من Safari ← مشاركة ← Add to Home Screen.
- Mac: من Safari ← File ← Add to Dock.

## ملاحظات مهمة قبل البيع
- اعمل مشروع Firebase ورابط منفصل لكل عميل.
- الرقم السري (بدون Firebase) قفل شاشة فقط وليس تشفيراً للبيانات.
- بدون Firebase البيانات على الجهاز فقط: صدّر نسخة احتياطية بانتظام.
- جرّب المزامنة بين موبايل وكمبيوتر بعد الربط وقبل التسليم.
- "عهدة سائق" محسوبة كمصروف فور صرفها؛ لو العهدة بتتسوى لاحقاً تحتاج وحدة تسوية عهد.

## ترتيب الملفات
- `index.html` — هيكل الصفحة
- `css/style.css` — التصميم والألوان
- `js/config.js` — مفاتيح Firebase
- `js/data.js` — البيانات التجريبية
- `js/app.js` — منطق النظام المحاسبي
- `js/background.js` — خلفية الشبكة العصبية
- `js/main.js` — التشغيل
- `manifest.json` / `service-worker.js` — التثبيت كتطبيق
- `firestore.rules` — قواعد حماية Firebase
- `icons/` — الأيقونات
