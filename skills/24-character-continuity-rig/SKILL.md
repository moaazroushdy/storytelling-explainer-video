---
name: 24-character-continuity-rig
description: استمرارية شخصية ورig وانفعالات ممثلة عبر المشاهد بلا قفز هوية.
---
# 24 — Character Continuity & Rig
من أنماط ClaudeAnimationBase وcartoon-shorts-kit وstickman skills وBlender rigs.
## Character Bible قبل أول مشهد
سيلويت، نسب، وجه، شعر/لبس، لوحة ألوان، 8 انفعالات، 4 أوضاع جسم،
مشية، إيماءة توقيع، وممنوعات هوية. صورة مرجع واحدة معتمدة.
## Rig
عظام/مفاصل معلنة، IK للقدم واليد، قدم مزروعة، squash/stretch بحد،
anticipation قبل الحركة، follow-through بعدها، وboil خفيف للرسم اليدوي.
## استمرارية
نفس الوجه واللبس والمقياس واتجاه الضوء عبر القطع؛ أي تغيير مقصود
يُعلن بصريًا. بروب له مالك ومكان؛ لا يختفي/يظهر بلا سبب.
## انفعال
يُمثَّل بثلاث مراحل (يدخل/يبلغ/يهدأ) لا قفزة وجه. العين تقود،
الجسم يؤكد، الصوت يزامن الكلمة لا كل حرف إلا lip-sync مقصود.
## QC
Contact sheet لكل مشهد، مقارنة وجه/لبس، فحص قدم منزلقة ويد مخترقة،
واختبار صامت: الانفعال يفهم بلا صوت.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **24-character-continuity-rig** — استمرارية شخصية ورig وانفعالات ممثلة عبر المشاهد بلا قفز هوية.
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
