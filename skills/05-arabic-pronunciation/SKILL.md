---
name: 05-arabic-pronunciation
description: Storytelling explainer video skill — 05-arabic-pronunciation. Egyptian dialect layer in skill 13.
---

# Arabic Pronunciation — النطق العربي
- نصين دائمًا: voice.txt كما يُنطق، captions.srt كما يُقرأ.
- تشكيل انتقائي: شَدة وكلمات ملتبسة وأسماء فقط (مُقيِّم، موحّدة، البَنا).
  التشكيل الكامل يفرض فصحى ويقتل الإيقاع المصري.
- أرقام وأسعار كلمات منطوقة: «اتنين مليون»، «ستة ونص».
- سلم إصلاح الكلمة: علامة واحدة ← تشكيل الكلمة ← إعادة إملاء منطوق
  ← قاموس نطق ← إعادة صياغة الجملة.
- بوابة: transcribe-back ومقارنة، صفر أخطاء تغير المعنى، سماع أول
  3 ثواني وآخر جملة. لا ادعاء 100%؛ الضمان حلقة قياس وإصلاح.

## الطبقة المصرية (Skill 13 — إلزامية مع دي)
النطق المصري الطبيعي له سكيل مكمّلة:
`skills/13-egyptian-dialect-pronunciation` فيها:
- **معجم اللهجة:** اكتب عايز/كده/دلوقتي/بيشتغل/عشان/لسه/هيحصل
  وما…ش للنفي — مش فصحى مكسّرة (الجدول الكامل هناك).
- **قواعد تشكيل دقيقة:** 4 حالات بس (ملتبس/شدة/اسم أول مرة/كلمة
  فشلت)، ممنوع تشكيل كامل أو إعراب أواخر في نص مصري.
- **مصطلحات إنجليزية:** إملاء منطوق في voice.txt (كافكا، سيرفر،
  إيه بي آي) وصورة صحيحة في الكابشن، وشرح مصري أول مرة.
- **بوابة transcribe-back موسعة:** صفر أخطاء معنى + رفض تحويل
  المصري لفصحى نطقًا، إصلاح جراحي للجمل الفاشلة بس.
أي تعارض: Skill 13 تحكم اللهجة، ودي تحكم سلم الإصلاح والبوابة.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **05-arabic-pronunciation** — Storytelling explainer video skill — 05-arabic-pronunciation. Egyptian dialect layer in skill 13.
- **Candidates:** generate diverse text/script candidates differing by angle, wording, structure, rhythm, typography, and call to action; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** clarity 30, audience fit 25, retention/persuasion 20, correctness 15, readability/safe-zone fit 10.
- **Hard gates:** correct Arabic shaping/RTL; selective tashkeel only; no broken glyphs; claims truthful; text inside safe zones.
- **Evidence:** rendered-frame glyph check, read-aloud/transcribe-back where spoken, safe-zone overlay, blind pairwise; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** check words with visuals, voice, timing, and platform overlays together; then run the repo final-whole climb before ship/publish.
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
