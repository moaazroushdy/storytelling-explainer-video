# PIPELINE — من الفكرة لفيديو شرح بالحكاية

## 0. Brief (5 دقائق)
جمهور واحد، ألم واحد، نتيجة واحدة، مدة مستهدفة، منصة، CTA واحد.
املأ `templates/brief.md`. لو البريف مش واضح، اسأل سؤال واحد بس.

## 1. Problem Story — قصة المشكلة
Skill: `skills/01-problem-story`. شخص له اسم، موقف يومي، 3 محاولات
فاشلة أو 3 إجابات متناقضة، سؤال معلق: «مين قال إن ده الصح؟»
المفهوم يظهر كحل لمشكلة اتحست، مش كتعريف.

## 2. Script — سكربت للأذن
Skill: `skills/02-script-voice-first`. بيتات: Hook → Tension →
Misconception → Mechanism (3 خطوات) → Proof → Human decision →
Callback → Slogan. جمل قصيرة، But/Therefore، رقم واحد في الجملة.
اقرأ بصوت عالٍ؛ اللي يتعثر في اللسان يتعاد كتابته.

## 3. Storyboard — مسرح طبقات لكل جملة
Skills: `skills/03-visual-metaphor-storyboard` + `skills/09-layered-motion-design`.
كل بيت: 5 طبقات (خلفية حية/مسرح/عناصر/توكن/واجهة)، دخول مستقل متدرج،
حركة كاميرا (zoom/pan يتبع التوكن)، حدث بصري كل 1–2 ثانية.
**ممنوع مشهد ثابت > ثانيتين، وKen Burns لوحده مش أنيميشن.**

## 4. Voice — الصوت الذهبي المصري
Skills: `skills/04-egyptian-golden-announcer-voice` +
`skills/05-arabic-pronunciation`. نصين: voice.txt منطوق وكابشن مقروء.
توليد، transcribe-back، إصلاح الكلمات الفاشلة بس، -16 LUFS، من غير
موسيقى افتراضيًا لو العميل طلب.

## 5. Render — محرك حسب الشكل
Skills: `skills/06-render-engines` + `skills/09-layered-motion-design` (إلزامي). HTML/Remotion للحركة والبيانات،
Manim للرياضيات، Motion Canvas للرسوم المتزامنة مع الصوت، FFmpeg
للتجميع والكابشن. توقيت المشاهد من الصوت الفعلي.

## 6. Presentation Twin — البرزنتيشن التوأم
Skill: `skills/07-presentation-twin`. نفس القصة شرائح بسيطة:
فكرة واحدة لكل شريحة، دخلة جامدة، كونسبت، إزاي اتعمل، خاتمة بطلب.

## 7. QC Gates — بوابات الجودة
Skill: `skills/08-qc-gates`. فريمات، صوت، عربي، أرقام بمصادر،
موبايل وديسكتوب، كابشن في المنطقة الآمنة، **Motion QC: شريط فريمات كل ثانيتين + قياس فرق فريمات، أي سكون >2s = FAIL**. لا تسليم من سكرين شوت واحدة.

## التسليم
MP4 + SRT + سكربت + برزنتيشن + تقرير QC قصير بالعربي:
إيه اتعمل، إيه اتقاس، وإيه لسه ناقص بصدق.
