# AssetHub 2.11: category tabs, admin-customised fields, JCP theme

**Status (18 Dec 2026):** the owner approved desktop revision 4 on 18 Dec. The phone layout (last section) is built in the mockup but not yet reviewed by the owner. No app code has been written. Handed over: see `docs/HANDOVER.md`.

`DEV-PRACTICES.md` and `ADMIN-CUSTOMIZATION.md`, mentioned below, are the owner's own rule files and aren't in this repository. Their rules are copied into `docs/HANDOVER.md` sections 4 to 6.
**Mockup:** `docs/mockups/2.11-categories/index.html`

## Intent
Management wants one place that shows what JC Print and KitaPrint own and who holds it: devices, phone lines, keys, accounts and supplies. Today everything is one list with the same fields for every item. Each family of things needs its own fields, and those fields must stay consistent and be editable by the Admin without a developer. That last part is the hardest and most important.

## Goals
- **Five starting tabs:** Devices, Mobile, Access keys, Accounts, Stationery & supplies. Each tab holds types, and each type has its own fields.
- **One field library:** a field is defined once, with its icon, kind and remembered choices, and is reused everywhere.
- **Inline admin editing:** an Admin turns on **Customise** and edits fields right on the form or tab:
  - add, hide, require, reorder and rename fields
  - edit choices
  - add types and tabs
- **Grouping in every tab**, to see where things stand at a glance (group by type, holder, site, status, plan and so on).
- **Dashboard gallery:** a JC Print / KitaPrint overview, then one section per tab with its own figures.
- **A JC Print theme** in place of the generic one.

## Non-goals (this release)
- Storing passwords. Accounts record only *where* a password lives; an encrypted vault is a later Admin setting.
- Purchasing, approvals and depreciation.
- Moving the backend off Apps Script and Sheets.

## Anti-goals
- Fields that drift. The same thing must never be called "Holder" in one place and "PIC" in another unless the Admin renames it on purpose.
- Customisation that loses data. Hiding or removing a field must never erase saved values.
- Settings that only look saved. Every setting must survive a reload and show on a second device.

## Approaches considered
| Approach | Trade-off | Decision |
|---|---|---|
| **A. Field library + templates per tab and type, with inline Customise mode** | One definition per field keeps data consistent. Inline editing makes it easy for the Admin. More work in the settings model. | **Chosen.** Matches ADMIN-CUSTOMIZATION.md and your request to edit on the spot. |
| B. A separate custom-field list for each type | Simple to build, but fields drift ("Holder" vs "Issued to" stored as different fields), and grouping and search across types break. | Rejected: breaks consistency. |
| C. Fixed fields in code per tab, with only show/hide settings | Fast and safe, but the Admin can't add fields; every new need goes back to a developer. | Rejected: fails the main requirement. |

## The model
- **Tab → Type → Fields.** A tab gives its fields to every type inside it, and a type adds its own on top.
- **A field is defined once:**
  - key, label, icon, kind (text, number, money, date, choice, yes/no, person, phone, link to asset), and whether it remembers typed values
  - kinds and icons are global
  - a type may show its own label for a shared field (e.g. "Holder" → "Issued to")
- **Each field has a state per type:** Hidden, Optional or Required, plus an order. Follow-up fields appear only when a certain choice is picked (e.g. Plan = Postpaid → Monthly bill, Bill due day).
- **Removing archives the field.** Saved values stay and show read-only. A field can be deleted for good only when no record holds a value. A field's kind can't change once data exists.
- **Records keep the fields they were saved with,** so old records still display after a form changes.

## Admin experience (my calls)
- **Customise toggle** in the top bar for anyone with the "customise forms" right. In Customise mode:
  - **Every field** shows a drag handle, its label (editable in place), an eye (hide), a Required toggle and a ⋯ menu (icon, kind, choices, follow-up rule, archive).
  - **"+ Add field"** at the end of each section adds a field from the library or a new one.
  - **"+ Type"** in the type chips and **"+ Tab"** in the tab bar.
- **Saving:** changes save automatically with a **Saved / Saving / Not saved** pill, every change can be undone, and every change is logged with who and when.
- **Settings page** with a side rail: Users & roles, Permissions (tick grid), Field library, Dropdown choices, Thresholds & defaults, Reference lists, Admin data. It exists for overview and roles; day-to-day edits happen inline.

## Starting tabs and fields
Every record has: name, site, area, status, holder, photos, notes and history.

- **Devices.** Types: laptop, desktop, monitor, printer/MFP, thermal printer, barcode scanner, network gear, camera, machine, accessory.
  - All devices: brand, model, serial, purchase date, price, supplier, warranty expiry, main device.
  - Computers: CPU, RAM, storage, OS, hostname, IP/MAC.
  - Printers: connection, IP, toner/ink.
  - Machines: power, service interval, last service.
- **Mobile.** Types: phone line, handset, tablet, mobile broadband.
  - Line: number, telco, plan (prepaid/postpaid), plan name, monthly bill, bill due day, account number, account holder name, contract end, SIM number.
  - Handset: brand, model, IMEI, line in use.
- **Access keys.** Types: door key, access card, cabinet key, vehicle key, remote/fob.
  - Fields: key type, tag number, opens, copies, holder, issued and returned dates.
- **Accounts.** Types: website, email, social media, marketplace store, software licence, Wi-Fi.
  - Fields: service, site address, username, password kept in, owner, two-step method and phone line, recovery email, renewal date and cost, licence key.
- **Stationery & supplies.** Types: stationery, printer consumables, tools.
  - Fields: item, unit, in stock, reorder level, storage place, unit cost, supplier.
  - Issue log for who has each piece or batch.

## Theme (my calls)
- **Ink** `#202530` for text and main actions.
- **JC Print yellow** `#FDB813` for the brand mark, the active tab and the Scan action only.
- **Background:** warm paper `#F7F6F2`, with white cards.
- **Fonts:** Poppins for headings (as on the brand websites) and Inter for body text.
- **Status colours mean one thing everywhere:** red = problem, amber = check, green = done. Amber is a deeper orange `#C2610C` so it never looks like brand yellow.
- **Icons:** one stroke icon set with a fixed icon per field.

## Backend translation (for the builders)
- **Settings sheet:** one JSON document per area (`forms`, `admin`), each with a revision number. A save takes the script lock, refuses to overwrite a newer revision, and merges lists by id so deletions are kept.
- **Field values:** stay in CustomValues (asset, field, value). Type and tab are stored on Assets.
- **Permissions:** checked in Apps Script on every read and write. A role without the right never receives hidden data.
- **Suggestions:** in their own sheet, one row per field and value, capped at 500 per field.

## Left to the builders
Sheet column names, migration of today's categories into Devices types (and Mobile Phone → Mobile handset), batching and caching, and the exact order of follow-up rules.

## Required tests (from ADMIN-CUSTOMIZATION.md)
- **Persistence:** settings survive a reload and appear on a second device.
- **Concurrent admins:** no lost or resurrected changes.
- **Rights:** a missing right hides the page and the server refuses the write.
- **Field states:** Required blocks saving, Hidden never appears, and a follow-up field shows only for its choice.
- **Old records:** they display after form changes.
- **Admin limits:** the last Admin can't be removed.

## Revision 2 (16 Dec): desktop first, general design rules
Changed after review against DEV-PRACTICES.md section 2 and the UI golden rules:
- **Groups:** groups are now **folder rows first**: bold, with a count and a "not in use" tag. They no longer fold open inside the list.
- **Clicking:**
  - One click selects a row and shows its **read-only details beside the list**.
  - A double-click opens the folder, or the record's edit popup in place.
- **Folders:** inside a folder you get a flat list with search on the left, **sortable column headers**, a status filter and **paging** (12 per page). Page navigation ("All type groups") sits top-right beside the main action.
- **Choices:**
  - Short choice lists (up to 5 options) are **radio buttons**, not dropdowns.
  - Longer or remembered values are type-ahead.
  - "Group by" and the status filter are radio-style segmented buttons.
- **Saving:** **Save sits top-right** of the edit popup and opens a **short summary** of what changes (old → new), with one confirm and an Undo afterwards. There's no "are you sure".
- **Scroll position** is kept across every re-render, so a Customise change no longer jumps the form back to the top.
- **Overview:** it leads with **what needs attention** (missing, in repair, low stock, renewals due, warranty ending), all computed from the data. Each tab section also leads with its attention tile.
- **Narrow desktop (~800px):**
  - the app rail becomes icons
  - the details panel slides over the list without covering the page row
  - no bar wraps or overflows (checked on all five tabs)
- **Phone layout:** deferred until the desktop design is approved.

## Rules check (desktop mockup, revision 2)
| Rule | Met by |
|---|---|
| N1 Visibility of system status | Saving / Saved pill; toasts after every change; counts on folders, lists and the rail |
| N2 Match the real world | Office words (holder, issued to, plan, reorder), field icons, folders named by their value |
| N3 User control and freedom | Undo on every customise change and on save; Cancel and Back in every popup; Close on details |
| N4 Consistency and standards | One field library; same toolbar order on every tab; one action pattern (select → details → Edit) |
| N5 Error prevention | Required fields block Save and focus the first missing one; field kind fixed once data exists; removing archives |
| N6 Recognition rather than recall | Radio choices and type-ahead suggestions; details show every value with its label and icon |
| N7 Flexibility and efficiency | Double-click shortcuts; Group by switch; sortable columns; search across the tab |
| N8 Aesthetic and minimalist design | Read-only details as a small table; colour only for status; bold only for group rows |
| N9 Recover from errors | Plain messages ("Fill in Phone number first"); Undo toasts |
| N10 Help and documentation | Hover text on rail, folders and controls; Customise banner explains what changes apply to |
| DP 2.1 One glance | Attention strip first on Overview; attention tile first per tab |
| DP 2.4 Same place every time | Search left of every toolbar; final action and page navigation top-right; toolbar order fixed |
| DP 2.5 Proximity, folders then files | Folder rows first, items inside a folder; actions sit in the details they affect |
| DP 2.6 Long lists get tools; no list in a list | Search, sort, status filter, paging; groups never expand inside the list |
| DP 2.7 Hide what a role can't use | Customise and Add tab only show for the customise right; permissions grid hides pages |
| DP 2.8 Clicks never jump the page | One click selects, double-click opens in place; scroll kept on every refresh; only buttons that name a page go to it |
| DP 2.9 Undo instead of "are you sure" | Summary then Undo; no confirmation ticks |
| DP 2.11 Narrow window | Checked at 800px: no toolbar or page row overflows |
| Golden: read-only ≠ input | Details are plain label/value rows; inputs only in the edit popup |
| Golden: popups never cover task buttons | Toasts bottom-left, at most two; details overlay starts below the page row |

**Known gaps in the mockup:**
- DP 2.10 (progress bars) has no long task to show yet.
- History in the details panel is a placeholder.
- The edit popup doesn't yet show who last changed a field.

## Revision 3 (17 Dec): customising fields is its own task
Changed after review of revision 2:
- **No Customise toggle.** Customising is a task you open with a button, not a mode you switch on.
- **Editing an asset and editing fields are separate:**
  - Each tab has a **Customise fields** button beside its Add button. It is admin only.
  - The button opens a **Customise fields page** that isn't tied to any record:
    - the tab's types on the left, with Add type and New tab
    - the form for the selected type on the right
    - the same on-the-spot controls (drag, click a label to rename, Required, hide, ⋯ for icon, choices and remove)
  - Opening it from inside a folder picks that folder's type.
- **Quick open from the form:** the Add/Edit popup has a ⚙ icon button (admin only). It opens Customise fields for that type. "Back to the form" returns to the same popup with the unsaved typing kept.
- **Add fields shows the whole library at once:**
  - It opens a wide dialog that lists every field in columns, grouped by the tab that uses it.
  - Fields already on the form are ticked and greyed.
  - Pick several, then press "Add N fields" (top-right).
  - You choose "Only {type}" or "Every type in {tab}".
  - A New field form sits beside the list.
  - At 1366×768 it fits without scrolling (checked: 47 fields).
- **Status without popups:**
  - Customise changes no longer show a toast.
  - One **connection chip** in the top bar shows Online · synced, then Saving…, then ✓ Saved.
  - Offline shows as amber "Offline · N waiting"; click the chip for details.
  - The Customise page shows "Last change: …" and has an **Undo** button.
  - Toasts are kept only for saving a record (with Undo).
- **Required fields:** a missing required field is now marked red inside the form ("Fill this in to save") instead of a toast. Saving with no changes just closes.
- **Scan is global:** a yellow Scan button sits beside the top-bar search. It finds the record in any tab and opens its details, or offers to add it as a new asset. Scan is no longer in the rail.
- **Role preview (mockup only):** click the avatar to view as Staff. Customise fields and the ⚙ button disappear.

## Rules check (desktop mockup, revision 3)
Rows that changed from revision 2:

| Rule | Met by |
|---|---|
| N1 Visibility of system status | Connection chip (online, saving, saved, offline with count); "Last change" line on the Customise page |
| N3 User control and freedom | Undo button on the Customise page; Done / Back to the form returns to exactly where you started, keeping the draft |
| N4 Consistency and standards | Customise is a page with its own button, like every other page; edit popup is only for assets |
| N5 Error prevention | Required fields marked inline; fields already on the form can't be added twice |
| N6 Recognition rather than recall | Whole field library visible in Add fields, with icons and grouping |
| N9 Recover from errors | Inline "Fill this in to save" beside the field |
| DP 2.4 Same place every time | Customise fields sits beside Add on every tab; Scan always in the top bar |
| DP 2.5 Proximity | Scan beside search (both find things); ⚙ inside the form it changes |
| DP 2.7 Hide what a role can't use | Staff don't see Customise fields or ⚙ (try the avatar) |
| DP 2.11 Narrow window | 800px: tab pages and Customise pages have no overflow (785 ≤ 800); top bar fits (736/736) |
| Golden: popups appear only when needed | No popup per customise edit; status lives in the chip |

**Known gaps:** the Add fields dialog scrolls at 800px wide (the new-field form moves below the list). Progress bars and history are unchanged from revision 2.

### Revision 3 checks (18 Dec): design critique and accessibility review
Fixed:
- **Escape** closes the top popover or dialog. Dialogs are marked modal.
- **Keyboard instead of dragging:** Move up / Move down in the ⋯ menu.
- **Name** is always required and can't be hidden (a record needs a name).
- **Screen readers:**
  - Required and show/hide report their on/off state.
  - Editable labels are announced as "Rename …".
  - Every text input has a label.
  - The connection chip announces changes.
- **Contrast:** the drag handle went from 2.2:1 to 4.9:1. All other text measured at 4.5:1 or better.
- **Wording:** type counts read "+9 fields" instead of "9 own".

Not fixed:
- Focus isn't trapped inside dialogs.
- Focus doesn't return to the button that opened a dialog.
- Screen-reader testing on a real device: to do when this is built.

## Revision 4 (18 Dec): one view, common habits
Feedback: the folder drill-in was unconventional. Opening one record took four steps (select group, open it, select record, double-click) and ended in a popup.

**Changes:**
- **One list:** groups are headers inside the list, as in Gmail, Notion or Jira. Click a header to fold it. There is no page to go into and no Back button.
- **Group by** is a dropdown that also has "No grouping". Each group shows 5 records, then "Show N more".
- **Search** opens every group that has a match.
- **Editing happens in the side panel:** the panel widens to 420px and Save sits top-right. There's no edit popup and no confirm popup.
  - The panel marks changed fields, and the Save button counts them ("Save 2 changes").
  - Undo is in the toast.
  - Cancel becomes Discard once something has changed, and Discard can be undone.
  - Clicking another row while there are unsaved changes shows "Save or discard … first" instead of throwing the changes away.
  - The ⚙ button still opens Customise and returns to the unsaved form.
- **Common habits:**
  - **Click** shows details.
  - **Double-click** or **Enter** edits.
  - **Right-click** opens a menu: Edit, Duplicate, Assign to, Move to, Set status, Delete. The ⋯ button in the panel opens the same menu.
  - **Right-click a group header** for: fold or open all, select all, add one here, and customise this type.
  - **Ctrl-click** picks several and **Shift-click** picks a range. The panel then offers set status, assign or delete for all of them.
  - **Drag** one or several records onto a group header or row to move them (change type, holder, site…), with Undo.
  - **Arrow keys** move through the list, **Delete** deletes with Undo, **Ctrl+A** picks every record shown, **Ctrl+S** saves, and **Escape** discards the edit or clears the selection.
  - On touch, a long-press opens the same menu: browsers fire it as a right-click.
- Removed: folder rows, the group-stats panel, the folder breadcrumb, and the save-summary popup.

**Checked in the browser at 1366px:** every action above. At 800px, the panel overlays the list as a 420px drawer and the page doesn't overflow (785 ≤ 800).

## Phone layout (18 Dec)
The desktop design was approved, so the phone layout comes next. It applies at 600px wide and below, and was built without a review stop, as asked.

**Research behind it:**
- **Bottom bar:** Android's guidance and Material 3 put 3 to 5 top-level places in a bottom bar on phones. A drawer is harder to reach and is being phased out.
- **Long-press:** on Android it starts multi-select with an action bar. On iOS it opens a context menu, and multi-select runs through a visible Select button.
- **Gestures:** NN/g's research shows hidden gestures are often missed, so every gesture has a visible way to do the same thing.
- **Forms:** longer forms belong on a full screen, not in a bottom sheet, because the keyboard covers the lower half.

**Design:**
- **Bottom bar:** Overview · Assets · **Scan** · More. Scan is the most frequent job on a phone, so it gets the yellow button in the thumb zone.
- **Assets:**
  - The category tabs become chips across the top.
  - Search is full width, with menus for Group by, Status and Sort that open next to the chip you tap.
  - There is one list. Group headers fold and stay on screen while scrolling.
  - Each row shows the name, holder and model, plus a status dot.
  - "Add device" is a floating button at the bottom right. It steps up while a toast is showing.
- **Tap a row:** the details page slides over the list, with Back top-left, ⋯ top-right and **Edit** in a bottom bar. Back returns to the same scroll position in the list, and focus goes back to the row.
- **Edit:** a full-screen form with **Cancel** left and **Save** right, where the keyboard can't cover them.
  - Toasts show at the top while a form is open.
  - Cancel returns to the details page, one level at a time. A new record returns to the list.
  - ⚙ (admin) opens Customise and comes back to the unsaved form.
- **Picking several:** long-press a row, or press **Select**. The header becomes "N selected" with Select all, and a dark bottom bar offers Status, Assign, Move and Delete. Each opens next to its button, and each is undoable.
- **⋯ menu on a record:** 4 choices at most (Duplicate, Assign to, Set status, Delete). Delete is admin only.
- **More:** the account with the role preview, connection details with the offline toggle, and for admins Customise fields and Settings. Settings has a "‹ More" back link.
- **Customise fields on a phone:**
  - Types appear as chips.
  - Each row has a label, Required, show/hide and ⋯.
  - Reorder with ⋯ Move up/down, since there's no dragging on a phone.
  - Add fields is full screen with 2 columns and Cancel on the left.
- **Scan:** full screen. A match opens that record's details page.
- **Touch:** every control is at least 44px. The connection chip draws at 36px but its touch area is 44px.

**Checks:**
- **Widths:** at 360, 375, 390, 430 and 600px, every view stays within the width.
- **Desktop:** rechecked at 1366px and unchanged.
- **Accessibility:**
  - Focus moves into a page when it opens and back to its row when it closes.
  - The new controls have names and on/off states.
  - Amber darkened from `#c2610c` to `#a85208`, because amber tags measured 3.7:1. Group counts now use the darker ink. The "—" for an empty value now meets 4.5:1.
- **Long-press:** lifting the finger after a long-press no longer counts as a tap.

**Not covered:**
- No real phone was used, and no screen reader.
- Swipe actions were left out on purpose, since the research says they are hard to discover.
- In the test browser's hidden pane the slide-in animation can freeze, so screenshots may catch it mid-slide. It runs normally on a visible screen.
