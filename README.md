# Storytelling Explainer Video — فيديو الشرح بالحكاية

نظام واحد لصناعة فيديو شرح مثل فيديو QIMA: مشكلة حقيقية تتحكي كقصة،
سكربت مكتوب للأذن، مسرح طبقات متحرك يشرح كل جملة (مش صور ثابتة)، صوت راجل مصري Golden Voice،
وبرزنتيشن توأم للفيديو، وبوابات جودة قبل التسليم.

## الاستخدام
قول: «اعمل فيديو شرح بالحكاية عن كذا» وسيب البايبلاين يمشي:
Brief → Problem Story → Script → Storyboard → Voice → Render → Presentation Twin → QC.

## الخريطة
- `PIPELINE.md` — البايبلاين الواحد من الفكرة للتسليم.
- `skills/` — 14 سكيل: قصة المشكلة، السكربت، الصورة، الصوت الذهبي،
  النطق العربي، البرزنتيشن التوأم، محركات الرندر، بوابات الجودة،
  **الحركة الطبقية (09): parallax + دخول مستقل + كاميرا zoom/pan + Motion QC**،
  **مناطق النص الآمنة (10): إحداثيات 1920×1080 للعنوان/المسرح/الكابشن،
  صفر قصّ، قواعد تصادم وauto-fit وفحص overlay**،
  **لغة الأشكال والأيقونات (11): ممنوع مخطط كله مربعات — حاوية/ترس/درع/
  سحابة/أسطوانة بيانات/سداسي pod بوصفات رسم**،
  **إيقاع الأحداث (12): حدث بصري كل ≤2 ثانية + دفتر أحداث لكل مشهد**،
  **نطق اللهجة المصرية (13): معجم عايز/كده/دلوقتي/بيشتغل، تشكيل
  انتقائي، مصطلحات إنجليزية، بوابة transcribe-back**،
  **الألوان المبهجة والخطوط (14): لوحة hex بتباين مقاس WCAG واقتران
  Cairo/Plex بأحجام ثابتة**.
- `skills/32-fine-arts-character-drawing` + `33-transition-sounds-sound-design`
  + `34-emotional-speech-performance` — رسم شخصيات فنون جميلة (روبريك جمال،
  حظر شخصية الحضانة، مكتبة 40 وضع لكل شخصية، لبس كاجول بروفيشنل أنيق)،
  أصوات ترانزيشن وأمبيانس (مطر/كافيه/شارع) متزامنة مع الصورة، ومشاعر
  الكلام: الصوت يتفاعل مع الفيديو بورقة إخراج لكل سطر.
- `assets/characters/sami-leila/` — مكتبة أوضاع سامي 40 + ليلى 40
  (catalog.json: وضع ← مشاعر ← بيت قصة) تستخدم في أي فيديو جاي.
- `docs/OWNER-FEEDBACK-LEDGER.md` — كل تعليقات صاحب القناة مؤرخة وموصلة
  بسكيلها/بوابتها؛ قراءتها pre-flight إجبارية قبل أي فيديو شرح جديد.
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
8. **لا حرف يتقصّ (10):** عنوان وكابشن وليبلز جوه مناطقها بإحداثيات
   ثابتة وهامش 96px، وفحص overlay قبل التسليم.
9. **لا مخطط كله مربعات (11):** كل مفهوم شكله يشبه معناه.
10. **حدث كل ثانيتين (12):** دفتر أحداث لكل مشهد، أكبر فجوة ≤2s.
11. **مصري طبيعي (13):** معجم اللهجة وتشكيل انتقائي وtranscribe-back.
12. **مبهج ومقروء (14):** ألوان فرحانة بتباين مقاس، خطوط واضحة على الموبايل.
13. **ألوان لذيذة احترافية (17):** 60-30-10، هارموني واحدة، color script.
14. **محرك فيرال (18):** هوك بصري، mechanism، share trigger، سكور مسجل — بلا وعود.
15. **كتابة أوضح (19):** محسوس قبل مجرد، قطع 15%، إعادة حكي.
16. **رسم حديث (20):** silhouette، Flat 2.0، شخصيات ببصمة ثابتة.
17. **عمق وشخصية وستايل (23–25):** 2.5D/3D وكاميرا، continuity/rig، style bible وproof frame.
18. **صوت ومونتاج ورندر (26–28):** SFX/beat sync، transcript editing، رندر حتمي وأمان/تراخيص.
19. **خريطة أدوات (22):** من كتالوج awesome-claude-video-skills
    (708 إدراجًا): اختيار بالوظيفة والترخيص لا النجوم، شكل خاص
    لا افتراضي، حدث مربوط بكلمة منطوقة.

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

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill Climbing — every stage + final whole

Core: [skills/bounded-hill-climbing/SKILL.md](skills/bounded-hill-climbing/SKILL.md). This repo uses bounded
candidate tournaments at every meaningful stage and again on the final whole:
diverse candidates → frozen objective + hard gates → cheap screening → diverse
beam/Pareto → one-lever refinement → keep only measured improvement above noise →
ledger → final-whole climb. Micro budget = 3 candidates/beam 2/1+1 rounds.
Standard = 5–8 screened to beam 3, max 2 refinement rounds/stage + max 3 final
rounds. Deep only by explicit owner order. Stop on target, 2 no-keep rounds,
marginal gain/noise, evaluator disagreement, or cap — never very long loops.

- **Domain:** video
- **Stage map:** Stage 0 Viral Front Gate → learner outcome → cold open → story/analogy → storyboard/art → voice → edit/transition → final whole → publish/measure
- **Every existing skill** carries a skill-specific Bounded Hill-Climb Contract.
- **Ledger:** `docs/hill-climb-ledger.md`.

**Stage 0 Viral Front Gate is mandatory before script/render:** seed viewer/persona,
demand evidence, one promise, packaging candidates, presentation/process opening,
hook, retention architecture, share/save/comment triggers, emotion arc, and
calibrated score/gate. No production before pass or logged owner override.

## First-Time-Right Art (owner order 2026-12-19)
Mandatory before any art/visual production in this repo: read and apply
`docs/FIRST_TIME_RIGHT_ART.md` — style bible + proof frame, 5–8 art-direction
candidates screened to beam 3, blind pairwise finalists, beauty rubric
avg>=8/no axis<7, Docker-terminal golden anchor, no full render/build before
proof frame passes, predicted-vs-owner-verdict ledger. Openings: 5–8 candidates,
muted first-2s topic+stakes+open question. Every transition declares intentional
SFX or deliberate silence with reason in the SFX ledger; QC fails missing declarations.

<!-- incomplete-list-open-loop:v1 -->
## Incomplete-List Open Loop (owner order 2026-12-19)
Where a list/table/checklist genuinely fits, consider the empty-table
retention pattern (`skills/incomplete-list-open-loop/SKILL.md`): Frame 0
shows a titled incomplete table/list/scale with named rows, muted-readable
(topic + stakes + open question in 2s, presentation-opening and
process-first compatible); rows fill one by one on beats, strongest/verdict
row last, completed table held at the end. Adaptation here: comparison/misconception table; question or analogy as title, definition last.
Declare row count + fill times in the brief/plan; every promised row paid
off, no fake/padded rows, safe-zone/168px readability, SFX or deliberate
silence per row fill. Bounded hill-climb tournament on list title, row
order, fill timing; measure stayed/VVSA, APV/completion, rewatch, share/save
vs comparable work, one variable per test. Evidence: Logan Forsyth breakdown
(8.3M -> 43.9M creator-reported repost example, not controlled proof).

<!-- hook-taxonomy-mandatory:v1 -->
## Hooks Mandatory (owner order 2026-12-20)
Every video/output here MUST pass the hook gate
(`skills/hook-taxonomy-mandatory/SKILL.md`, 36 hook types:
anticipation, fake-out, danger, curiosity gap, incomplete list,
process-first, before/after, impossible number, villain, confession,
wrong-answer, countdown, comparison, shock, question, pattern
interrupt, audio/text hooks, and more). No script/render without
declared hook: types, source scene, Frame 0, 0-4 word text, first
line, first sound, open question, stakes, partial/full payoff times.
STORY LAW: open at the MOST EXCITING scene (cold open / in medias
res), withhold its outcome, then rewind/continue and return to that
scene for payoff; never setup/greeting/logo/title/definition first.
Muted 2s: topic+stakes+question. Hill-climb 5-8 hook TYPES -> beam 3
-> blind pairwise; partial payoff ~25%, re-hook 40-60%, full payoff +
callback. Adaptation here: question/misconception/danger-demo opening, definition last, mechanism payoff. Truth/Arabic veto;
measure VVSA/stayed + APV/completion, predicted vs realised logged.
Evidence: Sam Foundation reel anticipation/fake-out/danger (creator
claim, lead-magnet engagement, not proof); no hook guarantees virality.
