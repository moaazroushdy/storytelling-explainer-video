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
