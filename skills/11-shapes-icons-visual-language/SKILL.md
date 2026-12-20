---
name: 11-shapes-icons-visual-language
description: Shapes and icons visual language for explainer videos — ban all-squares diagrams; icon/shape vocabulary per concept with draw recipes (container, gear, shield, cloud, database cylinder, hexagon pod, etc).
---

# Shapes & Icons Visual Language — لغة الأشكال والأيقونات

## القانون الأول
**ممنوع مخطط كله مربعات.** لو كل عنصر في المشهد مستطيل مدوّر الحواف
ولونه مختلف، ده مش شرح بصري — ده جدول متنكر. كل مفهوم له **شكل
يشبه معناه**: الحاوية صندوق، قاعدة البيانات أسطوانة، الحماية درع،
المعالجة ترس. المشاهد يفهم الدور من الشكل قبل ما يقرأ الليبل.
- حد أقصى: مستطيلان «كروت» في المشهد الواحد، وكل عنصر تاني شكل
  من القاموس تحت.
- تنويع إلزامي: مشهد فيه ≥4 عناصر لازم يستخدم ≥3 عائلات أشكال
  مختلفة (منحني/مضلّع/أيقونة مركبة).

## قاموس الأشكال (مفهوم ← شكل)
| المفهوم | الشكل | ملحوظة |
|---|---|---|
| حاوية/كونتينر/تطبيق معزول | صندوق شحن بأضلاع رأسية + قفل صغير | أضلاع = حاوية، مش كارت |
| خدمة/ميكروسيرفس/وحدة مستقلة | سداسي (hexagon pod) | سداسي = خلية/وحدة في نظام |
| قاعدة بيانات/تخزين دائم | أسطوانة (cylinder) بغطاء إهليجي | الكلاسيك المتفق عليه |
| معالجة/محرك/تشغيل | ترس (gear) بيدور ببطء | دوران = شغل بيحصل |
| حماية/أمان/صلاحيات | درع (shield) + علامة صح/قفل | الدرع يقفل لحظة الرفض |
| سحابة/إنترنت/خارجي | سحابة منتفخة (cloud) | حدود متقطعة لو «بره سيطرتنا» |
| طابور/انتظار | سير ناقل (conveyor) أو تذاكر متراصة | العناصر تتقدم على السير |
| رسالة/حدث/طلب | ظرف أو فقاعة كلام بذيل | التوكن نفسه ظرف بيطير |
| ملف/مستند/إيصال | ورقة بزاوية مطوية (dog-ear) | الزاوية المطوية = مستند |
| مستخدم/عميل | شخصية دائرية الرأس (avatar) | وش بسيط، تعبير يتغير |
| خادم/جهاز | رف سيرفر (مستطيل بأزرار/لمبات) | لمبة خضرا/حمرا = حالة |
| شبكة/اتصال | عقد دوائر + خطوط نابضة | نبضة تسافر على الخط |
| قرار/شرط | معيّن (diamond) بمخرجين | نعم/لا على المخرجين |
| بداية/نهاية | كبسولة (pill) / علم | كبسولة = طرف العملية |
| مال/سعر/قيمة | عملة دائرية أو وسم سعر (price tag) | عملة تدور عند العدّ |
| وقت/مهلة | ساعة/رملية (hourglass) | رمل ينزل = وقت بيخلص |
| خطأ/فشل | مثلث تحذير أو X داخل دائرة | اهتزاز قصير عند الظهور |
| نجاح/اعتماد | ختم دائري بعلامة صح | ختم ينزل بـovershoot |
| نمو/زيادة | سهم صاعد منحني + أعمدة | الأعمدة تكبر مع العدّ |
| بحث/فحص | عدسة مكبرة | العدسة تسافر فوق العناصر |
| ذكاء/نموذج AI | مخ/شريحة بسداسي داخلي + عقد | عقد تنبض أثناء «التفكير» |
| موقع/مكان | دبوس خريطة (pin) | ينزل ويرتد على النقطة |
| قفل/مفتاح/سر | قفل بقوس يفتح/يقفل | القوس يتحرك، مش أيقونة ثابتة |

## وصفات الرسم (Draw Recipes — SVG/HTML/Canvas)
كل شكل يُرسم بمسار واحد نظيف، حدّ (stroke) ‏3–5px بلون الحبر،
تعبئة لون فاتح من لوحة Skill 14، وظل ناعم واحد. أمثلة مسارات
(وحدة 100×100، تُقاس بالتحويل):
- **أسطوانة قاعدة بيانات:** إهليج علوي `ellipse cx=50 cy=18 rx=38 ry=12`،
  جسم `path M12,18 V82 A38,12 0 0 0 88,82 V18`، وقوس وسطي
  `path M12,50 A38,12 0 0 0 88,50` بخط أفتح.
- **سداسي pod:** `polygon points="50,4 90,27 90,73 50,96 10,73 10,27"`
  + أيقونة صغيرة في القلب.
- **درع:** `path M50,6 L86,18 V48 C86,72 70,86 50,96 C30,86 14,72 14,48 V18 Z`
  + صح `path M34,50 L46,62 L68,36` تُرسم draw-on.
- **ترس:** دائرة خارجية بأسنان (8 أسنان، تولّد بالكود: نقاط متناوبة
  نصف قطر 46/36 كل 22.5°) + ثقب وسطي r=16؛ دوران CSS ‏6s linear.
- **سحابة:** `path M28,78 a18,18 0 0 1 -2,-35 a24,24 0 0 1 46,-6 a16,16 0 0 1 4,41 Z`.
- **حاوية شحن:** مستطيل 92×64 + 5 أضلاع رأسية خطوط + شريط علوي
  وباب بقفل دائري على اليمين.
- **ورقة مطوية:** `path M24,6 H64 L80,22 V94 H24 Z` + مثلث الطية
  `path M64,6 V22 H80`.
- **فقاعة رسالة:** مستطيل مدوّر r=16 + ذيل مثلث أسفل-شمال.
- **معيّن قرار:** `polygon points="50,4 96,50 50,96 4,50"`.
- **عملة:** دائرة r=40 + دائرة داخلية r=30 متقطعة + رمز العملة.
- أيقونات جاهزة (Lucide/Tabler، MIT/ISC) مسموحة بشرط توحيد سمك
  الخط وحجم الشبكة، وممنوع خلط مكتبتين في مشهد واحد.

## قواعد الاستخدام
1. **الشكل = الدور، اللون = الحالة.** نفس المفهوم نفس الشكل طول
   الفيديو؛ اللون يتغير بس عند تغير الحالة (أخضر شغال/أحمر وقع/
   رمادي منتظر) — وده حدث بصري في Skill 12.
2. حجم موحد: العناصر الفاعلة 140–220px على 1080p؛ التوكن أصغر
   (64–96px) عشان العين تتبعه. بطل المشهد أكبر بـ1.5×.
3. كل شكل يدخل بحركة تناسب معناه: الترس يدور، الدرع يقفل،
   السحابة تنتفخ، الأسطوانة تتملي من تحت، الختم ينزل.
4. الليبل تحت الشكل أو جنبه داخل منطقة المسرح (Skill 10)،
   وممنوع ليبل جوه شكل ضيق يزحم الأيقونة.
5. اختبار الصمت: لو كتمت الصوت وشلت الليبلز، المشاهد يقدر يخمن
   دور كل عنصر من شكله؟ لو لأ، الشكل غلط.

## أخطاء قاتلة
- خمسة مربعات ملونة بأسماء مختلفة وخلاص.
- أيقونة زخرفية ما لهاش علاقة بالمفهوم.
- نفس الشكل لمعنيين مختلفين في نفس الفيديو.
- أيقونات من مكتبات مختلطة بسماكات خط مختلفة.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **11-shapes-icons-visual-language** — Shapes and icons visual language for explainer videos — ban all-squares diagrams; icon/shape vocabulary per concept with draw recipes container, gear, shield, cloud, database cylinder, hexagon pod, etc.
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
