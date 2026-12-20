# 34 — Emotional Speech Performance — المشاعر في الكلام

Owner order 2026-12-17: «مهارة المشاعر فى الكلام اللى بيتكلم الكلام
لازم يتفاعل مع الفيديو بمشاعر حلوة معبرة». The voice is an actor in
the scene, not a reader over it. Builds on emotional-voice-storytelling
(emotion arc, voice-direction sheet) + Skills 04/05/13 (golden
Egyptian voice, pronunciation veto) — this skill adds performance
interaction with visuals.

## Emotion arc + per-line direction sheet
Script stage produces a sheet, one row per line:
`line | emotion | intensity 1-10 | pace | pitch movement | pause
before/after | emphasis word | visual event it reacts to`.
Arc shape: hook curiosity → problem tension → discovery wonder →
objection firmness → mechanism clarity → proof confidence → relief/
warmth at solution → triumphant close. Intensity peaks at reveal and
close, valleys at empathy beats; flat intensity = monotone = fail.

## Voice interacts with the video
- **React, don't narrate over:** surprise breath/ lift at the reveal
  frame, warmth softening at agreement/handshake, tension tightening
  before objection, relief exhale at solution, smile audible at joke/
  payoff. The emphasis word lands ON the visual event frame
  (beat-sync, Skill 12), pause lets the payoff land before next line.
- **Timing:** pause 0.3–0.6s before verdict/number/brand; questions
  rise and wait a beat; lists accelerate slightly then land slow on
  the last item; close falls in pitch, slower (golden announcer).
- **Egyptian emotional prosody:** dialect as spoken (عايز/كده/دلوقتي),
  selective tashkeel, one emphasis word per sentence, numbers
  separated; emotion never breaks pronunciation (veto, ledger #3).

## Casting
Gender/age/personality match the character (woman voice for woman,
man for man, ledger #8); narrator distinct from characters; no
pitch-shift faking; same cast across series (voice lock in style
bible, Skill 25).

## TTS direction method
Write direction into the prompt/text: short breaths 6–10 words,
punctuation as acting beats (… pause, ! lift, ؟ rise), emotion tags
where the engine supports them, hardest + most emotional lines
auditioned first; transcribe-back + listening QC; regenerate failed
lines only, never ship garbled (veto).

## QC gate (pipeline §5/§8)
- [ ] Direction sheet exists, arc peaks/valleys marked
- [ ] Audio-only test: emotion of each beat identifiable blind
- [ ] Muted-visual test: story still readable; combined: voice
      reactions land on visual events (spot-check 5 beats)
- [ ] Anti-monotone: pace/pitch variance across lines, no flat run
      >3 lines at same intensity
- [ ] Casting matches characters; pronunciation veto clear

## Emotion palette (Egyptian explainer defaults)
| Beat | Emotion | Pace/pitch | Body/pose pair (Skill 32 library) |
|---|---|---|---|
| Hook question | curiosity, lift | medium, rising end | surprised 6 / curious 36 |
| Problem pain | empathy, weight | slower, lower | sad 10 / worried 33 |
| Wrong belief | gentle challenge | firm, short pauses | suspicious 34 / stop-hand 16 |
| Discovery | wonder | lift on reveal word | idea 5 / explaining 2 |
| Mechanism | clear confidence | steady, lists accelerate | pointing 3 / teaching 37 |
| Objection | calm firmness | slower, falling close | negotiating 17 / listening 15 |
| Proof | quiet pride | measured, number separated | counting 22 / confident 13 |
| Relief/agreement | warmth, audible smile | softer, exhale | handshake 18 / grateful 31 |
| Close/CTA | triumph, invitation | slow fall, pause before slogan | hero 40 / celebrating 8 |

## Direction sheet example
`العميل مش رافض.. | empathy→insight | 6→8 | slow, pause 0.4s |
emphasis: رافض | reacts to: objection card lands, pose 16→17`
One sheet per film, saved with script; TTS prompts carry the emotion
word + punctuation beats; human/Flow dialogue prompts quote the row.

## Anti-monotone repairs
Flat run detected → vary one lever per line (pace, pitch direction,
pause, intensity), re-audition hardest+most emotional lines, never
fix emotion by pitch-shifting (veto). Audio-only blind test must
identify hook/problem/reveal/close emotions without picture.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **34 — Emotional Speech Performance — المشاعر في الكلام** — 34 — Emotional Speech Performance — المشاعر في الكلام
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
