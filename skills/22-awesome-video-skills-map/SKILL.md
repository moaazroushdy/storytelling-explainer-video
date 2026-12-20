---
name: 22-awesome-video-skills-map
description: خريطة اختيار أدوات/سكيلز فيديو الشرح من كتالوج awesome-claude-video-skills — اختيار بالوظيفة والترخيص والأمان، لا بالنجوم.
---
# 22 — خريطة سكيلز الفيديو (awesome-claude-video-skills)
المصدر: https://github.com/zhuyansen/awesome-claude-video-skills
(القائمة نفسها CC0؛ كل ريبو مدرج بترخيصه الخاص — تحقق قبل أي نسخ/تشغيل).
العدّ الصادق 2026-12-17: العنوان يقول 180 (قديم)، README يقول 708،
ومجموع الفئات = 708 (Frameworks 131، Promo 133، Explainers 127،
Editing 81، Shorts 100، Avatars 11، Stories 45، Motion 47،
Scripts 10، Music 23). التصنيف والدرجات الأمنية من نموذج يقرأ README
لا مراجعة يدوية — درجة SAFE إشارة لا شهادة.

## قوانين الاختيار
1. **الوظيفة قبل النجوم:** حدد الوظيفة (شرح/حركة/مونتاج/شورتس) ثم
   رشّح 2–3، وقارن: ترخيص، آخر تحديث، تكلفة API، عربي/RTL، أمان.
2. **خط الأساس بلا سكيل:** في اختبار الكتالوج (16 سكيل، نفس البريف
   15 ثانية، 2026-10-11) الكل نجح في 4 فحوص، وحتى بلا سكيل نجح في
   4.4 دقيقة. السكيل تستحق مكانها فقط لو أعطت **شكلًا خاصًا أو
   workflow أو معالجة فوتيج** — وإلا فهي ضريبة سياق.
3. **الشكل الخاص ضد الافتراضي:** 6 من 16 خرجت شبه الافتراضي
   (أزرق مخضرّ + موجات + نص أبيض وسطي) و10 بشكل خاص (حكم بالعين).
   بوابة: أول فريم لا يشبه قالبًا عامًا؛ الهوية من 17/20 عندنا.
4. **الوقت تكلفة حقيقية:** من 2.0 دقيقة (explainroo) إلى 23.5
   (hyperframes) لنفس البريف. سجّل وقت الرندر في تقرير QC وقارنه
   بالجودة؛ الأسرع بلا شكل والأجمل بلا وقت كلاهما فشل جزئي.
5. **الصوت نصف المنتج:** 9 من 16 فقط أضافت صوتًا. عندنا الصوت
   إلزامي (04/05/13) ويقود التوقيت؛ أداة بلا صوت = محرك صورة فقط.

## زتونة فئة الشرح (127) — أنماط تتكرر
- **كلمة مفتاحية تهبط عليها الصورة:** الحركة تُربط بكلمة منطوقة
  (kazi، chengfeng، explainroo بـWhisper word timing) لا بزمن ثابت.
  عندنا: دفتر الأحداث (12) يُبنى من توقيت الكلمات الفعلي.
- **معاينة ستايل قبل الالتزام:** اختر ستايلًا، اعرض 20 ثانية، ثم
  الفيلم كاملًا (86-styles). عندنا: فريم 0 بثلاثة اتجاهات قبل الرندر.
- **موافقة على مراحل:** الإنسان يعتمد كل مرحلة (mortiflix،
  paper-cut بثلاث بوابات). عندنا: بريف ← سكربت ← ستوري بورد ← رندر.
- **تحقق مستقل من الادعاءات:** وكلاء جدد يراجعون كل ادعاء
  (codebase-video، paper2video fact-checked). عندنا: مراجع حقائق
  منفصل عن الكاتب قبل QC.
- **كولاج ورقي Vox:** طبقات عمق + قصاصات + عنوان مقصوص
  (vox-director MIT لكنه مدفوع API؛ بدائل مجانية موجودة).
  درس الشكل لا الأداة: عمق طبقات وملمس ورقي بلا نسخ هوية Vox.
- **عربي RTL موجود لكنه صغير:** sudadom/arabic-motion-graphics-skill
  (16 نجمة وقت الفحص) — إشارة أن دعمنا العربي ميزة نادرة؛ لا نعتمد
  عليه بلا فحص ترخيص/كود.

## تراخيص مرشحين (تحقق وقت الاستخدام، لا تعتمد على هذه القائمة)
- explainroo MIT، cinematic-skill MIT، vox-director MIT (API مدفوع)،
  iart-ai/explainer-video-skills MIT (مدمج عندنا vendor)،
  hyperframes Apache-2.0، motion-skills MIT،
  remotion-dev/skills بلا ملف ترخيص (جوهر فقط، لا نسخ).
- قاعدة: بلا ترخيص = فكرة عامة بكلماتنا فقط؛ CAUTION أمنيًا =
  اقرأ الكود قبل أي تشغيل؛ لا تشغّل سكربتات غريبة على بيانات العميل.

## بوابة QC 14 (من هذا المصدر)
اختيار الأداة موثق (وظيفة/ترخيص/تكلفة/وقت رندر)؛ أول فريم بشكل
خاص لا افتراضي؛ كل حدث بصري مربوط بكلمة منطوقة؛ معاينة ستايل
معتمدة قبل الرندر الكامل؛ مراجعة حقائق مستقلة؛ صوت موجود ويقود.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **22-awesome-video-skills-map** — خريطة اختيار أدوات/سكيلز فيديو الشرح من كتالوج awesome-claude-video-skills — اختيار بالوظيفة والترخيص والأمان، لا بالنجوم.
- **Candidates:** generate diverse edit/transition candidates differing by cut point, motion direction, sound bridge, rhythm, and information reveal; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** comprehension 25, retention/state change 25, continuity 20, emotion 15, technical cleanliness 15.
- **Hard gates:** no still/dead gap beyond format limit; cuts on meaning/beat; no confusing camera chaos; captions/audio stay synced.
- **Evidence:** frame strip around cuts, motion QA, loudness/sync checks, muted and sound-on review; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** watch the full sequence for rhythm, fatigue, and payoff timing; then run the repo final-whole climb before ship/publish.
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
