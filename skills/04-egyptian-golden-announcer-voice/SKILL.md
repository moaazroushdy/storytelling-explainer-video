---
name: 04-egyptian-golden-announcer-voice
description: Storytelling explainer video skill — 04-egyptian-golden-announcer-voice
---

# Egyptian Golden Announcer Voice — الصوت الذهبي المصري
صوت راجل قوي دافئ رنان، معلق إعلانات مصري: حضور من غير صراخ.
- طبقة منخفضة-متوسطة، صدر ممتلئ، ابتسامة مسموعة خفيفة.
- إيقاع واثق: جمل قصيرة، وقفة قبل الرقم المهم وبعده، تشديد على
  كلمة واحدة في الجملة (الرقم/الفعل)، هبوط نغمة في نهاية الحكم.
- تصعيد عاطفي مضبوط: حيرة في المشكلة، يقين في الحل، دفء في الخاتمة.
- لهجة مصرية طبيعية: «عشان، كده، النهارده، ما يألّفش» من غير تكلف فصحى.
- من غير موسيقى افتراضيًا عند الطلب؛ مستوى -16 LUFS؛ صمت قصير بين البيتات.
- إخراج لكل بيت في templates/voice-direction.md: شعور، سرعة، وقفة، تشديد.
تحذير: لا تقليد صوت شخص حقيقي بعينه؛ أسلوب عام فقط.

## Owner correction 2026-12-18 — Bright appetizing explainer + channel-grade voice (HARD GATE)
Owner rejected an explainer whose frames were all black/dark: «الألوان كلها سودة مش تفتح النفس». This overrides any dark default:
- **Explainer default is bright and appetizing (تفتح النفس):** warm cream `#FFF8EC` or sky-mist `#EAF6FF` background (60%), white/pastel cards, one saturated hero + one support colour (30/10), dark ink `#14213D` text. Saturated colours are fills/icons; text uses the deep variant of the same hue (contrast >=4.5:1, large >=3:1).
- **Black/near-black background is banned as explainer identity.** Dark is allowed only for one declared peak/night beat, never the whole video, and never `#0B0B10`-style stickman identity imported into an explainer. Stickman dark identity does not transfer to explainers.
- **Measured brightness gate before delivery:** extract a contact sheet (one frame per scene); every scene background must read light (mean frame luminance clearly light, no scene dominated by near-black), grayscale still reads, 168px thumbnail hero visible, mobile 390px readable. A dark contact sheet = FAIL, re-render, do not deliver.
- **Voice = channel-grade golden announcer:** deep warm resonant male Egyptian delivery (egyptian-golden-announcer-voice + arabic-ai-voice-pronunciation + emotional-voice-storytelling), audition hardest line, selective tashkeel, numbers as spoken words, pause before verdict, pitch falls at close, -16 LUFS, no music unless ordered. Generic/default TTS (e.g. gTTS) or a flat/female default voice is a FAIL for channel explainers when golden male was the house voice. Transcribe-back + listen first 3s, peak and close.
- Proof frame in final palette + voice audition are approved/checked before full render; colour script and voice choice are declared in the brief.
