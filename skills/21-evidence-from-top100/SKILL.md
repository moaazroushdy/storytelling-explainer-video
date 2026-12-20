---
name: 21-evidence-from-top100
description: قواعد مقاسة من تحليل أفضل 100 فيديو شرح (20 قناة × أعلى 5، 2.66 مليار مشاهدة).
---
# 21 — أدلة من أفضل 100 فيديو شرح
المصدر والمنهج والجدول الكامل: `research/top100-explainer-videos.md`.
## قوانين
1. **العنوان وعد لا تصنيف:** ≤8 كلمات، لغز/رقم/تناقض محدد (30% Why/How/What،
   26% رقم، 5% فقط Explained). ممنوع «شرح X» عنوانًا وحيدًا؛ اختبر 3 عناوين:
   سؤال، رقم، تناقض — واختر الأوضح صامتًا.
2. **فصول سؤال:** 73% عندهم فصول بوسيط 8. كل 60–120 ثانية سؤال فرعي جديد
   مكتوب في الستوري بورد، ويظهر في الوصف كـchapters. الفصل بلا سؤال = حذف/دمج.
3. **اعرض ثم اشرح:** الظاهرة/النتيجة الغريبة بصريًا في أول 10 ثواني قبل أي تفسير
   (Veritasium/Steve Mould/SmarterEveryDay). التفسير بعد ما العين شافت.
4. **مفهوم خاطئ إلزامي:** جملة «أغلب الناس فاكرة… بس الحقيقة…» مرة على الأقل،
   بدليل بصري، قبل الآلية.
5. **المدة على قد الوعد:** وسيط الفائزين 11.6د لكن بصيغ: 3–6د فكرة واحدة/اختبار،
   8–15د آلية بفصول، >15د لغز/تحقيق فقط. طول بلا سؤال جديد كل فصل = قص.
6. **قابلية مشاركة مصممة:** اختبار/سؤال/أغنية/نتيجة ترسل لشخص مسمى واحد.
7. **ثقة ظاهرة:** مصادر في الوصف دائمًا (20% فقط عند الفائزين — نتفوق)، حد معلن،
   CTA واحد في الآخر.
8. **أركيتايب واحد لكل فيديو:** اختر قبل السكربت: لغز مادي / عالم بصري / سؤال
   متفرع / نظام مبسط / ظاهرة تُعرض / تحقيق بفصول / رياضيات متحركة / خريطة بيانات.
   خلط أركيتايبين = إعادة هيكلة.
## PDCA
قبل النشر سجل: العنوان المختار وبدائله، الفتحة، المدة، عدد فصول السؤال،
التوقع (مشاهدات/احتفاظ) وسببه. بعد 7 و28 يوم: قارن بوسيط آخر 20 فيديو مشابه،
شخص أبكر مرحلة مكسورة (عنوان/فتحة/فصل/خاتمة)، غير متغيرًا واحدًا،
وقرر SEQUEL/REWORK/KILL/INCONCLUSIVE-SAMPLE. ممنوع الحكم من أعلى رقم.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **21-evidence-from-top100** — قواعد مقاسة من تحليل أفضل 100 فيديو شرح 20 قناة × أعلى 5، 2.66 مليار مشاهدة.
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
