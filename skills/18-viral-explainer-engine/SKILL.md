---
name: 18-viral-explainer-engine
description: Viral explainer engine — visual hook, open loop, mechanism/progress, foreshadow payoff, share trigger to named person, loop ending, honest probability (no guaranteed virality).
---
# محرك الشرح الفيرال — Viral Explainer Engine

## صدق الأول
مفيش فيرال مضمون. اللي نقدر نعمله: نرفع احتمال الإكمال والمشاركة
بميكانيكا مقاسة، ونسجل توقع قبل النشر ونقارن بعده. أي وعد برقم = كذب.

## الميكانيكا (من Jenny Hoyos / MrBeast / Contagious — زتونة)
1. **هوك بصري قبل كلامي:** أول فريم يفهم من غير صوت: تناقض/رقم/خطر/
   نتيجة غريبة. اسكتش أول فريم قبل كتابة أول جملة. لو يصلح عنوان+ثمبنيل
   لفيديو طويل، يصلح هوك.
2. **Open Loop + Foreshadow:** قول إيه هيحصل في الآخر، مش إزاي.
   «في آخر الفيديو هتعرف ليه نفس الشقة بتلات أسعار» — وعد محدد يتحقق.
3. **Mechanism — عداد تقدم مرئي:** 3 خطوات بتتملى، خريطة بتتقدم،
   توكن بيقرب من الهدف، عد تنازلي. المشاهد يحس إنه بيقرب كل ثانية.
4. **But/Therefore:** كل بيت يقلب اللي قبله أو يبني عليه؛ ممنوع
   «وبعدين... وبعدين» المسطحة.
5. **تصعيد رهانات صغير:** كل 20-30 ثانية سؤال أكبر/مثال أقرب لجيب
   المشاهد. الرهان المنخفض القريب يغلب الرهان الضخم البعيد.
6. **بساطة مقاسة:** جمل قصيرة، مصطلح يتشرح بمعناه قبل اسمه،
   رقم واحد في الجملة. اختبار: طفل ذكي 12 سنة يعيد الفكرة؟
7. **Share Trigger لشخص مسمى:** «ابعتها لصاحبك اللي...» + سبب اجتماعي
   (يبان فاهم/ينقذ حد/يضحك). المشاركة عملة اجتماعية (Contagious).
8. **نهاية حاسمة + Loop:** الخاتمة جملة واحدة قابلة للاقتباس، وبعدها
   وقف. للقصير: آخر فريم يركب على أول فريم فيعيد المشاهدة.
9. **تعليق بسؤال ثنائي:** «فريق كذا ولا كذا؟» أسهل من سؤال مفتوح.
10. **حفظ (Save) بقيمة مرجعية:** خريطة/جدول/قائمة أوامر في الآخر
    تستاهل الحفظ — سبب رجوع ومشاركة.

## سكور قبل النشر (من 20، أقل من 14 = إعادة كتابة)
هوك بصري 3 + وعد/foreshadow 2 + mechanism 3 + But/Therefore 2 +
تصعيد 2 + بساطة 2 + share trigger 2 + خاتمة/loop 2 + سؤال تعليق 1 +
قيمة حفظ 1. سجل السكور والتوقع (إكمال/مشاركة) قبل النشر؛ بعد 48 ساعة
قارن وعدّل متغير واحد بس في الفيديو الجاي.

## QC
- [ ] أول فريم مفهوم صامت؟ الوعد يتحقق في الآخر حرفيًا؟
- [ ] mechanism مرئي شغال طول الفيديو؟ share trigger مسمى؟
- [ ] سكور ≥14/20 مسجل؟ لا وعود فيرال في التقرير؟

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **18-viral-explainer-engine** — Viral explainer engine — visual hook, open loop, mechanism/progress, foreshadow payoff, share trigger to named person, loop ending, honest probability no guaranteed virality.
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
