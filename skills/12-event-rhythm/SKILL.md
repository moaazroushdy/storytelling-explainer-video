---
name: 12-event-rhythm
description: Event rhythm for explainer videos — a visual event at least every 2 seconds, per-scene event ledger, entrance/exit/transform patterns synced to narration.
---

# Event Rhythm — إيقاع الأحداث (حدث كل ثانيتين)

## القانون الأول
**حدث بصري كل ≤ ثانيتين، من أول فريم لآخر فريم.** مش «حركة خلفية
خفيفة» — حدث: عنصر يدخل، يتحول، يسافر، يعدّ، يقع، يتختم. أي فجوة
أكبر من ثانيتين من غير حدث = المشاهد يسرح = FAIL، حتى لو الصوت
شغال. (يكمل Skill 09: الطبقات هي المسرح، والإيقاع هو النبض.)

## دفتر الأحداث (Event Ledger — إلزامي لكل مشهد)
قبل الرندر، كل مشهد له جدول أحداث مربوط بتوقيت الصوت الفعلي.
ممنوع رندر مشهد من غير دفتره. القالب في `templates/event-ledger.md`:
| الوقت | الجملة المنطوقة | الحدث | النوع | المدة |
|---|---|---|---|---|
| 0.0s | «أحمد بعت الطلب» | الظرف يطير من أحمد للسيرفر | سفر | 0.8s |
| 1.2s | «والسيرفر استلمه» | لمبة السيرفر تنبض خضرا | تحول حالة | 0.4s |
| 2.0s | «بس الطابور طويل» | 3 تذاكر تتراص ورا الظرف | دخول متدرج | 0.6s |
قواعد الدفتر:
1. الفجوة بين بداية حدث وبداية اللي بعده ≤ 2.0s دائمًا؛ الهدف
   الذهبي 1.0–1.5s في الشرح، و0.6–1.0s في الذروة.
2. كل جملة منطوقة فيها اسم/رقم/فعل = حدث متزامن مع نطق الكلمة
   بالظبط (±0.15s)، مش قبلها ولا بعدها بثانية.
3. الوقفة الصوتية المقصودة (قبل مفاجأة) يقابلها تجميد ≤0.8s ثم
   حدث كبير — التجميد نفسه حدث محسوب في الدفتر.
4. نهاية كل مشهد: حدث إغلاق (ختم/تحول/سفر للخارج) يسلّم للمشهد
   اللي بعده، مش قطع جاف.

## أنماط الأحداث (Patterns)
### دخول (Entrance) — 0.35–0.6s، ease-out
- **Pop:** scale ‏0.6→1.05→1 مع fade (للأبطال والشارات).
- **Slide-in:** من جهة معناه (طلب جاي من الشمال يدخل من الشمال).
- **Draw-on:** خطوط/أسهم/صح تُرسم مع النطق (0.5–0.9s).
- **Drop+settle:** سقوط قصير + ارتداد واحد (ختم، دبوس، عملة).
- **Stagger:** مجموعة تدخل واحد ورا التاني بفاصل 0.15–0.3s —
  كل دخول حدث مستقل في الدفتر.
### تحول (Transform) — قلب الشرح
- **تغير حالة:** لون/لمبة/وش يتغير (رمادي→أخضر، هادي→قلقان).
- **عدّ (count-up):** الرقم يعدّ لحظة قوله، 0.6–1.2s، ويقف بنبضة.
- **امتلاء/تفريغ:** أسطوانة تتملي، شريط تقدم، رملية تنزل.
- **انقسام/اندماج:** عنصر يتقسم اتنين أو اتنين يبقوا واحد.
- **كشف (reveal):** غطاء يتشال/كاميرا zoom-in على التفصيلة.
- **انهيار/إصلاح:** عقدة تقع وتهتز، ثم ترجع تقف — الفشل يُمثَّل
  مش يتوصف.
### سفر (Travel) — التوكن بطل
- التوكن يمشي على مسار مرسوم (draw-on قبله أو معاه)، 0.7–1.4s
  للمحطة، ويسيب أثر/نبضة عند كل محطة يوصلها.
- الكاميرا pan/zoom تتبع التوكن (Skill 09) — السفر + الكاميرا
  حدثان متزامنان لا يلغيان بعض في الدفتر.
### خروج (Exit) — 0.3–0.5s، ease-in
- **Shrink-out / fade:** العنصر اللي خلص دوره يصغر ويختفي.
- **Exit-to-next:** التوكن يخرج من جهة دخوله في المشهد اللي بعده.
- ممنوع عنصر يختفي فجأة من غير خروج، وممنوع مسرح يفضى فجأة.

## إيقاع المشهد النموذجي (8–12 ثانية)
دخول بطل (0s) ← دخول خصم/مشكلة (1.2s) ← سفر/محاولة (2.4s) ←
تحول/فشل (3.8s) ← دخول الحل (5.2s) ← تحول/نجاح (6.6s) ← عدّ/ختم
(8s) ← حدث إغلاق وتسليم (9.2s). لو مشهدك فيه أقل من حدث كل
ثانيتين على الورق، المشهد طويل: قسّمه أو ضيف حدث شرح حقيقي —
ممنوع حشو حركة زخرفية بلا معنى (اهتزاز لمجرد الاهتزاز).

## QC الإيقاع (أرقام، في Skill 08)
1. الدفتر مرفق مع كل مشهد، وأكبر فجوة محسوبة ومكتوبة (≤2.0s).
2. شريط فريمات كل ثانية: أي فريمين متجاورين بلا فرق واضح = فجوة
   مشبوهة تُراجع ضد الدفتر.
3. فرق فريمات مقاس آليًا: أي مقطع >2s بلا تغير مرئي = FAIL.
4. أول حدث ≤0.5s من بداية الفيديو (الخطاف بصري قبل ما يكون كلام).

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **12-event-rhythm** — Event rhythm for explainer videos — a visual event at least every 2 seconds, per-scene event ledger, entrance/exit/transform patterns synced to narration.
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
