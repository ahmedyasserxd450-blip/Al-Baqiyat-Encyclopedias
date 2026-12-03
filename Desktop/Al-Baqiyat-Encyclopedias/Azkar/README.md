<div dir="rtl">

# 🕌 open-azkar | مكتبة الأذكار والأدعية بصيغة JSON

![JSON](https://img.shields.io/badge/Data-JSON-orange?style=flat-square)
![Arabic](https://img.shields.io/badge/Language-Arabic-green?style=flat-square)
![Open Source](https://img.shields.io/badge/Open_Source-Free-blue?style=flat-square)
![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square)

**قاعدة بيانات مفتوحة ومجانية للأذكار والأدعية الإسلامية بصيغة JSON، جاهزة للاستخدام المباشر في التطبيقات والمواقع.**

إذا كنت تبحث عن: **بيانات الأذكار JSON ، ملف أذكار الصباح والمساء، أدعية قرآنية ونبوية، الرقية الشرعية، أسماء الله الحسنى للمطورين** — فأنت في المكان الصحيح.

</div>

<div dir="rtl">

## ✨ ما هو هذا المشروع؟

مشروع **open-azkar** يوفر نصوص الأذكار والأدعية منظمة ونظيفة بصيغة `JSON` حتى يستطيع أي مبرمج استخدامها بسهولة بدون الحاجة لنسخ النصوص يدوياً أو تنظيفها.

**ماذا ستجد هنا؟**
- ✅ أكثر من **290 ذكراً** في **133 باباً** (الصباح، المساء، الصلاة، النوم، السفر...)
- ✅ **35 دعاءً قرآنياً** مع اسم السورة ورقم الآية
- ✅ **55 دعاءً من السنة النبوية**
- ✅ **12 نصاً للرقية الشرعية**
- ✅ **82 اسماً من أسماء الله الحسنى** مع الشرح

**لمن هذا المشروع؟**
- مطورو تطبيقات الأندرويد و iOS (خصوصاً Flutter)
- مطورو مواقع الويب الإسلامية
- مطورو بوتات تيليجرام وواتساب للأذكار
- الباحثون وطلاب العلم الذين يحتاجون نصوصاً جاهزة للمعالجة

## 📂 ملفات البيانات JSON — شرح مبسط

كل البيانات موجودة في مجلد `json/`. لا يوجد سيرفر ولا قاعدة بيانات معقدة، فقط ملفات JSON تفتح بأي محرر نصوص.

| الملف | ماذا يحتوي؟ | العدد | متى تستخدمه؟ |
| :--- | :--- | :---: | :--- |
| `json/1_athkar.json` | **الأذكار اليومية** مقسمة حسب الموضوع | 133 باباً / 290 ذكراً | تطبيق أذكار الصباح والمساء، أذكار بعد الصلاة، النوم، السفر، الطعام... |
| `json/2_quraan_ad3yah.json` | **أدعية من القرآن الكريم** | 35 دعاءً | قسم "أدعية قرآنية" في تطبيقك |
| `json/3_sunnah_ad3yah.json` | **أدعية من السنة النبوية** | 55 دعاءً | قسم "أدعية نبوية" |
| `json/4_ruqiya.json` | **الرقية الشرعية** (آيات وأدعية) | 12 نصاً | قسم الرقية والحفظ |
| `json/6_allah_names.json` | **أسماء الله الحسنى** مع المعنى | 82 اسماً | قسم الأسماء الحسنى + خاصية التظليل |

> **ملاحظة:** لا يوجد ملف رقم `5`، الترقيم يقفز من `4` إلى `6` وهذا طبيعي ولا يؤثر على الاستخدام.

### أمثلة على أبواب الأذكار في `1_athkar.json`
`أذكار الصباح`، `أذكار المساء`، `الأذكار بعد السلام من الصلاة`، `أذكار النوم`، `أذكار الاستيقاظ`، `دعاء السفر`، `دعاء دخول المسجد والخروج منه`، `دعاء الهم والحزن`، `دعاء قضاء الدين`، `الاستغفار والتوبة`، `فضل الصلاة على النبي ﷺ` ... وأكثر من 120 باباً آخر.

## 🧩 شرح الحقول — ماذا يعني كل حقل؟

### 1. ملف الأذكار `1_athkar.json`
بنيته عبارة عن **كائن (Object)**: اسم الباب ← قائمة أذكار.

```json
{
  "أذكار الصباح": [
    {
      "id": "athkar#1.1",
      "text": "أعوذ بالله من الشيطان الرجيم ﴿اللهُ لاَ إِلَٰهَ إِلاَّ هُوَ...﴾ [البقرة: ٢٥٥].",
      "counter": 1
    }
  ]
}
```

| الحقل | معناه ببساطة |
| :--- | :--- |
| `id` | رقم تعريفي ثابت لكل ذكر، لا يتكرر. مثال: `athkar#1.1`. استخدمه كمفتاح في قاعدة بياناتك أو لحفظ تقدم المستخدم. |
| `text` | نص الذكر كاملاً كما يُقرأ، مع التشكيل. |
| `counter` | عدد مرات التكرار. مثال: `3` يعني يُقال 3 مرات، و `100` مثل "سبحان الله وبحمده". |

### 2. الأدعية والرقية `2_quraan_ad3yah.json` و `3_sunnah_ad3yah.json` و `4_ruqiya.json`
بنيتها **قائمة (Array)** من العناصر:

```json
[
  {
    "id": "ad3yah#1.1",
    "text": "﴿أَعوذُ بِاللّهِ أَن أَكونَ مِنَ الجاهِلينَ﴾",
    "info": "سورة البقرة: آية ٦٧"
  }
]
```

| الحقل | معناه ببساطة |
| :--- | :--- |
| `id` | رقم تعريفي ثابت. `ad3yah#1` للقرآنية، `ad3yah#2` للنبوية، `ad3yah#3` للرقية. |
| `text` | نص الدعاء. |
| `info` | مصدر الدعاء. في الأدعية القرآنية تجد السورة والآية، وفي غيرها قد يكون فارغاً `""` وهذا طبيعي. |

مثال من الرقية:
```json
{
  "id": "ad3yah#3.6",
  "text": "أعوذُ بكلماتِ اللهِ التامَّاتِ مِن شرِّ ما خَلق.",
  "info": ""
}
```

### 3. أسماء الله الحسنى `6_allah_names.json`

```json
[
  {
    "id": "allahname#1",
    "name": "الله جل جلاله",
    "text": "المعنى: اسم «الله» دال على كونه مألوهاً معبوداً... الورود: ورد في القرآن (٢٧٢٤) مرة.",
    "inApp": true,
    "highlight": ["اللهُ", "الله", "لله"],
    "occurances": ["athkar#1.1", "athkar#1.2", "athkar#1.5"]
  }
]
```

| الحقل | معناه ببساطة |
| :--- | :--- |
| `id` | رقم الاسم، مثال: `allahname#1`. |
| `name` | اسم الله، مثال: `الله جل جلاله`. |
| `text` | شرح المعنى + عدد مرات الورود في القرآن. |
| `inApp` | `true` تعني أنه من الأسماء الأساسية المقترح عرضها في التطبيق (30 اسماً). |
| `highlight` | صيغ الكلمة للتلوين التلقائي داخل نصوص الأذكار في التطبيق. |
| `occurances` | قائمة بمعرفات الأذكار التي ورد فيها هذا الاسم، مفيدة للربط بين الأقسام. |
| `noHighlight` | حقل نادر (موجود في اسم واحد فقط) لاستثناء كلمات متشابهة لا يجب تلوينها. |

## 🚀 طريقة الاستخدام

لا يحتاج المشروع إلى تثبيت. فقط حمّل الملف الذي تريده أو انسخ الرابط الخام (Raw) من GitHub.

### جافاسكريبت (مواقع الويب)

```javascript
// قراءة أذكار الصباح
const res = await fetch('./json/1_athkar.json');
const athkar = await res.json();

console.log(athkar["أذكار الصباح"][0].text);
console.log("التكرار:", athkar["أذكار الصباح"][0].counter);

// قراءة الأدعية القرآنية
const res2 = await fetch('./json/2_quraan_ad3yah.json');
const quranDuas = await res2.json();
console.log(quranDuas.length); // 35
```

### بايثون

```python
import json

with open('json/1_athkar.json', encoding='utf-8') as f:
    athkar = json.load(f)

print(list(athkar.keys())[:5])  # أول 5 أبواب
print(athkar['أذكار الصباح'][0]['text'])
print(athkar['أذكار الصباح'][0]['counter'])
```

### Dart / Flutter (للتطبيقات الإسلامية)

```dart
import 'dart:convert';
import 'package:flutter/services.dart';

Future<void> loadAthkar() async {
  final data = await rootBundle.loadString('assets/json/1_athkar.json');
  final Map<String, dynamic> athkar = json.decode(data);

  final sabah = athkar['أذكار الصباح'] as List;
  print(sabah.length); // 25
  print(sabah[0]['text']);
  print(sabah[0]['counter']);
}
```

> انسخ مجلد `json/` إلى `assets/json/` في مشروع Flutter وأضفه في `pubspec.yaml`.

## 🗂️ هيكل المشروع

```
open-azkar/
├── README.md
├── LICENSE               # رخصة CC0 1.0 — استخدام حر تماماً
└── json/
    ├── 1_athkar.json         # الأذكار (133 باب / 290 ذكر)
    ├── 2_quraan_ad3yah.json  # أدعية قرآنية (35)
    ├── 3_sunnah_ad3yah.json  # أدعية نبوية (55)
    ├── 4_ruqiya.json         # الرقية الشرعية (12)
    └── 6_allah_names.json    # أسماء الله الحسنى (82)
```

## 💡 أفكار للاستخدام

- تطبيق عداد للأذكار يستخدم حقل `counter`
- تذكير صباحي / مسائي تلقائي
- صفحة "دعاء اليوم" عشوائي من ملفات الأدعية
- خاصية البحث في الأذكار باستخدام `id`
- تلوين أسماء الله داخل النصوص باستخدام `highlight` و `occurances`

## 🤝 المساهمة

المساهمات مرحب بها! إذا وجدت خطأ إملائياً أو تشكيلاً ناقصاً أو تريد إضافة باب جديد:

1. اعمل Fork للمشروع
2. عدّل ملف JSON المطلوب فقط وحافظ على نفس البنية (`id`, `text`, `counter` / `info`)
3. تأكد أن الملف يبقى JSON صالحاً (بدون فاصلة زائدة)
4. افتح Pull Request مع شرح بسيط للتعديل

## 📜 الترخيص والاستخدام

هذا المشروع متاح تحت رخصة **CC0 1.0 Universal (الملكية العامة)** — أي أن البيانات **حرة تماماً وتستطيع استخدامها كما تشاء**.

**ماذا يعني ذلك ببساطة؟**
- ✅ نسخ، تعديل، نشر، توزيع — حتى لأغراض **تجارية** — بدون إذن
- ✅ استخدام في التطبيقات، المواقع، الكتب، البوتات، الأبحاث
- ✅ لا يلزم ذكر المصدر قانونياً (لكن ذكره محل تقدير وشكر ❤️)

راجع ملف `LICENSE` للنص القانوني الكامل، أو اقرأ الملخص هنا: https://creativecommons.org/publicdomain/zero/1.0/deed.ar

## 🔍 كلمات مفتاحية للباحثين

**بالعربية:** بيانات الأذكار، ملف الأذكار JSON، تحميل أذكار الصباح والمساء، أدعية قرآنية جاهزة، أدعية السنة النبوية، الرقية الشرعية مكتوبة، أسماء الله الحسنى مع الشرح، قاعدة بيانات إسلامية، أذكار حصن المسلم.

**English keywords for developers:** azkar json, athkar data, azkar database, islamic azkar api, dua json, quran dua json, sunnah dua data, ruqyah json, allah names json, hisn al muslim json, morning evening athkar github.

---

<div dir="ltr">

### English Summary
**open-azkar** is a free, open-source Arabic Islamic dataset in JSON format: 290 daily athkar in 133 categories (`1_athkar.json`), 35 Quranic duas with surah reference (`2_quraan_ad3yah.json`), 55 Sunnah duas (`3_sunnah_ad3yah.json`), 12 ruqyah texts (`4_ruqiya.json`), and 82 Allah names with meaning and highlighting data (`6_allah_names.json`). Each entry has a stable `id`, a `text` field, plus `counter` (repeat count) for athkar or `info` (source) for duas. Just fetch / load the JSON files — no backend required. Ideal for Flutter, web, and Telegram-bot Islamic apps.

**License:** CC0 1.0 Universal (Public Domain) — use the data however you want, even commercially, no permission required. See `LICENSE`.

</div>

</div>
