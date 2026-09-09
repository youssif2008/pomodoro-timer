# ⏱️ Pomodoro Timer

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/No%20Dependencies-success?style=flat" />
</p>

<p align="center">
تطبيق ويب بسيط وأنيق لتقنية بومودورو (Pomodoro) لإدارة الوقت والتركيز في العمل، مبني بالكامل بـ HTML و CSS و JavaScript بدون أي مكتبات خارجية.
</p>

---

## ✨ المميزات

- **مؤقت دائري تفاعلي** بتصميم داكن (Dark UI) مع تدرّج لوني يتغيّر حسب المرحلة (تركيز / راحة).
- **دورات عمل قابلة للتخصيص بالكامل**:
  - مدة جلسة العمل (Work Session)
  - مدة الراحة القصيرة (Short Break)
  - عدد الجلسات قبل الراحة الطويلة
  - مدة الراحة الطويلة (Long Break)
- **مؤشر نقطي (Dots)** يعرض تقدّمك عبر الجلسات بصريًا.
- **نظام ضيوف (Guests)**: إضافة أشخاص وتتبّع عدد جلسات التركيز التي أنجزها كل واحد منهم بشكل منفصل.
- **إشعارات Toast** خفيفة عند انتهاء كل مرحلة (عمل/راحة) أو اكتمال الدورة كاملة.
- **لوحة إعدادات قابلة للطي** تظهر وتختفي تلقائيًا أثناء تشغيل المؤقت.
- تصميم **متجاوب (Responsive)** يعمل بسلاسة على الموبايل والديسكتوب.
- لا يحتاج إلى أي تثبيت أو Build step — ملف واحد يعمل مباشرة في المتصفح.

## 🖥️ طريقة التشغيل

المشروع عبارة عن ملف `index.html` واحد مستقل، يعني تقدر تشغّله بأي طريقة من دول:

**1. تشغيل مباشر:**
```bash
git clone https://github.com/MRxAlc0h0lic/pomodoro-timer.git
cd pomodoro-timer
```
بعدها افتح ملف `index.html` مباشرة في أي متصفح (Chrome, Firefox, Edge...).

**2. باستخدام Live Server (اختياري، للتطوير):**
```bash
npx live-server
```

> ملحوظة: الخط المستخدم (`DM Serif Display`, `DM Mono`, `DM Sans`) يتم تحميله من Google Fonts، فلازم يكون عندك اتصال بالإنترنت عشان يظهر التصميم بشكله الكامل.

## 🎮 طريقة الاستخدام

1. اضبط مدة العمل والراحة وعدد الجلسات من لوحة الإعدادات.
2. اضغط **Start** لبدء جلسة التركيز.
3. استخدم **Skip** لتخطي المرحلة الحالية، أو **Reset** لإعادة الضبط بالكامل.
4. لو بتشتغل مع مجموعة، أضف الأسماء من قسم **Guests** وفعّل تتبع أي شخص بالضغط على اسمه، وهيتم احتساب عدد جلساته تلقائيًا.

## 🛠️ التقنيات المستخدمة

| التقنية | الاستخدام |
|---|---|
| HTML5 | هيكل الصفحة |
| CSS3 (Custom Properties) | التصميم والانتقالات (Transitions) |
| JavaScript (Vanilla) | منطق المؤقت، الحالة، والتفاعل |
| Google Fonts | خطوط DM Serif Display / DM Mono / DM Sans |

## 📁 هيكل المشروع

```
pomodoro-timer/
└── index.html   # كل الكود (HTML + CSS + JS) في ملف واحد
```

## 🤝 المساهمة

المساهمات مرحّب بها! لو عندك فكرة تحسين أو لاحظت مشكلة:

1. اعمل Fork للمشروع.
2. أنشئ فرع جديد (`git checkout -b feature/new-feature`).
3. اعمل Commit للتعديلات.
4. افتح Pull Request.

## 📄 الرخصة

هذا المشروع متاح للاستخدام والتعديل بحرية. لو حابب تضيف رخصة رسمية (مثل MIT)، تقدر تضيف ملف `LICENSE` في جذر المشروع.

---

<p align="center">صُنع بـ ❤️ بواسطة <a href="https://github.com/MRxAlc0h0lic">MRxAlc0h0lic</a></p>
