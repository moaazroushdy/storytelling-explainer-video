---
name: 20-modern-illustration-characters
description: Modern flat illustration, icons and characters for explainer video — shape language, silhouette test, Flat 2.0 depth, one stroke/shadow rule, character sheet, expressive acting.
---
# رسومات وشخصيات حديثة — Modern Illustration

## الزتونة
الحديث مش تفاصيل أكتر؛ الحديث = شكل يقرأ في ثانية على موبايل.
Flat 2.0: أشكال مسطحة + ظل/عمق خفيف واحد + مساحة سلبية شغالة.

## قوانين
1. **Silhouette Test:** كل شخصية/أيقونة تتعرف كظل أسود صِرف.
   فشل = بسّط الشكل قبل إضافة أي تفصيلة.
2. **لغة أشكال:** دائرة=ودود/آمن، مثلث=خطر/حركة، مستطيل مدوّر=
   استقرار/تقنية. الشكل يقول الإحساس قبل الكلام.
3. **بناء من بدائيات:** دائرة+مستطيل مدوّر+قوس. تفصيلة واحدة
   مميزة لكل شخصية (قبعة/نضارة/شعر) — بصمة تتكرر.
4. **قاعدة واحدة:** سمك خط واحد، ظل واحد (قصير ناعم أو لا ظل)،
   نصف قطر زوايا واحد. الخلط هو اللي بيبان «رخيص».
5. **لوحة محدودة:** 5 ألوان من Skill 17؛ لون بطل للشخصية الرئيسية
   ثابت طول الفيديو.
6. **مساحة سلبية:** الفراغ جزء من الرسم؛ مشهد مزدحم = فكرة ضايعة.
   عنصر بطل واحد + داعم واحد في الفريم.
7. **أيقونات بأحجامها:** أيقونة 32px شكل واحد بلا تفاصيل داخلية؛
   spot illustration أكبر = 3-6 أشكال. اختبر بالتصغير دائمًا.
8. **Character Sheet قبل الرندر:** وش/جانب، 6 انفعالات، ألوان،
   نسب (رأس كبير نسبيًا للود)، إيدين بسيطة معبرة.
9. **تمثيل لا قفز:** انفعال يتبني (anticipation→فعل→reaction)،
   squash/stretch خفيف، عين تبص لهدف الحركة قبل الجسم.
10. **اتساق عائلة:** كل العناصر من نفس العائلة البصرية؛ ممنوع
    أيقونة واقعية جنب شخصية كرتونية في نفس المشهد.

## QC
- [ ] Silhouette + تصغير 168px ناجحين؟
- [ ] خط/ظل/زوايا موحدة؟ بصمة شخصية ثابتة؟
- [ ] فريم واحد = بطل واحد؟ انفعالات ممثلة لا قافزة؟

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **20-modern-illustration-characters** — Modern flat illustration, icons and characters for explainer video — shape language, silhouette test, Flat 2.0 depth, one stroke/shadow rule, character sheet, expressive acting.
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

## First-Time-Right Art (owner order 2026-12-19)
Mandatory before any art/visual production in this repo: read and apply
`docs/FIRST_TIME_RIGHT_ART.md` — style bible + proof frame, 5–8 art-direction
candidates screened to beam 3, blind pairwise finalists, beauty rubric
avg>=8/no axis<7, Docker-terminal golden anchor, no full render/build before
proof frame passes, predicted-vs-owner-verdict ledger. Openings: 5–8 candidates,
muted first-2s topic+stakes+open question. Every transition declares intentional
SFX or deliberate silence with reason in the SFX ledger; QC fails missing declarations.
