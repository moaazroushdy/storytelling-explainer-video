---
name: 17-delightful-professional-color
description: Professional delightful color system for explainer video — HSL thinking, 60-30-10, harmony, warm/cool depth, semantic roles, measured contrast, color script per story beat.
---
# ألوان احترافية لذيذة — Delightful Professional Color

## الزتونة
البهجة مش تشبع عالي في كل حتة. البهجة = خلفية هادية فاتحة، بطل واحد مشبع،
داعم واحد، وحبر غامق. فكر HSL مش Hex: Hue للهوية، Saturation للطاقة،
Lightness للتباين والعمق. القيمة (فاتح/غامق) هي اللي بتخلي المشهد يقرأ،
مش اللون لوحده.

## قوانين
1. **60-30-10:** 60% خلفية/محايد دافي، 30% لون داعم/مسرح، 10% لون بطل
   مشبع للتوكن والرقم واللحظة المهمة. لو البطل زاد عن 10% بيبطل بطل.
2. **هارموني واحدة لكل فيديو:** Split-complementary افتراضيًا (بطل + جاري
   المكمل) = طاقة من غير خناقة. Analogous للهدوء، Triadic للعب الأطفال/الفرح.
   ممنوع تبديل الهارموني كل مشهد.
3. **دافي يقرب، بارد يبعد:** البطل/الخطر/الإنسان دافي (برتقالي/مرجاني/دهبي)،
   الخلفية/التقنية/المسافة باردة (سماوي/فيروزي/نيلي فاتح). العمق بالحرارة
   قبل الظل.
4. **كل لون له وظيفة ثابتة طول الفيديو:** مشكلة=مرجاني، نجاح=أخضر،
   بيانات/تدفق=فيروزي، ذكاء=بنفسجي، بطل/قيمة=دهبي. ممنوع نفس اللون
   يعني حاجتين عكس بعض.
5. **Color Script:** قبل الرندر، شريط ألوان لكل بيت: مشكلة باردة باهتة
   نسبيًا ← فضول سماوي ← آلية فيروزية ← ذروة دافية مشبعة ← خاتمة
   دهبية. المشاهد يحس التقدم قبل ما يفهمه.
6. **تشبع بجرعات:** خلفية S 15-35%، داعم 45-65%، بطل 75-95%.
   كل حاجة 100% = صريخ بصري وتعب عين.
7. **تباين مقاس:** نص ≥4.5:1، عنوان/رقم ≥3:1، أيقونة ذات معنى ≥3:1.
   ألوان البطل الفاتحة تعبئة فقط؛ للنص النسخة الغامقة من نفس الهوية (Skill 14).
8. **اختبارين قبل التسليم:** Grayscale (المشهد يقرأ بقيم فاتح/غامق؟)
   وThumbnail 168px (البطل يتشاف؟). فشل أي واحد = تعديل قيمة/حجم مش إضافة لون.
9. **ظل واحد، نور واحد:** ظل ناعم قصير تحت العناصر أو بلا ظل؛ ممنوع
   خلط ظلال. تدرج من اللون لأفتح منه فقط.
10. **معنى مش باللون وحده:** لون + أيقونة/شكل/كلمة (صح/X/سهم) دائمًا.

## لوحات جاهزة (ابدأ منها، عدّل بالهوية)
- **تقني مبهج:** خلفية #EAF6FF، داعم #BFE3FF، بطل #FF8A3D، فيروزي #06B6A4، حبر #14213D.
- **دافي إنساني:** خلفية #FFF3E2، داعم #FFE0B8، بطل #FF6B5B، أخضر #2FBF71، حبر #2B2118.
- **ليل ذروة (مشهد واحد):** خلفية #0E2A47، بطل #FFB703، فيروزي #2EE6C8، نص #FFFFFF.

## QC
- [ ] 60-30-10 محترمة في كل مشهد؟ بطل واحد؟
- [ ] وظيفة كل لون ثابتة؟ Color script مكتوب؟
- [ ] تباين مقاس؟ Grayscale + 168px ناجحين؟

## Owner correction 2026-12-18 — Bright appetizing explainer + channel-grade voice (HARD GATE)
Owner rejected an explainer whose frames were all black/dark: «الألوان كلها سودة مش تفتح النفس». This overrides any dark default:
- **Explainer default is bright and appetizing (تفتح النفس):** warm cream `#FFF8EC` or sky-mist `#EAF6FF` background (60%), white/pastel cards, one saturated hero + one support colour (30/10), dark ink `#14213D` text. Saturated colours are fills/icons; text uses the deep variant of the same hue (contrast >=4.5:1, large >=3:1).
- **Black/near-black background is banned as explainer identity.** Dark is allowed only for one declared peak/night beat, never the whole video, and never `#0B0B10`-style stickman identity imported into an explainer. Stickman dark identity does not transfer to explainers.
- **Measured brightness gate before delivery:** extract a contact sheet (one frame per scene); every scene background must read light (mean frame luminance clearly light, no scene dominated by near-black), grayscale still reads, 168px thumbnail hero visible, mobile 390px readable. A dark contact sheet = FAIL, re-render, do not deliver.
- **Voice = channel-grade golden announcer:** deep warm resonant male Egyptian delivery (egyptian-golden-announcer-voice + arabic-ai-voice-pronunciation + emotional-voice-storytelling), audition hardest line, selective tashkeel, numbers as spoken words, pause before verdict, pitch falls at close, -16 LUFS, no music unless ordered. Generic/default TTS (e.g. gTTS) or a flat/female default voice is a FAIL for channel explainers when golden male was the house voice. Transcribe-back + listen first 3s, peak and close.
- Proof frame in final palette + voice audition are approved/checked before full render; colour script and voice choice are declared in the brief.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **17-delightful-professional-color** — Professional delightful color system for explainer video — HSL thinking, 60-30-10, harmony, warm/cool depth, semantic roles, measured contrast, color script per story beat.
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
