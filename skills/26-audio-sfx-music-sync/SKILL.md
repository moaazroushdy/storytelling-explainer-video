---
name: 26-audio-sfx-music-sync
description: صوت وSFX وموسيقى متزامنة بالكلمة والبيت، مع حقوق وقياس.
---
# 26 — Audio / SFX / Music Sync
من music-MV وCC0 audio وbeat-sync وlyric kits.
## طبقات
حوار أولًا، SFX يشرح فعلًا، موسيقى تحمل شعورًا لا تزاحم الكلام.
كل SFX له سبب بصري وتوقيت على الكلمة/الحدث، لا زينة عشوائية.
## مزامنة
Word timing من الصوت الفعلي؛ beat grid للموسيقى؛ قطع على بيت أو
نية درامية، لا metronome أعمى. كلمات أغنية حرف-بحرف عند MV فقط.
## حقوق
CC0/مرخص بسجل مصدر؛ صوت شخص لا يستنسخ بلا إذن؛ AI voice يعلن.
## قياس
-16 LUFS تقريبًا للشرح، true peak آمن، حوار واضح على موبايل،
فحص أول 3 ثواني وخاتمة، وtranscribe-back للعربي.
## QC
صامت يفهم بصريًا، وصوتيًا بلا صورة يفهم؛ أي SFX يغطي كلمة = FAIL.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **26-audio-sfx-music-sync** — صوت وSFX وموسيقى متزامنة بالكلمة والبيت، مع حقوق وقياس.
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

## First-Time-Right Art (owner order 2026-12-19)
Mandatory before any art/visual production in this repo: read and apply
`docs/FIRST_TIME_RIGHT_ART.md` — style bible + proof frame, 5–8 art-direction
candidates screened to beam 3, blind pairwise finalists, beauty rubric
avg>=8/no axis<7, Docker-terminal golden anchor, no full render/build before
proof frame passes, predicted-vs-owner-verdict ledger. Openings: 5–8 candidates,
muted first-2s topic+stakes+open question. Every transition declares intentional
SFX or deliberate silence with reason in the SFX ledger; QC fails missing declarations.
