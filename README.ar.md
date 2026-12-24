<div dir="rtl">

# كاتب برومبتات <span dir="ltr">Muse Video 2</span>

[English](README.md)

دي «سكيل» بتحوّل أفكارك وملاحظاتك المتلخبطة لبرومبت جاهز تنسخه وتحطه في <span dir="ltr">Muse Video 2</span> بتاع ميتا. اكتب بالعربي أو بالإنجليزي أو بالاتنين مع بعض.

ركّبها في الذكاء الاصطناعي اللي **بتكلمه**، زي <span dir="ltr">Claude</span> أو <span dir="ltr">Gemini</span> أو <span dir="ltr">ChatGPT</span>. هو يكتبلك البرومبت، وإنت تاخده تحطه في <span dir="ltr">Muse</span>.

## بتعمل إيه؟

- بتسيب الحوار والأسماء والأرقام والكلام المكتوب على الشاشة زي ما كتبتهم بالظبط
- بتقترح اختيار واحد لكل تفصيلة مهمة نسيتها، وتقولك ليه
- بتسألك عن الحاجات اللي إنت بس تعرفها، زي الشخصيات موجودة فين، وبرضه بتكتبلك مسودة كاملة على إجاباتها المقترحة
- بتختار الكادر وحركة الكاميرا وشكل العدسة المناسبين لكل لحظة
- بتكتب مشاهد جديدة، وتعديلات على فيديو موجود، وتكملة لفيديو، ومشاهد بصورك أو بعينة من صوتك
- بتطلّعلك الشخصيات والمشاهد من القصة، وتكتبلك برومبتات صور الشخصيات (<span dir="ltr">character sheets</span>) وأول لقطة في المشهد لما القصة تحتاجها
- بتقسم الفيديو الطويل لكليبات، وتقولك ترفع أنهي ملفات مع كل كليب
- بتنبهك لو فيه حاجة مش هتنفع، زي كلام أطول من مدة الفيديو

## إزاي تركّبها؟

### في أي شات، من غير تركيب

1. افتح ملف [SKILL.md](SKILL.md) ودوس على زرار التحميل اللي فوق الملف.
2. ارفع الملف في شات جديد، أو انسخ الكلام اللي جواه والصقه.
3. اكتب: «امشي على الملف ده واكتبلي برومبت»، وبعدها فكرتك.

### في <span dir="ltr">Claude</span>

1. حمّل ملف [muse-video-2-prompter.zip](https://github.com/codebelkalam/muse-video-2-prompter/releases/latest/download/muse-video-2-prompter.zip) وماتفكّش الضغط.
2. من الإعدادات، شغّل <span dir="ltr">**Code execution and file creation**</span>.
3. افتح <span dir="ltr">**Customize > Skills**</span>، دوس **+**، وبعدها <span dir="ltr">**Create skill**</span>، وبعدها <span dir="ltr">**Upload a skill**</span>، واختار الملف.

### في <span dir="ltr">Gemini</span>

1. حمّل ملف [SKILL.md](SKILL.md).
2. افتح صفحة <span dir="ltr">**Skills**</span> من موقع <span dir="ltr">Gemini</span> وارفع الملف.

### في <span dir="ltr">ChatGPT</span> المجاني أو الاشتراك الشخصي

ظبّطها مرة واحدة في «مشروع»، وكل شات جوه المشروع هيمشي عليها:

1. حمّل ملف [SKILL.md](SKILL.md).
2. اعمل مشروع جديد (<span dir="ltr">Project</span>) وضيف الملف فيه.
3. افتح تعليمات المشروع (<span dir="ltr">Instructions</span>) والصق الكلام ده:

</div>

```text
Before you answer, read SKILL.md in this project's files from start to finish and follow it. Use it to turn my notes into Muse Video 2 prompts.
```

<div dir="rtl">

ضيف السكيل كملف. الكلام اللي جواها أطول من خانة التعليمات، اللي بيتقال إن آخرها ٨٠٠٠ حرف.

### في <span dir="ltr">ChatGPT</span> للشركات والتعليم

لو الإدارة عندك سامحة، افتح <span dir="ltr">**Skills**</span> واختار <span dir="ltr">**Upload from your computer**</span>، وارفع ملف الـ<span dir="ltr">ZIP</span> اللي فوق.

### في أدوات البرمجة

لو بتستخدم <span dir="ltr">Claude Code</span> أو <span dir="ltr">Codex</span> أو <span dir="ltr">Cursor</span> أو غيرهم، ومعاك [Node.js](https://nodejs.org):

</div>

```bash
npx skills add codebelkalam/muse-video-2-prompter -g
```

<div dir="rtl">

## جرّبها

احكي فكرة الفيديو بأي ترتيب، وقول معاك ملفات إيه. مثلًا:

> اكتبلي برومبت: فيديو بالطول ١٥ ثانية وأنا بشرح كورس الفخار بتاعي. معايا صورتي وتسجيل بصوتي، استخدم التسجيل زي ما هو.

ولو عندك قصة فيها كذا شخصية، ممكن تطلب الصور الأول:

> طلّعلي الشخصيات والمشاهد من القصة دي، واكتبلي برومبتات صور الشخصيات وأول لقطة في كل مشهد محتاجها.

اعمل الصور في <span dir="ltr">Muse Image 2</span> أو <span dir="ltr">Nano Banana</span> أو <span dir="ltr">ChatGPT</span> أو أي أداة صور تانية، وبعدها ارفعها في <span dir="ltr">Muse</span> مع برومبتات الفيديو.

## خد بالك

- حدود الموديل متاخدة من [دليل ميتا للفيديو](https://dev.meta.ai/docs/skills/muse-video-2-guide.md) و[دليل الصور](https://dev.meta.ai/docs/skills/image-generation.md) و[صفحة الـAPI](https://dev.meta.ai/docs/muse-video.md) يوم ٢٤ ديسمبر ٢٠٢٦، وممكن تتغير.
- السكيل بتكتب برومبت بس، مابتعملش الصور ولا الفيديو نفسه. والنتيجة بتختلف من مرة للتانية.
- المشروع ده مستقل، ومش تبع ميتا.

## الرخصة

مفتوحة المصدر برخصة [MIT](LICENSE). من [كود بالكلام](https://codebelkalam.com).

</div>
