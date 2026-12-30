# TEST_LOG — LAB 66 Airport & Airfield Engineering Lab

Date: 2026-12-30 (16:00 Asia/Baghdad slot). Built locally; not published at test time.
Credit: المطور مرتضى / Developer Mortada.

## Default dashboard values (headless-verified)
Corrected runway 3,567.35 m (display 3,567.3), TODA margin −167.35 m (TORA 3200 / TODA 3400 / ASDA 3350 / LDA 3080, shortfall warning), crosswind 13.79 kt (headwind 11.57), wind-rose coverage 84.0% (SE sector 16.97 kt fails 15 kt limit), ACN/PCN simplified 0.867, simplified CBR thickness 356.73 mm, OLS clearance +15.0 m, throughput 40.0 mov/h, simplified delay 4.25 min (ρ=0.85), stands 26, fuel 6.0 days, baggage belts 3 (90%), noise screening radius 3,162.28 m, population in radius 25,133. Apron 112,320 m². Synthetic CSV sample: total 456 movements, peak 34 @16:00, movements-weighted wind coverage 92.76%, mean delay 4.09 min, max 8.6 min.

## Builder self-test
- `node --check`: all 3 inline scripts pass.
- Headless DOM harness (Node vm + stubs, 390 px): 38/38 checks pass (defaults, ρ≥1 delay null, freq-sum clearing, transitional OLS, invalid-input clearing, strict CSV errors, injection guard, Sabouna routing).

## 20 independent tester agents (2026-12-30)
Angles: 1 runway math PASS · 2 wind/rose PASS (3 low) · 3 pavement PASS · 4 OLS PASS (3 low) · 5 capacity/delay FAIL-minor (stands ceil float overshoot) · 6 apron/fuel/baggage PASS · 7 noise PASS (1 low) · 8 CSV strict PASS · 9 bilingual PASS (minor) · 10 dashboard/stale PASS (minor) · 11 animation v2 PASS · 12 Sabouna PASS · 13 exports FAIL (medium: inputs missing from CSV, CSV rows missing from JSON) · 14 mobile/a11y PASS (minor) · 15 docs PASS · 16 security PASS · 17 charts FAIL-narrow (no negative margin bar, Arabic rose labels English) · 18 input validation PASS (1 medium-low: CSV movements unbounded) · 19 identity/honesty PASS · 20 code quality PASS.

## Bugs fixed after the 20-tester round
- Exports: all numeric inputs added to CSV (`9-inputs`) and as numbers in JSON; section-8 CSV rows in CSV export and rows+raw text in JSON (`operationsCsv`); CSV UTF-8 BOM + charset; `csvCell` leading-whitespace/`|` formula guard + CR quoting; null → empty CSV cell; sector freq/speed origin `input`; noise screening disclaimer row; stale export-blocked status cleared when inputs fixed (numeric and CSV paths).
- Charts: negative TODA margin bar added (section + dashboard); Arabic sector labels on rose charts (short forms to avoid phone overlap); zero bars draw no stub; negative value labels below bar; pavement curve range includes marker CBR; delay chart shows red over-capacity marker at ρ≥1 and localized mov/h label.
- Wind: float-dust crosswinds snap to 0.00; failing sectors listed even when frequencies ≠100%; frequency tolerance 0.01+EPS; crosswind limit 0 allowed.
- Capacity/baggage: ceil epsilon (exact-integer stands/belts no longer overshoot); interval shown at 1 dp.
- Wording/disclosure: margin exactly 0 and OLS clearance exactly 0 worded correctly; OLS funnel-edge discontinuity disclosed AR+EN; noise plausibility warning (gap >50 dB or radius >50 km); cross-field `aria-invalid` (displaced/physical, threshold/reference); headwind Arabic term «الأمامية»; equation-box parentheticals bilingual; KPI precision raised (ratio 0.867, OLS +15.0, simplified labels).
- CSV: movements capped at 100,000/hour; duplicate hour flagged even when the first row had another error.
- Sabouna: message typed during an in-flight request is kept in the input, not lost.
- Docs: README Arabic CBR formula added; MODEL_NOTES export/CSV/OLS/noise clarifications.

## Rechecks
- 3 independent retest agents (exports+charts / wind+capacity+CSV+Sabouna / general regression): all PASS after one extra fix found by retest A (export status also cleared on CSV-only fix; short Arabic rose labels). Retest B: 12/12 items PASS. Retest C: 14 KPI defaults, 114/114 i18n keys, no opacity:0, no API-key field, contact/credit intact.
- Coordinator final check: `node --check` 3/3 pass; grep checks (no `opacity:0`, no API-key/password input, @hd34/+17633422732/+447576061496 and credit present).

## Not tested
- Real iPhone render/animation (needs Mortada's phone after publish).
- Live Sabouna POST (verified by code inspection: exact endpoint, `{message,project,lang,history≤10}`, honest failure).
- Real-browser pixel rendering of charts/hero (headless DOM + code/geometry simulation only).
- Accessibility with a real screen reader; Windows Excel opening of exported CSV (BOM added for it).
