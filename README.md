# JCP AssetHub

A mobile-first asset register for JC Print & Office and KitaPrint. Staff scan, register and look after devices, and admins run maintenance, audits and reports.

- **Current build:** see [`public/version.json`](public/version.json) (2.10.5 at the time of writing).
- **What changed in each release:** [CHANGELOG.md](CHANGELOG.md).

## How it is built

| Part | Where | Notes |
|---|---|---|
| Frontend | [`public/`](public) | Static PWA on Firebase Hosting. No build step. |
| Backend | [`apps-script/`](apps-script) | Google Apps Script (`Code.gs`, `AssetGroups.gs`) over Google Sheets and Drive. |
| Text reading | Apps Script | OCR.Space reads labels and Groq AI interprets the text. |
| Barcode reader | [`public/vendor/zxing-wasm/`](public/vendor/zxing-wasm) | Vendored, with licence and provenance files. |
| Tests | [`tests/`](tests) | Node unit and mock tests, plus Playwright browser tests. |

## Folders

```
apps-script/      backend source and manifest
docs/             feature notes, one per change (newest: UNIFIED_ASSET_WORKFLOWS.md)
docs/archive/     old release packages, handoff notes and screenshots
docs/assets/      images used by the docs
public/           the app as served by Firebase Hosting
tests/            unit, mock and browser tests (fixtures in tests/fixtures/)
.github/          CI: source checks on every push and pull request
```

## Local checks

Use Node.js 24.

```sh
npm ci
npm test
npx playwright install chromium
npm run test:browser
for file in public/*.js; do node --check "$file" || exit; done
for file in apps-script/*.gs; do node --check < "$file" || exit; done
```

The browser tests use the real frontend with a fake backend and image fixtures. They don't check the live site, phone cameras, real AI answers or writes to Sheets and Drive.

## Configuration and secrets

- `public/api-config.js` has a blank backend URL on purpose. The live site sets its own.
- OCR.Space and Groq keys live in Apps Script Script Properties only. Never put them in frontend files, commits or workflow files.
- Firebase project mappings (`.firebaserc`) and local Apps Script settings (`.clasp*.json`) are ignored by Git. Copy `.firebaserc.example` to start.

## Working on it

- Work on a branch and open a pull request. Don't push to `main`.
- Deployment is done by the owner only. There is no deploy workflow in this repo.
- When the Apps Script changes, both `.gs` files are updated together, and any setup step is named in the release's feature note.
