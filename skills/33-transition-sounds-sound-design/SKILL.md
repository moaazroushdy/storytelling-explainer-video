# 33 — Transition Sounds & Sound Design — أصوات الترانزيشن وتصميم الصوت

Owner order 2026-12-17: «اصوات الترانزيشن مثلا فى الفيديو عايزك تعمل
مهارة ليه ولو فيه مطر مثلا وهكذا». Sound is a storytelling layer, not
decoration: what the eye sees, the ear must believe.

## Taxonomy
- **Transition SFX:** whoosh/swipe (scene travel, direction matches
  camera), pop (element/card arrival), ding/chime (correct/idea),
  riser (tension before reveal), impact/boom (stakes, sparingly),
  page turn (chapter), sparkle (magic/value), record-scratch (wrong
  way, comedy only), silence drop (before verdict/close).
- **Ambience beds per scene:** rain, café murmur, street/city, office
  hum, wind, birds/garden, market, night crickets, classroom. Bed
  changes when place changes; crossfade 0.5–1s, never hard-cut beds.
- **Weather/elements synced to visuals:** rain visible = rain audible
  (intensity follows visual density), thunder lands on/just after
  flash, wind rises with leaves/cloth motion, water splash on entry,
  fire crackle near flame. Mismatch = QC fail.
- **Foley for character actions:** footsteps on walk/run (surface
  matched), handshake cloth, typing, phone buzz/ring, paper, money
  count, door, chair. Action without its sound feels weightless.
- **UI/diagram sounds:** counter ticks, bar fill sweep, checkmark
  ding, error buzz (soft, never harsh), coin/value chime.

## Rules
1. **SFX event ledger per scene** (with Skill 12 event ledger): every
   visual event ≤2s declares sound or deliberate silence. Transition
   sound starts ~2–4 frames before/at the visual cut, ends with the
   landing; whoosh direction = camera/element direction.
2. **Voice is king:** SFX/ambience/music duck under narration
   (sidechain or manual −10 to −14 dB under voice), no SFX masking
   consonants; music only when ordered/appropriate, no-music default
   for golden-voice pieces (owner ledger #2).
3. **Silence is design:** 0.3–0.5s silence before verdict, reveal, or
   emotional turn; captions also pause (ledger #9).
4. **Loudness:** master −16 LUFS integrated (Shorts −14 acceptable),
   true peak ≤ −1 dBTP; SFX peaks below voice peaks except designed
   impact; no clipping, no pumping.
5. **Sources:** CC0/licensed only, provenance ledger per asset
   (source, license, file) — Skill 29 rights rule; never rip audio
   from other videos. Generated SFX documented as generated.
6. **Consistency:** one sound palette per series (same whoosh/pop/ding
   family), volume grammar stable across episodes; new sound = new
   meaning, introduced with its visual.
7. **Anti-cheese:** no cartoon boings in serious beats, no whoosh on
   every cut (max ~1 transition SFX per scene change, accents on
   arrivals), rain/ambience never louder than dialogue intelligibility.

## QC gate (pipeline §8)
- [ ] SFX ledger exists, every scene covered or silence declared
- [ ] Weather/ambience matches visible place and intensity
- [ ] Transitions synced to cuts/beats, direction correct
- [ ] Voice intelligible over beds (listen phone speaker + headphones)
- [ ] Loudness measured, peaks clean, provenance recorded

## Scene sound recipes (start points, adjust to picture)
| Scene | Bed | Accents | Notes |
|---|---|---|---|
| Rain / sad street | rain loop, distant traffic | thunder after flash, wet footsteps, umbrella pop | rain intensity tracks visual density; duck −12dB under voice |
| Sunny café | café murmur, cups | chair, spoon, door bell | warmth; no intelligible background speech |
| Office / sales call | soft room tone | phone buzz, keyboard, paper, chair | call voice slightly band-limited vs narrator |
| Market / street Egypt | street ambience, distant horns | footsteps, bag rustle | keep horns rare, never startle |
| Garden / morning | birds, light wind | leaves, footsteps grass | hope/relief beats |
| Night / reflection | crickets, low wind | breath, page turn | silence drops before verdict |
| Diagram / numbers | none or soft hum | counter ticks, bar sweep, check ding | one accent per data event, ticks stop on landing |
| Chapter transition | bed crossfade 0.5–1s | page turn or soft whoosh | direction matches camera travel |
| Objection / tension | bed thins out | low riser, then silence 0.3s | firmness, never horror sting |
| Agreement / close | warm bed returns | handshake cloth, soft chime, confetti pop | relief exhale from Skill 34 lands here |

## Mix workflow
1. Lay voice first, timed to picture. 2. Beds per scene, crossfaded.
3. Foley/accents from SFX ledger on visual frames. 4. Duck beds/SFX
under voice (sidechain or keyframed −10 to −14 dB). 5. Master
−16 LUFS, TP ≤ −1 dBTP, check phone speaker: voice first, rain/
ambience felt not competing. 6. Provenance ledger updated same commit.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **33 — Transition Sounds & Sound Design — أصوات الترانزيشن وتصميم الصوت** — 33 — Transition Sounds & Sound Design — أصوات الترانزيشن وتصميم الصوت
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
