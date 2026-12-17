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
