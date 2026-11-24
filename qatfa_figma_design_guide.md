# دليل وخطة تصميم واجهات منصة «قطفة» على فيجما (Figma Professional Master Guide)
### مع حزمة برومبتات الذكاء الاصطناعي (AI Prompts Kit) للرسم والتوليد الأولي

---

## 1. هيكل ملف فيجما الاحترافي (Figma File Structure)
لتنظيم العمل وتفادي الفوضى والتشتت، قسّم صفحات الملف (Pages) في القائمة الجانبية لفيجما إلى 5 صفحات رئيسية:

- **00_Cover & Specs:** واجهة الملف، اسم المشروع، وروابط مستودع التوثيق.
- **01_Foundations:** التوكينات الأساسية (الألوان، الخطوط، الشبكة الشبكية، الظلال، الزوايا).
- **02_Components (UI Kit):** جميع المكونات الذكية وعناصر الـ Auto Layout والمتغيرات (Variants).
- **03_Buyer Flow (تجربة المشتري):** الشاشة الرئيسية، تفاصيل القطفة، خريطة الأسواق، الحجوزات.
- **04_Seller Hub (تجربة المقاوتي):** نافذة النشر الخاطف (< 20 ثانية)، إعداد القوائم المسبقة، إدارة التوفر.
- **05_Modals & Micro-flows:** نوافذ التأكيد، توثيق OTP، شيت مشاركة Deep Link، ونموذج الإبلاغ.

---

## 2. إعداد الأساسات ونظام التصميم (Design System Setup)

### 2.1 إطار العمل وشبكة المحاذاة (Canvas & Grid)
- **الإطار المعتمد:** `iPhone 16 / 15 Pro` (أبعاد `393 × 852 px`).
- **نظام القياس:** مضاعفات الرقم 8 (`8pt Grid System`).
- **شبكة الأعمدة (Layout Grid):**
  - النوع: Columns (4 أعمدة).
  - الهامش الجانبي (Margin): `16px`.
  - المسافة بين الأعمدة (Gutter): `12px`.
  - التوجيه: من اليمين إلى اليسار (RTL).

### 2.2 جدول الألوان المعتمد لفيجما (Color Variables)
أنشئ مجموعة متغيّرات لونية في فيجما (`Local Variables -> Color`):

| اسم المتغير في فيجما | كود اللون (Hex) | الدلالة وموضع الاستخدام |
| :--- | :--- | :--- |
| `Brand/DarkGreen` | `#0B3420` | الهيدر التراثي، شعار التطبيق، الحالات المؤكدة |
| `Brand/SproutGreen` | `#22C55E` | أوراق الشعار، شارات [طازج الآن]، مؤشرات التوفر |
| `Brand/AgateOrange` | `#FF5722` | زر الإضافة العائم (+ اعرض قطفتك)، أرقام الأسعار، نقاط التنبيه |
| `Brand/WhatsApp` | `#25D366` | زر الحجز المباشر عبر تطبيق واتساب |
| `Surface/Background` | `#F4F6F8` | خلفية التطبيق العامة (مقاومة لضوء الشمس العاكس) |
| `Surface/Card` | `#FFFFFF` | خلفية بطاقات القطفة والنوافذ المنبثقة |
| `Status/SoldOut` | `#D32F2F` | شارة [نفدت الكمية] وحالات الإلغاء والبلاغات |
| `Text/Primary` | `#1A202C` | العناوين الرئيسية وأسماء الأصناف |
| `Text/Muted` | `#718096` | أسماء المقاوتية وتوقيت التحديث ("منذ 15 دقيقة") |

### 2.3 مقاسات الخطوط (Typography Styles)
اعتمد خط **Cairo** المتاح مجاناً على Google Fonts وفيجما:
- `Display/Large` -> 24px | Bold | السطر: 32px (عنوان الشعار وشاشات الترحيب)
- `Heading/H1` -> 20px | Bold | السطر: 28px (أسماء الأسواق وعناوين المتاجر)
- `Heading/H2` -> 17px | SemiBold | السطر: 24px (أسماء أصناف القطفة)
- `Price/Tag` -> 18px | ExtraBold | السطر: 22px (أرقام السعر بالريال)
- `Body/Regular` -> 14px | Regular | السطر: 20px (بيانات المقاوتي والوصف)
- `Caption/Small` -> 11px | Medium | السطر: 16px (الطوابع الزمنية وشارات التوثيق)

---

## 3. خطة بناء المكونات الرئيسية (Master Components Checklist)

### أ. بطاقة القطفة (Master Product Card) - عمودين
1. اضغط `F` وارسم إطاراً بعرض `172px`.
2. طبّق **Auto Layout** عمودي (`Shift + A`) مع مسافات داخلية: الأعلى/الأسفل `8px` واليمين/اليسار `8px`، وتباعد بين العناصر `6px`.
3. اضبط `Corner Radius: 16px` وخلفية بيضاء `#FFFFFF`، مع ظل:
   - `Drop Shadow: X: 0, Y: 4, Blur: 14, Spread: 0, Color: #000000 (Opacity: 5%)`.
4. **حاوية الصورة:** إطار بارتفاع `124px` بعرض `Fill Container` مع `Corner Radius: 12px`.
   - أضف شارة طازجة داخلها باستخدام Absolute Position: إطار أخضر `#22C55E` بنص أبيض `🌿 طازج الآن`.
5. **معلومات القطفة:**
   - نص الاسم: `همداني فاخر` (Cairo SemiBold 16px).
   - سطر التاجر: Auto Layout أفقي مع أيقونة مستخدم صغيرة واسم `أبو محمد السالمي` بلون `#718096`.
   - السعر: Auto Layout أفقي بنص برتقالي `#FF5722` عريض `14,000 ر.ي`، وبجانبه سعر قديم مشطوب بلون رمادي فاتح.
6. **شريط الأزرار التفاعلية:**
   - Auto Layout أفقي بمسافة `6px`.
   - زر اتصال دائري أو مربع صغير بأيقونة هاتف خضراء.
   - زر حجز واتساب عريض بلون أخضر `#25D366` مع أيقونة الواتساب ونص `حجز واتساب`.
7. **إنشاء المتغيرات (Variants):**
   - الحالة 1: `State = Available` (الألوان خضراء والأزرار نشطة).
   - الحالة 2: `State = SoldOut` (تتحول الشارة إلى حمراء [نفدت الكمية] وتصبح أزرار التواصل رمادية معطلة).

### ب. شريط التنقل السفلي المفرّغ (Floating Bottom Navigation)
1. ارسم إطاراً بعرض `393px` وارتفاع `84px` بخلفية بيضاء وظل خفيف للأعلى `Y: -4, Blur: 20, Opacity: 4%`.
2. رتّب الأزرار الأربعة بالتساوي عبر Auto Layout:
   - اليمين: `الرئيسية` (أخضر داكن نشط)، `الأسواق` (رمادي).
   - اليسار: `حجوزاتي` (رمادي)، `حسابي` (رمادي).
3. **الزر العائم المركزي (FAB):**
   - ارسم دائرة بقطر `60px` بلون برتقالي عقيقي متوهج `#FF5722` مع ظل برتقالي:
     - `Drop Shadow: Y: 6, Blur: 18, Color: #FF5722 (Opacity: 35%)`.
   - ضع أيقونة `+` بيضاء بوزن عريض في المنتصف، وأسفلها نص صغير `اعرض قطفتك`.
   - ارفع الزر للأعلى بمقدار `16px` فوق حافة الشريط السفلي ليبرز كلياً.

### ج. الهيدر التراثي الصنعاني (Sana'ani Heritage Header)
1. ارسم إطاراً بعرض `393px` وارتفاع تقريبي `230px` بخلفية خضراء داكنة متدرجة من `#092817` إلى `#0F3D24`.
2. أضف طبقة زخرفة لواجهات بيوت صنعاء والقمريات التراثية بنمط تكراري (Vector Pattern) بشفافية `12%` ووضع دمج `Overlay` أو `Soft Light`.
3. قسّم المحتوى داخله إلى ثلاثة مستويات بـ Auto Layout:
   - **السطر العلوي:** محدد السوق المنسدل `[ سوق الملح ⌵ ]` يميناً، الشعار `قطفة - QATFA` في المنتصف، وجرس الإشعارات بنقطة التنبيه البرتقالية يساراً.
   - **حقل البحث الفوري:** مستطيل أبيض كبسولي (Pill) بزوايا `999px` وبداخله نص رمادي: `ابحث عن نوع القات أو المقاوتي...` مع أيقونة البحث وأيقونة الفلاتر المتقدمة.
   - **شريط الفلاتر السريع (Chips Carousel):** رقاقات كبسولية تبدأ بـ `[الكل]` (أخضر داكن ممتلئ)، يليها أصناف القات المشهورة بخلفيات شبه شفافة أو حدود بيضاء ناعمة.

---

## 4. حزمة برومبتات الذكاء الاصطناعي (AI Prompts Kit)

يمكنك استخدام هذه البرومبتات في أدوات التوليد الصوري وتوليد واجهات فيجما لتسريع العمل بنسبة 90%:

### 4.1 برومبت توليد شاشات فيجما بالذكاء الاصطناعي (Figma AI / Uizard / Claude UI)
انسخ هذا البرومبت في أدوات توليد تصاميم الـ UI:

> **System Prompt (لواجهة الهاتف بالإنجليزية لضمان الدقة العالية):**
> `"Design an ultra-clean, modern mobile e-commerce marketplace app screen in Figma (iOS 393x852) for a Yemeni agricultural marketplace called 'Qatfa' (قطفة). 
> Visual Identity: Dark Yemeni Sana'ani heritage forest green (#0B3420) header with subtle Yemeni geometric skyline motifs, pure white cards (#FFFFFF), soft anti-glare grey background (#F4F6F8), vibrant Yemeni agate orange (#FF5722) for accent badges and FAB, and fresh organic shoot green (#22C55E) for status tags.
> Structure (RTL layout, Arabic Cairo font):
> 1. Top Header: Market dropdown selector ('سوق الملح'), centered modern Arabic logo 'قطفة' with twin leaf icon, notification bell with orange badge.
> 2. Search & Chips: Rounded pill search bar with filter icon, horizontal scroll chips: 'الكل', 'همداني ممتاز', 'أرحبي قطفة أولى', 'شامي غيلاني'.
> 3. Promo Banner: High quality bundle card with badge 'وصل قبل 25 دقيقة - الكمية محدودة' and orange CTA button 'احجز حزمتك الآن'.
> 4. Trust Badges Strip: 'مقاوتة موثقون ميدانياً', 'قطات اليوم فقط', 'صور حقيقية 100%'.
> 5. 2-Column Product Grid: Cards showing high-res fresh leafy bundles, 'طازج الآن' green tag, seller name with avatar, bold orange price '14,000 ر.ي', phone call button and green WhatsApp booking button.
> 6. Bottom Navigation Bar: Floating center orange circular FAB (+ اعرض قطفتك) between 4 nav tabs (الرئيسية, الأسواق, حجوزاتي, حسابي)."`

---

### 4.2 برومبت توليد صور حزم القات الواقعية (للبطاقات والبانرات)
استخدم هذا البرومبت في Midjourney / DALL-E 3 / Flux لتوليد صور حقيقية عالية الدقة لوضعها داخل بطاقات فيجما:

> **Prompt for Product Photos:**
> `"High-resolution realistic product photograph of fresh premium fresh agricultural shoots (Catha edulis / Qat bundles), tied neatly in traditional bundles, vibrant red tender stems and glossy fresh green young leaves, wrapped in moist protective film, natural sunlight market lighting, commercial e-commerce product photography, macro depth of field, authentic Yemeni marketplace atmosphere, sharp focus, 8k resolution --ar 4:3 --style raw"`

---

### 4.3 برومبت توليد الزخرفة التراثية الصنعانية لخلفية الهيدر (Sana'a Skyline Watermark)
استخدم هذا البرومبت لتوليد خلفية الفكتور التراثية أو طبقة القمريات:

> **Prompt for Heritage Texture:**
> `"Minimalist single-color vector illustration pattern of Old Sanaa traditional Yemeni stone architecture, geometric Qamariya stained glass windows, tower houses, mud-brick palace silhouettes, flat line art, white shapes on solid black background, seamless repeat pattern, clean minimalist lines, Otl Aicher pictogram style, high contrast vector --ar 16:9"`
*(بعد توليدها، حولها إلى فكتور أو اجعلها بيضاء بشفافية 10% فوق خلفية الهيدر الخضراء).*

---

### 4.4 برومبت توليد الشعار المتجهي (Vector Logo Prompt)
إذا أردت إعادة توليد أيقونة الشعار كعنصر مستقل:

> **Prompt for Qatfa Logo Mark:**
> `"Minimalist modern corporate logo mark for 'Qatfa', two elegant stylized fresh agricultural green leaves sprouting dynamically upwards, clean geometric curves, flat vector, solid white silhouette or vibrant emerald green, transparent background, mid-century modernist symbol style, Swiss design, ultra simple, reads at 16px --ar 1:1"`

---

## 5. خطة العمل الميدانية في فيجما لإنهاء العمل في ساعتين

| الخطوة | الوقت المتوقع | الإجراء المطلوب |
| :--- | :--- | :--- |
| **1. ضبط الأساسات** | 15 دقيقة | استيراد خط Cairo، إنشاء المتغيرات اللونية (الأخضر، البرتقالي، الرمادي)، وضبط إطار 393px مع Layout Grid. |
| **2. بناء المكونات الأساسية** | 30 دقيقة | رسم بطاقة القطفة (Master Card) بحجم 172px مع Auto Layout والمتغيرات (طازج / نفد). |
| **3. تصميم الشاشة الرئيسية** | 25 دقيقة | تجميع الهيدر التراثي، البانر الإعلاني، شريط الأصناف، شبكة البطاقات (4 بطاقات مكررة بمحتوى مختلف)، والشريط السفلي مع الـ FAB. |
| **4. اشتقاق شاشة التفاصيل** | 15 دقيقة | تكرار إطار الشاشة الرئيسية، تكبير حاوية الصورة في الأعلى لمعرض صور، وإضافة بطاقة موقع المفرش بالسوق وزري الاتصال والواتساب العريضين. |
| **5. اشتقاق شاشة النشر السريع** | 20 دقيقة | بناء نافذة النشر الخاطف المفتوحة من زر `+`: زر كاميرا كبير، حقل إدخال السعر النقدي، ورقاقات الأصناف المجهزة مسبقاً لاختيارها بنقرة واحدة. |
| **6. ربط البروتوتايب السريع** | 15 دقيقة | ربط بطاقة المنتج بشاشة التفاصيل، وزر `+` بنافذة النشر، والتمرير العمودي (Vertical Scrolling) لشبكة البطاقات. |

---

## 6. إضافات فيجما السحرية الموصى بها (Must-Have Plugins)
1. **Content Reel:** لتعبئة أسماء المقاوتية والأسواق اليمنية والأسعار بنقرة واحدة.
2. **Lucide Icons أو Iconsax:** للحصول على أيقونات الهاتف، الواتساب، الموقع، الكاميرا، والدرع الموثق.
3. **Remove BG:** لتفريغ صور الحزم والشعارات فوراً داخل فيجما دون برامج خارجية.
4. **Stark:** لفحص تباين الألوان تحت ضوء الشمس والتأكد من مطابقة معايير الـ Outdoor High Contrast.
