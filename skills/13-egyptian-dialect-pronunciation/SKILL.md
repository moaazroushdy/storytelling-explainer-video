---
name: 13-egyptian-dialect-pronunciation
description: Egyptian dialect pronunciation for explainer voice-over — dialect lexicon, selective tashkeel rules, English tech-term transliteration, transcribe-back gate. Extends skill 05.
---

# Egyptian Dialect Pronunciation — نطق اللهجة المصرية (امتداد Skill 05)

Skill 05 حطّت الأساس (نصين، تشكيل انتقائي، سلم إصلاح). دي الطبقة
المصرية: الكلام يطلع **مصري طبيعي زي ما الناس بتتكلم**، مش فصحى
مكسّرة ولا عامية مكتوبة غلط تخلي الـTTS ينطقها فصحى.

## قانون اللهجة
- اكتب كما يُنطق في القاهرة: الجيم مصرية (g)، القاف همزة في
  الكلام اليومي (قال→آل في الحوار، لكن «القاهرة/القانون» تفضل
  بقافها لو السياق رسمي)، الثاء/الذال تاء/دال في الكلمات اليومية
  (تلاتة، ده، كده).
- ممنوع خلط فصحى وعامية في نفس الجملة من غير قصد (مش: «سوف يقوم
  النظام بمعالجة الطلب عشان كده») — اختار سجل واحد: مصري مثقف
  بسيط، وهو سجل الشرح الافتراضي.

## معجم اللهجة (اكتبها كده في voice.txt)
| اكتب | لا تكتب | ملحوظة نطق |
|---|---|---|
| عايز / عايزة / عايزين | أريد / يريد | عايز = ʕāyiz |
| كده | هكذا / كذا | كِده |
| دلوقتي | الآن | دِلْوَقتي — تشكيل أول مرة لو اتنطقت غلط |
| بيشتغل / اشتغل | يعمل | الباء المضارع المصري إلزامية |
| بيحصل / حصل | يحدث | |
| عشان | لأن / من أجل | عَشان |
| ليه؟ / إزاي؟ / إيه؟ / مين؟ / فين؟ | لماذا/كيف/ماذا | همزة قطع واضحة |
| ده / دي / دول | هذا/هذه/هؤلاء | |
| كمان | أيضًا | |
| بس | لكن/فقط | حسب المعنى |
| أوي | جدًا | قوي في الكابشن، أوي في الصوت |
| شوية | قليلًا | |
| بسرعة / على طول | فورًا | على طول = مباشرة |
| هيحصل / هيشتغل | سوف يحدث | هـ المستقبل، مش سوف |
| مش هيقدر / ما يقدرش | لن يستطيع | نفي مصري: ما…ش |
| لسه | ما زال | لِسّه بشدة |
| خلاص | انتهى | |
| طب / طيب | حسنًا | |
| يعني | أيْ | كلمة ربط الشرح الأولى |
| مثلًا / زي ما | على سبيل المثال | |
| واحد / اتنين / تلاتة / أربعة… عشرة | واحد/اثنان/ثلاثة | أرقام مصرية منطوقة |
| مية / متين / ألف / مليون | مائة/مائتان | |
| نص / ربع / تلت | نصف/ربع/ثلث | |
| جنيه | جنيهًا | «مية جنيه» مش «مائة جنيهًا» |
| يبقى / بقى | إذن/أصبح | |
| أصلًا | في الأصل | |
| المفروض | من المفترض | |
| لازم | يجب | |
| ممكن | يمكن | |
| أكيد / طبعًا | بالتأكيد | |
| جرّب / شوف / بص | حاول/انظر | أفعال أمر مصرية |
| بيبعت / بيستلم / بيخزن | يرسل/يستلم/يخزّن | باء المضارع دايمًا |

## التشكيل الانتقائي — قواعد دقيقة
التشكيل أداة إصلاح، مش زينة. شكّل بس في 4 حالات:
1. **كلمة ملتبسة المعنى:** عَلَم/عِلْم، مُقيِّم، موحّدة، البَنا.
2. **شدة تغيّر النطق:** لِسّه، جرّب، يوضّح، بيشتغل ما تحتاجش.
3. **أول نطق لاسم علم/منتج/شخص** وبعدين سيبه.
4. **كلمة فشل فيها الـTTS في transcribe-back** — شكّلها هي بس.
ممنوع: تشكيل كامل للجملة (يفرض فصحى ويقتل الإيقاع)، وتشكيل أواخر
الكلمات (إعراب) في نص مصري، وتشكيل الكابشن المقروء بنفس كثافة
الصوت (الكابشن أخف: شدة وملتبس بس).
سلم الإصلاح من Skill 05 يفضل: علامة واحدة ← تشكيل الكلمة ←
إعادة إملاء منطوق (دلوقتي←دِلوقتي) ← قاموس نطق ← إعادة صياغة.

## المصطلحات الإنجليزية التقنية
- **القاعدة:** المصطلح المشهور يتنطق زي ما المهندسين المصريين
  بيقولوه، ويتكتب في voice.txt بالإملاء اللي يخلي الـTTS يقوله
  صح، وفي الكابشن بصورته الإنجليزية الصحيحة:
  | الكابشن | voice.txt (إملاء منطوق) |
  |---|---|
  | Kafka | كافكا |
  | server | سيرفر |
  | database | داتابيز (أو «قاعدة البيانات» لو الجمهور عام) |
  | queue | كيو — أو «طابور» وده الأفضل للجمهور العام |
  | API | إيه بي آي |
  | cache | كاش |
  | deploy | ديبلوي |
  | container | كونتينر |
  | Kubernetes | كوبرنيتس |
  | latency | لاتنسي — أو «زمن الاستجابة» |
  | throughput | ثروبوت — أو «معدل المعالجة» |
- أول مرة: المصطلح + شرح مصري قصير («الكيو، يعني الطابور»)،
  وبعدين المصطلح لوحده. ممنوع 3 مصطلحات إنجليزية في جملة واحدة
  لجمهور عام.
- ممنوع ترك كلمة إنجليزية بحروف لاتينية جوه voice.txt العربي —
  الـTTS هيقراها بحروف أو يقف عندها. اللاتيني للكابشن بس،
  مع عزل bidi (Skill 10).

## بوابة Transcribe-Back (إلزامية قبل الرندر)
1. ولّد الصوت، فرّغه نصيًا (Whisper أو ما يعادله) بنفس اللهجة.
2. قارن التفريغ بـvoice.txt كلمة كلمة: **صفر أخطاء تغيّر المعنى**
   (اسم غلط، رقم غلط، نفي سقط، مصطلح اتنطق كلمة تانية).
3. أخطاء لهجة تُرفض كمان: كلمة مصرية اتنطقت فصحى (دلوقتي بقت
   «الآن» نطقًا)، أو باء مضارع سقطت، أو همزة اتبلعت.
4. الإصلاح جراحي: الكلمات الفاشلة بس بسلم Skill 05، إعادة توليد
   الجملة المتأثرة بس، وإعادة تفريغها — مش إعادة الفيديو كله.
5. سماع بشري: أول 3 ثواني + آخر جملة + كل جملة فيها رقم/اسم.
   سجّل في تقرير QC: عدد الكلمات الفاشلة قبل/بعد الإصلاح.
لا ادعاء «نطق 100%» — الضمان حلقة قياس وإصلاح موثقة.

## Owner correction 2026-12-18 — Dialect gate (physics explainer rejected)
«اللهجة مش مصرية… أنا عايز الصوت واللهجة مصرية». Fusha sentences with a few Egyptian words = FAIL. Every voice line must pass the read-aloud test: باء المضارع, عشان/كده/دلوقتي/ليه/إزاي, نفي ما…ش, spoken Egyptian numbers, selective tashkeel only, golden channel voice (never default TTS voice). Transcribe-back losing Egyptian markers = regenerate that line.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **13-egyptian-dialect-pronunciation** — Egyptian dialect pronunciation for explainer voice-over — dialect lexicon, selective tashkeel rules, English tech-term transliteration, transcribe-back gate. Extends skill 05.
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
