# CAT 6 Field Validation Tool

![CAT 6 Field Validation Package PWA in its dark theme: Field SOP tab showing the rough-in verification procedure](docs/screenshot.png)


KGS CAT 6 Field Validation Package (SOP, tool comparison, spec language) plus the Structured Cabling Field Verification Checklist, in one offline app.

Rev 1.1 adds current certification and qualification testers (Fluke DSX-602 and the Versiv DSX2 modules, Softing WireXpert, TREND LanTEK IV, AEM TestPro, Fluke LinkIQ, TREND SignalTEK QT, and NetAlly LinkRunner), with manufacturer source links. The comparison states what each tier measures and what it does not.


Version **v00.02.000** (2026-12-04). Full history: [`CHANGELOG.md`](CHANGELOG.md) and Help → Revision log in the app.

- **Web app:** https://thebmgatkgs.github.io/CAT6-Field-Validation-Tool/ (GitHub Pages from `CAT6_Field_Validation_Tool`, root).
- **Windows installer:** the published installer is still [`CAT6.Field.Validation.Tool.Setup.00.01.000.exe`](https://github.com/theBMGatKGS/CAT6-Field-Validation-Tool/releases/download/v00.01.000/CAT6.Field.Validation.Tool.Setup.00.01.000.exe) from the [v00.01.000 release](https://github.com/theBMGatKGS/CAT6-Field-Validation-Tool/releases/tag/v00.01.000). There is no GitHub Actions workflow that builds a new installer. Rebuild locally with `cd electron && npm install && npm run dist` (wine on Linux) to ship `CAT6.Field.Validation.Tool.Setup.00.02.000.exe`. Until that rebuild, the Windows app is the previous content.

## Install and offline use
- The tool runs entirely in the browser; nothing is uploaded.
- After the first visit it works offline.
- To install it as an app:
  - Chrome or Edge: click the install icon in the address bar.
  - iPhone or iPad: Share → Add to Home Screen.

## Build
- Web/PWA: GitHub Pages serves the repo root. Open `index.html`.
- Windows: `cd electron && npm install && npm run dist` (wine needed on Linux) → `electron/dist/CAT6.Field.Validation.Tool.Setup.<version>.exe`.
- Version lives in `index.html` ("Version xx.xx.xxx"); bump `CACHE_NAME` in `sw.js` and add a CHANGELOG entry with each release.
