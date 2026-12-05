# BUILD-SETTINGS — MoGo Italiano

سجل إعدادات البناء. كل بناء جديد لازم يمشي على نفس الأرقام دي.

## الحزمة والإصدار
- package: `com.mogo.italiano`
- versionName: `1.0.3`
- versionCode: `10007` (اللي قبله: `10006`، `10005`، `10004`)
- لازم كل بناء جديد ياخد versionCode أعلى من اللي قبله، وإلا مش هيتثبت فوق القديم.

## اسم التطبيق (launcher label)
- من build `10007`: `مو جو` — ده اللي بيظهر تحت الأيقونة على الشاشة.
- العنوان اللي جوه التطبيق نفسه: `اتعلم إيطالي mox` (جوه `index.html`، منفصل عن الـlabel).
- قبل كده (build `10006`) كان الـlabel: `اتعلم إيطالي mox`.

## التوقيع
- cert SHA-256: `70:24:20:A8:73:E3:B6:36:F1:F1:CF:24:53:61:9D:7C:0F:3A:DB:EC:79:40:4F:F1:ED:BC:48:32:7F:98:4C:97`
- Owner: `CN=com.mogo.italiano`
- المفتاح بيطلع من اسم الحزمة نفسه، فطول ما الاسم `com.mogo.italiano` البصمة هتفضل زي ما هي، والتحديث هيتثبت فوق النسخة القديمة.

## الـAPK المنشور
| النسخة | الحجم (بايت) | SHA-256 |
| --- | --- | --- |
| build `10007` (الحالية) | 10,901,088 | `22699e3f31d9b0deb956596f25b5eadfa2909f97cd505c83d1132166cf22d262` |
| build `10006` | 10,899,360 | `8e6e750c3af41c7c5f175b0a89c171d6eb118fd79eb5c319ee7d31ad5427a4ab` |

- الملف على الريبو اسمه `1-MoGo-1.0.3-build10007.apk` (صفحة الرفع بتاعت GitHub بتضيف رقم في أول الاسم)، والزرار في `index.html` بينزّله باسم `MoGo-1.0.3.apk` عن طريق `download`.

## ملفات المصدر — فولدر `source/`
نسخة محفوظة من كل ملف اتبنى منه التطبيق، وبينزّل من الروابط دي:

| الملف | الحجم (بايت) | SHA-256 |
| --- | --- | --- |
| [italiano-pro-0ad0a5ca.html](https://github.com/moxelhagary/italiano/blob/main/source/italiano-pro-0ad0a5ca.html) | 740,843 | `8f7269cf80e4b8dc93f828ea0b3060f177704ed19aba994eef8c4fdab30b90b6` |
| [mogo-web-final.zip](https://github.com/moxelhagary/italiano/blob/main/source/mogo-web-final.zip) | 192,744 | `eafd70130e5075423f1e84df0e1a2a0d76087937907fe0d829f5bff590e10795` |
| [italiano-pro-mox-068f8313.html](https://github.com/moxelhagary/italiano/blob/main/source/italiano-pro-mox-068f8313.html) | 919,939 | `355ebefdc037ddb1303e2334d15f6e96cb3a894f1405c28fb33f7a2bf26f5767` |

- `italiano-pro-0ad0a5ca.html` — المصدر الأصلي (5500 كلمة).
- `mogo-web-final.zip` — النسخة النهائية بعد شيل قسم الـ+15 وترتيب الجمل، وهي اللي اتبنى منها الـAPK (`index.html` جواها 735,447 بايت + `icon.png` 192×192).
- `italiano-pro-mox-068f8313.html` — مصدر نسخة 7000 كلمة، محفوظ لآخر السنة.

## المحتوى
- 5500 كلمة
- 62 موضوع
- 127 جملة
- قسم الـ+15 (الشتايم) اتشال بالكامل من الكود، والجمل مترتبة حسب الاستخدام اليومي.

## طريقة البناء
- freewebtoapk.com، معالج الزائر (guest) — 5 خطوات: (1) اسم التطبيق + ارفع الـZIP، (2) الأيقونة، (3) شاشة البداية، (4) الإعدادات (Fullscreen + Auto-rotate + الباكدج)، (5) ابنِ ونزّل.
- مفيش مشروع محفوظ على الموقع، فكل بناء بيبدأ من الأول بنفس الخطوات.
- اسم التطبيق في الخطوة الأولى هو اللي بيطلع launcher label في `AndroidManifest`.
- جوه الـAPK: `assets/www/index.html` ملفوف بـ`ENCF` (13 بايت في الأول)، يعني مش نص مقروء.
- بعد كل بناء: راجع البصمة بـ`keytool -printcert`، واتأكد إن الـlabel و`versionName` و`package` صح.

## ملاحظة آخر السنة
- قسم الإعلان (7000 كلمة) وقسم الترجمة مؤجلين لإصدار 28 ديسمبر 2026. مش بيتشحنوا في أي بناء قبل الميعاد ده.
- النسخة التجريبية: 10 ديسمبر 2026.
