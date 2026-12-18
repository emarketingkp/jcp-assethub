# Scanning module redesign: design notes

Date: 18 Dec 2026
Status: simulation only, not reviewed by the owner yet. Handed over on 18 Dec 2026: see `docs/HANDOVER.md`, section 7C, for the fixes in priority order.
Simulation: `docs/mockups/scan/index.html`. Serve the repo root over http (`python -m http.server`) and open `/docs/mockups/scan/`; the barcode reader can't load from a file. A panel beside the phone picks what the camera sees, where the scanner was opened from, and the connection.

**Revision 2 runs the app's own code.** The labels are drawn with real Code 128, EAN-13 and QR barcodes, modelled on Dell, HP, Samsung, TP-Link and Epson labels with sample values. The app's code then reads them:
- **Barcodes:** the ZXing reader (`public/vendor/zxing-wasm`), with the worker's options, then `AssetCode.classify`.
- **Label text:** `AssetInput` (the local dictionary), then `AssetRecognition.fromOcr`, `attachAi` and `consolidate`.
- **Matching:** `AssetGroups.matchKind`, plus a line-by-line port of `suggestAssetMatches_` and `suggestUniversalMatches_` from Code.gs.

Only the camera, OCR.Space and Groq are pretend. OCR returns the label's printed lines. Groq returns a fixed answer in its real format, and `attachAi` checks it against the text as it would in the app.

## Why
The user's feedback: the current UI looks "so same everywhere", and scanning needs its own critical redesign, built and tested end to end.

## What today's scanner does wrong
Mapped from `public/app.js`, `asset-workflows.js`, `asset-media.js` and `Code.gs` on `main`.

**Waiting and lookups**
1. **Everything waits for everything.** Create, Find existing and Review stay disabled until every photo has been through all four stages (codes, OCR, AI, matching). That can take up to about 95 s, even when a barcode already identified the asset (app.js:3516).
2. **Live code reading is patchy.**
   - On the Scan page, a phone skips live reading on the first camera start (app.js:3257). It only switches on after a scan is reset (app.js:3385).
   - It needs the browser's built-in BarcodeDetector and has no fallback, so it never runs on iPhones. The serial-field popup does fall back to ZXing and works on both.
   - It acts on the first code in view (`codes[0]`), even a warranty QR.

**Layout and screens**

3. **The decision comes last.** Possible matches, which decide whether this is new or existing, sit below the editing fields. "Create separate asset anyway" then adds a browser `confirm()`.
4. **Too many screens.**
   - Three camera UIs: the scanner, the serial popup, and the audit and Scan-tag file inputs.
   - Five result layouts, two of them dead code.
   - Three code paths behind feature flags.

**Updating, wording and guests**

5. **Updating shows every field.** Even an exact match opens the full Keep/Apply review of every field.
6. **Developer words on screen:** "Universal recognition V2.7", "OCR read", "AI mapping".
7. **Edits are lost.** Removing one photo wipes all manual edits and conflict choices (app.js:3495).
8. **Guests can scan but can't act.** Every match action sends a guest to a sign-in prompt.

## Research used
- **Scandit usability guidance:**
  - Highlight each detected code on screen.
  - Confirm a read with sound, vibration and a visual cue together.
  - Don't make the viewfinder a keyhole.
  - Dim the area outside it.
- **Material Design barcode pattern:**
  - Freeze the frame once a code is found.
  - Show the result in a bottom sheet while staying in the scanner.
  - Show progress when a lookup is needed.
- **Label-OCR products** (ServiceTitan, Quickbase, Scandit Smart Label Capture):
  - Map values to fields.
  - Flag low-confidence values for a person to check.
  - Show what was captured.
  - Handle both matched and unmatched assets.
- **UI Pro Max UX rules:**
  - Fit loading feedback to the wait.
  - Show progress for multi-step work.
  - Give every error a recovery path.
  - Announce errors to screen readers.
- **Platform note:** vibration works only on Android. iPhone browsers ignore it, so the visual cue must carry the meaning on its own.

## The design
**One scanner for every way in.** The Scan button, "Update from scan", audits and a serial field's barcode button all open the same camera. A purpose line at the top says what the scan is for, such as "Updating Dell Latitude 3420", "Audit · JC Print Sales · 2 of 4 found" or "Serial for a new device".

**The camera has its own look.** It is dark and full-screen, with a wide frame and the area outside it dimmed.
- **Controls in the thumb zone:** Type code, the shutter ("Photo of label") and Photos (in an audit, the List).
- **Top corners:** Close and Light.
- **Codes are read live on every phone.** The native reader is used where it exists, with the ZXing worker as the fallback.
- **Every code in view gets a box:**
  - green with the asset's name if it is known;
  - yellow if it isn't in AssetHub;
  - dashed and "Web link, skipped" for URLs.
- **Every code is looked up together,** never just the first.

**A known code answers in under a second.** The lookup runs on the phone against its copy of the register, so it works offline too. A bottom sheet shows "Found by serial / asset tag / MAC address" with the asset's details as plain text (not inputs). It offers:
- **Open** (primary);
- **Compare the label with the record**;
- **Add this serial to the record**, when the label has a serial the record lacks;
- **Scan next**.

**An unknown code starts reading the label at once.** The frame the code came from is used as the photo. The sheet shows 4 named steps (Codes, Reading the text, Filling in the fields, Checking AssetHub) and the expected time ("4 to 6 seconds", or "about 15" on a slow connection). Values appear as soon as they're known, and "Stop and fill in by hand" is always available.
- **Cost:** this auto-read uses the 30-per-hour AI quota. If that becomes a problem, change it to a "Read the label" button.

**The decision comes before any form.** One of:
- **Not in AssetHub yet:** a preview of the values read, with a doubtful one marked "Check". Buttons: Add as a new monitor / It's already in AssetHub / Scan next.
- **Known model, new serial:** 3 of this model exist, none with this serial. The primary button is "Add as new: AOC 22" 6" (with the name worked out), because a different serial usually means a different unit. "It's one of these 3" lists them.
- **Found:** as above.

**The new-asset form:**
- Full screen, with Cancel and Save at the top.
- Each value says where it came from: "From the label", "Matches the barcode" or "Typed in".
- A doubtful value has an amber border and the reason, for example "This part of the label is damaged. It may say 23.8" or 28.8"".
- The place defaults to the last scan's place.
- The label photo is attached.

**Updating from a label shows only what differs:**
- **Different on the label:** a side-by-side of the record and the label. The switch is off by default, because labels show factory specs and parts get upgraded.
- **Missing from the record:** switched on by default.
- **Same on both:** folded away.
- **Different serial:** warns "usually means a different unit".
- **Different brand:** a red guard, "This label may be from a different device". Save stays off until "It's the same device. I've checked" is ticked.
- **Saving:** Save shows a toast with Undo. There's no confirm popup.

**Updating mode protects the target.** Scanning another asset's code shows "This is a different asset", with Scan again / Open that one instead / Stop updating. An asset-tag sticker shows "Right asset", with guidance to photograph the maker's label.

**Audits are continuous.** Each scan ticks the item and the hint says "✓ Ticked … · 2 of 4". Codes from other rooms and unknown codes are noted for the end. Finishing says how many will be marked Missing, and offers Undo.

**The serial field ignores asset tags and web links.** With one candidate, it fills the field straight away. With several, it asks "Which code is the serial?", serial-like codes first and MAC addresses labelled.

**Every error says what to do next:**
- **Blurry:** "Couldn't read this label", with 3 tips, then Try again / Type the code / Fill in by hand, keep the photo.
- **Offline:** "Saved to read later". The photo is queued and the user gets a notice when it has been read.
- **Camera blocked:** the steps to allow it, plus Type the code / Choose a photo.
- **Unknown typed code:** "Add as new with this serial", or Type it again.

**Feedback:** the frame turns green, the code boxes appear, and the phone buzzes on Android. Sound is off by default. Toasts follow the house timings (3 s, or 6.5 s with Undo) and move to the top while a sheet or page is open.

## What the real code showed (revision 2)
Running the app's reader and parser on realistic labels found problems a hand-made mock-up hid.

1. **The barcode worker misses codes on busy labels.**
   - The cause: `barcode-worker.js` runs its harder pass only when the first pass found nothing but QR codes.
   - On the Samsung box, the first pass returns the two IMEIs and stops, so the S/N and the shop barcode are never read. On the Epson label, the first pass finds nothing; the fallback then reads the barcode.
   - A harder pass on a still frame finds every code. It cost 16 to 27 ms on a desktop, against 5 to 8 ms for the first pass.
   - Design: live frames keep the fast pass; once the label is held still, or on a photo, run one harder pass. The simulation logs which codes today's worker would have missed.
2. **"Model:" on a label is often a regulatory code.** The local parser takes "Model: C634A" (Epson) and "Model: SM-A155F/DSN" (Samsung) as the model, while the AI reads L3210 and Galaxy A15. `consolidate` turns this into a conflict, and the app runs no matching until it is resolved (app.js:3547).
   - Design: the result sheet puts that choice first ("Which model is right?", each option with the label line it came from) and matches once it's picked. Picking L3210 then finds the registered Epson as "Known model, new serial".
3. **"Memory: 6 GB / 128 GB" becomes a RAM conflict.** The dictionary maps "Memory" to RAM and keeps the whole line; the AI splits RAM and storage. The user is asked to pick, which they shouldn't need to. Suggested parser fix: split "x / y" memory lines into RAM and storage.
4. **One line can appear twice.** The local parser and the AI name the same line differently ("Input" and "input_rating"), so `consolidate` keeps both. The UI shows a value once.
5. **Web addresses become details.** "Default access: http://tplinkwifi.net" was kept as an attribute. `fromOcr` filters "website" but not other labels with a URL. The UI drops URL values; the parser should too.
6. **A guessed category is never filled in.** `attachAi` moves an inferred category into suggestions. The form shows "Pick a type" with a one-tap "Use Devices · Laptop", and says guesses aren't filled in.
7. **Merged values keep the first status.** When the dictionary guessed "Epson" and the AI quoted "EPSON" from the label, the merged value stays "Guessed", and the form says "Guessed from 'EPSON'. Check it." Suggested parser fix, which the simulation applies: when the AI quotes the label for the same value, keep it as supported.
8. **Code.gs labels a service-tag match "exact JCP Asset ID"** (`suggestUniversalMatches_`). The simulation says "Same service tag"; the server text should be fixed.

**What the UI now shows from the parser**
- **Each field:** where it came from (Matches the barcode, From the label, or Guessed) and the label line it was read from.
- **Identifiers:** IMEI, MAC address, part number and the rest, by their `ID_LABELS` names.
- **Conflicts:** a choice, with the source line of each option.
- **Match reasons:** in plain words, for example "Same brand", "Same model" and "Different serial".
- **Barcode boxes:** at the positions ZXing reports. A web link or shop barcode is marked as skipped.
- **Other details:** the form fills the 2.11 type's own fields (for example IMEI for a handset). Everything else goes under "Other details from the label", where each item can be removed.

**Fixed after tapping through at phone size (375 × 812)**
- **Unpicked conflicts:** no option is preselected, the field reads "Pick above", and the subtitle names what to pick ("model and RAM"). Once all are picked, they fold into one line with Change, so "Add as a new …" stays on screen.
- **While reading:** a field the AI hasn't reached says "Still checking…", not "Not on the label". A serial already read from the barcode shows straight away.
- **Update from label:** only useful identifiers (IMEI, MAC, part number, service tag) and the type's own fields start switched on. Regulatory codes and ratings sit under "Other details on the label", off. With nothing switched on, the toast says "Label photo added to …", not "0 changes".
- **Camera overlay:** codes that aren't in AssetHub get an outline only, with no tag. Boxes clear after a save, so a just-added asset isn't labelled "Not in AssetHub". Tags sit beside a barcode when there's room, so they don't cover the printed line above.
- **Scrolling:** a sheet or page that reaches its end no longer scrolls the page behind it.

## Checks done
- **Scenarios:** all 7 camera scenarios across the 4 entry points, plus slow and offline connections, driven by script. Every outcome matched the design after these fixes:
  - A typed unknown code tried to read the label. It now offers to add it.
  - Escape threw an error on form pages.
  - The old sheet's text was left behind after a restart.
  - Cancel on "Update from label" skipped back to the camera. It now returns to the Found sheet.
- **Widths:** at 360 and 390 px, no screen spills sideways and every control is at least 44 px.
- **Keyboard:**
  - Controls hidden under a sheet or page can't be tabbed to.
  - Focus moves to each new sheet or page.
  - Escape goes back one level.
- **Copy:** one term per thing ("the record" for an asset's entry, "AssetHub" for the system). No developer words. "Damaged" instead of "creased" for readers whose first language isn't English.
- **Correction from the user:** phones can read codes live today. The critique above now gives the exact gaps instead.

## Not covered
- **Not on real phones yet.** No real camera, iPhone Safari, or screen reader has been tried. The owner can't test on a phone, so all runs used a phone-sized desktop browser (375 × 812, touch emulation).
- **Revision 2 checks:** 8 scenarios, 4 entry points and offline were run again against the real reader and parser. At 360 px nothing spills sideways and no control is under 44 px.
- **Simulated pieces:** the camera, OCR and AI answers, and the OCR and AI wait times. ZXing timings on phones and the 30-per-hour AI quota still need measuring under this design.
- **Linked parts:** the after-save "Add a part of this" is shown, but nested matching units and batch entry are not redesigned yet.
- **Guests:** what a guest sees is left open. Showing found assets read-only would remove the dead-end sign-in prompts.
