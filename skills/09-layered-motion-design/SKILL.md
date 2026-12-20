---
name: 09-layered-motion-design
description: Layered motion design for storytelling explainer videos — parallax, independent element animation, camera moves, animated diagrams, motion QC. No static slides.
---

# Layered Motion Design — الحركة الطبقية (لا صور ثابتة)

## القانون الأول
الفيديو التفسيري مش سلايدز بتتبدل. كل مشهد = مسرح طبقات حي:
لو وقفت الفيديو في أي ثانية، لازم تلاقي عنصر بيتحرك أو بيتبني.
**ممنوع: مشهد ثابت > ثانيتين. ممنوع: صورة واحدة + زوم بطيء وخلاص (Ken Burns لوحده مش أنيميشن).**

## الطبقات الخمس (كل مشهد)
1. **خلفية حية**: تدرج + شبكة/نقط بتتحرك ببطء (parallax أبطأ طبقة) + توهجات ملونة تنبض.
2. **مسرح أوسط**: الأرضية/المسار/السير/الخطوط اللي الحدث ماشي عليها.
3. **العناصر الفاعلة**: كروت، أيقونات، عقد، أبطال — كل عنصر يدخل لوحده بتوقيته (stagger 0.15–0.4s).
4. **التوكن/الحدث**: الشيء اللي بيتنقل (إيصال، رسالة، عملة) — بيتحرك على مسار مرسوم، وبيسيب أثر.
5. **واجهة**: عنوان يدخل منزلقًا، كابشن، شارات أرقام تعدّ (count-up)، ختم/علامة صح تنبض عند الحسم.

## قواعد الحركة
- **دخول مستقل**: كل عنصر له دخول (slide/fade/scale/pop) بتأخير متدرج، مش كلهم مرة واحدة.
- **كاميرا**: كل مشهد حركة كاميرا واحدة واضحة: zoom-in على نقطة الاهتمام، zoom-out للكشف، أو pan يتبع التوكن من محطة لمحطة. سرعة الكاميرا ثابتة الإيقاع (ease-in-out)، لا اهتزاز.
- **Parallax**: الخلفية تتحرك أبطأ من المسرح، والمسرح أبطأ من العناصر — إحساس عمق حقيقي.
- **الرسم التدريجي**: الخطوط والمسارات والأسهم تُرسم (draw-on) مع الكلام، مش تظهر جاهزة.
- **الحالة تتغير قدام العين**: عقدة تقع، رسالة تتكرر، طابور يتقدم، عدّاد يزيد، لون يتحول أحمر→أخضر. الشرح بالفعل لا بالوصف.
- **إيقاع**: حدث بصري كل 1–2 ثانية على الأقل (دخول/حركة/تحول). أطول سكون مسموح: ثانيتان عند وقفة صوتية مقصودة فقط.
- **انتقالات**: العنصر المشترك يكمل للمشهد اللي بعده (التوكن نفسه يسافر)، أو wipe/zoom-through. القطع الجاف لصورة جديدة = سلايد، مرفوض إلا كصدمة مقصودة.
- **Easing**: دخول ease-out، خروج ease-in، نبض الحسم overshoot خفيف. حركة خطية ميكانيكية ممنوعة إلا للسير المتحرك.
- **تزامن الصوت**: العنصر يظهر لحظة نطق اسمه؛ الرقم يعدّ لحظة قوله؛ الوقفة قبل المفاجأة يقابلها تجميد قصير ثم انفجار حركة.

## مرجع QIMA (اتقاس 2026-12-17)
فيديو مُقيِّم المرجعي: مشاهد قصيرة متتابعة، عناصر تدخل طبقة فوق طبقة،
زووم على نقطة الاهتمام ثم انتقال لمحطة تالية، والتوكن (الشقة/السعر) بطل
بيتنقل. الدرس: **الكاميرا بتسافر والعناصر بتتبني** — مش صورة ثابتة وكلام فوقها.

## Motion QC (قبل التسليم، أرقام لا انطباعات)
1. **شريط حركة**: فريم كل 2 ثانية في صورة واحدة — لو فريمين متجاورين شبه متطابقين، المشهد ميت.
2. **فرق فريمات**: قياس تغير الصورة بين ثوانٍ متباعدة؛ أي مقطع >2s بلا تغير مرئي = FAIL.
3. **عدّ الأحداث**: كل مشهد ≥ حدث بصري كل ثانيتين (دخول/سفر/تحول/عدّ).
4. **كاميرا**: كل مشهد فيه zoom أو pan موثق في الستوري بورد.
5. **طبقات**: ≥3 طبقات متحركة بسرعات مختلفة في كل مشهد.
6. فريمات ممثلة تُفحص بصريًا: عربي متصل، لا تداخل، منطقة آمنة.

## أخطاء قاتلة (اتعلمت بالرفض)
- سلايد ثابت 10 ثوانٍ + تعليق صوتي = «صور ثابتة» مهما كان التصميم حلو.
- Ken Burns وحده لا يصنع فيديو.
- كل العناصر تظهر مرة واحدة في أول فريم.
- مخطط جاهز كامل من أول لحظة بدل بنائه خطوة خطوة مع الشرح.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **09-layered-motion-design** — Layered motion design for storytelling explainer videos — parallax, independent element animation, camera moves, animated diagrams, motion QC. No static slides.
- **Candidates:** generate diverse explanation candidates differing by cold open, analogy, example, diagram, sequence, and interaction; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** comprehension 35, retention 25, relevance/benefit 20, visual clarity 10, action/next step 10.
- **Hard gates:** topic + stake + question early; no title/agenda-first opening; facts sourced; Arabic/RTL correct where used.
- **Evidence:** timed outline, diagram contact sheet, comprehension questions, presenter/audience read; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** test the full timed explanation for understanding, fatigue, and final action; then run the repo final-whole climb before ship/publish.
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
