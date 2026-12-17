# Awesome Video Skills — زتونة الشخصيات والرسم البسيط (2026-12-17)

## العدّ الصادق
- المجموعة: `zhuyansen/awesome-claude-video-skills` — القائمة الفعلية
  **702 ريبو** (مش 190 كما قيل)، كلها مصنّفة في
  `~/workspace/your_files/awesome-video-skills-study/` (6 مجموعات:
  promo-avatar 143، shorts-story 142، general 131، explainer 125،
  editing-music 104، motion-craft 57).
- ذو صلة واسعة بالأنيميشن (كلمات character/animation/draw…): ~200.
- **ذو صلة صارمة بتركيزنا** (شخصية/ستيكمان/كارتون/رسم يدوي/وايت بورد/
  ماسكوت/كلاي/ورق مقصوص/تعبير وجه/rig): **69 ريبو** بعد استبعاد
  نتيجة إيجابية كاذبة واحدة (After Effects expressions).
- عمق الدراسة بصراحة: الدراسة الأولى قرأت README لأعلى 20 بالنجوم في
  كل مجموعة (حتى 120 ريبو) والباقي من الوصف فقط؛ من الـ69 كان
  **11 فقط** داخل Top-20 مجموعاتهم (README مقروء)، والباقي وصف
  مصنّف. في هذه الجولة قُرئت بعمق إضافيًا README/أدلة 7 ريبو
  شخصيات متخصصة (ClaudeAnimationBase بما فيه ANIMATION_GUIDE كاملًا،
  CharAI، buildwithhanif، omnieditx، yenceesanjeev، WinkLore،
  geomotion). لم يُثبَّت أو يُنفَّذ أي كود خارجي. الأفكار معاد
  تنفيذها بصياغة أصلية؛ التراخيص تُراجع قبل أي نسخ كود.

## أهم المصادر وما أخذناه منها
| الريبو | الزتونة | دخل فين |
|---|---|---|
| JohnHeibel/ClaudeAnimationBase (3,692★) | ANIMATION_GUIDE: خط boil ‏12/ث، زوايا مرسومة لا 3D، 31 انفعالًا تُمثَّل (anticipation→squint→take→overshoot)، reads بالتوقيت، مبادئ الحركة كاملة، contact sheet/strip/crop | مهارة 15 §§2,4,6,7 |
| riponcm/CharAI (9★) | شخصية = ملف بيانات + rig هيكلي + سكربت إخراج قصير؛ فيزياء تستقر (شعر/وشاح)، المزاج يغيّر المشية، lip-sync، `seek(t)` نقي | مهارة 15 §§3,5,6 |
| buildwithhanif/claude-animation-skill (217★) | detail bible (قاعدة→ملمس→حافة)، rigs بتشريح حقيقي (نملة tripod gait)، chibi/bean rigs، harness فحص (sheet/strip/verify) | مهارة 15 §§1,5,7 |
| yenceesanjeev/2d-character-sketch (25★) | شخصية JSON واحدة تشترك في 54 تعبيرًا/25 إيماءة/29 حركة/50 رد فعل؛ إيماءة على كلمة بعينها | مهارة 15 §6 |
| omnieditxstudio-IT/antigravity-animation-skill (6★) | 2-bone IK rigs بأسماء، دوران yaw، رمش، prop grips، «غير روبوتي» كهدف معلن | مهارة 15 §3 |
| WinkLore/cartoon-shorts-kit (112★) | هيكل 3D بأقدام مزروعة تحت رسم مسطح، ملابس تدور على أسطوانة غير مرئية، فم من توقيت الكلمات، PASS/FAIL checkers | مهارة 15 §§3,6 |
| hughminhphan/motion-kit (58★) | منحنى easing لكل نوع حركة، المدة من المسافة، ردود فعل متتابعة لا stagger موحّد | مهارة 15 §4 |
| alexgreensh/anidoodle (3,216★) + deenukhan/animation-styles (434★) | 32/39 ستايل مرسوم بالكود، شخصية ثابتة عبر اللقطات والستايلات، style audition لنفس البيت | مهارة 15 §§1,2 |
| doorlessai/stickman-video-director (12,115★) | أقرب منافس لستوديو الستيكمان: 20+ ستايل + بوابة اعتماد سكربت/معاينة قبل الرندر الكامل | مرجع مقارنة، لا تبنّي |
| EverMind-AI/Raven (6,443★) | cast sheet + storyboard أول 30 ثانية للاعتماد قبل البناء الكامل | مهارة 15 §1 |
| hi-nikola/hand-drawn (539★) | رسم حقيقي ضربة-بضربة (skeleton strokes + semantic islands) مقابل تحريك برمجي — لا تمرير صورة منزلقة كرسم | مهارة 15 §2 |
| gnipbao/story-to-handdrawn-video (2,625★) | كشف ثلاثي: نص → حبر → لون، أو قلب صفحة؛ 75 ستايل/327 أصل | مرجع reveal |
| hacimertgokhan/geomotion (8★) | مورف خطوط من أشكال بسيطة (دائرة→نجمة→قلب) بهويات ثابتة | انتقالات تحوّل |
| squall01337/mixamo-llm-mocap (496★) + dillydog580/animate-roblox-characters (78★) | فيديو→rig mocap / rigs Blender مدققة — لين 3D، خارج تركيز الرسم البسيط هنا | مذكور فقط |

## ما لم نجده (بصراحة)
- لا ريبو في الـ69 يقدم نظام squash/stretch أو walk-cycle كمهارة
  مستقلة موثقة؛ المبادئ موجودة داخل أدلة عامة (ClaudeAnimationBase
  الأوضح) ومحركات (CharAI) — فصغناها كقواعد قابلة للفحص في مهارة 15.
- العربي شبه غائب (ريبو واحد في motion-craft)؛ بواباتنا العربية
  (مهارتا 05 و10) تظل هي المرجع، والكابشن لا يُرسم يدويًا.
- أغلب الـ69 مكرر (ستيكمان/وايت بورد/كارتون Remotion) أو بلا ترخيص
  واضح — القيمة في القواعد والبوابات، لا في عدد الريبو.
