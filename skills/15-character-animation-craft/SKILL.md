---
name: 15-character-animation-craft
description: Character design simplicity, rigging, squash/stretch, walk cycles, facial acting and beautiful simple drawing for storytelling explainer videos. Use at storyboard/render whenever a character appears or moves.
---

# Character Animation Craft — حرفة الشخصية المتحركة

المصدر: دراسة `zhuyansen/awesome-claude-video-skills` (702 ريبو فعليًا،
69 منها شخصيات/رسم بسيط — التفاصيل والعدّ الصادق في
`research/awesome-video-skills-characters.md`). الأفكار معاد صياغتها
بأسلوبنا؛ لا كود منسوخ. أقوى المصادر: `JohnHeibel/ClaudeAnimationBase`
(دليل ANIMATION_GUIDE + 31 انفعالًا)، `riponcm/CharAI` (شخصية كبيانات +
rig هيكلي)، `buildwithhanif/claude-animation-skill` (detail bible + rigs
بتشريح)، `yenceesanjeev/2d-character-sketch` (54 تعبيرًا/25 إيماءة)،
`omnieditxstudio-IT/antigravity-animation-skill` (2-bone IK)،
`WinkLore/cartoon-shorts-kit` (قدم ثابتة تحت رسم مسطح)،
`hughminhphan/motion-kit` (منحنى لكل حركة)، `alexgreensh/anidoodle`
(شخصية ثابتة عبر اللقطات/الستايلات).

## 1. تصميم الشخصية: بساطة تُقرأ في ثانية
- **سيلويت أولًا:** لو غطيت الألوان وبقي الشكل الأسود مفهومًا ومميزًا
  عن باقي الشخصيات، التصميم ناجح. وضعية مفتاحية (key pose) تُقرأ
  كصورة ثابتة قبل أي حركة بينها — الحركة لا تصلح وضعية ضعيفة.
- **شكل أساسي واحد + علامة واحدة:** دائرة/بيضة/مستطيل مدوّر للجسم،
  وعلامة هوية واحدة لا تتغير (قبعة، شعر، لون، إكسسوار) — هي اللي
  بتثبّت الشخصية عبر اللقطات والستايلات (anidoodle, Raven cast sheet).
- **Character sheet قبل أول مشهد:** 5 زوايا (أمامي، 3/4، جانبي،
  خلفي 3/4، خلفي) + شبكة انفعالات + الحجم النسبي. الدوران يتم
  بزوايا مرسومة (turnaround) مش بتدوير 3D وهمي في رسم مسطح.
- **كبيرة بما يكفي للإحساس:** الشخصية البطل في لقطة متوسطة تشغل
  جزءًا واضحًا من الكادر؛ الصغيرة جدًا للقطات التأسيسية الواسعة فقط.
- **تفاصيل بسطح-بسطح (detail bible):** كل سطح = قاعدة → ملمس → حافة،
  وسماكة الخط تقل مع العمق. بساطة لا تعني فراغًا: 2–3 تفاصيل مدروسة
  (هاتش، ظل ناعم، لمعة) تكفي، والباقي نظيف.

## 2. الرسم الجميل البسيط
- **خط حي (boil):** إعادة رسم الخط باهتزاز خفيف ~12 مرة/ثانية تعطي
  إحساس «مرسوم بالإيد»؛ كل عنصر له seed ثابت حتى لا يهتز الثابت.
- **ألوان ناعمة، لا أسود/أبيض صِرف:** حبر دافئ وكريمي بدل الأسود
  والأبيض الخام؛ الشخصية تنفصل بوضوح عن الخلفية (قيمة/لون مختلف).
  العمق من التراكب والحجم واللون (الأبعد أصغر وأبهت وأزرق) لا من
  منظور مزيف.
- **أرِ ولا تكتب:** رد الفعل علامات مرسومة (عرق، قلب، لمبة، سحابة)
  لا لافتة مكتوب عليها الشعور. لو الشخصية ماسكة يافطة تشرح حالتها،
  اللقطة فشلت. (استثناءنا: الكابشن العربي في منطقته الآمنة — مهارة 10.)
- **ستايل واحد يُختار بتجربة:** نفس البيت يُرسم في 2–3 أيدي/ستايلات
  ويُختار بالأدلة (animation-styles/anidoodle style audition)، ثم يثبت.

## 3. الـRig: شخصية كبيانات لا كصور
- الشخصية ملف بيانات صغير (أبعاد، ألوان، علامة هوية) + هيكل عظمي
  بمفاصل (رأس/رقبة/كتف/كوع/رسغ/حوض/ركبة/كاحل)؛ المشهد «يُخرجها»
  بأوامر قصيرة (امشِ، لوّح، اندهش) والمحرك يولّد الحركة (CharAI).
- **2-bone IK** للأذرع والأرجل: اليد تصل للهدف والكوع ينحني طبيعيًا؛
  قبضة على البروب (prop grip) حتى لا يطفو الشيء بجانب اليد.
- **قدم مزروعة (planted feet):** القدم على الأرض لا تنزلق أثناء
  المشي/الوقوف — الانزلاق أشهر علامة «كود بيحرّك أشكال» (WinkLore).
- كل فريم دالة نقية في الزمن `seek(t)`: نفس t = نفس الفريم دائمًا،
  فيمكن الرندر المتوازي والفحص بأي ترتيب (CharAI, ClaudeAnimationBase).

## 4. مبادئ الحركة (اللي بيفرّق حي عن ميكانيكي)
الكود بيحرّك كل جزء معًا، بنفس المنحنى، بنفس المقدار — وكل مبدأ
تحت بيكسر واحدة من الثلاثة:
1. **Anticipation:** حركة صغيرة عكس الاتجاه قبل الكبيرة (انحناءة قبل
   قفزة، تضييق عين قبل اندهاش) — تقول للعين «بص هنا».
2. **Squash & stretch:** انضغاط عند الاصطدام/الهبوط، وتمدد مع السرعة،
   مع حفظ الحجم تقريبًا (أقصر=أعرض). مبالغة محسوبة: الخفيف لا يُقرأ.
3. **Slow in/out:** لا سرعة ثابتة أبدًا؛ easing لكل حركة، ونوع
   المنحنى حسب نوع الحركة، ومدة الحركة مشتقة من مسافتها (motion-kit).
4. **الوزن:** الثقيل يبدأ ويقف ببطء وبهبوط بلا ارتداد؛ الخفيف ينطلق
   ويرتد ويستقر مرفرفًا. البدء والوقف بيقولوا الوزن.
5. **أقواس لا خطوط مستقيمة:** الأيدي والرؤوس والمقذوفات تمشي في قوس.
6. **Overlap / follow-through:** العين تقود، الجسم يتبع، والأطراف
   والشعر والقبعة تتأخر وتتجاوز وتستقر أخيرًا (spring/settle).
   فيزياء تستقر: الشعر والوشاح يكملان بعد الوقوف ثم يهدآن (CharAI).
7. **ضد التوأمة (anti-twinning):** ذراع تعمل والأخرى أصغر؛ توقيتات
   ومراحل مختلفة بين الشخصيات — لا رمش جماعي ولا نطّ موحّد.
8. **رد فعل لا تزامن موحّد:** العناصر تستجيب لبعضها بتتابع سببي،
   مش stagger منتظم لكل شيء (motion-kit).
9. **إيقاع واحد:** نبضة (BPM) واحدة تقود الـidle والارتداد والرقص
   حتى بلا موسيقى؛ الضربات على النبض.

## 5. المشي (walk cycle)
- دورة كاملة: contact → down (انضغاط) → passing → up (تمدد) ثم
  المرآة؛ الجسم يعلو ويهبط مرتين في الدورة، والذراعان عكس الرجلين.
- **المزاج يغيّر المشية:** سعيد = خطوة أخف وأعلى وذراع أوسع؛ حزين =
  رأس منحنٍ وخطوة قصيرة بطيئة؛ غاضب = ميل أمامي وضربة قدم (CharAI).
- لا انزلاق قدم، لا مشي في المكان بلا سبب، واتجاه الشاشة ثابت عبر
  القطعات (يمشي يمينًا يفضل يمينًا).
- مخلوقات غير بشرية بمشيتها الحقيقية (النملة tripod gait عند
  buildwithhanif) — التشريح الصح يبيع الوهم.

## 6. الوجه والانفعال: تمثيل لا تبديل
- **الوجوه تمثّل ولا تقفز:** تغيير الانفعال يمر بـanticipation →
  تضييق/رمش → take → overshoot ثم استقرار؛ ممنوع تبديل عين/فم بين
  فريمين فجأة (ClaudeAnimationBase `emotions()`).
- مكتبة انفعالات جاهزة قبل الإنتاج: هدف 12+ انفعالًا أساسيًا على
  الأقل (المراجع وصلت 31 و54) + إيماءات مخزنة (25 عند 2d-character-
  sketch) تُستدعى على كلمة منطوقة بعينها.
- **أرِ الفكرة:** تلاحظ → تفكر → تتصرف، والعين تتحرك أولًا. المشاهد
  يفهم الاختيار لما يشوفه بيتعمل.
- رمش دوري غير متزامن، وفم من توقيت الكلمات (lip-sync) عند الكلام،
  وحركة idle لكل انفعال — لا شيء ساكن تمامًا أبدًا (مع قاعدة
  «لا سكون >2s» في مهارة 09).
- سبب ثم رد فعل بالتتابع لا فوق بعضهما؛ رد الفعل غالبًا أهم لحظة،
  ادّيه وقته (reads: كل معلومة بصرية لها زمن تُرى وتُفهم وتستقر).

## 7. فحص قبل التسليم (يدخل بوابات مهارة 08)
- Contact sheet لكل لقطة (أول/وسط/آخر) + strip لكل حركة مفتاحية
  وانتقال + crop لكل وجه يحمل القصة. النظر الفعلي، لا افتراض.
- أسئلة الفحص: الحدث واضح من الشيت وحده؟ الشخصية كبيرة ومنفصلة عن
  الخلفية؟ anticipation وfollow-through موجودان؟ قفزات/ snaps؟
  أجزاء تتحرك معًا بنفس السرعة أو مرآة يمين/شمال؟ أقدام تلمس الأرض
  وأيدٍ تلمس ما تمسكه؟ وجه قفز بلا تمثيل؟ أي سكون ميت؟
- انتقال عند كل وصلة (brush wipe / iris / match cut / cut on action)
  ونهاية ترنّ مع البداية (نفس المكان/الوضعية، متغيرة).

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **15-character-animation-craft** — Character design simplicity, rigging, squash/stretch, walk cycles, facial acting and beautiful simple drawing for storytelling explainer videos. Use at storyboard/render whenever a character appears or moves.
- **Candidates:** generate diverse art/visual candidates differing by silhouette, composition, palette, lighting, camera, pose, and motion language; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** beauty/appeal 25, story clarity 25, character consistency 20, motion readability 15, production feasibility 15.
- **Hard gates:** no crude placeholder as final; character/style locks preserved; anatomy/hands/text checked; safe zones respected.
- **Evidence:** contact sheet, character/style lock comparison, motion strip, mobile-size review, blind pairwise; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** judge art inside the timed sequence with voice, captions, and platform UI; then run the repo final-whole climb before ship/publish.
- **Ledger:** record candidate, lever, evidence, score, gates, cost, keep/revert/beam decision, and next hypothesis in the repo hill-climb ledger.
- **Viral Front Gate:** before production, this skill inherits Stage 0 seed/persona, demand, one promise, packaging/opening, retention, share/save, emotion, and score/gate; no script/render before pass or logged owner override.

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
