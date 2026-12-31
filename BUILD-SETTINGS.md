# BUILD-SETTINGS — MoGo Italiano

سجل إعدادات البناء. كل بناء جديد لازم يمشي على نفس الأرقام دي.

## الحزمة والإصدار
- package: `com.mogo.italiano` — **لازم يتكتب بإيدك** في خطوة الإعدادات: Advanced Options → Custom Package Name. لو سبته فاضي الموقع بياخد `com.webapp.mogo` وبعدين مفتاح التوقيع بيبقى مختلف والتحديث مش هيتسطّب.
- versionName: `12.00`
- versionCode: `10040` (اللي قبله: `10039`، `10011`، `10009`، `10008`، `10007`، `10006`، `10005`، `10004`)
- لازم كل بناء جديد ياخد versionCode أعلى من اللي قبله، وإلا مش هيتثبت فوق القديم.

## اسم التطبيق (launcher label)
- من build `10008`: `MoGo` — ده اللي بيظهر تحت الأيقونة على الشاشة.
- العنوان اللي جوه التطبيق نفسه: `اتعلم إيطالي mox` (جوه `index.html`، منفصل عن الـlabel).
- تاريخ التغيير: `10006` كان `اتعلم إيطالي mox`، و`10007` كان `مو جو` (اتلغى)، والصح من `10008` هو `MoGo`.

## التوقيع
- cert SHA-256: `70:24:20:A8:73:E3:B6:36:F1:F1:CF:24:53:61:9D:7C:0F:3A:DB:EC:79:40:4F:F1:ED:BC:48:32:7F:98:4C:97`
- Owner: `CN=com.mogo.italiano`
- المفتاح بيطلع من اسم الحزمة نفسه، فطول ما الاسم `com.mogo.italiano` البصمة هتفضل زي ما هي، والتحديث هيتثبت فوق النسخة القديمة.

## قائمة الأداة (freewebtoapk) — مقفولة من build 10009
- التطبيق مبني على تمبلت freewebtoapk نفسه، وكان بيحقن شريط علوي بنفسجي (#6366F1) وزرار دائري بيفتح قائمة فيها App Information / Privacy Policy / Contact Us / Share App / Rate App / Exit.
- الحل: في خطوة 4 (Settings) اقفل «Enable Side Menu» و«Top bar (app bar with the menu button)»، واقفل الستة عناصر بتوع القائمة.
- القيم دي بتتحفظ في `assets/config.json` جوه الـAPK (مشفّر AES، مبدوء بـ`ENCF`): لازم `enableSideMenu=false` و`enableTopBar=false`.
- الإعدادات اللي مش بتتغيّر: الإعلانات مقفولة، شاشة البداية `#0A0F1C`، Fullscreen، Auto-rotate، pull-to-refresh، صوت الضغط، pinch zoom، كاميرا.

## الـAPK المنشور
| النسخة | الحجم (بايت) | SHA-256 |
| --- | --- | --- |
| build `10040` (الحالية) — `MoGo-12.00-10040.apk` | 44,086,290 | `1220255dc64e5a127b776dfd9005d3ca7be946369233f8c93f674ad6b4d4daa1` |
| build `10009` (الحالية) — `MoGo-1.0.3.apk` | 10,902,160 | `ce25241b0db2cfd374954ba69f6e3a48665c45bcb19a8d23b862d7e816ae0e17` |
| build `10008` — `MoGo-1.0.3.apk` | 10,902,144 | `8bc391f2437fac089c6da3b0e90771bb84b042e32dd98d84811c8a6343511e19` |
| build `10007` — `1-MoGo-1.0.3-build10007.apk` | 10,901,088 | `22699e3f31d9b0deb956596f25b5eadfa2909f97cd505c83d1132166cf22d262` |
| build `10006` — `7-MoGo-1.0.3-build10006.apk` | 10,899,360 | `8e6e750c3af41c7c5f175b0a89c171d6eb118fd79eb5c319ee7d31ad5427a4ab` |

- الملف الحالي على الريبو اسمه `MoGo-12.00-10040.apk`، والزرار في `index.html` بيشاور عليه بنفس الاسم. الملفات الأكبر من 25 ميجا مش بتنفع ترفع من صفحة GitHub في المتصفح (الحد 25 ميجا)، فلازم `git push`.
- صفحة الرفع بتاعت GitHub بتضيف رقم في أول اسم الملف لو رفعت من غير حيلة إعادة التسمية؛ الطريقة الصح: ارفع الملف في input مؤقت، وبعدين لفه في `File` باسمه النهائي وابعته على `#upload-manifest-files-input`.

## ملفات المصدر — فولدر `source/`
نسخة محفوظة من كل ملف اتبنى منه التطبيق:

| الملف | الحجم (بايت) | SHA-256 |
| --- | --- | --- |
| [italiano-pro-0ad0a5ca.html](https://github.com/moxelhagary/italiano/blob/main/source/italiano-pro-0ad0a5ca.html) | 740,843 | `8f7269cf80e4b8dc93f828ea0b3060f177704ed19aba994eef8c4fdab30b90b6` |
| [mogo-web-final.zip](https://github.com/moxelhagary/italiano/blob/main/source/mogo-web-final.zip) | 192,744 | `eafd70130e5075423f1e84df0e1a2a0d76087937907fe0d829f5bff590e10795` |
| [italiano-pro-mox-068f8313.html](https://github.com/moxelhagary/italiano/blob/main/source/italiano-pro-mox-068f8313.html) | 919,939 | `355ebefdc037ddb1303e2334d15f6e96cb3a894f1405c28fb33f7a2bf26f5767` |

- `italiano-pro-0ad0a5ca.html` — المصدر الأصلي (5500 كلمة).
- `mogo-web-final.zip` — النسخة النهائية بعد شيل قسم الـ+15 وترتيب الجمل.
- `italiano-pro-mox-068f8313.html` — مصدر نسخة 7000 كلمة، محفوظ لآخر السنة.

## المحتوى
- 5500 كلمة، 62 موضوع، 127 جملة، 223 قسم (62 موضوع كبير + 161 قسم فرعي).
- قسم الـ+15 (الشتايم) اتشال بالكامل من الكود.
- من build `10009`: المواضيع الكبيرة مترتبة حسب الاستخدام اليومي — أول 15: أساسيات، تعبيرات الوقت، الساعة، الأكل والشرب، الفلوس، المدينة، العربية، البيت، الصحة، الشغل، الدراسة، السفر، التكنولوجيا، الهدوم، المشاعر. وآخر 8: الضرايب، التأمين، الجيش، البناء، النجارة، الفضاء والنجوم، حكايات وأميرات، عند البيطري.
- الترتيب بيتحكم فيه ترتيب عناصر `cats` اللي مالها `parent` جوه `const DATA` في `index.html`؛ الأقسام الفرعية بتتبعت لأبوها بـ`parent` فمش بتتأثر.

## طريقة البناء
- freewebtoapk.com، معالج الزائر (guest) — 5 خطوات: (1) اسم التطبيق + ارفع الـZIP، (2) الأيقونة، (3) شاشة البداية، (4) الإعدادات (Fullscreen + Auto-rotate + Custom Package Name + قفل Side Menu/Top bar)، (5) ابنِ ونزّل.
- مفيش مشروع محفوظ على الموقع، فكل بناء بيبدأ من الأول بنفس الخطوات.
- اسم التطبيق في الخطوة الأولى هو اللي بيطلع launcher label في `AndroidManifest`.
- جوه الـAPK: `assets/www/index.html` ملفوف بـ`ENCF`، يعني مش نص مقروء (الملف الأصلي قبل التشفير 735,447 بايت).
- تنزيل الـAPK من المعالج بيتم من `window.generatedApkBlob` (Blob) — بيتقري بـFileReader على قطع 1.2 ميجا.
- بعد كل بناء: راجع بصمة الشهادة، والـlabel، و`versionName`/`versionCode`/`package` من `AndroidManifest`، وافك تشفير `assets/config.json` واتأكد إن `enableSideMenu` و`enableTopBar` = false.

## ملاحظة آخر السنة
- قسم الإعلان (7000 كلمة) وقسم الترجمة مؤجلين لإصدار 28 ديسمبر 2026. مش بيتشحنوا في أي بناء قبل الميعاد ده.
- النسخة التجريبية: 10 ديسمبر 2026.
