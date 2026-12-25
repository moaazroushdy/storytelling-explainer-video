---
name: arabic-ai-voice-pronunciation
description: Make Arabic AI voice (Egyptian dialect first, MSA when chosen) pronounce correctly and naturally — selective tashkeel, dialect-as-spoken spelling, numbers/names expansion, pronunciation lexicon, engine-specific controls (ElevenLabs, Gemini TTS, Azure ar-EG, Google Chirp), and a transcribe-back verification gate before any Arabic voice ships. MANDATORY beside emotional-voice-storytelling and arabic-video-typography for every Arabic VO/dialogue/ad/documentary. One Arabic quality system: this skill owns what is heard, arabic-video-typography owns what is read.
---

# Arabic AI Voice Pronunciation — النطق العربي الصح من غير تكلّف

User order 2026-12-15: Arabic speech must come out correct; tashkeel
matters, but full tashkeel makes it overdone/robotic. Study the best
YouTube creators on Arabic + AI, build the skill, put it in every video
repo. Companion: `arabic-video-typography` (what is read). Together =
**the Arabic Quality System**: one script, two renderings, one gate.

**Honesty law:** no engine guarantees 100% correct Arabic pronunciation.
Anyone claiming it is selling. What we guarantee is a measurable loop:
prepare → generate → transcribe back → diff → fix only the failed words
→ regenerate only failed lines → human listen. Ship only when the gate
in §8 passes. Report the measured score, never "100%".

## 1. The core insight — two scripts, always

Never send the caption script to the voice engine. Keep two synchronized
files per video:

| File | Purpose | Spelling |
|---|---|---|
| `voice.txt` (TTS phonetic script) | fed to the engine only | written as spoken: dialect spelling, selective tashkeel, numbers as words |
| `captions.srt` (on-screen) | burned/uploaded captions | correct standard spelling, clean punctuation, no phonetic hacks |

Every pronunciation hack lives in `voice.txt` only. The viewer never
sees ينطأ or أُدّامك; the viewer reads ينطق وقدامك. Typography rules
for the caption file: `arabic-video-typography`.

## 2. Selective tashkeel — the precision tool, not the default

Arabic hides short vowels; the engine guesses them from context and
sometimes lands on a different real word (عِلْم knowledge vs عَلَم flag;
كَتَبَ he wrote vs كُتُب books). Full tashkeel forces formal MSA
pronunciation, stiffens rhythm, can confuse engines trained mostly on
undiacritized text, and every mark is a billed character.

Rules:
1. **Mark only where the reading can change**: ambiguous words, names
   (people/places/brands), rare/technical terms, minimal pairs, and
   words a previous take misread. Partial marking is the norm.
2. **Shadda is the highest-value mark** in dialect: it carries meaning
   engines miss (علّم teach vs علم know; قدّام in front). Mark shadda
   on dialect words that need it even when vowels stay unmarked.
3. **Case endings (إعراب) only in MSA register** and only where the
   ending is actually pronounced; in Egyptian dialect, final-vowel
   marks make it sound like a news bulletin — omit.
4. **Never auto-tashkeel the whole script blindly.** Automatic
   diacritizers still err on roughly 1 in 5 words (harder sets worse),
   and each error is spoken confidently. If used, human-review every
   marked word that carries meaning.
5. **Escalation ladder per failed word**: (a) add the one critical
   mark → (b) full tashkeel on that word only → (c) respell as spoken
   → (d) pronunciation-dictionary alias / SSML phoneme → (e) rephrase
   the line. Stop at the first rung that passes the gate.

## 3. Dialect-as-spoken spelling (Egyptian first)

Engines are trained mostly on MSA; dialect text in standard spelling
gets read with MSA phonetics. In `voice.txt` only:

- **قاف عامية → همزة** in everyday words: قدامك→أُدّامك، فوق→فوء،
  ورق→ورأ، حقيقية→حئيئية، دلوقتي stays دلوقتي (test; some voices
  already soften it). **Protect learned/MSA words** where Egyptians
  keep the qaf: قرار، قانون، تقنية، دقة، القاهرة — keep ق + light
  tashkeel so the engine does not soften them.
- **جيم مصرية** is /g/ (جمل = gamal). Egyptian voices usually know;
  MSA voices say /dʒ/. If wrong: respell with گ only if the engine
  supports it, else switch voice/engine — test, don't assume.
- **ذ/ث/ظ in dialect** often surface as د/ت/ض (ذهب→دهب، ثانية→تانية).
  Spell as spoken when the character would say it that way.
- **Write the dialect word, not the MSA synonym**: عايز، كده، أوي،
  علشان، لسه، برضه. A dialect voice reading MSA vocabulary sounds
  dubbed; an MSA voice reading dialect spelling sounds broken. Match
  script register to voice register — decide both before writing.
- **Elongation for emphasis sparingly**: واااي works; every word
  stretched reads as shouting. Max one stretched word per line.

## 4. Numbers, money, dates, names, Latin words

- **Numbers as spoken words, always**, in dialect form: 130 جنيه →
  مية وتلاتين جنيه; 20 ثانية → عشرين ثانية; 4:30 → أربعة ونص;
  phone/OTP digit-by-digit with commas. Arabic number grammar
  (gender, counted noun) is exactly what engines get wrong.
- **Percent/currency/units spelled**: 50% → خمسين في المية.
- **Names get tashkeel + lexicon entry** on first use: معاذ رشدي
  حجازي، ميباتندو، ميبابل — brand names are pronunciation assets;
  lock them in the lexicon (§6) and reuse verbatim forever.
- **Latin words**: test both ways. Keep Latin script (AI, Flow) when
  the voice handles code-switching; respell in Arabic (إيه آي) when it
  doesn't. One convention per video, decided by a 5-second test take.
- **Abbreviations expanded**: د. → دكتور, م. → متر where meant.

## 5. Breath, punctuation, line length

- One breath per line: **6–10 words per line** for dialect ads;
  short sentences beat long ones. If you can't say it in one breath,
  the engine will fake the breath in the wrong place.
- Punctuation is the pause control: ، short pause, . full stop,
  … hesitation/weight, — interruption, ؟ rising question. Arabic
  punctuation (، ؛ ؟) in captions; engines accept either — test.
- Generate **line by line / scene by scene**, never one giant block:
  failed lines regenerate alone, good takes are kept, and prosody
  stays controllable. Stitch with 80–150ms gaps, not zero.
- Emotion/direction goes in the engine's style field or audio tags,
  **never inside the spoken text** (it will be read aloud or distort
  pronunciation). Emotional arc itself: `emotional-voice-storytelling`.

## 6. Pronunciation lexicon — the compounding asset

Maintain `pronunciation-lexicon.tsv` per channel/brand:
`written form | voice.txt form | IPA (optional) | engine notes | verified take`.
Seed entries: ميباتندو، ميبابل، الحاج محمود، أم يوسف، معاذ، بصائر،
كلوزا. Every misread word that gets fixed enters the lexicon the same
day; every new script is checked against it before generation. This is
how pronunciation quality compounds instead of resetting per video.

## 7. Engine specifics (verify current docs before production)

- **ElevenLabs**: dialect comes from the voice, language from the
  text — pick a voice recorded in Egyptian Arabic, audition 3–4 with a
  real line. Pronunciation dictionaries (alias form; IPA needs newer
  models). v3/v4: punctuation + audio tags, no SSML break; v2 models
  accept break tags. Stability mid for ads; too low = drift/misreads,
  too high = flat. Free tier = no commercial licence.
- **Gemini TTS (AI Studio)**: style/scene instructions carry dialect
  + persona + pace ("Egyptian Arabic, Cairo dialect, warm neighbor,
  unhurried"); keep directions out of the spoken text. Strong at
  instruction-following; test numbers/names explicitly.
- **Azure Speech ar-EG** (Salma/Shakir): true Egyptian locale +
  SSML `<phoneme alphabet="ipa">`, `<sub alias>`, custom lexicon,
  `<say-as>`. The most deterministic control; voice can sound more
  formal — best when correctness beats emotion.
- **Google Cloud Chirp 3 HD**: SSML subset incl. `<phoneme>`, `<sub>`,
  custom pronunciations (IPA/X-SAMPA); ar-XA is MSA-leaning.
- **Arabic-first tools** (Lahajati/Vocla class): dialect control is
  the selling point; verify licence, stability and export before
  building a pipeline on them.
- **Voice cloning** carries accent from the reference recording and
  fixes dialect identity, but word-level pronunciation is still
  guessed — §§2–6 still apply. Clone only your own voice or with
  documented consent; disclose AI voice.

## 8. Verification gate — transcribe back, then decide

No Arabic voice ships on vibes. For every take:
1. **ASR round-trip**: transcribe the generated audio (Whisper /
   Gemini transcribe / Azure STT, ar-EG where available).
2. **Diff** transcript vs intended `captions.srt` text (normalize:
   strip tashkeel, unify ة/ه and ي/ى only for scoring, expand digits).
   Score word accuracy; list every substituted word.
3. **Pass bar**: zero meaning-changing errors (names, numbers, brand,
   negation, CTA) and ≥95% word accuracy on the round-trip
   `[ASSUMPTION — house bar, tighten with data]`. ASR itself errs, so
   a flagged word gets a human listen before it counts as failure.
4. **Human listen** of first 3 seconds + every flagged word + final
   line, on phone speaker, before montage. Garbled/non-Arabic speech
   in any second = reject the take, not the video.
5. Fix via §2 ladder, regenerate **only failed lines**, re-run gate.
   Log fixes into the lexicon (§6).

## 9. Before/after examples (voice.txt form)

| Intended (captions) | Weak voice.txt | Fixed voice.txt | Why |
|---|---|---|---|
| التعب من قلة النوم موجود | التعب من قلة النوم موجود | التَّعَب من قِلّة النوم موجود | shadda + قلة vocalized; meaning locked |
| بصحى تعبانة قبل ما اليوم يبدأ | بصحى تعبانة قبل ما اليوم يبدأ | بَصْحى تعبانة... قبل ما اليوم يبدأ | first vowel + breath pause |
| ابعتها لأبوك اللي بيقول أنا تمام وهو ماسك ركبته | same | ابعتها لأبوك، اللي بيقول أنا تمام... وهو ماسك رُكبته | breath lines + ركبة vowel |
| العلبة بـ130 جنيه | العلبة بـ130 جنيه | العلبة بمية وتلاتين جنيه | number as spoken |
| قدامك دقيقة واحدة | قدامك دقيقة واحدة | أُدّامك دئيئة واحدة | qaf→hamza dialect spelling (voice.txt only) |
| لسه فيّا حيل يا ولاد | لسه فيا حيل يا ولاد | لسه فيّا حيل يا ولاد | shadda carries the word |
| طاقتي رجعت لعيالي | same | طاقتي رجعت... لعيالي | pause = emotional beat |

## 10. Checklist (copy into every Arabic production)

- [ ] Register decided: Egyptian dialect / MSA; voice matches register
- [ ] `voice.txt` and `captions.srt` separated; hacks only in voice.txt
- [ ] Selective tashkeel: ambiguous words, names, shadda where needed
- [ ] Dialect spelling applied; learned qaf words protected
- [ ] Numbers/money/dates/percent as spoken words
- [ ] Lexicon checked; new names added
- [ ] Lines 6–10 words; punctuation = breath plan
- [ ] Direction in style field/tags, not in spoken text
- [ ] Test take of hardest line before full generation
- [ ] ASR round-trip diff passed; zero meaning-changing errors
- [ ] Human listen: first 3s, flagged words, last line, phone speaker
- [ ] Fixes logged to lexicon; score reported honestly

## Sources studied (2026-12-15)

YouTube creators (descriptions/chapters inspected, essence distilled,
nothing copied): Jarrab Tech — ElevenLabs Arabic test, Egyptian/Gulf,
with/without tashkeel, numbers/English names, 3 voices
(youtube.com/watch?v=SV6_sHb3Nbg); OSHA Ai — ElevenLabs + Google AI
Studio, partial vs full tashkeel, dialect trials
(youtube.com/watch?v=2q7tpz_UlSM); الذكاء العربي — professional AI
voiceover, script-to-be-spoken, foreign words/numbers
(youtube.com/watch?v=Eo4jLgWOqHk); Ayman Ghazaly — realistic AI voice,
punctuation/diacritics/settings (youtube.com/watch?v=VTCNlKqFwIE);
Google AI Studio Arabic TTS tutorial — scene/context, emotional tags
(youtube.com/watch?v=e9I21hO8ax0); 5 free Arabic TTS tools incl.
Azure (youtube.com/watch?v=C6fBOwZr2rc); Arabic voice in Google AI
Studio — style instructions + smart tashkeel
(youtube.com/shorts/gCd1G2seyuw); Eleven v4 complete Arabic guide,
dialects incl. Egyptian (youtube.com/watch?v=kJzqH_43FFg). Prior
creator study: Gamal Farag Abdel Nasser (Facebook reel, 2026-12-14) —
write as you speak, 6–10 word breaths, light tashkeel, comment gate.

Technical/practitioner: AIWizard — Egyptian/Gulf pronunciation fixes,
two-script split, qaf matrix; The AI City — 4-tool Arabic test
(ElevenLabs/Lahajati/Gemini/Fish); FutureMindAI — ElevenLabs Arabic
prep sheet; Samar/8frame/NOBE — selective tashkeel, character cost,
numbers as words; Microsoft Learn — Azure SSML phonemes ar-EG;
Google Cloud — Chirp SSML/custom pronunciations; Moknah research
summary — partial diacritization, CATT error rates; XTTS Arabic
stress test — full/partial synthetic tashkeel gave no stable gain
over raw text, unseen pause tokens catastrophic (use only controls
the engine was trained/documented for).

Evidence grades: engine docs and measured tests (a); creator consensus
across independent channels (b); single-creator claims (c) — test on
our lines before trusting.

## 11. V2 upgrade — research essence, Egyptian lexicon, emotion arc (2026-12-17)

User order: strongest possible Arabic skill for ALL future Arabic voice,
from the biggest sources; **selective tashkeel only — never every letter**;
Egyptian colloquial spelling; per-line emotion direction (enthusiasm,
tension, curiosity, insistence, flow/harmony) that persuades and holds focus.

### 11.1 What the best sources agree on (essence, not name-drops)

Video creators studied (descriptions/chapters + prior full studies):
OSHA Ai (ElevenLabs + Google AI Studio; partial vs full tashkeel;
Egyptian/Saudi/Levantine trials — youtube.com/watch?v=2q7tpz_UlSM);
Jarrab Tech (Egyptian vs Gulf, with/without tashkeel, numbers/English
names, 3 voices same line — youtube.com/watch?v=SV6_sHb3Nbg);
الذكاء العربي (script-to-be-spoken, foreign words/numbers as Arabic
letters — youtube.com/watch?v=Eo4jLgWOqHk); Eleven v4 Arabic guide
(dialects incl. Egyptian — youtube.com/watch?v=kJzqH_43FFg);
Dr Maha Medhat + متقن (Claude script → ElevenLabs Egyptian; review
script word by word; test a short sentence for pronunciation/performance
before generating all — youtube.com/watch?v=TPu8Cf2AAJA,
youtube.com/watch?v=HGxAgWRpELs).
Practitioner/Arabic-first: Vocla guides (dialect first then voice;
tashkeel ambiguous words only; pronunciation dictionary; regenerate
only failed lines; Egyptian script: write as spoken, keep ج/ق spelling
first and preview, respell only on failure — voclalabs.com);
8frame (Egyptian named by Gemini ar-EG + Azure Salma/Shakir; every
diacritic is a billed character on most services — 8frame.co);
SonexLabs (missing vowels force guessing; full diacritisation adds
i'rab and sounds like formal reading, not a phone call; rephrasing to
remove ambiguity beats marking — sonexlabs.com).
Research: Egyptian G2P is a 3-step problem — restore short vowels,
map spoken-only characters, then phonemes (ACL Anthology, Mubarak et
al.); automatic diacritisers still err (DER ~10.6% best in KSAA-2026
Fine-Tashkeel; Egyptian subset 3.70%) and case endings are the main
bottleneck — therefore human-reviewed selective marks, never blind
full auto-tashkeel (lrec.elra.info/lrec2026-ws-osact-31).

**Converged law:** accent comes from the VOICE, language/register from
the TEXT. Choose dialect → choose a voice recorded/tagged in that
dialect → write spoken spelling → mark only ambiguity → audition the
hardest line → transcribe back → fix only failed words/lines → lexicon.

### 11.2 Selective-tashkeel decision rule (letter level, applied sparingly)

Mark a letter ONLY if removing the mark can change the heard word:
1. **Shadda** where doubling carries meaning/rhythm: شُقّة، جِدّتها،
   بصّ، موحّدة، اتعلّم، بنفكّ، ما يألّفش.
2. **First-vowel** on ambiguous/passive verbs and minimal pairs:
   كَتَب/كُتُب، عَلَم/عِلْم، شُحِن/دُفِع/أُلغِي (passive = classic trap;
   or rephrase with تم + noun to delete the trap).
3. **Names/brands/places** on first use: مُقيِّم، سارة (test), البَنا.
4. **Sukun** only to kill a wrong inserted vowel in a cluster.
5. **Never**: tanwin/i'rab endings in Egyptian; full-word vowelling as
   default; auto-tashkeel output without human review of every
   meaning-carrying word. Budget guide `[ASSUMPTION]`: marks on
   roughly ≤10–15% of words in Egyptian promo/explainer scripts; if
   more seems needed, the script register or the voice is wrong —
   fix that first. Each mark may also cost a billed character.

Escalation per failed word stays §2: one mark → word tashkeel →
spoken respelling → dictionary/SSML → rephrase. Stop at first pass.

### 11.3 Egyptian (Cairo) colloquial spelling lexicon — voice.txt forms

Write the dialect word, not the MSA synonym. Core set (extend per
production, verify by audition + transcribe-back):
عايز/عايزة، كده، أوي، عشان/علشان، لسه، برضه، دلوقتي، إزاي، إيه،
ده/دي/دول، اللي، مش، ما...ش (ما يألّفش، ما يبقاش، متقلقش)،
هنعمل/هتعمل (future هـ)، بيقول/بتقول (present بـ)، تلاتة، كتير،
تمن، دهب، كده، النهارده، بكره، امبارح، شوية، حتة، وجع دماغ،
من غير، على طول، خالص، جدًا→أوي (promo), طب، يعني، أصلًا،
برّه، جوّه، قدّام→أُدّام (only if preview fails), فوق→فوء (same).
Letters: ج = hard g (جديد، جنيه، جامد) — write ج normally, never
exotic glyphs; ق = glottal stop in daily words (قال→آل، قلب→ألب،
الوقت→الوأت) but keep ق in learned words (القاهرة، القرآن، قانون،
قرار، تقنية، قيمة، لجنة) — write ق first, respell to همزة ONLY if
the preview reads it fusha; ث→ت/س (تلاتة، كتير، مثلًا→مسلًا test);
ذ→د/ز (ده، كده، ذوق→زوء test); ظ→ز مفخمة/ض (مظبوط keep, test).
ة = -a at pause, -et in construct (عربية أحمد). Long vowels shorten
before two consonants (بابها). Stress: long-vowel syllable or
penultimate. Numbers/money as spoken dialect words, isolated by
punctuation. Latin brands: test Latin vs Arabic respelling once,
lock one convention per video.

### 11.4 Emotion arc per line — direction sheet is mandatory

Every line gets ONE primary emotion + intensity (1–5) + pace delta +
emphasis word before generation. Default persuasive arc for
promo/explainer: **enthusiasm (hook, bright, forward) → tension
(problem/numbers, tighter, pauses lengthen) → curiosity (question
rises, silence before answer) → insistence (proof/verdict, slower,
pitch settles, one word stressed) → flow/harmony (relief/benefits,
vowels open, even rhythm) → seal (brand+slogan slowest, falling)**.
Rules: emotion changes at least every 2–3 lines or attention decays;
contrast is the mechanism (fast setup → slow verdict), never one
energy for 2 minutes; enthusiasm = smile + forward pace, NOT volume;
tension = shorter clauses + longer pre-number pauses; curiosity =
rising question + held beat; insistence = repetition shape + pitch
drop; harmony = parallel benefit triplets (حماية أقوى، تجربة أسهل،
من غير وجع دماغ) in even rhythm. Direction lives in voice choice,
speed per chunk, punctuation and line breaks — never as bracketed
stage text the engine might read aloud (unless the engine documents
audio tags and a test proves they are not spoken).

### 11.5 Gate additions (all future Arabic)

- [ ] Dialect chosen before voice; voice tagged/recorded in dialect
- [ ] Marks selective per §11.2; no i'rab in Egyptian; budget sane
- [ ] Lexicon §11.3 applied; new fixes appended same day
- [ ] Direction sheet: emotion/intensity/pace/emphasis per line
- [ ] Hardest-line audition across candidate voices before full gen
- [ ] Transcribe-back zero meaning-changing errors; ASR artefacts
      named honestly (سارة/السعر class), human listen decides

## EGYPTIAN-ONLY GATE — Gulf/Khaleeji = VETO (owner order 2026-12-19)

Owner verdict on Kafka v3 proof narration: «مش عايز اللي بيتكلم دا واحد
خليجي، عايزه مصري بلهجة مصرية» — the speaker sounded Gulf. This is a
**golden negative example**: a deep, clean, well-paced Arabic voice that
is not Egyptian FAILS, exactly like garbled Arabic and fusha bulletin.
No score, beauty, or convenience overrides dialect identity. Never
substitute Gulf/fusha/Levantine silently; if no Egyptian route works,
declare the blocker and ship an audition-ready package instead.

### Voice identity law
- Speaker = Egyptian male announcer, Cairo dialect as spoken at home
  and at work. Timbre, intonation, stress and particles must all read
  Egyptian to an Egyptian ear in the first 3 seconds.
- Reject on audition if any marker sounds Gulf: ق pronounced as hard
  qaf/ga in daily words, ج as /dʒ/ or /j/, ذ/ث/ظ kept fusha, Gulf
  lexicon/particles (شلون، وايد، الحين، أبغى، زين، عشانك بصيغة خليجية),
  Gulf sentence melody (final rise, stretched emphatics), or a
  «pan-Arab» neutral that no Egyptian would claim.
- Egyptian markers that MUST be heard: ق→همزة in spoken words
  (دقيقة→دِئيئة، قدام→أُدّام، وقت→وأت), ج = hard g (جنيه، جامد،
  بييجي), ذ/ث/ظ as spoken (ده، كده، تلاتة، كتير، مظبوط), negation
  ما…ش (ما يضيعش، مش من الأول), lexicon عايز/كده/دلوقتي/علشان/
  لسه/برضه/أوي/إزاي, present بـ and future هـ, Egyptian stress and
  falling verdict endings.

### Audition protocol (before ANY full narration)
1. Hardest line first, same for every candidate voice: dialect traps
   + numbers + technical terms + verdict, e.g. «أُدّامك دِئيئة واحدة.
   والإيصال ده لازم يوصل لمصلحة الضرايب، من غير ما يضيع في السكة،
   ولا يتبعت مرتين. هنا بييجي دور كافكا.»
2. Score the dialect-marker checklist above line by line; one Gulf
   marker = reject the voice, not the line.
3. Transcribe-back the audition; record dialect verdict
   (Egyptian ✓ / Gulf ✗ / fusha ✗) beside the transcript before
   generating scene narration.
4. Owner ear is final judge of dialect identity; ASR cannot pass it.

### Phonetic spelling — «اكتبوها زي ما بتتنطق» (owner reference 2026-12-19)
Write the TTS script as pronounced, captions in correct spelling —
two columns always: display text | TTS phonetic text.
- همزة ء replaces spoken ق: دقيقة→دِئيئة، حقيقية→حئيئية، فوق→فوء.
  Protect learned words where Egyptians keep ق (القاهرة، قرار، قانون،
  تقنية) — keep ق + light mark, audition decides.
- شدّة where doubling carries rhythm/meaning: سجلّ، مرتّبة، يتصلّح،
  يعدّي، كلّم. سكون kills a wrong inserted vowel: بَصْحى، مِشْ.
- Selective tashkeel ONLY on ambiguous letters (كسر/فتح/ضم where the
  reading can flip) — never every letter; full tashkeel = fusha drift.
- ذ/ث/ظ respelled as spoken when the character says them so:
  دهب، تانية، تلاتة. ج stays ج (Egyptian voice reads hard g; if it
  reads /dʒ/, the voice is wrong — change voice, not spelling).
- Numbers as spoken words, separated: مرتين، واحدة، تلاتة.
- Technical terms as said at work, pronunciation-marked, one locked
  convention per film: كافكا، بروديوسر، توبيك، بارتيشنز، كونسيومر،
  أوفست، آيدمبوتنت، لينك — or Latin (Producer/Topic/Offset) only if
  audition proves clean code-switching.
- Conversion table (display → TTS): دقيقة→دِئيئة · قدامك→أُدّامك ·
  حقيقية→حئيئية · الوقت→الوأت · قال→آل · قلب→ألب · فوق→فوء ·
  ورق→ورأ · ذهب→دهب · ثانية→تانية · ثلاثة→تلاتة · كثير→كتير ·
  الآن→دلوقتي · يريد→عايز · هكذا→كده · لأن→علشان · ماذا→إيه.

### Ledger
- 2026-12-19 Kafka v3 proof: narration cut from v2 «golden» voice,
  owner heard Gulf → VETO. Lesson: «golden» depth without Egyptian
  identity is a failed take; dialect audition precedes production.

<!-- incomplete-list-open-loop:v1 -->
## Incomplete-List Open Loop (owner order 2026-12-19)
Where a list/table/checklist genuinely fits, consider the empty-table
retention pattern (`skills/incomplete-list-open-loop/SKILL.md`): Frame 0
shows a titled incomplete table/list/scale with named rows, muted-readable
(topic + stakes + open question in 2s, presentation-opening and
process-first compatible); rows fill one by one on beats, strongest/verdict
row last, completed table held at the end. Adaptation here: verdict/evidence table fills on story beats; strongest row last.
Declare row count + fill times in the brief/plan; every promised row paid
off, no fake/padded rows, safe-zone/168px readability, SFX or deliberate
silence per row fill. Bounded hill-climb tournament on list title, row
order, fill timing; measure stayed/VVSA, APV/completion, rewatch, share/save
vs comparable work, one variable per test. Evidence: Logan Forsyth breakdown
(8.3M -> 43.9M creator-reported repost example, not controlled proof).

<!-- hook-taxonomy-mandatory:v1 -->
## Hooks Mandatory (owner order 2026-12-20)
Every video/output from this skill MUST pass `hook-taxonomy-mandatory`
(36 hook types: anticipation, fake-out, danger, curiosity gap,
incomplete list, process-first, before/after, impossible number,
villain, confession, wrong-answer, countdown, comparison, shock,
question, pattern interrupt, audio/text hooks, and more). No script/
render without declared hook: types, source scene, Frame 0, 0-4 word
text, first line, first sound, open question, stakes, partial/full
payoff times. STORY LAW: open at the MOST EXCITING scene (cold open /
in medias res), withhold its outcome, then rewind/continue and return
to that scene for payoff; never setup/greeting/logo/title/definition
first. Muted 2s: topic+stakes+question. Hill-climb 5-8 hook TYPES ->
beam 3 -> blind pairwise; partial payoff ~25%, re-hook 40-60%, full
payoff + callback. Adaptation here: first line + first sound carry the hook promise; SFX/silence declared frame-synced. Truth/Arabic veto;
measure VVSA/stayed + APV/completion, predicted vs realised logged.

## 12. Veo / Google Flow Arabic dialogue — practical Cairo section (2026-12-20)

Research update (sources below; practitioner evidence, not Google
guarantees — Google docs list English as Veo prompt language and
Arabic dialect adherence is unstable, so every clip passes §8
transcribe-back + owner ear; fallback = generate visuals with ambient
sound and lay Egyptian TTS/human VO in post).

### 12.1 Prompt anatomy for spoken Arabic in Flow
- Directions in **English**, dialogue in **Arabic script** (production-
  verified pattern). Name the language/dialect on **every** spoken
  line: `Dialogue in natural Egyptian Arabic, Cairo dialect:` — omitting
  it causes random-language/fusha output.
- One speaker per clip preferred; two speakers only with distinct
  voice descriptions and short lines. **6–12 words per 8s clip**
  (max ~18 words/10s); longer lines rush, cut lip-sync, garble endings.
- Speaker attribution + voice profile reused verbatim every clip:
  `Voice: female, early 30s, Egyptian Arabic Cairo accent, upbeat warm
  delivery, clear articulation, natural pace.` Naming prevents drift.
- Quotation marks are contested: Google guide shows quotes; field
  tests prefer colon form `Noura says: <line>` because quotes push
  burned-in text. Default colon; quoted form only if speech fails.
- **No ellipsis / no mid-sentence periods** in a dialogue line — they
  stop voice and lip-sync. Commas for pauses; punctuation only at end.
  (Our earlier scripts used «...» — replace with commas in Flow prompts;
  captions keep display punctuation.)
- Keep tashkeel/accents on the line — marks drive pronunciation; never
  strip them. Selective only (§2/§11.2): shadda + ambiguous first vowel.
- Numbers/foreign words spelled as spoken Arabic: لِيدْز، مِيّة،
  تَلاتِين، خمسين كريدت، ألفين ستة وعشرين، ڤيو تلاتة نقطة واحد.
  Counted nouns Egyptian form: ثانية واحدة، ثانيتين، تلات ثواني.
- Transliteration line after Arabic dialogue can help some models lock
  sounds (qaf→glottal in Cairo, jeem→g); optional test lever, one
  variable at a time. Arabic on-screen text never generated — captions
  in post only.
- Audio layer explicit: `quiet room tone, no music` unless music
  ordered; name background voices' language or ban speech in silent
  clips positively (`ambient sound only, no dialogue, no speech`).
- Face framed medium/close for lip-sync; calm head movement while
  speaking; one camera move per clip.

### 12.2 Ready Flow dialogue block (paste-ready, Egyptian)
```
Dialogue in natural Egyptian Arabic, Cairo dialect, spoken exactly as
written, no extra words. Voice: female, early 30s, Egyptian Cairo
accent, upbeat warm confident delivery, clear articulation, natural
pace, jeem pronounced as hard g, qaf softened to glottal stop in
everyday words. Noura says: <line, 6-12 words, selective tashkeel,
numbers as spoken words, commas for pauses, no ellipsis>
Audio: quiet room tone, no music, no subtitles, no on-screen text.
```

### 12.3 Gemini TTS / Laomedeia notes
- Laomedeia = Gemini prebuilt voice, style **Upbeat** (Google docs);
  Arabic (Egyptian) ar-EG is a supported language code. Voice carries
  timbre/energy, **dialect comes from text + instruction**: set
  language ar-EG where available and write script in Egyptian spoken
  spelling; Gemini TTS speaks text largely as written and does not
  normalize dialect to MSA (practitioner-verified) — so fusha text =
  fusha delivery even with an upbeat voice.
- Style instruction example: `Speak in natural Egyptian Arabic, Cairo
  dialect, warm upbeat young woman, clear articulation, unhurried
  pace, smile in the voice, falling intonation at verdicts.`
- Verify by transcribe-back (§8) preserving dialect; owner ear final.

### Sources (2026-12-20)
one36ty Arabic UGC prompts (dialect layer + transliteration; fusha
announces itself as ad); byosamah veo-video-generator skill (Arabic
speech supported, specify dialect, single speaker, Arabic text does
not render); XMA Media Veo 3 guide (English prompt language, test
Arabic with native speaker, VO separately for client work, <20 words);
raphaelbgr ai-video-prompting veo-flow + dialogue-and-voice skills
(English directions + target-language dialogue, name language every
line, colon vs quotes contested, no ellipsis, voice profiles);
dreamdrive Veo 3 dialogue (6–12 words/8s, one line, face framing);
store.pyraai Arabic limits (ambient-only fallback, ban calligraphy);
Google Cloud Gemini Live voice docs (Laomedeia Upbeat, ar-EG);
Etch181 gemini-tts skill (speaks dialect as written, transcribe-back
loop); micdrop Arabic TTS (tashkeel guessing, numbers as words).

## قانون مالك 2026-12-21 — قواعد تشكيل مصري + آيات + تلاوة
المرجع القانوني: `~/workspace/ai-cinema-director/skills/arabic-tashkeel-prompts/references/egyptian-tashkeel-rules.md`
(مرآة: `~/workspace/custom-skills/arabic-tashkeel-prompts/references/`).
كل كلام عربي منطوق يُراجَع كاملًا قبل التوليد: نسخة منطوقة كما تُسمع
ونسخة شاشة نظيفة؛ باء «أنا» مفتوحة `بَتْعَبْ` وباء «إنت/هي» مكسورة
`بِتِكْتِبْ` (ضمة ممنوعة)؛ `هَتْقِبِلْ`/`هِتْإِبِل` تاء ساكنة وقاف→همزة
بشروط المرجع؛ ة هاء وقفًا `جُوَّهْ`؛ `وَرَاكْ` واو مفتوحة؛ `خِطِّتِي`
خاء مكسورة. آية الشاشة نص موثق ورقم معزول `(النجم: ٣٩)` لا ملتصق.
تلاوة = تجميد صورة وصمت حولها، لا حوار تحتها. فحص آلي:
`~/workspace/ai-cinema-director/scripts/tashkeel_lint.py` قبل الكريدت.

## دمج 2026-12-21 — كتابة صوتية مشددة (ai-cinema-director §12)
قاف عامية = همزة إلزاميًا في النسخة المنطوقة (`هَتْإِبِلْ`،
`بَئَالِي`، `اِتْأَفَلْ`، `أَئُولْ`، `أَئْدَرْ`، `بَتْئَدَّمْ`) وقاف
للديني/الفصيح/الملتبس فقط؛ ة = ألف في الظروف (`جُوَّا`) وهاء
ساكنة غيرها (`الوَرْشَهْ`)؛ `أَنَا بَـ` مرساة متكلم، `بِتِـ`
مخاطب، `بِيِـ` غائب؛ واو عطف `وَ` لا سكون أبدًا؛ لا كلمة تبدأ
بسكون (`تِكُونْ`، `بِكِتِيرْ`)؛ `خَطْوِتَكْ` × `خِطِّتِي`؛
`بَسْ` بلا شدة؛ كابشن الشاشة إملاء طبيعي منفصل عن نسخة النطق.
مرجع كامل + مثال 12 كليب: ai-cinema-director
skills/arabic-tashkeel-prompts/references/ (egyptian-tashkeel-rules
§12 + worked-example-tawakkul-12-clips)؛ فحص آلي
scripts/arabic_text.py --strict-egyptian + tashkeel_lint.py.
