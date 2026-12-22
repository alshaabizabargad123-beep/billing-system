# System Specification — Alshaabi Billing & Receipts System

**Status:** baseline product specification. Describes the system as built today (legacy `index.html`) and defines the functional scope the rebuild must preserve.
**Primary source:** the Arabic application guide `docs/sources/system-explanation-ar.pdf` ("دليل تعريفي بالتطبيق — مجموعة الشعبي - نظام الفواتير", 3 pages), translated and structured below.
**Verified against:** the repository's legacy `index.html` on 2026-12-22 (see §8). Where the guide and the source differ, the source wins and the difference is recorded in §8.
**Related:** `docs/REBUILD_PLAN.md` (how the rebuild is architected and phased), `DESIGN.md` (how it looks), `docs/DECISIONS.md`, `docs/LEGACY_AUDIT.md` (defects to remove).

**How to use this spec:** requirement IDs (`HOME-01`, `INV-07`, …) are stable references for plans, tickets, tests and PRs. "Legacy" requirements describe behaviour that must exist in the rebuild unless the rebuild plan explicitly replaces the mechanism (for example storage, sync, authentication — see §9).

---

## 1. Purpose and context

- Alshaabi Group (مجموعة الشعبي) is a dates-trading company. The system is an **accounting and administrative web application in Arabic (RTL)**, delivered as a **single HTML file**, for managing **invoices, vouchers, accounts, rep warehouses, and daily reports** in two currencies: US dollar (`$`) and Syrian pound (`ل.س`).
- Its operational purpose is to replace handwritten paper receipts: field reps issue invoices, returns, receipts and payment vouchers from a phone or computer, print them (A4 or 80 mm thermal), and the office exports **TXT** files for **Al Ameen Soft** (برنامج الأمين) and Excel tables.
- One interface serves both desktop and mobile, with PWA metadata (`manifest.webmanifest`, `sw.js`, app icons).

---

## 2. System overview (as built)

| Aspect | Legacy implementation |
|---|---|
| Delivery | One HTML file with inline CSS and JavaScript; PWA assets |
| Language / direction | Arabic, RTL |
| Currencies | `$` (USD) and `ل.س` (SYP) |
| Payment methods | نقداً (cash), آجل (credit), شام كاش (Sham Cash) |
| Default cash-box accounts | `131` for SYP, `132` for USD; each rep can be mapped to specific `boxS` / `boxD` accounts |
| Local storage | `localStorage['fatura_db']` (whole database), `sessionStorage['fatura_user']` (session user), `localStorage['thermal_all']` (thermal mode), `localStorage['mix_rate']` (exchange rate) |
| Cloud sync | Conditional, Firebase Firestore, only on `*.netlify.app` (§6) |
| Screen set | 16 sections: login/setup, dashboard, invoice/return, lists, vouchers, reports, customers, items, statements, chart/ledger, entry, journal, stock, admin, settings |

---

## 3. Functional specification

### 3.1 Dashboard — `scrHome`

| ID | Requirement |
|---|---|
| HOME-01 | Period filters: today, last 7 days, this month, all time. |
| HOME-02 | KPI cards: sales, returns, net sales, cash sales, credit sales, receipt vouchers, payment vouchers — per currency, with optional `≈ $` equivalent at the current rate. |
| HOME-03 | Receivables: total owed by customers, with the top customers list. |
| HOME-04 | Cash-box balances from daily journals and entries (SYP box `131`, USD box `132`). |
| HOME-05 | 14-day net-sales bar chart, switchable between `$` and `ل.س`. |
| HOME-06 | Sales distribution by rep (document count, net `$`, net `ل.س`). |
| HOME-07 | Top items (by quantity) and top customers (by net value). |
| HOME-08 | Recent invoices table, plus the section tiles (customisable colours/icons). |
| HOME-09 | Mobile rep home (`#repHome`): simplified grid of large action tiles for rep-only users on phones (new sale, new return, receipt, invoices, statement, stock) replacing the dashboard. |

### 3.2 Invoices and returns — `scrInvoice`

| ID | Requirement |
|---|---|
| INV-01 | Issue two document types: sales invoice (فاتورة مبيعات) and return invoice (فاتورة مرتجع). |
| INV-02 | Sequential numbering per rep (each rep has independent counters for sales, returns, receipts, payments, Sham Cash, stock; global counters exist for documents without a rep). |
| INV-03 | Custom invoice types / sales patterns (أنماط الفواتير): name, optional rep, icon; shown as hub tabs above the invoice screen. |
| INV-04 | Header fields: customer name and account number (linked suggestions), document number, type, currency, warehouse number, rep, date, payment method, note. |
| INV-05 | Item entry combines code and name in one merged cell; typing a code or name suggests matching items and fills unit, price and item data. |
| INV-06 | Lines support quantity, gift quantity (هدايا), unit, unit price, discount %, discount value (قيمة الحسم), addition value (قيمة الإضافة), and computed line total. Entering a discount value clears the % and vice versa. |
| INV-07 | Gift lines: a toggle turns a line into a gift (price/discount/addition disabled, total shows "هدية"; quantity counts as gifted stock). |
| INV-08 | Editing a line's total back-calculates its unit price (requires the `price` permission). The unit field is read-only. |
| INV-09 | A new blank line is added automatically after the last filled line. |
| INV-10 | Bulk row entry: paste rows from Excel/TSV (code, name, qty, unit, price) and import a TXT file or pasted TXT (supports the app's own export layouts and legacy layouts; unknown codes are reported). |
| INV-11 | Copy the items of the customer's last invoice into the current invoice. |
| INV-12 | Invoice-level discount: percentage and/or fixed amount, capped at the subtotal; totals show subtotal before discount, discount, net, and total discount (line + invoice). |
| INV-13 | Mixed-currency cash payment: for cash invoices, record amount paid in the other currency, its equivalent in the invoice currency, and a rate; shows remaining amount; stores paid USD/SYP and rate. |
| INV-14 | Cash invoices default the customer account to the rep's cash box (131 SYP / 132 USD); switching to credit restores the customer's account. |
| INV-15 | Stock warning: saving a sale invoice warns when the rep's stock balance would go negative for any item (save can continue after confirmation). |
| INV-16 | Duplicate prevention: document number + type + rep must be unique; editing keeps the document's identity. |
| INV-17 | Document navigation: first / previous / next / last by number among visible documents. |
| INV-18 | Print A4, print thermal 80 mm, save as PDF, download Excel, download TXT, new, delete (permission `del`). |
| INV-19 | Printing an invoice produces **two copies** on separate pages: **نسخة الزبون** (customer copy) then **نسخة المندوب** (rep copy) — applies to A4 and thermal. |
| INV-20 | Saving a Sham Cash invoice automatically creates its receipt voucher (or payment voucher for a return) in the Sham Cash series. |
| INV-21 | Saving a mixed-currency cash invoice automatically posts a read-only line in the rep's daily journal for the other currency. |
| INV-22 | When a saved invoice carries a price for an item whose reference price is empty, the item's price (and unit if empty) is learned. |
| INV-23 | When editing an existing invoice, its automatic receipt voucher and automatic journal line are rebuilt; deleting an invoice removes them. |

### 3.3 Vouchers, daily journals and journal entries — `scrReceipts`, `scrJournal`, `scrEntry`

| ID | Requirement |
|---|---|
| VCH-01 | Receipt voucher (سند قبض) and payment voucher (سند دفع), each with a "شام كاش" method variant using its own numbering series. |
| VCH-02 | Fields: type, method, number, date, currency, customer/payee name (suggestions from customers and leaf accounts), account number, rep, amount, exchange rate when voucher currency differs from the account currency (with equivalent display), note. |
| VCH-03 | Amount in Arabic words (تفقيط), with currency unit and sub-unit (قرش / سنت). |
| VCH-04 | Save (new or edit), print A4, print thermal 80 mm, save as PDF, download Excel, new. |
| VCH-05 | Voucher list with type/method filter (all, receipt, payment, receipt Sham Cash, payment Sham Cash), per-currency totals (receipts, payments, difference), edit, print, thermal, delete. Export list to Excel and a daily vouchers sheet (التاريخ، المكافئ، التعادل، العملة، البيان، الحساب، مقبوضات، مدفوعات). |
| VCH-06 | Voucher hub tabs: journal entry (سند قيد), receipt, payment, daily journal SYP (`ل.س`), daily journal USD (`$`), plus custom voucher types. |
| VCH-07 | Saving, editing or deleting a voucher automatically synchronises its read-only line in the rep's daily journal. |
| JRN-01 | Daily journal (سند يومية) per rep and currency (SYP box 131 / USD box 132), with a custom journal type per tab. |
| JRN-02 | Header: account (box code and name), date, currency, exchange rate (with inverse), rep, memo, previous balance. Lines: payments (مدفوعات), receipts (مقبوضات), account (customer or account), note, currency, rate, equivalent, line date. |
| JRN-03 | Automatic lines from vouchers and mixed-currency invoice payments are read-only and removed when their source is removed; manual lines can be added and deleted. |
| JRN-04 | Running previous balance and final balance; navigation by first / −10 / −1 / number / +1 / +10 / last. |
| JRN-05 | Save (new or edit), new, print (A4 landscape), export journals as TXT for a date range, saved-journals list. |
| ENT-01 | Journal entry (سند قيد) in double-entry form: date, currency, exchange rate, rep, memo, lines with debit, credit, account, note, currency, rate, equivalent. |
| ENT-02 | Validation before save: at least two lines, every line has an account and exactly one of debit/credit, debits equal credits, and a rate is provided when the line's account currency differs. |
| ENT-03 | Navigation by number, edit, delete (permission `del`), print A4 landscape, saved-entries list. |
| ENT-04 | Journal entry lines posted to customer accounts appear on the customer's statement in the account currency. |

### 3.4 Chart of accounts and ledger — `scrChart`

| ID | Requirement |
|---|---|
| ACC-01 | Hierarchical chart of accounts seeded from `ACC_SEED` (4,344 accounts), with expand/collapse tree, search, balances rolled up to parent accounts in the parent's currency at the current exchange rate (optionally by manual balance). |
| ACC-02 | Account card: code, name, parent account, currency, notes, customer link (or create a customer), manual balance; add, edit, delete (cascades to children with confirmation). |
| ACC-03 | Customers directory tab (`CUST_SEED` seeds): account code, name, currency, balance, linked account; can create an account from a customer. |
| ACC-04 | General ledger tab (دفتر الأستاذ): per account (code or name), date range, opening balance, movements with debit/credit/running balance, print. |
| ACC-05 | Exchange-rate bulletin (نشرة الأسعار): dated USD rate entries (`db.rates`), latest used for conversions. |

### 3.5 Customer statements — `scrAccounts`

| ID | Requirement |
|---|---|
| STM-01 | Customer list grouped under parent accounts, with balance shown as "عليه" (debit) or "له" (credit), filters by name/account, currency and sort, zero-balance toggle, and totals. |
| STM-02 | Choosing a customer asks for the currency (when "all" is selected) and opens the statement. |
| STM-03 | Statement detail: KPIs, currency selector, date range, option to show cash invoices (informational, no balance effect), option to show invoice items (quantity and unit). |
| STM-04 | Statement rows are clickable to open the source document, with a back button returning to the statement. |
| STM-05 | Statement derives from invoices (credit sales debit, returns credit, cash invoices neutral), vouchers (auto vouchers of cash invoices neutral; foreign-currency amounts converted at rate), non-automatic journal lines, and journal entry lines. Print A4 landscape. |

### 3.6 Rep warehouses and stock — `scrStock`

| ID | Requirement |
|---|---|
| STK-01 | Movement document: type "تحميل" (main warehouse → rep) or "تفريغ" (rep → main warehouse), date, rep, rep warehouse number, main warehouse (selectable, add new), note, item rows (code, name, qty, unit), total pieces. |
| STK-02 | Add rows, paste rows from Excel/TSV, save (new or edit), print movement document, new movement; movement log. |
| STK-03 | Rep stock balance per item = **loads − unloads − sold − gifts + returns**, with columns for each component; print and export balance to Excel. |
| STK-04 | Low-stock warning on invoice save (INV-15). |

### 3.7 Customers and items — `scrCustomers`, `scrItems`

| ID | Requirement |
|---|---|
| CUS-01 | Default customers and items: **dates (تمور), packaging (تغليف), dairy products (منتجات ألبان)** — seeded on first use. |
| CUS-02 | Customers: add (account number + name), search, edit card, delete, Excel/CSV/TSV/TXT import (local parser, including a built-in `.xlsx` ZIP/inflate reader), paste from Excel, PDF import via pdf.js, PDF export of the customer list. |
| CUS-03 | Items: add (name/code combined, unit, reference price), search, edit card, delete, paste from Excel, import from Excel/CSV/TSV/TXT. |
| CUS-04 | Items screen tabs: **items directory**; **item movement** (حركة مادة: by item with optional date range and warehouse — document rows with incoming, outgoing and running balance, plus totals for in / out / gifts); **invoice movement by warehouse** (حركة الفواتير حسب المستودع: by warehouse and date range — counts of sales and return invoices, sold/gift/return quantities, net quantity, net values in `$` and `ل.س`, and a clickable invoice list). |

### 3.8 Reports — `scrReports`

| ID | Requirement |
|---|---|
| REP-01 | Daily TXT export for a chosen day: sales invoices, returns, receipt vouchers, payment vouchers, or all in one file. |
| REP-02 | Filters: date range and rep (rep filter applies to summary, daily yield, top items, top customers). |
| REP-03 | General summary (KPIs and per-currency totals), daily yield table, rep summary table. |
| REP-04 | Top 15 items (code, name, unit, quantity, gifts, value `$`, value `ل.س`). |
| REP-05 | Top 10 customers **per currency** (document count, sales, returns, net). |
| REP-06 | Quick customer statement inside reports: by customer name or account number over the report date range, with print. |
| REP-07 | Rep detail report (invoices and vouchers per rep, with counts and totals) for a selected rep, printable. |

### 3.9 Users, permissions, settings, confirmations

| ID | Requirement |
|---|---|
| USR-01 | First run: administrator setup screen (`scrSetup`). Thereafter login (`scrLogin`) with username and optional password/PIN stored as a hash (`hashPin`). |
| USR-02 | 15 permission flags (`PERM_DEFS`): `txe`, `inv`, `ret`, `rc`, `vall`, `rep`, `mas`, `stk`, `del`, `rall`, `radd`, `edit`, `price`, `exp`, `own` (see `docs/REBUILD_PLAN.md` §5 for meanings). Admin role bypasses individual flags. |
| USR-03 | Each rep can be linked to a warehouse, cash-box accounts (`boxS` for SYP, `boxD` for USD) and a customer group (a subset of customers assigned to that rep). A rep-only user is locked to their rep name and warehouse. |
| USR-04 | User management: add user (role user/admin), edit permissions, set/change PIN, delete user (not self, not the last admin), rename own username. Rep-only visibility: users without `rall` see only their rep's documents; `own` restricts to documents they created. |
| SET-01 | Admin area (`scrAdmin`): manage invoice types and voucher types; TXT export per rep/kind/date; per-user TXT edit permission. |
| SET-02 | Settings (`scrSettings`): logo upload and watermark toggle, next-number counters (invoice, return, receipt, payment, stock), reps and warehouses (with per-rep next numbers), current username, section colours/icons customisation, users and permissions, JSON backup download, restore from backup, danger zone (delete all data). |
| SET-03 | Explicit confirmation (by intercepting `window.confirm`) before adding, saving or deleting customers, items, reps, users, warehouses, invoices, vouchers, entries, stock movements, accounts, or removing the logo. |

### 3.10 Keyboard shortcuts

| Shortcut | Function |
|---|---|
| `Alt+1..0` | Jump between application sections/screens (`1` home … `0` settings). |
| `Ctrl+S` | Save the current invoice or document. |
| `Ctrl+P` | Print the current document. |
| `Insert` / `Alt+N` | Create a new document / add a row inside the invoice table. |
| `Ctrl+F` or `F3` | Quick search in lists and tables. |
| Arrow keys / `Escape` | Move between invoice table cells / close pop-ups and suggestion lists. |

---

## 4. Printing, exports and backup

The application provides built-in printing and data exchange with external accounting software **without any backend server**.

| ID | Requirement |
|---|---|
| PRT-01 | A4 printing through a hidden iframe. Invoices print automatically in **two copies**: customer copy (نسخة الزبون) and rep copy (نسخة المندوب). |
| PRT-02 | Thermal 80 mm print mode, enabled/disabled from the top bar, persisted in `thermal_all`; applies to invoices and vouchers (and reports when enabled). |
| EXP-01 | Local PDF generation in the browser (`pdfFromBody`): page HTML → SVG → canvas → JPEG pages → hand-built PDF 1.4 file. No external PDF library. |
| EXP-02 | Excel export: tables and data exported as SpreadsheetML XML (`.xls`) readable by Microsoft Excel. |
| EXP-03 | TXT export for Al Ameen Soft: selectable and orderable columns; default 15 columns in this order — `date`, `cust`, `acc`, `no`, `wh`, `code`, `qty`, `price`, `gifts`, `disc`, `pay`, `cur`, `note`, `dval`, `aval`; optional extra columns `mname`, `rep`, `kind`; optional header row; preview-and-edit window (`txtPreview`) before download; daily export or export per rep; permission `txe` controls editing. |
| EXP-04 | Voucher lists and daily vouchers sheet exported to Excel (see VCH-05). |
| BAK-01 | JSON backup: download the whole database as JSON, restore from a previous backup (replaces current data), and wipe all data and accounts from settings. |

---

## 5. Company identity (printed on documents)

Printed voucher/receipt header (from the guide and `company-info.js`):

- سورية - دمشق - س.ت 91467
- موبايل: 0945116688
- الرقم الضريبي: 101010187217

---

## 6. Storage, synchronization and technical notes (legacy)

| ID | Requirement / fact |
|---|---|
| SYS-01 | Database stored in the browser at `localStorage['fatura_db']`; current user at `sessionStorage['fatura_user']`; thermal print mode at `localStorage['thermal_all']`; exchange rate at `localStorage['mix_rate']`. |
| SYS-02 | Cloud sync is **conditional on Netlify**: it only activates when the hostname ends with `netlify.app`. It uses Firebase v10.12.2 (project `alshaabi-invoices`) with Google sign-in, splits the database into 250,000-character chunks (`CH = 250000`) stored in Firestore, and runs an approval flow through the `requests` and `config/allowed` collections. |
| SYS-03 | External dependencies: PDF customer import uses pdf.js 3.11.174 from a CDN; `.xlsx` import is parsed locally with a JavaScript ZIP/inflate reader. |
| SYS-04 | **Client-only constraint (legacy):** permissions, login, PIN hashing, and the allowed-accounts list all live in frontend code. Without cloud sync, data stays inside the browser of the device used, so periodic JSON backups are advised. |

---

## 7. Roles and end-to-end flows

1. **Field rep (مندوب):** logs in on a phone → mobile rep home → creates a sales invoice or return (customer, items, gifts, discount, payment method; cash box auto-selected for cash) → saves → prints A4 or thermal (two copies: customer + rep) → optionally issues a receipt voucher (with amount in words) → stock and statement update automatically.
2. **Office employee:** maintains customers, items, accounts, vouchers, daily journals, entries and stock movements; reviews statements, ledger and reports.
3. **Accountant / admin:** keeps users, permissions, reps, document types and numbering; reviews reports; exports the daily TXT for Al Ameen Soft and Excel tables; keeps JSON backups.

---

## 8. Verification notes — guide vs. legacy source

The guide matches the repository's `index.html`. Facts worth recording explicitly:

| Topic | Note |
|---|---|
| Guide vs UI wording for payment vouchers | The guide says "سندات قبض وصرف"; the UI and code use "سند دفع" (payment voucher). The rebuild keeps the UI wording and treats the guide's phrase as a synonym. |
| Top customers | Confirmed in the source: top **10** customers per currency (`slice(0, 10)` in reports); top **15** items (`slice(0, 15)`). |
| Reverse price calculation | Confirmed in the source: editing a line total recalculates unit price when the user has the `price` permission (`invoice-line-total` script). |
| Two-copy printing | Confirmed in the source: `printInvoiceData` and `printThermalInvoice` are wrapped to print "نسخة الزبون" then "نسخة المندوب" with a page break. |
| Items tabs | Confirmed in the source: items directory, item movement (حركة مادة), invoice movement by warehouse (حركة الفواتير حسب المستودع). |
| Quick statement in reports | Present in the source (`renderStatement` / `printStatement` inside Reports) in addition to the full statements screen; the guide lists only the TXT export under reports. |
| Live hosted site | The deployed Netlify site currently serves an older build than the repository's `index.html`; this spec follows the repository file. |

---

## 9. Rebuild implications

- **In scope:** every requirement in §3–§5 and §7. The rebuild plan's functional inventory (`docs/REBUILD_PLAN.md` §5) maps each legacy screen to its React route; this spec is the detailed acceptance baseline.
- **Replaced mechanisms (not parity targets):** client-only `localStorage` database, whole-database Firestore sync, client-side permissions, Google sign-in/guest approval, silent seed replacement, raster PDF generation, SpreadsheetML `.xls` (replaced by real `.xlsx`, D-08), runtime Google Fonts and CDN pdf.js (`SYS-03`, `SYS-04` — see `docs/LEGACY_AUDIT.md` and `docs/REBUILD_PLAN.md` §4).
- **Explicit parity requirements to highlight for implementation and tests:** two-copy invoice printing (`INV-19`, `PRT-01`), line-total back-calculation (`INV-08`), item movement and warehouse invoice movement reports (`CUS-04`), quick statement in reports (`REP-06`), per-rep cash-box mapping (`USR-03`), amount in words (`VCH-03`), mixed-currency payment (`INV-13`, `INV-21`), automatic Sham Cash vouchers (`INV-20`), TXT column contract (`EXP-03`), confirmation prompts (`SET-03`), keyboard shortcuts (`§3.10`).

### Traceability to the rebuild phases (`docs/REBUILD_PLAN.md` §20)

| Spec area | Phase |
|---|---|
| USR-01..04, SET-01..02 | Phase 0 (auth), Phase 1 (users, permissions, reps, settings) |
| ACC-01..05, CUS-01..04 | Phase 1 (master data, accounts, items tabs); ledger and item movement views Phase 4 |
| HOME-01..09 | Phase 2 (mobile rep home), Phase 4 (full dashboard) |
| INV-01..23, PRT-01..02, EXP-01/02 (invoice scope) | Phase 2 (demo path) |
| VCH-01..07, JRN-01..05, ENT-01..04 | Phase 3 |
| STK-01..04, STM-01..05, REP-01..07 | Phase 4 |
| EXP-03, BAK-01 (managed backups), SET-03 audit | Phase 5 |
| SYS-02..04 | Retired/replaced across Phase 0–5 |
