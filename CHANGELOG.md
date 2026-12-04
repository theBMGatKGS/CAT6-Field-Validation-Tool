# Changelog — CAT 6 Field Validation Tool

## v00.02.000 — 2026-12-04
- Tool Comparison now separates verification, qualification, and certification, and states what each tier measures and what it does not.
- Adds current certifiers from manufacturer pages: Fluke DSX-602 (DSX-600 is discontinued), DSX2-5000, DSX2-8000, Softing WireXpert 500 and 4500, TREND LanTEK IV, and AEM TestPro CV100. VIAVI Certifier10G and Certifier40G are listed as discontinued, supported through 30 June 2029.
- Adds qualification testers: Fluke LinkIQ / LinkIQ Duo, TREND SignalTEK QT, and NetAlly LinkRunner AT (the handheld line formerly sold by NetScout). Adds the TREND VDV II Pro as another verifier.
- Corrects the DSX-600 card. The handbook states TIA-1152 Level IIIe and IEC 61935-1 Level IV for Category 6A. The previous “Level IV” label treated that IEC level as a TIA level. The DSX-600/602 does not load-test PoE, negotiate link speed, measure DC resistance unbalance, or certify Category 8.
- Spec language and the checklist closeout block now call for a Level IIIe certifier, and for Level 2G when Category 8, alien crosstalk, or DC resistance unbalance is required. Report formats include LinkWare, eXport, AnyWARE, and TestDataPro.
- Claims that were not on a manufacturer page are marked rather than filled in. Source links are in the Tool Comparison tab. They are ordinary links; the app does not fetch them, so offline use is unchanged.
- Service worker cache name bumped to `cat6-field-validation-00-02-000`.
- No new Windows installer is published with this revision. The repo has no workflow that builds one. `npm run dist` in `electron/` is still the way to produce `CAT6.Field.Validation.Tool.Setup.00.02.000.exe`.

## v00.01.000 — 2026-10-12
- First build. Combines two KGS source documents into one offline web app (PWA) and a Windows installer.
  - `index.html`: "CAT 6 Field Validation Package — KGS" (Rev 1.0, May 2026), UI unchanged.
  - `checklist.html`: "Structured Cabling Field Verification Checklist — CAT 5/5e/6/6A", UI and form logic unchanged, shown as tab ② inside the package and also usable on its own.
- Tab order: ① Field SOP · ② Field Checklist · ③ Tool Comparison · ④ Spec Language. Tabs open from the URL hash (e.g. `index.html#checklist`).
- Google Fonts (Barlow, Barlow Condensed, IBM Plex Mono) bundled locally in `fonts/` so the app looks the same offline.
- Service worker caches the whole app for offline use from a GitHub Pages path; opening `index.html` from disk works without it.
- Electron wrapper in `electron/`; `npm run dist` builds `CAT6.Field.Validation.Tool.Setup.00.01.000.exe` (NSIS).
- App version shown in the header ("App: Version 00.01.000") and footer.
- Help panel (Quick Start, per-tab help, FAQs, Install & privacy, Disclaimer) and Revision log, modeled on PipeCAD Project Merge.
