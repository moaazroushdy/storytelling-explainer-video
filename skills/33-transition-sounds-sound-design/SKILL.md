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
