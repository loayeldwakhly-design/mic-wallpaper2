# خلفية فيران تفاعلية لسطح المكتب — Mice Room

خلفية سطح مكتب تفاعلية لويندوز: أوضة مرسومة من فوق، فيها فيران صغيرة بتتمشى لوحدها، وبتتفاعل مع حركة الماوس.

![لقطة من الخلفية](docs/preview.png)

## إيه ده؟

ملف HTML واحد بيرسم المشهد بالكامل على `canvas`، من غير أي صور أو خطوط أو مكتبات خارجية، وبيشتغل كخلفية سطح مكتب عن طريق [Lively Wallpaper](https://livelywallpaper.net).

- 5 فيران بيمشوا في الأوضة، بيقفوا يستريحوا شوية وبعدين يكملوا.
- لما تسيب الماوس على السجادة، بيتجمعوا ويلفوا حواليه في دايرة.
- لما تحرك الماوس بسرعة، بيجروا بعيد، وبعدها بيمشوا وراك من بعيد.
- بيشتغل أوفلاين، من غير نت، ومن غير أي تثبيت.

## التشغيل

1. نزّل [Lively Wallpaper](https://livelywallpaper.net) وثبّته.
2. نزّل الريبو: زرار **Code** ثم **Download ZIP**، وفك الضغط في مكان ثابت على الجهاز.
3. افتح Lively، دوس **+**، واختار الملف `mice-wallpaper/index.html`.
4. الخلفية هتظهر في المكتبة، دوس عليها تتطبق.

> Lively بيوصّل حركة الماوس للخلفية افتراضيًا. لو الفيران مش بتتحرك مع الماوس، شوف:
> Lively settings ← Wallpaper ← Interaction ← Wallpaper Input.

## الملفات

- `mice-wallpaper/index.html` — الخلفية نفسها، كل حاجة جواها.
- `docs/preview.png` — اللقطة اللي فوق.

## ملاحظات

- الأوضة بتترسم مرة واحدة وبتتخزن، وبعدها كل فريم بيرسم صورة واحدة و5 عناصر صغيرة، فالاستهلاك خفيف.
- في إعدادات Lively سيب خيارات الإيقاف عند تشغيل تطبيق ملء الشاشة وعند التشغيل على البطارية مفعّلة.
- لو نقلت أو مسحت الفولدر بعد ما تضيف الخلفية، Lively مش هيلاقيها، فخليها في مكان ثابت.

## الترخيص

MIT — شوف ملف [LICENSE](LICENSE).

---

## English

A tiny interactive desktop wallpaper for Windows: a cozy top-down room where five little mice wander on their own, gather and circle when your cursor rests on the rug, and scatter when you move the mouse quickly.

- One `index.html`. Everything is drawn with canvas: no images, fonts, libraries or network requests.
- Runs in [Lively Wallpaper](https://livelywallpaper.net). Install Lively, download this repo, then add `mice-wallpaper/index.html` as a wallpaper.
- Lively forwards mouse input by default (Settings → Wallpaper → Interaction → Wallpaper Input).
- Licence: MIT.

