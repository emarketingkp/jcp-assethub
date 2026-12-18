# JCP AssetHub: handover guide

Written 18 Dec 2026 for the team taking the project over. Start here: this page says where everything is, what was decided and why, what's waiting, and how the work was done. The detailed documents it points to are all in this repository.

## 1. The app in one minute

JCP AssetHub is a mobile-first asset register for JC Print & Office and KitaPrint.
- **What staff do:** photograph or scan equipment labels (PCs, laptops, monitors, printers, phones, machines) to register or update assets.
- **What else it tracks:** where each asset is, who has it, repairs, physical audits and reports.

| Part | Where | Notes |
|---|---|---|
| Frontend | `public/` | Static web app on Firebase Hosting, installable on a phone. No build step. |
| Backend | `apps-script/Code.gs`, `apps-script/AssetGroups.gs` | Google Apps Script web app, with Google Sheets as the database and Google Drive for photos. Always deploy the two files together. |
| Label text | Apps Script | OCR.Space reads the text. Groq AI (model `openai/gpt-oss-20b` by default) sorts it into fields and quotes the label line for each value. |
| Barcodes | `public/vendor/zxing-wasm/` | ZXing reader 3.1.5, with licence and source notes. The phone's own BarcodeDetector is used first where it exists. |
| Tests | `tests/` | Node unit and fake-backend tests, plus Playwright browser tests. |

**Roles**
- **Guest:** browses and adds new assets.
- **Staff:** day-to-day work.
- **Admin:** settings, plus actions that can't be undone.

## 2. Where everything is

### Branches

| Branch | State | What's on it |
|---|---|---|
| `main` (remote) | 2.10.5, merged 13 Nov 2026 (PR #12) | The current app. Ready to deploy; the 2.10.5 fixes are not yet confirmed on a real phone. |
| `design/2.11-categories` (this branch) | Local, **not pushed yet** | No app code: design documents, mockups, this guide and the speed research. Specifically: the 2.11 design and desktop and phone mockup, the scanning redesign and its simulation, and the speed research. |
| `chore/repo-tidy` | Local, **not pushed yet** | Moves old release notes and screenshots from the root into `docs/archive/`, adds `.gitattributes` and rewrites `README.md`. Docs only. Merge it before or after this branch; neither touches the other's files. |
| `origin/fix/photo-save-race` | Pushed, not merged | Keeps selected photos attached when saving. 1 commit on top of `main`. |
| `origin/fix/similar-asset-grouping` | Pushed, not merged | Restores grouping of similar assets in the register. Contains the photo fix above, so merging this one merges both. |
| `origin/release/2.9.0` | Pushed, not merged | The recorded 2.9.0 release. Commit `513761d` ("Stop serial camera synchronously when its popup closes") is not on `main`. On `main`, the serial camera stops only when the popup's `close` event fires (`public/asset-media.js:17`). Decide whether to carry it over. |
| `backup/local-2.10.0-before-sync`, `ui/usability-overhaul` | Old | Already in `main`. Safe to delete once you agree. |

Every other remote branch is already merged into `main`.

### Documents

| Read | For |
|---|---|
| `README.md` (also rewritten on `chore/repo-tidy`) | Set-up, local checks, secrets |
| `CHANGELOG.md` | What changed in each release |
| `docs/*.md` | One note per feature change, oldest to newest. The newest is `UNIFIED_ASSET_WORKFLOWS.md`. The earlier speed work is in `PERFORMANCE_AND_FAST_ENTRY.md`. |
| `docs/superpowers/specs/2026-12-16-category-tabs-design.md` | The 2.11 design: category tabs, fields the Admin can customise, the theme, and the four desktop revisions and phone layout with the reason for each change |
| `docs/superpowers/specs/2026-12-18-scan-module-design.md` | The scanning redesign: what's wrong today (with line references), the research, the design, and what running the app's real reader and parser showed |
| `docs/OPTIMIZATION_RESEARCH.md` | Speed research for every module, ranked, with sources |
| `docs/mockups/2.11-categories/index.html` | Clickable 2.11 mockup (desktop and phone) |
| `docs/mockups/scan/index.html` | Scanning simulation, running the app's own barcode reader and parser |
| `HANDOFF_NOTES.md` (moved to `docs/archive/HANDOFF_NOTES_2.10.0.md` on the tidy branch) | Deploy steps and test status as of 2.10.0 |

## 3. How the project got here

### V1.9 to V2.6 (up to 16 Oct 2026): foundation
- **V1.9:** reliable phone saving through a form-and-iframe transport for login, OCR and writes. Separate live scanner and label-photo modes. Scan became the main phone action.
- **V2.3:** phone-first navigation, and scanning inside an audit with a server snapshot of the expected assets.
- **V2.5:** an audit checklist, readable reports, a CSV export, an A4 print layout, and a comparison before merging two records.
- **V2.6:** scan-to-update with field-by-field reconciliation, and a choice of main photo.

### V2.7 to V2.9 (19 to 23 Oct): recognition and data entry
- **V2.7:**
  - Groq extraction that records the label text behind every field.
  - Several photos per scan, with conflicts shown for review.
  - Cautious match suggestions against existing assets.
  - A local dictionary for brands and categories (`public/data/input-knowledge.json`).
  - Barcode values need approval before they are used as a serial.
  - Faster search, measured at 209 ms → 48 ms median for 1,000 records.
- **V2.8 (deployed 22 Oct):** direct scan saves, and simple main and linked assets in place of equipment sets.
- **V2.9 (23 Oct):** one shared editor for creating and editing, optional asset names, staff-only private fields, several matching units at once, and draft recovery.

### 2.10.0 (30 Oct, merged 2 Nov): usability overhaul
This came from a review in which users found the app hard to read, with scattered buttons and dead ends. Two code audits found about 88 issues.

What changed:
- **Readability:** larger text and one main button colour.
- **Nothing stuck:** an "On this device" screen to retry, edit or discard drafts and unsent saves.
- **One action pattern:** a main button plus a ⋯ menu, and Back that returns where you started.
- **Undo for every record:** restore, unmerge, archive, and cancel or reset audits.
- **Security fixes:** status rules on old routes, only registered photos served, guest-safe reports, and no hard-coded admin password.

### 2.10.1 to 2.10.5 (10 to 13 Nov): stabilisation
- **Photos and saving:**
  - Photos are copied into the app the moment they're picked, because Android only lends a picked file briefly.
  - Saves that fail on a dropped connection retry by themselves.
- **Messages:** plain-language error messages.
- **Asset details:** Overview, Photos and Activity tabs.
- **Admin:** can delete trial assets; their history is kept.

### 2.11 design (16 to 18 Dec): category tabs, customisable fields, theme
**Requirements**
- Tabs per family: Devices, Mobile, Access keys, Accounts, Stationery & supplies.
- Types inside each tab, each type with its own fields.
- Admin adds, removes, hides and reorders fields without a developer.
- Grouping in every tab, a dashboard gallery per site and tab, and a proper JC Print theme.

**How the design changed**

| Revision | What changed | Why |
|---|---|---|
| 1 | Field library, a template per type, and an inline Customise mode | |
| 2 | Rebuilt desktop-first to the general design rules | |
| 3 | Customise fields became its own page per tab | Kept separate from editing an asset |
| 4 (approved 18 Dec) | One list with foldable group headers; editing in the side panel; common desktop habits (double-click to edit, right-click menus, Ctrl/Shift-click, drag onto a group, keyboard), all with Undo | The owner found drill-in folders "unconventional" and asked for it to "feel natural" |
| Phone layout (after approval) | Bottom bar with Scan, category chips, one grouped list, details and edit pages that slide over, long-press or Select to pick several, a More page | Tested at 360–600 px; not reviewed by the owner yet |

**Not started:** app code for 2.11. The design lists what the builders still have to decide, and the tests they must write.

### Scanning redesign (18 Dec): design and simulation
The current scanner looked "the same everywhere". The owner asked for a critical redesign, tested end to end.

**The simulation**
- **One scanner for every entry point:** the Scan button, Update from scan, Audit and a Serial field.
- **Instant answers:** every code in view is looked up together, and a known code answers in under a second.
- **Decision before forms:** you see "found / new / same model as another" before any form opens.
- **Updates show only differences,** with a guard when a label seems to come from another device.

**Revision 2** draws real-style labels with real barcodes and runs the app's own code on them:
- the ZXing reader;
- `AssetCode.classify`;
- the local dictionary;
- `AssetRecognition.fromOcr` / `attachAi` / `consolidate`;
- a line-by-line port of the server's matching.

Only the camera, OCR and AI answers are pretend. This exposed real problems: the barcode worker misses codes on busy labels, and regulatory "Model:" codes create conflicts. The full list is section 7 of this guide.

**Testing:** every combination of label and entry point (32 runs) was tapped through at phone size in a desktop browser. No real phone was available.

### Speed research (18 Dec)
Four reviews covered the server, app start-up and the register, scanning and photos, and web best practices. I re-checked the top claims in the code myself. Results are in `docs/OPTIMIZATION_RESEARCH.md`. Summary in section 7.

## 4. How we work (keep these)

These are the owner's development rules, and the project followed them throughout.

1. **Discuss first, mockup before code.** Nothing is built until the owner approves a clickable mockup. Check mockups against Nielsen's 10 heuristics and at about 800 px wide; bars must not wrap.
2. **Branches only.** Never push to `main` and never deploy. The owner merges and deploys. Use neutral branch names.
3. **A fix comes with a test** that fails before and passes after. Run the whole suite as CI does. CI must pass on the pushed branch before anything is called done.
4. **UI changes come with before and after screenshots** from a real browser.
5. **Live tests touch only the test record,** and every change is put back afterwards. The owner signs in; never type or ask for passwords on the live site.
6. **Undo instead of "are you sure".** Ask first only when something can't be undone.
7. **No secrets in the repo.** The OCR.Space and Groq keys live in Apps Script Script Properties only.
8. **Test with made-up data.** Never commit real customer files, order PDFs, spreadsheets or letters.
9. **Release gate:**
   - data checked on a copy first;
   - roles tested;
   - the full suite and CI pass;
   - a live-like check done;
   - the rollback known (previous build, and whether the data shape changed);
   - the docs updated.
10. **After a deploy:**
    - Do every check in the deploy note.
    - Reload old tabs; the app has its own "new version" check.
    - Do one real action on the test record and reverse it.
    - Write down what you found.

## 5. House UI rules

Check every screen against these before calling UI work done. They come from the owner's own review on a phone: "if I struggle to read it, other users will struggle more".

**House rules**
- Read-only information must not look like a button or an input.
- Each screen has one clear main action.
- Show only what the task needs. Secondary things are side notes, not rows or big cards.
- Nothing is a dead end: anything created can be removed, undone or left.
- Cancel, close and Back return to the exact screen the task started from, one level at a time.

**Layout**
- **One glance:** within a few seconds of opening a page, the user knows what needs attention, how much there is, and what to do next.
- **Search** sits on the left of every toolbar.
- **The final action** sits top-right.
- **Repeating controls** never move between pages.
- **Colour only when it means something:** red is a problem, amber means check, green means done.
- **Hide what a role can't use;** don't grey it out.
- **Clicks never jump the page,** and the scroll position is kept on refresh.

**Phone**
- Touch targets are at least 44 px, with space between them.
- Frequent actions sit at the bottom, within thumb reach.
- A menu opens next to its button. Use a bottom sheet only for a button at the bottom.

**Popups (toasts)**

| Kind | How long it stays |
|---|---|
| Confirmation | 3 s |
| Confirmation with a button (e.g. Undo) | 6.5 s |
| Plain error | 8 s |
| Error with a button (e.g. Try again) | Until dismissed |

- Popups never cover the task's own buttons. While a form is open on a phone, they show at the top.

**Response time**
- Aim for about 400 ms per interaction. Show no spinner before about 1 s. After 10 s, show real progress.
- The screen never waits for Apps Script after a tap: answer from the data on the phone, then sync quietly.

## 6. Admin customisation rules (for 2.11)

2.11 lets the Admin change fields without a developer. The pattern comes from another live project of the owner's:
- **Defaults first.** Defaults work with zero setup. The first change creates the saved settings.
- **One settings record per area,** with a revision number. A save is refused if a newer revision exists. Lists are merged by id so that deleted items stay deleted.
- **Records keep the fields they were saved with,** so old records still display after a form changes.
- **Server-side checks.** The server must refuse what the app hides; a permission that only hides a button is not a permission. Gate on the permission, not on a role name.
- **Logging and Undo.** Every admin change is logged (who, when, what) and can be undone.

**Tests every project needs**
- Each setting survives a reload and shows on a second device.
- Two admins editing at once lose or resurrect nothing.
- A role without a right can't see the page, and the server refuses the write.
- Disabling a login stops it straight away.
- A Required field blocks saving, and a Hidden field never appears.
- Old records still display after a form change.
- The last Admin can't be removed or demoted.

## 7. What's waiting, in the order I'd do it

### A. Before anything new
1. **Push this branch and `chore/repo-tidy`, then open pull requests.** Check push access to the company repo first; in October the personal account had none.
2. **Merge the two fix branches** (`fix/similar-asset-grouping` brings both). Decide on the 2.9.0 camera commit `513761d`.
3. **Deploy 2.10.5 and confirm it on real Android phones:** photo registration, saving, and the automatic retry. Check sync times under System Setup → System.
4. **Fix the browser tests.** They have failed since 2.10.0 because they expect the old screens, so CI checks less than it seems. Unit tests (re-run 18 Dec): 161 pass. 1 fails, `tests/barcode-vendor.test.js`, only because it needs `npm ci` first.
5. **Remove the old asset form and set flow,** leaving the unified editor as the only path.

### B. Speed
Details are in `docs/OPTIMIZATION_RESEARCH.md`. First, time an empty server call: that shows how much of each call is Google's fixed start-up cost.
1. **Server: skip work when nothing changed.** Every sync reads about 12 whole sheets even when nothing changed (`Code.gs:389`). A change counter in Script Properties would answer "nothing new" at once. This is most of the measured 8 s, on every launch and every 60 s.
2. **Server: cache sign-in checks.** Every signed-in request reads the whole Sessions and Users sheets (`Code.gs:2093`). Cache the result for 1–2 minutes.
3. **Start-up: use the saved copy first.** The service worker fetches every app file from the network on each launch. Serve the saved copy first.
4. **Register: stop re-downloading every asset's details** after each launch.
5. **Scanning: shrink photos and skip unneeded AI calls.** Shrink photos to about 1,600 px before OCR; photos up to 2 MB are sent untouched today. Skip OCR and AI when a scanned tag has already identified the asset. In the audit, use the barcode result without waiting for OCR.

### C. Scanning redesign: parser and reader fixes found by the simulation
1. **Barcode worker misses codes.** `public/barcode-worker.js` runs its harder pass only when nothing but QR codes was found, so it misses the S/N on a phone box. Add one harder pass on a still frame (about 20 ms on a desktop).
2. **Regulatory codes taken as the model.** "Model: C634A" (Epson) and "Model: SM-A155F/DSN" (Samsung) are regulatory codes, but the local parser takes them as the model. The design asks the user to pick before matching; the app already holds matching back until the conflict is resolved (`app.js:3547`).
3. **Memory line kept whole.** "Memory: 6 GB / 128 GB" is kept as one RAM value. Split it into RAM and storage.
4. **Duplicates and web addresses.** The same label line can be kept twice under two names, and web addresses ("Default access: http://…") are kept as details.
5. **Confirmed values marked "guessed".** When the dictionary guessed a value and the AI quoted the label for the same value, the merged result stays marked as guessed.
6. **Wrong reason text.** `Code.gs` `suggestUniversalMatches_` labels a service-tag match "exact JCP Asset ID".
7. **The main Scan page's live reading.** It is off on a phone's first camera start (`app.js:3257`), has no ZXing fallback, so it never reads live on iPhone, and acts only on the first code it sees.

### D. 2.11
The owner approved desktop revision 4; the phone layout has not been reviewed. Build it in small releases once the design is signed off:
1. field library and templates;
2. Customise fields;
3. tabs and types;
4. theme;
5. dashboard gallery.

### E. Questions only the owner can answer
1. **Which OCR.Space plan is the key on?** The free plan rejects files over 1 MB and allows 500 calls a day.
2. **What daily AI limit does the Groq account show?** Groq's page lists `gpt-oss-20b` at 100 calls a day on some plans, below the app's own 30-per-hour limit.
3. **Does everyone use the app through one Google account?** Apps Script allows 30 calls at once per user, which matters on audit days.
4. **Should found assets be visible to guests, read-only?** Today every match action sends a guest to a sign-in prompt.

## 8. Running things locally

**Checks** (Node.js 24):
```sh
npm ci
npm test
npx playwright install chromium
npm run test:browser          # currently fails: see 7A.4
for file in public/*.js; do node --check "$file" || exit; done
for file in apps-script/*.gs; do node --check < "$file" || exit; done
```

**Mockups:**
- The 2.11 mockup opens straight from the file.
- The scanning simulation loads the app's barcode reader, so it must be served over http from the repository root:
```sh
python -m http.server 8765 --bind 127.0.0.1
# then open http://127.0.0.1:8765/docs/mockups/scan/
```
- The simulation's panel shows which real modules loaded. It needs internet once, for the QR printing library.

**Deploying** (the owner does this):
1. Test on a copy of the data.
2. Deploy `public/` to Firebase Hosting.
3. Replace both `.gs` files in Apps Script and deploy a new version.
4. Run any setup function named in the release's feature note (for example `setupAssetGrouping()`).
5. Check that System Setup → System shows the new backend version.

**Script Properties used by the backend** (names only; never commit the values):
- `OCR_API_KEY`
- `GROQ_API_KEY`
- `GROQ_MODEL` (optional)
- `INITIAL_ADMIN_USERNAME` and `INITIAL_ADMIN_PASSWORD` (new database only)
