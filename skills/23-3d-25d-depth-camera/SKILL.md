---
name: 23-3d-25d-depth-camera
description: عمق 2.5D/3D وكاميرا سينمائية للشرح — طبقات، parallax، إضاءة، و2D داخل 3D.
---
# 23 — 3D / 2.5D Depth & Camera
من أنماط كتالوج awesome-claude-video-skills (banana3-25d-parallax،
vork، cinematic-3d-video، cartoon-shorts-kit، Blender skills) — جوهر بكلماتنا.
## اختيار العمق
- 2D مسطح: بيانات/أيقونات سريعة. 2.5D: صورة/مشهد بطبقات RGBA وparallax.
  3D حقيقي: مكان يُستكشف، منتج، شخصية في ديكور، كاميرا تسافر.
- لا 3D للزينة: كل بعد ثالث يشرح علاقة (داخل/حول/فوق/عبر).
## قوانين
1. خمس طبقات عمق على الأقل: خلفية، ديكور، بطل، أمامية، واجهة نص.
2. سرعات parallax مختلفة مقاسة؛ الأمامية أسرع، النص ثابت لا يهتز.
3. كاميرا: هدف واحد لكل حركة (اكشف/اتبع/اقترب/انسحب)، easing واحد،
   لا اهتزاز بلا سبب، وخط نظر الشخصية يقود الـpan.
4. إضاءة: مصدر واحد معلن، ظل اتجاهي ثابت، بطل أفتح/أدفأ من الخلفية.
5. 2D داخل 3D: سيلويت واضح، قدم مزروعة على الأرض، ظل تماس،
   مقياس ثابت عند الاقتراب، بروب يمسك ويتحرك مع اليد.
6. أصول CC0/مرخصة فقط مع سجل مصدر؛ موديل بلا ترخيص = لا استخدام.
## QC
شريط حركة، فحص انزلاق قدم/اختراق طبقات/قص نص، grayscale للعمق،
ووقت رندر مسجل. أي مشهد 3D ثابت >2s = FAIL مثل 09.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **23-3d-25d-depth-camera** — عمق 2.5D/3D وكاميرا سينمائية للشرح — طبقات، parallax، إضاءة، و2D داخل 3D.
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
