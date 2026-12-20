---
name: 19-writing-clarity-voice
description: Better explainer writing from existing repos/skills — problem-first, concrete before abstract, one idea per sentence, spoken Egyptian, cut ruthlessly, read-aloud gate.
---
# كتابة أوضح وأقوى — Writing Clarity

## مصادر الزتونة (من ريبو/سكيلز موجودة عندنا)
legendary-viral-shorts (هوك/But-Therefore)، hook-and-copywriting
(وعد محدد)، legendary-presentations (عنوان=خلاصة، دخلة جامدة)،
Made to Stick (محسوس/بسيط/غير متوقع)، StoryBrand (المشاهد البطل).

## قوانين
1. **المشكلة قبل الحل، والمحسوس قبل المجرد:** مثال من جيب المشاهد
   قبل أي تعريف. المصطلح ييجي بعد معناه: «صندوق بيشيل التطبيق
   بكل حاجته... اسمه كونتينر».
2. **جملة = فكرة = صورة.** لو الجملة محتاجة صورتين، اقسمها.
   رقم واحد في الجملة، واسم واحد جديد في البيت.
3. **فعل نشط وفاعل واضح:** «اللجنة توافق» مش «يتم الاعتماد».
   ممنوع مبني للمجهول إلا لو الفاعل مجهول فعلًا.
4. **اقطع بلا رحمة:** كل كلمة ما بتزودش معنى/إيقاع/إحساس تتشال.
   مسودة تانية أقصر 15% على الأقل من الأولى.
5. **اكتب للأذن المصرية:** اقرأ بصوت عالٍ؛ التعثر = إعادة كتابة.
   كلمات منطوقة (عايز/كده/دلوقتي)، تشكيل انتقائي (Skill 13).
6. **عنوان كل بيت = خلاصته:** لو شلت الكلام وسيبت العناوين،
   القصة تتفهم.
7. **دليل قبل ادعاء:** رقم بمصدر/مثال حقيقي/اعتراف بحد قبل أي
   «الأفضل/الأسرع». الادعاء بلا دليل يتشال أو يتحول لسؤال.
8. **إيقاع متنوع:** جملة طويلة شارحة، بعدها قصيرة حاسمة. كده.
   الرتابة تقتل حتى لو المحتوى صح.
9. **خاتمة ترجع للفتحة (Callback):** نفس الشخص/السؤال، بس المعنى
   اتغير. جملة أخيرة ≤8 كلمات قابلة للاقتباس.
10. **اختبار إعادة الحكي:** شخص خارجي يسمع مرة واحدة ويعيد الفكرة
    في جملة. فشل = المشكلة في الكتابة مش في السامع.

## QC
- [ ] قراءة بصوت عالٍ بلا تعثر؟ مسودة أقصر 15%؟
- [ ] كل مصطلح اتشرح قبل اسمه؟ كل ادعاء له دليل؟
- [ ] اختبار إعادة الحكي ناجح؟

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **19-writing-clarity-voice** — Better explainer writing from existing repos/skills — problem-first, concrete before abstract, one idea per sentence, spoken Egyptian, cut ruthlessly, read-aloud gate.
- **Candidates:** generate diverse voice/audio candidates differing by performer/voice, emotion direction, pace, pause map, music/SFX, and mix; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** intelligibility 30, emotion fit 25, dialect/pronunciation 20, rhythm 15, mix/loudness 10.
- **Hard gates:** Egyptian dialect where required; no meaning-changing pronunciation error; gender/character match; no music unless ordered/appropriate.
- **Evidence:** hardest-line audition, transcribe-back, loudness/true-peak, first-3s and closing listen; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** check voice against picture beats, captions, emotion arc, and ending; then run the repo final-whole climb before ship/publish.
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
