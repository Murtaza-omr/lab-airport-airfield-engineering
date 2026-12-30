# LAB 66 — Model Notes / ملاحظات النموذج

Airport & Airfield Engineering Lab — مختبر هندسة المطارات والمدرجات والعمليات الجوية الأرضية
المطور مرتضى / Developer Mortada · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

**Educational only.** Every model below is simplified and labelled in-page. Nothing here is
airport/runway design, operations planning, or code compliance (ICAO Annex 14, Doc 9157 and
FAA advisory circulars are references only — see `REFERENCES.md`), and nothing substitutes a
licensed engineer or a regulator.
**تعليمي فقط.** كل نموذج أدناه مبسّط وموسوم داخل الصفحة. لا شيء هنا تصميم مطار/مدرج أو تخطيط
عمليات أو مطابقة كود، ولا بديل عن مهندس مرخّص أو جهة تنظيمية.

## 1. Runway length corrections & declared distances
- `f_elev = 1 + 0.07·elev/300` (+7% per 300 m elevation)
- `ISA = 15 − 6.5·elev/1000` (°C); `f_temp = 1 + 0.01·(Tref − ISA)` (+1% per °C above ISA;
  below ISA the factor drops below 1 in this teaching form)
- `f_grad = 1 + 0.10·gradient%` (+10% per 1% gradient)
- `L_corrected = L_basic · f_elev · f_temp · f_grad` (sequential)
- `TORA = physical`, `TODA = TORA + clearway`, `ASDA = TORA + stopway`,
  `LDA = physical − displaced` (displaced must be < physical)
- `margin = TODA − L_corrected`; negative ⇒ explicit shortfall warning.
- Defaults: basic 2400 m, elev 500 m, Tref 35 °C, gradient 0.8% ⇒ ISA 11.75 °C,
  factors 1.11667 × 1.2325 × 1.08, corrected ≈ **3567.35 m**; physical 3200, clearway 200,
  stopway 150, displaced 120 ⇒ TORA 3200, TODA 3400, ASDA 3350, LDA 3080, margin ≈ **−167.35 m**.
- Limits: no aircraft performance, weight, flap, wind, runway surface state, obstacle
  departure profile or declared-distance optimisation. Real runway length comes from
  aircraft flight-manual performance and the applicable design code.

## 2. Wind components & wind-rose coverage
- `headwind = V·cos(wind_dir − heading)`, `crosswind = |V·sin(wind_dir − heading)|`
  (wind_dir = direction wind comes **from**). Defaults heading 90°, wind 140°/18 kt ⇒
  headwind ≈ **11.57 kt**, crosswind ≈ **13.79 kt** (limit 15 kt).
- Editable 8-sector rose (labelled synthetic sample): N 10%/14 kt, NE 14/16, E 22/18,
  SE 16/24, S 10/15, SW 12/18, W 8/16, NW 8/11 (sum 100%). Frequencies must sum to
  100 ± 0.01 or coverage is cleared with a bilingual error (no silent normalisation).
- `coverage = Σ freq%` over sectors with `crosswind ≤ limit` at the representative speed.
  Default: SE crosswind ≈ 16.97 kt > 15 fails ⇒ coverage **84%**.
- Both runway directions are assumed usable, so tailwind in one direction is headwind in
  the opposite and is **not** deducted (labelled). Real usability also limits tailwind,
  gusts, visibility and surface condition, and uses full wind statistics, not one
  representative speed per sector.

## 3. Pavement screening (simplified, labelled)
- `ratio = ACN/PCN` — a teaching comparison only, **not** an official PCN determination
  and not a bearing-strength assessment (modern ACR/PCR differs). Defaults 52/60 ≈ **0.87**.
- `totalReps = departures/yr × design life` (defaults 12000 × 20 = 240000).
- `t_mm = (180 + 90·log10(totalReps/10000))·√(10/CBR)·√(wheelLoad_kN/200)` — a labelled
  simplified CBR curve, **not FAA design** (no layer structure, materials, climate,
  gear geometry or load spectra). Defaults CBR 8%, wheel load 220 kN ⇒ t ≈ **356.7 mm**.
- If the formula yields t ≤ 0 (tiny repetitions) the section is rejected with an error
  instead of displaying a meaningless thickness.

## 4. Obstacle limitation (simplified, labelled)
- `approach_h = distance · slope` (default 3000 m × 2% = **60 m**).
- `funnel_half = 150 + 0.15·distance` (default 600 m).
- If `offset ≤ funnel_half`: approach surface governs, `allowable = approach_h`.
  Else transitional governs: `allowable = (offset − 75)·0.143` (14.3% from a 75 m
  strip half-width).
- `clearance = allowable − obstacle_h` (default 60 − 45 = **+15 m**; negative ⇒
  penetration warning).
- Limits: single obstacle, two surfaces only. Not a full Annex 14 OLS (no inner approach/
  transitional, balked landing, conical or outer horizontal surfaces, no code-number
  variations, no survey).

## 5. Capacity, delay & gates
- `interval = max(separation, occupancy)` (defaults max(90, 55) = 90 s);
  `throughput = 3600/interval` = **40 mov/h**.
- `ρ = demand/throughput` (34/40 = **0.85**).
- Simplified M/D/1-style delay: `delay_min = (ρ/(1−ρ))·(service_min/2)`,
  `service_min = interval/60` ⇒ (0.85/0.15)·0.75 = **4.25 min**.
- At ρ ≥ 1 delay is undefined: KPI shows — with an over-capacity warning (never Infinity).
- `stands = ceil(arrivals/h × turnaround_h × factor)` = ceil(18 × 1.25 × 1.15) = **26**
  (factor is a labelled user input).
- Limits: no aircraft mix/wake categories, weather, taxiway/runway-exit geometry, parallel
  runways, ATC procedures or schedule peaking. Not an airfield simulation.

## 6. Apron & ground operations
- `apron = stands × (standW × standL) × taxilane_factor`
  = 26 × (45×60) × 1.6 = **112,320 m²** (11.23 ha). Factor is a labelled user input;
  no stand geometry, wingtip clearance, equipment staging or service-road layout.
- `fuel_days = storage × usable% / daily_uplift` = 6000 × 0.85 / 850 = **6.0 days**.
- `belts = ceil(bags/flight × flights/h / belt_capacity)` = ceil(180×18/1200) = **3**,
  utilisation = 3240/(3×1200) = **90%**.

## 7. Noise screening (simplified, labelled)
- `r = 100·10^((Lref − Lthr)/20)` — spherical spreading only. Defaults Lref 95 dB at
  100 m, threshold 65 dB ⇒ r ≈ **3162 m**; `area = πr²` ≈ 31.42 km²;
  `population = area × density` = 31.42 × 800 ≈ **25,133 people**.
- Threshold must be below reference level or the section is rejected.
- Limits: **not INM/AEDT and not a regulatory contour.** Ignores atmospheric absorption,
  terrain shielding, flight tracks, fleet mix, operations count and time of day.
  A single-event level (e.g. SEL) is not cumulative Leq/Ldn; population-in-circle is a
  screening estimate at constant density, not measured exposure.

## 8. Strict hourly-operations CSV
- Header exactly `hour,movements,wind_dir_deg,wind_speed_kt,delay_min` (BOM stripped,
  CRLF accepted, trailing blank lines ignored; 200 KB / 5000-row caps checked first).
- Per row: exactly 5 strict decimal fields; hour integer 0–23 and unique; movements
  integer ≥ 0; wind direction 0–360; speed 0–100 kt; delay 0–600 min. **All** errors
  are collected with line numbers (bilingual); any error clears all CSV results — no
  partial results, no silent fixes/coercion.
- Outputs: total movements; peak hour and its movements; **movements-weighted** wind
  coverage = % of movements whose crosswind (vs current section-2 heading) ≤ current
  limit; mean delay = arithmetic mean of hourly delay_min; max delay.
- Built-in sample: labelled synthetic 24 hours, peak 34 movements at 16:00, total 456
  movements. It is generated teaching data, not a real airport. Editing the text or
  importing a file relabels the origin as user-entered; origin is carried into exports.

## Cross-cutting guards
- Invalid input in any section ⇒ that section shows — with bilingual errors, dependent
  sections (6 needs 5) clear too, and exports are **blocked with a message** until all
  sections (including wind-rose coverage and CSV) are valid.
- No NaN/Infinity is displayed: non-finite results reject the section/CSV; ρ ≥ 1 delay
  and undefined coverage show —.
- CSV export is formula-injection guarded (cells starting `= + - @` prefixed with `'`,
  fields quoted as needed); JSON export carries all inputs plus results and data origin.
- Sabouna AI answers lab keywords locally from live state; general questions POST to the
  Sabouna service with at most the last 10 history turns. There is no API-key field.

- CSV wind coverage shows — when total movements = 0 or section 2 is invalid (no division by zero). Movements per hour are capped at 100,000 by the strict parser.
- Exports: CSV (UTF-8 BOM) and JSON both carry all numeric inputs, section results and the section-8 CSV rows (JSON also the raw CSV text), so results are reproducible from the export.
- OLS simplified surfaces do not meet continuously at the funnel edge; allowable height can jump when crossing it (disclosed in-page).
- Noise screening warns when the reference-to-threshold gap exceeds 50 dB or radius exceeds 50 km (extrapolation beyond plausible screening range).
