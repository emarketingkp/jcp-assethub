# Speed research, module by module

Date: 18 Dec 2026. Research only: nothing here has been changed in the app.

**Method**
- Four read-only reviews covered the server, app start-up and register, scanning and photos, and sourced web guidance.
- Each item's **Checked** column says whether I confirmed it in the code myself (Yes) or took it from a review (Review).
- The seconds are estimates from counting server calls, not measurements, except where marked as measured.

**What we know for certain:** on 20 Oct 2026, from outside, loading the starting data took 6.5 s, and checking for changes took 8 s while returning nothing new (docs/PERFORMANCE_AND_FAST_ENTRY.md). Almost every finding below comes back to that: each server call costs seconds, and the app makes more calls than it needs.

## Do these first
In order of time saved for everyone, every day:

1. **Answer "nothing changed" without reading the sheets** (Server 1). This saves most of the 8 s on every launch and every 60 s background check.
2. **Stop reading the Sessions and Users sheets on every request** (Server 2). This adds seconds to every call while signed in.
3. **Start the app from its saved files** (Start 1). The register would show at once instead of after about 23 file checks.
4. **Stop re-downloading every asset's details on each launch** (Register 1). Hundreds of background calls compete with what the user is doing.
5. **Shrink photos before OCR, and don't spend AI calls when a barcode already answered** (Scan 1–3). This is faster, and it may fix failures: see question 1.

Before changing anything, time an empty server call that returns `{}`. That separates Google's fixed start-up cost (which we can't remove) from the sheet reading (which we can).

## Server (Apps Script)

| # | What happens now | Fix | Saves | Effort | Checked |
|---|---|---|---|---|---|
| 1 | **Every sync reads everything.** Even when nothing changed, it reads the Assets, Categories, Sites, Areas and CustomFields sheets, the whole activity log, Maintenance, AuditEntries and Audits (`Code.gs:389`). | Keep a change counter in Script Properties and raise it on every write (`invalidateDataCache_`, `Code.gs:2290`). If the phone's copy is current, reply "unchanged" straight away. Run a full sync now and then, to catch edits made directly in the sheet. | ~6 s of 8, on every check | M | Yes |
| 2 | **Every signed-in request reads all of Sessions, then Users** (`Code.gs:2093`). Sessions only grows, because logged-out rows are never removed. | Cache token → user for 1–2 minutes, clear it on logout or user change, and prune old session rows. | 1–2 s per call (guess) | M | Yes |
| 3 | **Saving re-reads the same sheets.** The Assets sheet is read about 4 times per save, and the activity log and movements are read in full just to check for duplicates. Every save also wipes all cached reads (`Code.gs:2290`), so the reply then reads 11 sheets again, all while holding the save lock. | Check for duplicates only when resuming an interrupted save, clear only the sheet that changed, and build the reply after releasing the lock. | Several seconds per save; less waiting during fast entry | S–M | Partly |
| 4 | **Equipment-grouping settings are looked up from sheet headers on every request** (about 17 calls) (`AssetGroups.gs:13`). | Store the result once when grouping is set up. | 0.5–1.5 s (guess) | S | Review |
| 5 | **Sync reads the whole activity log to return 200 rows** (`Code.gs:419`). | Read only the last 200 rows. | Grows with the log | S | Yes |
| 6 | **The saved-operations ledger is never cleaned.** Each row can hold up to 45 KB and the whole sheet is read on every save. | Empty the stored plan once an operation completes, keeping only its ID and fingerprint. | Grows with use | M | Review |
| 7 | **The reply includes data the phone doesn't use.** Full before and after copies in the activity rows, every deleted ID, and for admins all reference lists on every sync. | Leave them out when nothing changed. | Smaller replies | S | Review |
| 8 | **One server call per thumbnail.** Each call reads 4 sheets, including the sign-in checks. | Batch thumbnails, or serve them from a public thumbnail address. | Seconds per screen of photos | S–M | Review |
| 9 | **Drive uploads hold the global save lock.** The AI rate counter waits on the same lock for at most 5 s, so AI can fail while a photo is uploading. | Write to Drive before taking the lock, store the folder ID, and don't lock the counter. | Fewer failures | S–M | Review |

## App start-up and register (phone)

| # | What happens now | Fix | Saves | Effort | Checked |
|---|---|---|---|---|---|
| Start 1 | **Every file is downloaded fresh first.** The service worker fetches all ~23 files, `app.js` included, with `no-cache` on every launch. The saved copy is used only if the network fails outright, so on weak signal the app stays blank until the browser gives up (`service-worker.js`, `firebase.json` max-age=0). | Serve the app's files from the saved copy (the cache name already changes with every release), and give the page itself a 1.5 s network timeout. The existing update check still picks up new versions. | 0.5–1.5 s per launch; much more on weak signal | S | Yes |
| Start 2 | **Saved data is thrown away after 7 days** (`app.js:45`). | Always show it, marked "updated 9 days ago", then refresh. | 8 s+ after a week away | S | Yes |
| Start 3 | **About 590 KB of scripts load before the app starts,** including the scanner, label reading and admin code. | Load the scanner, recognition and admin code when first needed. | 150–400 ms on mid-range Android (guess) | M–L | Review |
| Register 1 | **Asset details are fetched over and over.** Opening an asset almost always fetches it again (6–8 s, then a redraw). After each launch, details for every asset are re-downloaded in batches of 12 (`app.js:1437`), about 40 calls for 500 assets. | Trust saved details when the `updated_at` date matches the list. Prefetch only missing or changed ones, checking the phone's storage first. | Server load and redraws | S–M | Partly |
| Register 2 | **Each list redraw adds a new thumbnail watcher** (`app.js:1395`), so the same image can be requested more than once. | Use one shared watcher, and don't repeat a request that's already running. | Fewer duplicate calls | S | Yes |
| Register 3 | **Background timers run all the time.** The save queue is checked every 5 s (`app.js:2344`) and a full sync runs every 60 s (`app.js:699`), even when the app is in the background or nothing changed. Each run rewrites the whole register to storage and redraws the list. | Skip while hidden, and skip writing and redrawing when there are no changes. Check the queue only when something is added or the connection returns. | Battery, smoothness | S | Yes |
| Register 4 | **The whole register is copied into localStorage as well as IndexedDB,** and saved once per asset inside loops. | Keep the IndexedDB copy only, and save once after a short pause. | Main-thread stalls; avoids the 5 MB localStorage limit | S | Review |
| Register 5 | **Search redraws on every key press.** | Wait 100–150 ms after typing stops. | Smoother typing | S | Review |

## Scanning, photos and label reading

| # | What happens now | Fix | Saves | Effort | Checked |
|---|---|---|---|---|---|
| Scan 1 | **Photos up to 2 MB go to OCR unshrunk** (`image.js:62`), sent as base64 (+33%) through a form post. OCR is also told to upscale them (`scale:'true'`, `Code.gs:1359`). | Always shrink to ~1600 px at JPEG quality ~0.8 (about 300–500 KB), drop the upscale setting, and turn on auto-rotate. | 1–5 s upload; may fix failures (question 1) | S | Yes |
| Scan 2 | **A scanned JCP tag still goes through OCR and AI.** Matching waits for both, so the scan spends one of the 30 AI calls per hour. | When a barcode identifies the asset, match it straight away and skip OCR and AI unless the user asks. | 3–8 s and quota | S–M | Review |
| Scan 3 | **Matching starts only after AI finishes.** | Match right after OCR and the local dictionary, and again only if AI changes something. | 1.5–4 s | S | Review |
| Scan 4 | **The AI runs with default reasoning effort and up to 2,300 output tokens** (`Code.gs:3833`). The same text sent twice is answered twice. | Set reasoning effort to low, and cache answers by text for 6 h before counting against the limit. | 1–3 s per call, plus quota | S | Yes |
| Scan 5 | **The barcode reader misses codes on busy labels.** Its harder pass only runs when nothing but QR codes was found (found in the scan simulation). | One harder pass when the frame is still (about 20 ms on a desktop). | Fewer re-scans | S | Measured |
| Scan 6 | **The serial reader may never start on iPhone.** If the 700 ms limit runs out while the reader is still loading, it is shut down and reloaded on the next try. | Load the reader in advance, keep it after a timeout, and don't count loading time against the limit. | Makes it work | S | Review; test on an iPhone |
| Scan 7 | **Typing in the scan form rewrites all photos to storage** on every key press (`asset-workflows.js:95`). Copying the draft creates new photo objects, so the cached bytes are missed. | Store photos once and save only the text, 300–500 ms after typing stops. | Typing lag, memory | M | Review |
| Scan 8 | **Each photo is decoded 4–5 times.** iPhones may save PNG labelled as WebP, because Safari can't encode WebP from a canvas. | Prepare the stored copy once while OCR runs. If the image type comes back different, fall back to JPEG. | Memory, upload size | S–M | Review; test on an iPhone |
| Scan 9 | **Photos upload one at a time, after leaving the scanner.** | Send them together, and write to Drive before taking the lock. | 2–5 s per extra photo | M–L | Review |
| Scan 10 | **The results panel is redrawn about 10 times per photo,** with full-size images. | Use thumbnails and update only the parts that changed. | Smoothness | M | Review |

## Audit

| # | What happens now | Fix | Saves | Effort | Checked |
|---|---|---|---|---|---|
| Audit 1 | **Scanning a tag waits for barcode and OCR together** (`app.js:2922`), then asks the server to match, although the room list is already on the phone. | Use the barcode result as soon as it arrives, match against the room list on the phone, and call OCR or the server only when that finds nothing. | 4–12 s per item | S | Yes |
| Audit 2 | **Starting an audit runs two server calls one after the other,** and the room list is fetched on every open without being saved. | Save the room list on the phone and run the calls together. | 6–14 s | M | Review |

## Saves and drafts

| # | What happens now | Fix | Saves | Effort | Checked |
|---|---|---|---|---|---|
| Save 1 | **The save queue sends one request at a time** (6–8 s each). Setting the main photo first fetches the asset just to get its date. The user doesn't wait, but "Pending" lingers and other phones see changes late. | Send waiting changes together in one call (needs a server change), and use the date the phone already has. | 60–80 s for 10 edits | M–L | Review |

## Questions only you can answer
1. **Which OCR.Space plan is the key on?** The free plan rejects files over 1 MB and allows 500 calls a day. The app sends photos up to 2 MB untouched, so on a free key some label photos would fail. Scan 1 fixes this either way.
2. **What are the AI provider's limits on your account?** Groq's page lists the current model (`gpt-oss-20b`) at 100 calls a day, but the table may not show your plan. If 100 a day applies, it runs out well before the app's own 30-per-hour limit is reached. Groq's limits page in your account shows the real number.
3. **Does everyone use the app through one Google account?** Apps Script allows 30 calls at once per user, which matters for an audit day with several phones.

## Sources
- Apps Script content redirects and best practices: https://developers.google.com/apps-script/guides/content, https://developers.google.com/apps-script/guides/support/best-practices
- Cache and quota limits: https://developers.google.com/apps-script/reference/cache/cache, https://developers.google.com/apps-script/guides/services/quotas
- Key-value store speeds (Jan 2026): https://justin.poehnelt.com/posts/apps-script-key-value-stores/
- OCR.Space limits and engines: https://ocr.space/OCRAPI
- Groq reasoning effort, latency and limits: https://console.groq.com/docs/reasoning, https://console.groq.com/docs/production-readiness/optimizing-latency, https://console.groq.com/docs/rate-limits
- Caching and service workers: https://web.dev/articles/stale-while-revalidate, https://web.dev/articles/http-cache, https://firebase.google.com/docs/hosting/manage-cache
- zxing-wasm options: https://github.com/Sec-ant/zxing-wasm
