# LAB 66 — Airport & Airfield Engineering Lab
# مختبر هندسة المطارات والمدرجات والعمليات الجوية الأرضية

**المطور مرتضى / Developer Mortada · Developer: MURTAZA**
MURTAZA ENGINEERING & TECHNOLOGY LABS

Preview / المعاينة (after publish / بعد النشر): https://murtaza-omr.github.io/lab-airport-airfield-engineering/
Repository / المستودع: https://github.com/Murtaza-omr/lab-airport-airfield-engineering
Unified labs platform / المنصة الموحدة: https://murtaza-omr.github.io/murtaza-engineering-labs/
Mortada Platform / منصة المطور مرتضى: https://murtaza-omr.github.io/

## English

Interactive educational university lab, computed entirely in your browser (single `index.html`, no external libraries):

1. **Runway length & declared distances** — labelled ICAO-style educational corrections applied sequentially: elevation +7% per 300 m, temperature +1% per °C above ISA at elevation (ISA=15−6.5·elev/1000), gradient +10% per 1% gradient. TORA/TODA/ASDA/LDA from physical length, clearway, stopway and displaced threshold; margin = TODA − corrected length, with an explicit shortfall warning when negative (the default case).
2. **Wind & orientation** — headwind/crosswind components, plus an editable labelled synthetic 8-sector wind rose (frequency % + representative speed kt, must sum to 100%). Coverage = Σ frequency where crosswind ≤ your limit; both runway directions usable, so tailwind is not deducted (labelled assumption).
3. **Pavement screening (simplified, labelled)** — ACN/PCN ratio comparison (not an official PCN determination) and flexible thickness from a simplified CBR curve t=(180+90·log10(totalReps/10000))·√(10/CBR)·√(wheelLoad/200) mm (not FAA design).
4. **Obstacle limitation (simplified, labelled)** — approach surface height = distance × slope inside a funnel of half-width 150+0.15·distance; outside, transitional height (offset−75)·0.143 governs. Clearance with penetration warning.
5. **Capacity, delay & gates** — effective interval = max(separation, occupancy), throughput = 3600/interval, labelled M/D/1-style delay (ρ/(1−ρ))·(service/2) with over-capacity handling at ρ≥1 (delay shows —, never Infinity), stands = ceil(arrivals × turnaround × factor).
6. **Apron & ground operations** — apron area from stands × footprint × your taxilane factor, fuel storage days, baggage belts required with utilisation.
7. **Noise screening (simplified, labelled)** — single-event spherical-spreading radius r=100·10^((Lref−Lthr)/20), area and population inside. Not INM/AEDT, not a regulatory contour; single-event SEL ≠ Leq.
8. **Strict hourly-operations CSV** — exact header `hour,movements,wind_dir_deg,wind_speed_kt,delay_min`, integer unique hours 0–23, all errors collected with line numbers, any error clears results (no partial/silent fixes). Total/peak movements, movements-weighted wind coverage against your current heading/limit, mean/max delay. The built-in 24-hour sample is synthetic and labelled in the UI and in exports.

Live dashboard with 14 KPIs, real computed canvas charts in every section, event log, CSV/JSON export (formula-injection guarded, data origin labelled, blocked with a message while any input is invalid), full Arabic RTL / English LTR toggle, and the Sabouna AI assistant (red ball, eyes follow your pointer, local answers from live data; general questions go to the Sabouna service — no API key ever).

**Educational only:** not airport or runway design, not operations planning, not code compliance (neither ICAO Annex 14 nor FAA), not a substitute for a licensed engineer or a regulator. Simplified models are labelled in-page and in `docs/MODEL_NOTES.md`.

### How to use
1. Open the preview link (after publish); start at the live dashboard (14 KPIs) and note the default negative TODA margin.
2. Change elevation, temperature and gradient in section 1, then heading and the wind-rose table in section 2.
3. Try ACN/PCN and CBR in section 3; move the obstacle inside/outside the funnel in section 4.
4. Raise demand past throughput in section 5 to see the over-capacity warning; follow stands into apron area in section 6.
5. Paste your operations data in section 8 and press Analyse CSV, or keep the labelled synthetic sample; export CSV/JSON from the dashboard.
6. Ask Sabouna AI (the red ball) about any KPI or section.

### Contact
Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## العربية

مختبر جامعي تعليمي تفاعلي يُحسب بالكامل في متصفحك (ملف `index.html` واحد، بلا مكتبات خارجية):

١. **طول المدرج والمسافات المعلنة** — تصحيحات تعليمية موسومة بأسلوب ICAO تُطبق بالتتابع: الارتفاع +٧٪ لكل ٣٠٠ m، الحرارة +١٪ لكل °C فوق ISA عند الارتفاع، الميل +١٠٪ لكل ١٪. وTORA/TODA/ASDA/LDA من الطول الفيزيائي والطريق الصافي وطريق التوقف والعتبة المزاحة؛ الهامش = TODA − الطول المصحّح مع تحذير قصور صريح عند السلبية (وهي الحالة الافتراضية).
٢. **الرياح والاتجاه** — مركّبات أمامية وعرضية، ووردة رياح اصطناعية موسومة قابلة للتحرير بثمانية قطاعات (تكرار % وسرعة ممثلة kt، المجموع ١٠٠٪). التغطية = مجموع تكرار القطاعات ضمن حد الرياح العرضية؛ الاتجاهان قابلان للاستخدام فلا تُخصم الريح الخلفية (افتراض موسوم).
٣. **فرز الرصف (مبسّط موسوم)** — مقارنة نسبة ACN/PCN (ليست تحديد PCN رسمياً) وسماكة مرنة من منحنى CBR مبسّط t=(180+90·log10(totalReps/10000))·√(10/CBR)·√(wheelLoad/200) بالمليمتر (ليست تصميم FAA).
٤. **تحديد العوائق (مبسّط موسوم)** — ارتفاع سطح الاقتراب = المسافة × الميل داخل قمع نصف عرضه 150+0.15·المسافة؛ وخارجه يحكم السطح الانتقالي (الإزاحة−75)·0.143. خلوص مع تحذير اختراق.
٥. **السعة والتأخير والبوابات** — فاصل فعال = الأكبر بين الفصل والإشغال، إنتاجية 3600/الفاصل، تأخير مبسّط موسوم بأسلوب M/D/1 مع معالجة تجاوز السعة عند ρ≥1 (يظهر — بلا Infinity)، ومواقف = سقف(وصول × استدارة × عامل).
٦. **الساحة والعمليات الأرضية** — مساحة ساحة من المواقف × البصمة × عامل ممرات تدريج تدخله، أيام مخزون وقود، أحزمة أمتعة مطلوبة مع استغلالها.
٧. **فرز الضوضاء (مبسّط موسوم)** — نصف قطر حدث واحد بانتشار كروي r=100·10^((Lref−Lthr)/20) ومساحة وسكان داخله. ليس INM/AEDT ولا محيطاً تنظيمياً؛ وSEL لحدث واحد ليس Leq.
٨. **CSV تشغيل صارم ساعة بساعة** — رأس دقيق `hour,movements,wind_dir_deg,wind_speed_kt,delay_min`، ساعات صحيحة فريدة ٠–٢٣، كل الأخطاء بأرقام أسطرها، وأي خطأ يمسح النتائج كلياً. إجمالي/ذروة حركات، تغطية ريح مرجّحة بالحركات مقابل اتجاهك وحدّك الحاليين، متوسط/أقصى تأخير. عيّنة الـ٢٤ ساعة اصطناعية موسومة في الواجهة والتصدير.

لوحة حية بـ١٤ مؤشراً، رسوم canvas محسوبة حقيقية في كل قسم، سجل أحداث، تصدير CSV/JSON (محمي من حقن الصيغ، مصدر البيانات موسوم، ويُحجب برسالة عند أي مدخل غير صالح)، تبديل كامل عربي RTL / English LTR، ومساعدة صابونة AI (كرة حمراء، عيناها تتبعان مؤشرك، إجابات محلية من بياناتك الحية؛ الأسئلة العامة عبر خدمة صابونة — بلا أي مفتاح API أبداً).

**تعليمي فقط:** ليس تصميم مطار أو مدرج، ولا تخطيط عمليات، ولا مطابقة كود (لا ICAO Annex 14 ولا FAA)، ولا بديل مهندس مرخّص أو جهة تنظيمية. النماذج المبسّطة موسومة داخل الصفحة وفي `docs/MODEL_NOTES.md`.

### طريقة الاستخدام
١. افتح رابط المعاينة (بعد النشر) وابدأ بلوحة التحكم (١٤ مؤشراً) ولاحظ هامش TODA السالب افتراضياً.
٢. عدّل الارتفاع والحرارة والميل في القسم ١، ثم الاتجاه وجدول وردة الرياح في القسم ٢.
٣. جرّب ACN/PCN وCBR في القسم ٣؛ وحرّك العائق داخل القمع وخارجه في القسم ٤.
٤. ارفع الطلب فوق الإنتاجية في القسم ٥ لترى تحذير تجاوز السعة؛ وتابع المواقف إلى مساحة الساحة في القسم ٦.
٥. الصق بيانات تشغيلك في القسم ٨ واضغط «حلّل CSV» أو أبقِ العيّنة الاصطناعية الموسومة؛ ثم صدّر CSV/JSON من اللوحة.
٦. اسأل صابونة AI (الكرة الحمراء) عن أي مؤشر أو قسم.

### التواصل
إنستغرام [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)
