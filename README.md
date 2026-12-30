# MO Real Estate — موقع الشركة / company website

موقع ثابت (HTML + CSS بس)، من غير build step ومن غير أي طلب على الإنترنت:
الخطوط والصور كلها جوه الفولدر. عربي افتراضي + نسخة إنجليزي في `en/`.
Static site, Arabic by default, English under `en/`. No build step, no external requests.

## تشغيله / Running it
افتح `index.html` في أي متصفح. باقي الصفحات: `magan.html`، `roma.html`،
`zewail.html`، `glow-terra.html`.
Open `index.html` in a browser. The English version is `en/index.html` with the
same five pages. Each header has a language switch (English / العربية) that links
to the same page in the other language and remembers the choice in localStorage.

## الفولدر / Files
- `index.html` — الرئيسية (هيرو + المشاريع الأربعة + ليه تشتري معانا + تواصل)
- `magan.html` / `roma.html` / `zewail.html` / `glow-terra.html` — صفحة لكل مشروع
- `en/` — نفس الخمس صفحات بالإنجليزي (LTR)، نفس التصميم والصور
- `assets/css/style.css` — كل التنسيقات + تعريف خط Cairo (نفس الملف للغتين)
- `assets/fonts/` — Cairo 400/600/700 (عربي + لاتيني)، مستضافة محليًا
- `assets/img/` — اللوجو وصور المشاريع (WebP) وأيقونة الموقع

## ملاحظات / Notes
- كل الأسعار مكتوبة بـ«من»، وتحت كل أسعار: «الأسعار بتتغير، كلمنا نأكدلك آخر سعر.»
- العنوان بالإنجليزي على كل الصفحات: Capital Business Park, Building 2, 5th Floor, Sheikh Zayed
- صور مچان مول مأخوذة من فيديو المشروع. جلو تيرا تاورز من غير صور دلوقتي،
  فالهيرو بتاعها تايبوجرافي.
