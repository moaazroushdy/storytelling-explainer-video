---
name: 14-bright-color-font-system
description: Brighter cheerful color and font system for explainer videos — palette hex values with measured contrast ratios, font pairing and sizes for Arabic RTL at 1920x1080.
---

# Bright Color & Font System — ألوان مبهجة وخطوط واضحة

## القانون الأول
**الشرح مبهج مش كئيب.** خلفية فاتحة دافية أو سماوية، ألوان مشبعة
فرحانة للعناصر، وحبر غامق للنص. الأسود الصِرف والرمادي الباهت
ممنوعين كخلفية افتراضية — الداكن اختيار مقصود لمشهد واحد (ذروة/
ليل) مش هوية الفيديو كله. كل لون له دور، وكل نص له نسبة تباين
مقاسة (WCAG) مش انطباع.

## اللوحة (Hex + الدور)
### خلفيات فاتحة (الافتراضي)
| الاسم | Hex | الاستخدام |
|---|---|---|
| Cream كريمي | `#FFF8EC` | خلفية رئيسية دافية |
| Sky Mist سماوي | `#EAF6FF` | خلفية بديلة/مشاهد تقنية |
| White | `#FFFFFF` | كروت فوق الخلفية |
| Dark Navy | `#0E2A47` | مشهد ذروة/ليل فقط، أو شريط عنوان |
### حبر النص
| Ink | `#14213D` | نص رئيسي على الفاتح (تباين 15.1:1 على الكريمي) |
| Ink Soft | `#33415C` | نص ثانوي (9.7:1) |
### ألوان مبهجة (تعبئة أشكال/أيقونات/أسهم — Skill 11)
| Sun شمس | `#FFB703` | انتباه/بطل/عملة |
| Coral مرجاني | `#FF6B5B` | مشكلة/حرارة/تنبيه ودود |
| Teal فيروزي | `#06B6A4` | نجاح/تدفق/بيانات |
| Sky أزرق | `#2196F3` | تقنية/روابط/سفر |
| Violet بنفسجي | `#7C5CFF` | ذكاء/سحر/تمييز |
| Green أخضر | `#2FBF71` | صح/نمو/اعتماد |
| Pink وردي | `#FF5D8F` | لمسة فرح/شخصية |
### نسخ غامقة للنص على الفاتح (نفس الهوية، تباين ≥4.5:1)
| Amber Deep | `#9A5B00` | 5.1:1 على الكريمي |
| Coral Deep | `#C22E1F` | 5.4:1 |
| Teal Deep | `#04786B` | 5.1:1 |
| Sky Deep | `#0B5FA5` | 6.2:1 |
| Violet Deep | `#5B3DF0` | 5.9:1 |
| Green Deep | `#177245` | 5.6:1 |

## قواعد التباين (مقاسة، لا تُخترع)
- نص عادي (<40px): تباين ≥ **4.5:1**. نص كبير/عنوان/رقم بطل:
  ≥ **3:1**. أيقونة/شكل له معنى: ≥ 3:1 ضد خلفيته.
- الألوان المبهجة الفاتحة (Sun/Coral/Teal/Green/Pink) على الكريمي
  تباينها 1.7–2.8:1 — **تعبئة وأشكال بس، ممنوعة كنص** على الفاتح.
  للنص استخدم النسخة الغامقة من نفس اللون.
- على Dark Navy تنعكس القاعدة: المبهجة تبقى نصًا ممتازًا
  (Sun ‏8.4:1، Green ‏6.1:1، Teal ‏5.7:1، Coral ‏5.2:1،
  Pink ‏5.0:1، Sky ‏4.7:1) والأبيض 14.6:1.
- حالة العنصر باللون + شكل/أيقونة معًا (أخضر+صح، أحمر+X) —
  ممنوع المعنى باللون وحده (عمى ألوان + شاشات باهتة).
- مشهد واحد: خلفية واحدة + لون بطل واحد + لون داعم واحد + حبر.
  قوس قزح كامل في كل مشهد = ضوضاء، مش بهجة.
- تدرجات: من لون اللوحة لأفتح منه (خلط مع أبيض 70%)، ممنوع
  تدرج بين لونين متصارعين (أحمر→أخضر).

## نظام الخطوط (عربي RTL + لاتيني)
### الاقتران الافتراضي (مجاني، مفتوح)
- **عناوين وأرقام بطلة:** «Cairo» ExtraBold/Black أو «Rubik»
  Bold — هندسي ودود يناسب البهجة. لاتيني مرافق: Rubik نفسه.
- **نص وليبلز وكابشن:** «IBM Plex Sans Arabic» Regular/SemiBold
  أو «Cairo» Regular — وضوح عالي على الموبايل.
- بدائل مقبولة: «Tajawal»، «Almarai» (رسمي أكتر). ممنوع خطوط
  زخرفية/ديوانية في الشرح، وممنوع أكثر من عائلتين في الفيديو.
- الأرقام: غربية (123) في الشرح التقني، بخط tabular لو متاح
  عشان العدّ ما يهزش العرض.
### الأحجام (1920×1080 — تتوافق مع Skill 10)
| العنصر | الحجم | الوزن |
|---|---|---|
| عنوان رئيسي | 64–88px | ExtraBold |
| عنوان فرعي | 40–48px | Bold |
| رقم بطل | 72–120px | Black |
| ليبل عنصر | 32–40px | SemiBold |
| كابشن | 40–44px | SemiBold على scrim |
| نص ثانوي/وحدة | ≥28px | Regular |
- ارتفاع سطر العربي ≥1.3 (التشكيل والنقط محتاجة هوا)، وتباعد
  حروف صفر — **ممنوع letter-spacing على العربي** (بيفك الاتصال).
- ظل نص خفيف واحد بس عند الحاجة فوق صورة؛ على خلفية فاتحة
  ممنوع ظل — التباين يكفي.
- اختبار الموبايل: صغّر الفريم لـ390px عرض؛ العنوان والليبل
  والكابشن لازم يتقروا من غير زوم.

## QC اللون والخط
1. كل نص في فريم ممثل: تباينه محسوب ومكتوب (≥4.5 أو ≥3 للكبير).
2. مفيش نص بلون مبهج فاتح على خلفية فاتحة.
3. عائلتا خط كحد أقصى، أحجام داخل الجدول، عربي متصل بلا تفكيك.
4. لوحة المشهد: خلفية + بطل + داعم + حبر — لا رابع صارخ.

## Owner correction 2026-12-18 — Bright appetizing explainer + channel-grade voice (HARD GATE)
Owner rejected an explainer whose frames were all black/dark: «الألوان كلها سودة مش تفتح النفس». This overrides any dark default:
- **Explainer default is bright and appetizing (تفتح النفس):** warm cream `#FFF8EC` or sky-mist `#EAF6FF` background (60%), white/pastel cards, one saturated hero + one support colour (30/10), dark ink `#14213D` text. Saturated colours are fills/icons; text uses the deep variant of the same hue (contrast >=4.5:1, large >=3:1).
- **Black/near-black background is banned as explainer identity.** Dark is allowed only for one declared peak/night beat, never the whole video, and never `#0B0B10`-style stickman identity imported into an explainer. Stickman dark identity does not transfer to explainers.
- **Measured brightness gate before delivery:** extract a contact sheet (one frame per scene); every scene background must read light (mean frame luminance clearly light, no scene dominated by near-black), grayscale still reads, 168px thumbnail hero visible, mobile 390px readable. A dark contact sheet = FAIL, re-render, do not deliver.
- **Voice = channel-grade golden announcer:** deep warm resonant male Egyptian delivery (egyptian-golden-announcer-voice + arabic-ai-voice-pronunciation + emotional-voice-storytelling), audition hardest line, selective tashkeel, numbers as spoken words, pause before verdict, pitch falls at close, -16 LUFS, no music unless ordered. Generic/default TTS (e.g. gTTS) or a flat/female default voice is a FAIL for channel explainers when golden male was the house voice. Transcribe-back + listen first 3s, peak and close.
- Proof frame in final palette + voice audition are approved/checked before full render; colour script and voice choice are declared in the brief.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **14-bright-color-font-system** — Brighter cheerful color and font system for explainer videos — palette hex values with measured contrast ratios, font pairing and sizes for Arabic RTL at 1920x1080.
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
