# LAB 66 — References / المراجع

المطور مرتضى / Developer Mortada · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

Educational references only. This lab's simplified models are labelled in `MODEL_NOTES.md`
and do **not** implement these documents, check compliance with them, or substitute for
design/operations work under them.
مراجع تعليمية فقط. نماذج هذا المختبر المبسّطة موسومة في `MODEL_NOTES.md` ولا تطبّق هذه
الوثائق ولا تفحص مطابقة لها ولا تغني عن أعمال تصميم/تشغيل بموجبها.

1. ICAO, *Annex 14 to the Convention on International Civil Aviation — Aerodromes,
   Volume I: Aerodrome Design and Operations* — background for declared distances
   (TORA/TODA/ASDA/LDA), obstacle limitation surfaces and wind usability concepts
   (simplified here; no Annex 14 procedure is implemented).
2. ICAO, *Doc 9157 — Aerodrome Design Manual* (Parts 1–5: runways, taxiways/aprons,
   pavements, visual aids, electrical systems) — background for runway-length correction
   ideas (elevation/temperature/gradient) and apron/pavement teaching forms used here.
3. FAA, *AC 150/5300-13 — Airport Design* — general airport geometry, runway/taxiway/
   apron design background (not implemented).
4. FAA pavement advisory circulars, AC 150/5320 series (e.g. AC 150/5320-6, Airport
   Pavement Design and Evaluation; AC 150/5335-5, Standardized Method of Reporting
   Airport Pavement Strength — PCN) — background only; this lab's ACN/PCN ratio and CBR
   thickness curve are labelled teaching simplifications, not FAA design or PCN
   determination. Note the industry transition from ACN/PCN to ACR/PCR.
5. ICAO, *Doc 9184 — Airport Planning Manual* — capacity, gate/stand and apron planning
   background (the M/D/1-style delay and stand factor here are labelled simplifications,
   not planning-manual procedures).
6. FAA, *Aviation Environmental Design Tool (AEDT)* and its predecessor INM — named only
   to state what this lab's spherical-spreading noise screening radius is **not**: it is
   not an AEDT/INM model and not a regulatory noise contour.
7. Standard queueing theory (M/D/1) — form of the labelled simplified delay estimate
   (ρ/(1−ρ))·(service/2); real runway delay needs airfield simulation with fleet mix,
   wake separation and weather.
