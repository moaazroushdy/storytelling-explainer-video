# مثال كافكا — درس الحركة الطبقية

v1 (مرفوض من العميل 2026-12-17): 14 سلايد ثابت، كل سلايد ~10 ثوانٍ.
الحكم: «صور ثابتة، مش نافع خالص» — رغم إن التصميم والصوت كانوا كويسين.

v2: نفس القصة والصوت، أنيميشن طبقي كامل (Skill 09):
- خلفية parallax حية + جسيمات أمامية بسرعة مختلفة.
- كل عنصر يدخل لوحده متدرجًا (pop/slide)، الخطوط تُرسم، المسارات marching-ants.
- الإيصال توكن بطل يسافر: أحمد ← الضرايب، عبر المحطات، ويرجع في حلقة الإصلاح.
- كاميرا zoom/pan في كل مشهد، وpan يتبع التوكن في رحلة WE.
- حالة تتغير قدام العين: نظام يقع ويميل، رسالة تتكرر، طوابير تتقدم،
  أوفست يسقط ويرجع يكمل، منصة تقع والأحداث تتكوم ثم تتدفق، إيصالان يندمجوا.
- Motion QC: شريط فريمات + قياس فرق فريمات، لا سكون >2s.

الدرس: الشرح بالفعل لا بالوصف. لو الفريم ثابت ثانيتين، المشهد ميت.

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
