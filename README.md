# Storytelling Explainer Video — فيديو الشرح بالحكاية

نظام واحد لصناعة فيديو شرح مثل فيديو QIMA: مشكلة حقيقية تتحكي كقصة،
سكربت مكتوب للأذن، مسرح طبقات متحرك يشرح كل جملة (مش صور ثابتة)، صوت راجل مصري Golden Voice،
وبرزنتيشن توأم للفيديو، وبوابات جودة قبل التسليم.

## الاستخدام
قول: «اعمل فيديو شرح بالحكاية عن كذا» وسيب البايبلاين يمشي:
Brief → Problem Story → Script → Storyboard → Voice → Render → Presentation Twin → QC.

## الخريطة
- `PIPELINE.md` — البايبلاين الواحد من الفكرة للتسليم.
- `skills/` — 9 سكيلز: قصة المشكلة، السكربت، الصورة، الصوت الذهبي،
  النطق العربي، البرزنتيشن التوأم، محركات الرندر، بوابات الجودة،
  **الحركة الطبقية (09): parallax + دخول مستقل + كاميرا zoom/pan + Motion QC**.
- `research/` — زتونة أفضل صناع الشرح والكتب والفيديوهات الناجحة
  وريبو GitHub، بالعدّ والنسب والتراخيص.
- `templates/` — قوالب جاهزة: بريف، بيت شيت، إخراج صوت، تشيك ليست QC.
- `examples/qima/` — تفكيك فيديو QIMA بيت بيت كنموذج مرجعي.

## قوانين لا تتكسر
1. شخص واحد ومشكلة واحدة وسؤال واحد؛ الحل ما يظهرش قبل ما الألم يتحس.
2. الإجابة الغلط اللي المشاهد مصدقها تتقال الأول وتتفكك (Veritasium).
3. كل جملة منطوقة لها صورة تشرحها؛ صورة من غير وظيفة تتشال.
4. الصوت يتحضر قبل الرندر ويقود التوقيت، مش العكس.
5. عربي مصري طبيعي: تشكيل انتقائي، أرقام منطوقة، مراجعة transcribe-back.
6. أرقام وحقائق بمصدر؛ المجهول يتقال مجهول. لا وعود فيرال مضمونة.
7. **لا مشهد ثابت > ثانيتين.** كل مشهد طبقات حية وكاميرا بتسافر وعناصر بتتبني؛
   سلايد ثابت + صوت = مرفوض مهما كان التصميم حلو (درس رفض فيديو كافكا v1).

## مهارات مدمجة من iart-ai/explainer-video-skills (2026-12-17)
اتنسخت بالكامل (29 ملف) من https://github.com/iart-ai/explainer-video-skills
بترخيص MIT (© 2026 iart.ai) — النص الكامل والـREADME الأصلي في
`vendor/iart-ai-explainer-video-skills/`. المهارات الستة في `skills/`:
- `explainer-video/` — فيديو شرح من سكربت لشاشة.
- `diagram-animation/` — أنيميشن دياجرام وشارتات.
- `isometric-animation/` — أنيميشن أيزومتريك.
- `whiteboard-animation/` — أنيميشن وايت بورد (رسم بيتبني).
- `wrapped-video/` — فيديوهات Wrapped/ملخصات.
- `repo-launch-video/` — فيديو إطلاق ريبو.
وكمان `scripts/` (أدوات فحص/كونتاكت شيت — تتراجع قبل أي تشغيل)،
و`showcase.html`/`showcase.gif`، و`.claude-plugin/`.

## Roblox Story System (added 2026-12-17)
Skill: `skills/roblox-story-system/SKILL.md` — channel brand kit + 4-niche formula library (In This Town / Huss Huss Huss / Stand / Karma), uniqueness engine, idea-prompt and upload-package rules. Pipeline: idea (niche+uniqueness gate) -> script (hook sentence 1, <=4 characters/places, seeable beats) -> packaging (5 counted titles, pinned comment) -> publish checklist. Gate additions never lower existing rules: hook <=3s, rule visible Frame 0, twist/callback ending, no "Roblox" in name/handle/logo.
