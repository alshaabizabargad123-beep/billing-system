# Alshaabi Receipts System — Technical Audit & Recommendations

**Date:** 2026-12-22
**Scope:** Local project `D:\projects\alshaabi-organization-reciepts-system` (static source files) and the hosted URL `https://extraordinary-daifuku-badcec.netlify.app/` (read-only inspection).
**Method:** Static reading of all HTML / CSS / JS files, syntax check of every JS file with `node --check`, live HTTP inspection of the hosted site. No production data was modified and no login was performed on the live system.

---

## 0. Executive Summary

The application is a **100% client-side, offline-first, single-page app** written in plain HTML/CSS/JavaScript (no framework, no build step, no backend of its own). All business data lives in **one browser `localStorage` key (`fatura_db`)**, and synchronisation between devices is done by **overwriting the whole database as a single blob in Firestore** (last writer wins).

That architecture is the direct cause of the reported **"only one employee can enter at a time"** problem — it is not a bug in one function, it is the data model. Two devices that both save will silently overwrite each other's invoices, receipts and customers. A proper fix requires choosing a real multi-user backend (Firestore documents per record, or Supabase/Postgres) while keeping the current UI and design unchanged.

In addition, the audit found several **data-loss risks on upgrade** (seed scripts that *replace* customers/items/accounts), **client-side-only security and a permission bypass**, a **stored XSS / broken-button hazard from unescaped IDs**, **UTC date bugs** (wrong default date between midnight and 03:00 in Syria), and a **mismatch between the local repo and the live site** (the live URL still serves an older monolithic build).

### Top risks at a glance

| # | Severity | Finding | Area |
|---|----------|---------|------|
| 1 | Critical | Whole-DB last-write-wins sync: concurrent employees overwrite each other's data; remote pull reloads the page and can discard an unsaved invoice | Data / multi-user |
| 2 | Critical | Deploying the local code over the live database would **replace all customers, items and accounts** with seed data on first load (then sync the wiped DB to everyone) | Data loss |
| 3 | Critical | Permissions are enforced only in the UI: any signed-in user can edit invoices regardless of the `edit` permission, and all "security" can be bypassed from the browser console | Security |
| 4 | High | Login security: users without a PIN can log in with any/empty password; weak non-cryptographic PIN hash; owner e-mails and Firebase config hard-coded; guest approval flow can be bypassed depending on Firestore rules | Security |
| 5 | High | `localStorage` quota: database already contains ~770 KB of seed data before any invoice; `saveDB()` has no error handling, so a full quota silently loses saves | Data |
| 6 | High | Unescaped document IDs inside inline `onclick="..."` → a receipt/invoice number or rep name containing `'` breaks the list buttons and allows stored script injection | Security / bugs |
| 7 | High | Live site ≠ local repo; local repo is missing `manifest.webmanifest`, `sw.js`, icons | Deployment |
| 8 | Medium | `todayISO()` uses UTC — wrong default invoice date between 00:00 and 03:00 Damascus time | Correctness |
| 9 | Medium | Per-rep numbering extension does not recalculate the number after a rep user's rep/warehouse is auto-filled | Correctness |
| 10 | Medium | Excel export ignores the selected rep tab; `.xls` is SpreadsheetML XML, not real XLSX; sheet names not sanitised | Export |

---

## 1. Technical Stack (what the system is built on)

| Layer | Current implementation |
|-------|------------------------|
| Frontend | Plain HTML + CSS + vanilla JavaScript (ES2017+), RTL Arabic, no framework |
| Structure | `index.html` (763 lines) + 11 CSS files + 46 JS files loaded as classic `<script>` tags in a fixed order |
| State | One global object `db` persisted as JSON in `localStorage['fatura_db']`; session user in `sessionStorage['fatura_user']` |
| Build / package | None — no `package.json`, no bundler, no transpiler, no minification |
| Auth | Local username list inside `db.users`; optional PIN hashed with a custom 64-bit non-cryptographic hash (`hashPin`) |
| Cloud sync | Firebase JS SDK v10.12.2 (dynamic import from gstatic) → Firestore project `alshaabi-invoices`; Google popup sign-in |
| Cloud sync scope | **Only on `*.netlify.app` hostnames** (`google-sync.js:3`) — silently disabled on any custom domain |
| Hosting | Netlify static site (URL returns HTTP 200) |
| Printing | Hidden iframe + `window.print()`; A4 and 80 mm thermal HTML; Google Fonts (Amiri, IBM Plex Sans Arabic) loaded from the network |
| PDF | Custom JPEG-in-PDF writer: HTML → SVG `foreignObject` → canvas → JPEG pages. No library for invoice PDFs |
| PDF import (customers) | pdf.js 3.11.174 loaded at runtime from cdnjs (no SRI) |
| Excel export | SpreadsheetML 2003 XML with `.xls` extension (`exportTableXLS`) |
| TXT export (Al Ameen Soft) | TSV with BOM, preview/edit modal, per-column config (`txt-columns.js`) |
| PWA | `manifest.webmanifest`, `sw.js`, icons referenced by `index.html` — **missing from the local folder** (present on the live site) |

All 46 JS files pass `node --check` — there are no syntax errors. Total JS ≈ 1.0 MB (of which `app-core.js` alone is 415 KB / 2,968 lines, including two very large embedded data tables on lines 2844 and 2855).

---

## 2. Local Repository vs. Live Site (important)

The hosted URL and the local folder are **not the same build**:

| Check | Live site | Local repo |
|-------|-----------|------------|
| HTML size | ~873 KB, all CSS/JS inlined in one HTML file | `index.html` 44 KB + separate `css/` and `js/` |
| `css/erp-theme.css`, `js/google-sync.js` | not present in page | present |
| `manifest.webmanifest`, `sw.js`, `icon-192.png` | HTTP 200 | **missing** |
| `js/app-core.js` | HTTP 404 | present |

Consequences:

1. Any fix made locally will not reach users until the local folder is deployed to Netlify.
2. The live data has the *older* database shape (e.g. no `dataV`, `custSeedV2`, `itemSeedV1` flags). **Deploying the local code as-is over the live site would trigger the destructive seed scripts described in §4 on every user's first load and then sync the wiped database to everyone.** A backup + non-destructive migration must be shipped first.
3. The PWA files must be copied from the live site (or regenerated) into the repo before deploying, otherwise Netlify will serve 404s for manifest, service worker and icons.

---

## 3. Critical — Multi-User Architecture ("only one employee at a time")

### How it works today

- `js/app-core.js:24-59` — `loadDB()` reads the entire database from `localStorage['fatura_db']`; `saveDB()` writes the entire database back.
- `js/google-sync.js:65-106` — every `saveDB()` sets `g_dirty = '1'` and schedules a full push after 3 s. `push()` serialises the **whole `fatura_db` string** into 250,000-character chunks (`appdata/c0…cn` + `appdata/meta {ts,n}`).
- `sync()` compares `meta.ts` with the device's `g_ts`:
  - remote newer and local not dirty → `pullAll()` → **replaces local DB and calls `location.reload()`**;
  - local dirty or local newer → **pushes its whole DB, overwriting the remote copy**.
- There is no merge, no per-record timestamps, no version check between read and write, and no lock.

### What this causes in daily use

1. **Lost documents.** Employee A and Employee B both work offline/in a weak-connection area. A saves 5 invoices and syncs; B then saves 3 receipts and syncs. B's push overwrites the entire remote DB, so A's 5 invoices disappear from every device (and from B's next pull).
2. **Same-number collisions.** Two devices generate the same document number (per-rep counters are computed from the local copy). When both push, the record with the same ID replaces the other.
3. **Lost work while typing.** If a user has an invoice form open with unsaved rows and another device pushes, the `visibilitychange` handler pulls the remote DB and reloads the tab (the 3 s debounce / "not dirty" condition), discarding the in-progress form.
4. **Two tabs on the same PC.** `db` is loaded once at boot; there is no `storage` event listener, so the second tab overwrites the first tab's changes.
5. **`wipeAll()` is global.** "حذف كل البيانات" writes an empty DB, which is pushed 3 s later and wipes every other device.
6. **Cost and latency.** Every single save rewrites all chunks of the database (writes billed per document in Firestore), growing with the size of the DB.

This is why the team experiences the system as "one employee at a time". It cannot be fixed by a bug-fix patch inside `google-sync.js`; the storage model has to change.

### Recommended fix (keeps the UI and all business decisions)

**Option A — Stay on Firebase, make Firestore the source of truth (recommended, least changes):**

- One Firestore document per record in collections: `invoices/{id}`, `receipts/{id}`, `payments/{id}`, `journals/{id}`, `entries/{id}`, `stock/{id}` with `updatedAt`, `updatedBy`, `deleted` (soft delete) fields.
- Shared master data as separate documents: `customers`, `items`, `accounts`, `reps`, `settings` (or sub-collections if they grow).
- Document ID = natural key already used by the app (`sale:123@rep-name`, `rc:45:…`) so saving the same document twice is idempotent (no duplicate, no overwrite of *different* documents).
- Number allocation via a Firestore transaction on a counter document (`counters/{type}/{rep}`) — guarantees unique numbers across devices.
- Real-time listeners (`onSnapshot`) replace the 3 s push/pull; Firebase's built-in IndexedDB persistence gives offline queueing for employees in the field (writes are queued and replayed when the connection returns), with `serverTimestamp()`.
- Conflict policy for edits: last-write-wins **per document** (with an `updatedAt` check), never per database.

**Option B — Supabase (Postgres) or a small Netlify Functions + Postgres/Neon API.** Better reporting/SQL and stricter server-side rules; requires rewriting the sync layer and auth, slightly more work.

**Also required with either option:**

- Add a "sync status" indicator and conflict notification (currently a tiny chip `مزامنة: …`).
- Handle deletions explicitly (tombstones) so a deleted record does not come back from another device.
- Remove `location.reload()` on remote updates; re-render from state instead. Keep the unsaved invoice form safe.

---

## 4. Critical — Destructive Seed Scripts (data loss on upgrade / deploy)

Two scripts overwrite existing data instead of merging:

1. **`js/accounts-seed.js:5-21`** — runs when `db.dataV !== 3` and executes:
   - `db.accounts = ACC_SEED.map(...)` (line 11)
   - `db.customers = CUST_SEED.map(...).concat(CUST_NONAME...)` (line 15)
   - `db.items = ITEM_SEED.map(...)` (line 17)
   - `saveDB()` and `localStorage.setItem('g_dirty','1')` (lines 18-19)

   On any database created before `dataV === 3`, **every customer, item and account added manually by the company is deleted** and replaced by the seed lists. Because `g_dirty` is set, the wiped database is then pushed to Firestore and destroys the other devices' copy too.

2. **`js/app-core.js:2845-2846`** —
   `if (!db.custSeedV2) { db.customers = SEED.map(...); … saveDB(); }`
   replaces the whole customer list with a 4,005-entry inline table on first run of this build. (The item seed at 2856-2866 is correctly additive — it only appends missing items — so it can serve as the pattern for the others.)

3. **Data duplication / two sources of truth.** `accounts-data.js` (ACC_SEED, 4,344 accounts, ~553 KB once loaded), `accounts-seed.js` (CUST_SEED 3,687 + ITEM_SEED 377 + 10 unnamed customers) and the 147 KB/4,005-entry `SEED` embedded in `app-core.js` describe overlapping data in three formats. The customer list seeded by `accounts-seed.js` is immediately replaced by the one in `app-core.js`, so they are not even consistent with each other. This must be consolidated into one data file.

4. **Initial `localStorage` footprint** is ~770 KB (accounts 553 KB + customers 186 KB + items 28 KB) before a single invoice is created — ~15 % of the usual 5 MB `localStorage` quota.

**Fix:** seed only into an empty database (`!db.accounts?.length`, `!db.customers?.length`, `!db.items?.length`), with an explicit versioned migration that merges by code/name and never removes user-created records. Take a JSON backup from every device (or make sure the latest DB is pulled) before deploying.

---

## 5. Security & Access Control

> The system handles customer lists, prices and balances. Security is currently "trust the browser".

| Finding | Evidence | Impact |
|---------|----------|--------|
| **Permission bypass — editing** | `app-core.js:514` shows "عرض" when the user lacks `edit`, but still calls `openInvoice(id)`; `openInvoice` (472-490) and `saveInvoice` (435-470) never check `can('edit')`. | Any user who can open the invoices screen can modify any invoice they can see. |
| **Permissions are UI-only** | `can()`, `vis()`, `repOnly()` (63-76) run in the browser; all data (all reps' invoices, users, PIN hashes) is in `localStorage` and in the shared Firestore DB. Anyone can call `saveInvoice`, `deleteInvoice`, change `db.users`, or read `localStorage` from DevTools. | The whole permission model is advisory. Must be enforced by backend security rules or removed from claims of security. |
| **No-PIN accounts** | `doLogin` (111-123): `if (!usr \|\| (usr.pin && hashPin(pass) !== usr.pin))` — if `usr.pin` is undefined, **any password, including empty, logs in**. `renderUsers` shows a lock icon only when a PIN exists. | A shared tablet left logged out can be entered as any user (including admin) whose PIN was not set. |
| **Weak PIN hash** | `hashPin` (77-83) is a non-cryptographic 64-bit string hash, unsalted, stored in the DB and exported in backups. | PINs are trivially brute-forced/rainbow-tabled if a backup or the Firestore DB leaks. |
| **Firestore guest approval** | `google-sync.js:58-63`: for non-owner Google accounts, if `getDoc(appdata/meta)` **succeeds** the code calls `enter()` immediately; the approval request (`guest()`, 24-36) runs only if the read throws. The owner's approval writes `config/allowed` (line 43) but **the client never reads `config/allowed`**. | Whether an unapproved Google account gets in depends entirely on Firestore rules that are not in the repo. If rules allow read on `appdata/meta` (or after approval via rules), anyone with any Google account enters and sees everything. Rules must be reviewed and tested; approval logic should rely on a server-verified custom claim / allow-list, not on "read failed". |
| **Hard-coded owners & config** | `google-sync.js:4-5` — two owner e-mails and the Firebase web config. | Firebase API keys are not secrets, but the owner e-mail list is. Access must be gated by rules/custom claims, not by an e-mail array in client code. |
| **Credentials shared in chat** | The live admin email/password was posted in the request. | Change that password now and enable 2FA on the Google/Firebase account. Do not store production credentials in the repo or tickets. |
| **Sync silently disabled off Netlify** | `google-sync.js:3` returns unless hostname matches `/\.netlify\.app$/`. | As soon as the company uses a custom domain (e.g. `alshaabi.com`), Google login/sync stops working with no message. Use a config flag, not hostname detection. |
| **Data at rest** | Everything (balances, customer phone/address-type data, hashes) is plain JSON in `localStorage`; backup JSON includes `users[].pin`. | On shared devices any user can export all data. Consider excluding credential fields from backups, and encrypting/backing up only what is needed. |
| **Rename user desync** | `saveAccount` (1859-1872) renames the user and updates `by` on invoices/receipts/payments only — not `reps`, journals, entries, `repCounters`, or documents' `rep`; `by` in journals/entries is untouched. | A rep-only user renaming their account loses visibility (`vis` compares `rep` and username) and vouchers stay under the old rep name. |
| **`wipeAll`** | 1902-1909 — no role check beyond the prompt; pushes empty DB to all devices via sync. | One user can destroy the company's data everywhere. Disable in multi-user mode or move it behind a server-side admin check + backup. |

---

## 6. Data Integrity & Correctness Bugs

### 6.1 Default date is UTC (wrong date 00:00–03:00 Damascus time)
- `app-core.js:11`: `todayISO = () => new Date().toISOString().slice(0, 10)`.
- Also `initReportDates` (843), `journal-entry.js:48`, `daily-journal.js:77` use `toISOString().slice(0,10)`, and `home-dashboard.js:9,19` compute day ranges with UTC.
- Syria is UTC+3. Between midnight and 03:00 local time, invoices, vouchers, journals and the daily dashboard default to **yesterday**. Fix: local-date helper `new Date(Date.now() - tzOffset*60000).toISOString().slice(0,10)` or `Intl.DateTimeFormat('en-CA')`.

### 6.2 Per-rep numbering fails for rep-only users (and fast typists)
- `numbers-by-rep.js` wraps `newInvoice` / `newVoucher` and calls `repNext(...)` using the current `rep` / `rcRep` field.
- `newVoucher` (`app-core.js:599-609`) clears `rcRep` and computes `rcNo` before the rep is set; `newInvoice` (283-299) clears `rep` too.
- For a rep-only user, the rep field is filled by `user-as-rep.js`'s `lock()` **after** those wrappers have run, and `lock()` does not trigger `change`. Result: the first invoice/voucher of a rep session receives the **global** counter, not the rep's counter, and is not bumped in `repCounters`. Subsequent ones correct themselves only after a `change`/`blur` event, which disabled fields never fire.
- Also `numbers-by-rep.js` binds only `change`/`blur` with a 60 ms timeout for a manually typed rep name, so saving immediately after typing can keep the previous number.

### 6.3 Excel export ignores the selected rep tab
- `renderList()` (503-509) filters by `listRep`, but `exportListExcel()` (2339-2347) calls `listItems()` only — so exporting while a rep tab is active exports all visible reps. Same for the returned "المرتجعات" block. `exportVoucherDays()` also ignores `vFilter`.

### 6.4 Excel format (`exportTableXLS`, 2325-2338)
- Produces **SpreadsheetML 2003 XML with a `.xls` extension**, not real `.xlsx`. Excel may show "the file format and extension don't match" warnings; some importers (including Al Ameen Soft, depending on the import screen) accept only real `.xlsx`/`.csv`. Confirm which import path is used; if the accountant imports these tables into Al Ameen, generate real `.xlsx` (SheetJS/exceljs) or CSV.
- Sheet name is cut to 31 chars but not stripped of invalid characters (`: \ / ? * [ ]`) → Excel repair dialog.
- File names are built from user data (`d.no`) — characters like `:`, `/`, `*` are invalid on Windows.
- Values are typed by JS `typeof v === 'number'`; numeric strings (e.g. `"0100"`) stay text (usually desired for codes) — just be deliberate about it.

### 6.5 Stored XSS / broken actions via unescaped IDs
- IDs embed free-text fields: invoice `d.id = type + ':' + d.no + '@' + norm(rep)` (449-454); voucher `prefix + d.no + ':' + Date.now()` (634); journal/entry IDs also include numbers.
- They are interpolated raw into inline handlers: `onclick="openInvoice('${x.id}')"`, `printInvoiceA4ById('${x.id}')`, `deleteInvoice('${x.id}')` (514-517), `editVoucher('${v.id}')`, `printVoucherById('${v.id}')`, `deleteVoucher('${v.id}')` (698-702), `editJournal('${x.id}')` (daily-journal.js:90), `editEntry('${x.id}')` (journal-entry.js:60).
- A document number or rep name containing `'` (e.g. `O'Brien`, or a pasted voucher number) breaks every action button on the row; crafted input such as `');alert(document.domain);//` executes script in every user's browser when the list renders/is clicked, and the data is shared through sync.
- `renderRibbon` (163) wraps JS in `esc()` — HTML-entity encoding does not protect a JavaScript context inside an HTML attribute (the browser decodes entities before running the handler). The values there are currently static, so this is a latent hazard only.
- Fix: store `data-id`/`data-act` attributes (escaped as HTML) and use delegated event listeners, or a proper `jsStr()` escaper. Do the same for every `onclick` built by string concatenation.

### 6.6 `localStorage` quota and silent failures
- `saveDB()` (59) has no `try/catch`. When the 5 MB origin quota is reached (large DB, logo data URL up to ~500 KB PNG, thousands of invoices, seeds), `setItem` throws `QuotaExceededError`. The exception aborts `saveInvoice` **before** the success alert, leaving the new invoice only in memory and lost on reload; sync pushes from `localStorage`, so it is never uploaded either.
- `sg()` in `google-sync.js` swallows storage errors (lines 7, 74, 80) — the dirty flag and sync timestamps can silently fail.
- Fix: wrap `saveDB`, surface a clear error + automatic backup export; move to IndexedDB (or Firestore offline cache) for bulk data.

### 6.7 Smaller logic issues
- `newInvoice` sets `invNo` from the global `db.counters` (286, 316); the per-rep wrapper overwrites it, so behaviour depends on script order. Make `repNext` the single source of truth.
- `renderList` prints totals with `b.sum += x.net`; restored/imported bills from older backups may carry string values (`"123"`), producing string concatenation. Coerce with `num()` at load or in totals.
- `num()` (`app-core.js:9`) handles commas only; Arabic-Indic digits (٠١٢٣) or Arabic decimal/thousands separators typed on an Arabic keyboard become `0`/wrong numbers silently. Normalise digits in `num()` (and `inputmode` is already set).
- Customer validation is absent on invoice save: an invoice can be saved with an empty customer name/account. `cashAcc` sets 131/132 automatically for cash, which is fine, but non-cash invoices rely on the user.
- `saveInvoice` when editing and changing `rep` keeps the old `id` if the number/type are unchanged (`newId = editingId`, 450) → the `@rep` part of the ID can disagree with the stored `rep`.
- `editVoucher` keeps the old ID when the number changes (`old.id.startsWith(prefix)`) — fine today because lookups use `id`, but ids are not human-stable.
- `syncAuto` (daily-journal.js:188-199) keys the auto journal document by `currency + rep`, and `post-vouchers-to-journal.js` also creates `auto` documents for the same `currency + rep`; both can push lines into the same document, and `dropAuto`/voucher resync filter lines by `auto && inv` prefixes. This is fragile — an invoice mix-payment and a manual voucher for the same rep/currency can interleave, and deleting/editing one rebuilds only its own lines by convention. It also rewrites the whole journal on every document load (`post-vouchers-to-journal.js:25`).
- `hashPin`/`doLogin` described in §5.
- `savePDF()` and `savePDFVoucher()` (2231, 724-728) just open the print dialog; the actual downloadable PDF is a separate newly-added menu item (`downloadInvoicePdf`). Two different "PDF" behaviours are exposed to users.

### 6.8 PDF generation (`app-core.js:2701-2773`)
- Output is a **raster JPEG image** (not selectable/searchable), 2× scale, `toDataURL` → large files.
- Canvas size limits: on iOS Safari the maximum canvas area is ~16.7 M pixels (and lower on older devices); long invoices will produce a blank or failed PDF. There is no per-page splitting of table rows — pages cut through rows at fixed pixel height.
- Text uses Google Fonts; when the HTML is rasterised through `<img src="data:image/svg+xml…">`, external font stylesheets are not loaded inside the SVG image, so the PDF can fall back to a different font than the print preview.
- Invoice PDFs are generated client-side only; there is no server-rendered fallback. Acceptable for now, but use a real PDF text renderer (e.g. `html2pdf`/`pdfmake` or server-side generation) if accountant-ready PDFs matter.

### 6.9 Printing
- Every print/PDF depends on Google Fonts over the network (`PRINT_FONT`, line 2020; also the `<head>` stylesheet). In poor connectivity the print layout shifts after the 1.5 s race (`printHTML`, 2130-2152). Bundle the fonts locally (`.woff2` + `@font-face`) for a field-use system.
- `saveFile` (2098-2103) contains a leftover `window.claude.use('downloads')` hook from an AI sandbox — dead code in production, should be removed.
- Hidden-iframe printing shows a toast on mobile when popups are blocked; printing from iOS/Android field tablets is inherently unreliable (consider server-generated PDF + share sheet).

---

## 7. Missing PWA / Offline Assets

`index.html:17-18` and `js/register-sw.js` reference:

- `manifest.webmanifest` — **not in the repo** (exists on the live site)
- `sw.js` — **not in the repo**; live version is network-first with a runtime cache (`caches.match` fallback), so it only works offline for pages already fetched, and it does not precache the app shell
- `icon-192.png`, `apple-touch-icon.png` — missing locally; the manifest also lists `icon-512.png` and `icon-maskable-512.png`

Because field employees "move around", a precaching service worker (app shell: HTML, CSS, JS, fonts) plus an offline queue is a high-value enhancement. Today the app cannot open without a network connection if the browser cache is cold, and all PDF imports of customers require an internet fetch of pdf.js.

Third-party runtime dependencies without integrity pins: Firebase SDK (gstatic), pdf.js (cdnjs), Google Fonts. Self-host or pin versions with SRI for reliability.

---

## 8. Architecture & Maintainability Findings

1. **Monolithic core with monkey-patching.** `app-core.js` is 415 KB / 2,968 lines and contains everything: DB, auth, routing, invoices, vouchers, stock, accounts, reports, printing, exports, PDF. Other files extend it by wrapping globals (`saveInvoice` is wrapped in `invoice-tabs.js`, `daily-journal.js`, and twice inside `app-core.js`; `downloadTxt`/`daySection`/`importTxt` are redefined/re-wrapped in `txt-columns.js` and `app-core.js:2915`; `renderAdmin` is wrapped by three files). Every wrapper depends on script order in `index.html` and on `t0/savedAt` timing hacks to detect "the invoice that was just saved". One failure in a wrapper silently cancels the chain (many `catch (e) {}`).
2. **Global namespace pollution.** ~150 top-level functions/variables on `window`; classic scripts share one lexical scope, so duplicate `const` names across files would break the whole app.
3. **Injected HTML everywhere.** Building DOM via string concatenation with `onclick` attributes (see §6.5) couples markup, logic and escaping; a large share of the bugs above come from this.
4. **Embedded datasets in JS.** 147 KB single-line array inside `app-core.js` plus 238 KB `accounts-data.js` and 66 KB `accounts-seed.js`. Should be `assets/*.json` loaded/fetched once (or kept in backend), not parsed in the main bundle.
5. **No tooling.** No git repository, no README/onboarding doc, no `package.json`/lockfile, no linter/formatter, no tests, no CI, no `.gitignore`, no `netlify.toml`. Nothing documents the Firestore schema/rules or the Al Ameen TXT column format.
6. **No error reporting.** Sync errors, PDF errors and storage errors are swallowed or reduced to a generic alert; there is no way for the owner to know a save failed.

### What is done well (keep it)
- Local-first behaviour means the app keeps working on a flaky connection.
- Deep domain coverage (invoices, returns, receipts/payments, Shام Cash, per-rep warehouses/stock, customer statements, price lists, journal entries, daily journals, reports, thermal/A4 printing, Al Ameen TXT export with preview/edit, customer/item import from Excel/PDF).
- Clear permission *intent* and per-user "own documents" visibility design.
- Arabic RTL UX, responsive layouts, keyboard navigation and mobile rep home are thoughtfully done.
- Backup/restore, idempotent natural IDs, and additive seeding (items) show good instincts.

---

## 9. Recommended Plan (preserving design and business decisions)

### Phase 0 — Safety first (before any deploy)
1. **Backup**: export a JSON backup from every device currently in use; keep the live site untouched until the new build passes a rehearsal restore.
2. **Rotate credentials** shared in the request (Google account password + 2FA). Review Firestore rules with the Firebase console; decide who may read/write `appdata/*`, `requests/*`, `config/*`.
3. Put the project under git (`git init`, `.gitignore` for local/test artefacts) and add `README.md` describing stack, data keys, Firestore layout, deployment and Al Ameen TXT format.

### Phase 1 — Low-risk bug fixes (same architecture, ~1–2 days)
- Local-time `todayISO()` everywhere; fix report/dashboard date ranges.
- Escape IDs / replace inline `onclick` handlers for dynamic IDs with `data-*` + delegation.
- Enforce `can('edit')` in `openInvoice`/`saveInvoice` (and `can('rc')`, `can('radd')`, etc.) and disable Save for view-only mode.
- Require a PIN for every user, use Web Crypto PBKDF2/SHA-256 for new PINs, force re-login at change; never include `pin` in backups.
- Non-destructive, run-once seeding guarded by "empty list" + explicit merge by code/name; consolidate the three seed sources into one `assets/seed.json`.
- `try/catch` around `saveDB` with quota detection and a clear Arabic error message + auto backup download; coerce numbers on load.
- Fix per-rep number recalculation when `rep`/`rcRep` is auto-filled; make `repNext` the only numbering source.
- `exportListExcel` respects the selected rep tab; sanitise sheet/file names; validate dates; add `import`/`export` column contract tests.
- Remove `window.claude` hook; restore `manifest.webmanifest`, `sw.js`, icons; bundle fonts locally.
- `google-sync`: replace hostname check with explicit config; remove hard-coded owner list in favour of claims/rules.

### Phase 2 — Real multi-user (the main ask, ~1–2 weeks)
- Choose Option A (Firestore-per-record + realtime + offline persistence) or Option B (Supabase + RLS). Recommended: **Option A** to reuse the existing Firebase project, auth and hosting.
- Data model: `invoices`, `receipts`, `payments`, `journals`, `entries`, `stock`, `customers`, `items`, `accounts`, `reps`, `users`, `settings`, `counters` (+ tombstones for deletes). Document ID = existing natural key.
- Auth: Firebase Auth (Google or email/password per employee); role/permissions from a server-read `users/{uid}` document or custom claims; Firestore rules enforce `vis()` and every `can()`.
- Replace `google-sync.js` push/pull with repository layer + `onSnapshot`; counters in transactions; no page reloads; merge-safe imports from existing `localStorage` DB on first login after migration.
- Write a one-time migration: on first sign-in after upgrade, upload the device's local DB to a `migrations/` staging area, owner approves/merges, then live collections are built — no automatic destructive seed.
- E2E scenario test: two devices offline editing different invoices, reconnect, both survive; same-number creation on two devices → one gets "next free number" via transaction.

### Phase 3 — Refactor into modules without touching the design (~1 week, with tests)
- Introduce Vite (or plain ES modules) and split `app-core.js` by responsibility: `core/store.js`, `core/auth.js`, `core/permissions.js`, `core/dates.js`, `features/invoices/*`, `features/vouchers/*`, `features/stock/*`, `features/accounts/*`, `features/reports/*`, `features/print/*`, `features/export/*`, `data/seed.json`. Keep CSS files and class names/IDs untouched.
- Replace wrapper chains with explicit hooks/subscribers (`on('invoice:saved', …)`) and pure functions for calculations; add Vitest unit tests for row totals, discounts, currency conversion, `amountWords`, TXT/Excel/PDF export fixtures, and Playwright smoke tests for login → invoice → save → export.
- Remove inline handlers progressively; add a CSP (`script-src 'self'`) once inline handlers are gone — this also neutralises the stored-XSS class.
- Deploy via Netlify with `netlify.toml` (headers/cache), preview deploy before production; add a Netlify build preview against a copy of the Firestore project.

---

## 10. How Multi-User Would Feel After Phase 2

- Every employee signs in with their own account on their own phone/laptop and works simultaneously.
- Saves appear on the owner's and other employees' screens within a second (realtime), without reloads.
- A rep in the field without coverage keeps creating invoices/receipts; the app queues the writes and syncs automatically when the connection returns.
- Document numbers are unique per rep/type across all devices (transactional counters).
- Permissions are enforced by the server (Firestore rules) — the UI checks remain only as convenience.
- Daily TXT/Excel exports for Al Ameen are generated exactly as today from the live data; the print layouts and screens are unchanged.

---

## Appendix A — Key File / Line References

| Topic | Location |
|-------|----------|
| DB load/save, UTC date, hashPin, permissions | `js/app-core.js:5-130` |
| Invoice new/save/open/delete, ID construction | `js/app-core.js:283-586` |
| Voucher save/edit/delete | `js/app-core.js:588-745` |
| Reports | `js/app-core.js:838-1070` |
| Settings/users/backup/wipe | `js/app-core.js:1734-1909` |
| Print helpers, fonts, `saveFile` | `js/app-core.js:2020-2152` |
| Excel/TXT export | `js/app-core.js:2323-2419` |
| Boot, mobile nav | `js/app-core.js:2448-2495`; mobile block 2457-2495 |
| Embedded customer SEED + destructive guard | `js/app-core.js:2842-2851` |
| Auto receipts / TXT / print overrides | `js/app-core.js:2872-2965` |
| PDF generation | `js/app-core.js:2700-2773` |
| Sync (Firestore) | `js/google-sync.js:1-108` |
| Seed (destructive) | `js/accounts-seed.js:5-21`, `js/accounts-data.js:1` |
| Per-rep numbering wrappers | `js/numbers-by-rep.js`, `js/user-as-rep.js`, `js/next-numbers-per-rep.js` |
| Journal posting | `js/daily-journal.js:184-208`, `js/post-vouchers-to-journal.js` |
| Script load order | `index.html:702-751` |
| Missing PWA assets | `index.html:17-18`, `js/register-sw.js` |

## Appendix B — Suggested `README.md` checklist
Project purpose; stack; how to run locally (any static server, noting sync/auth only activate on Netlify today); data model (`fatura_db` keys); Firestore collections/rules; seed sources; Al Ameen TXT column contract; deployment steps; backup/restore procedure; known limitations.
