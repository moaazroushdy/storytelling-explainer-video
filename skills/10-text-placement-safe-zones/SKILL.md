---
name: 10-text-placement-safe-zones
description: Text placement and safe zones for 1920x1080 explainer videos — titles, captions and labels never clipped; exact coordinates, margins, collision rules, auto-fit, QC overlay check.
---

# Text Placement & Safe Zones — مكان الكلام والمناطق الآمنة (1920×1080)

## القانون الأول
**ممنوع أي حرف يتقصّ أو يلمس حافة الشاشة.** عنوان مقصوص أو كابشن نازل
تحت أو ليبل لازق في الحافة = FAIL فوري مهما كان باقي الفيديو حلو.
كل نص له منطقة (zone) بإحداثيات ثابتة، وكل عنصر يُقاس قبل الرندر،
مش بعد ما المشاهد يشوف الغلطة.

## شبكة الإحداثيات (1920×1080، الأصل أعلى-شمال)
- **الهامش الآمن العام (safe margin): 96px** من كل حافة (5% من العرض).
  المنطقة الآمنة للمحتوى: `x: 96–1824` ، `y: 64–1016`.
- **منطقة العنوان (Title Zone):** `x: 96–1824` ، `y: 56–216`.
  العنوان الرئيسي محاذاة وسط أو يمين (RTL) داخلها، سطر أو سطرين كحد
  أقصى، وارتفاع السطر ≥ 1.25× حجم الخط. ممنوع العنوان ينزل تحت y=216
  (دي منطقة المسرح) أو يطلع فوق y=56.
- **منطقة المسرح (Stage Zone):** `x: 96–1824` ، `y: 232–856`.
  كل العناصر والليبلز والأيقونات هنا. الليبل ملتصق بعنصره لكن داخل
  المسرح دائمًا؛ لو العنصر قريب من الحافة، الليبل يتحرك للداخل
  (flip) بدل ما يخرج بره.
- **منطقة الكابشن (Caption Zone):** `x: 240–1680` (هامش جانبي أوسع
  240px)، `y: 880–1016`. سطرين كحد أقصى، كل سطر ≤ 42 حرف عربي
  تقريبًا، وخلفية شبه شفافة (scrim) بعرض النص + padding ‏24px أفقي
  و12px رأسي. الكابشن ما يغطيش عنصرًا فاعلًا: لو التوكن نازل تحت
  y=856، الكاميرا أو المسرح يترفع، مش الكابشن يتحرك.
- **شريط الأرقام/الشارات (Badge strip):** أعلى-شمال أو أعلى-يمين
  داخل الهامش: `x: 96–560` أو `x: 1360–1824` ، `y: 56–150`، بشرط
  ما يصطدمش بالعنوان (لو العنوان وسطي وطويل، الشارة تنزل للمسرح).
- **مناطق ممنوعة:** شريط سفلي y>1016 (أزرار/شريط تقدم المنصة)،
  وأركان 96×64 الأربعة، وأي نص فوق وجه شخصية أو فوق توكن متحرك.

## أحجام الخط الدنيا (على 1080p، تُقرأ على موبايل)
- عنوان رئيسي: 64–88px Bold. عنوان فرعي: 40–48px.
- ليبل عنصر: 32–40px SemiBold. ليبل صغير/وحدة: ≥28px — أقل من كده
  يتشال أو يكبر العنصر، ممنوع خط 20px «عشان يكفي».
- كابشن: 40–44px، ارتفاع سطر 1.3.
- رقم بطل (count-up): 72–120px.

## قواعد التصادم (Label Collision Rules)
1. **صفر تداخل** بين أي صندوقين نصيين (bounding boxes)؛ حد أدنى
   للفجوة بين الليبلز المتجاورة: 16px أفقي و12px رأسي.
2. الليبل ما يغطيش عنصره ولا سهم/مسار التوكن؛ لو المكان ضيق:
   خط قائد (leader line) قصير من الليبل للعنصر، والليبل في أقرب
   فراغ داخل المسرح.
3. ليبلز عربية RTL: المحاذاة يمين داخل صندوقها، والأرقام/الإنجليزي
   داخل الجملة تتعزل (bidi isolate) عشان الترتيب ما يبوظش.
4. عند دخول عناصر جديدة (stagger)، تُحجز أماكن الليبلز من أول
   فريم في الستوري بورد — ممنوع ليبل يقفز أو يزحزح ليبل تاني
   أثناء المشهد.
5. الأسهم والخطوط تمر خلف الليبلز (z-order: مسرح ← مسارات ←
   عناصر ← ليبلز ← عنوان ← كابشن).

## Auto-Fit / Shrink (قبل أي قصّ)
ترتيب الإصلاح الإلزامي لما النص ما يكفيش:
1. **اختصر النص** (كلمة أقل، مش خط أصغر): العنوان ≤ 7 كلمات،
   الليبل ≤ 3 كلمات.
2. **لفّ على سطرين** داخل نفس المنطقة (لو المنطقة تسمح).
3. **صغّر الخط بخطوات 4px** لحد الحد الأدنى للمنطقة فوق — وتحت
   الحد الأدنى ممنوع، ارجع لخطوة 1.
4. **وسّع الصندوق** داخل المنطقة الآمنة (مش براها أبدًا).
5. قياس فعلي قبل الرندر: عرض النص يُقاس بمحرك الخط نفسه
   (canvas measureText / PIL textlength) + padding، ولو العرض
   > عرض المنطقة يتنفذ السلم ده تلقائيًا. **ممنوع `overflow:hidden`
   كحل** — القصّ الصامت هو الغلطة نفسها.

## QC Overlay Check (بوابة، مش اقتراح)
قبل التسليم، رندر فريم ممثل من كل مشهد + طبقة overlay فيها حدود
المناطق (عنوان/مسرح/كابشن/هامش) وافحص بصريًا:
```bash
# فريم + رسم حدود المناطق (ffmpeg drawbox)
ffmpeg -ss <t> -i in.mp4 -frames:v 1 \
 -vf "drawbox=x=96:y=64:w=1728:h=952:color=red@0.8:t=3,\
drawbox=x=96:y=56:w=1728:h=160:color=yellow@0.8:t=3,\
drawbox=x=240:y=880:w=1440:h=136:color=cyan@0.8:t=3" \
 overlay-<scene>.png
```
- أي نص يعبر خط أحمر/أصفر/سماوي = FAIL، يتصلح ويتعاد الفحص.
- افحص كمان أطول كابشن وأطول عنوان في الفيديو كله (مش أول مشهد بس).
- نسخة 9:16 أو قصّ موبايل: المناطق تتقاس من جديد على أبعادها،
  ممنوع إعادة استخدام إحداثيات 16:9 بالقياس الأعمى.

## أخطاء قاتلة (اتعلمت بالرفض)
- عنوان يلمس الحافة أو نصفه مقصوص في أول فريم.
- كابشن سطرين نازل تحت الشاشة أو مغطي التوكن.
- ليبلز متداخلة فوق بعض في مخطط مزدحم.
- خط صغير «عشان يكفي» بدل اختصار الكلام.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **10-text-placement-safe-zones** — Text placement and safe zones for 1920x1080 explainer videos — titles, captions and labels never clipped; exact coordinates, margins, collision rules, auto-fit, QC overlay check.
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
