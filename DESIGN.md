# DESIGN.md — Alshaabi Billing & Receipts System

**Status:** authoritative design reference for the rebuild. The project lead approved the current look of the legacy application (`index.html` as rendered today). The rebuild must keep that look; colour, typography, and layout changes need the lead's sign-off.

**How to read this file:** every colour, font, radius, and shadow used by the rebuild comes from the token tables below. Components use tokens, never raw hex values. Print output keeps the green/gold brand layer; the screen keeps the navy/blue ERP layer.

---

## 1. Design intent

- **Arabic-first, RTL, accounting-grade.** The interface is dense, calm, and functional: a navy command bar, a light grey canvas, white panels with thin borders, and money shown in bold near-total cards.
- **Two visual layers, deliberately split:**
  1. **Screen UI — "ERP modern":** navy bar (`#172b4d`), blue accents (`#2f6fed`), blue primary buttons (`#2459a9`) on `#f3f5f8`.
  2. **Brand & print — green/gold heritage:** deep green (`#14403A`), brass gold (`#B8934A`), cream paper, Amiri titles. Used on printed invoices, vouchers, statements, thermal receipts, report headers, and the invoice save button accent.
- **No redesign in v1.** The React + Tailwind rebuild reproduces the legacy screens and prints 1:1, with cleaner component boundaries, better spacing consistency, accessible focus states, and 44 px touch targets on mobile. A visual redesign is a separate future project.

---

## 2. Colour tokens — screen UI (active theme)

These override the base brand palette on screen (`erp-modern-overrides` in the legacy file). They are the colours a user sees today.

### 2.1 Core surfaces and text

| Tailwind token (`@theme`) | Hex | Legacy var | Used for |
|---|---|---|---|
| `--color-band` | `#172b4d` | `--band`, `--accent` | Top bar, `sysdoc` header, page `h1`, KPI values |
| `--color-band-2` | `#253b57` | — | `h2` headings |
| `--color-primary` | `#2459a9` | `--m3-primary` | Primary buttons, warehouse badge, active markers |
| `--color-primary-ink` | `#ffffff` | `--m3-on-primary` | Text on primary |
| `--color-primary-soft` | `#e5efff` | `--m3-primary-container` | Active nav pill, selected suggestion, focus tints |
| `--color-primary-soft-ink` | `#173b73` | `--m3-on-primary-container` | Text on soft primary, doc-number field text |
| `--color-accent` | `#2f6fed` | `--brass`, `--focus` | Focus border, KPI top border, totals underline |
| `--color-accent-line` | `#4d83df` | — | 3 px line under the top bar |
| `--color-accent-underline` | `#8bb4ff` | — | Active sub-nav underline on navy |
| `--color-bg` | `#f3f5f8` | `--bg`, `--m3-surface-low` | App canvas |
| `--color-surface` | `#ffffff` | `--surface` | Panels, cards, inputs, tables |
| `--color-surface-high` | `#f5f7fa` | `--m3-surface-high` | Subtle fills |
| `--color-ink` | `#202b38` | `--ink` | Body text |
| `--color-ink-muted` | `#667586` | `--muted` | Labels, hints, secondary text |
| `--color-ink-label` | `#526174` | — | Invoice field labels (12 px, bold) |
| `--color-ink-ghost` | `#34506f` | — | Ghost button text |
| `--color-ink-th` | `#46576b` | — | Table header text |
| `--color-line` | `#dce3ea` | `--line` | Panel borders, table dividers |
| `--color-line-strong` | `#b9c5d1` | `--line-strong` | Input borders, ghost button borders |
| `--color-outline` | `#aebbc9` | `--m3-outline` | Disabled / decorative outlines |
| `--color-outline-soft` | `#e1e7ee` | `--m3-outline-soft` | Hairlines inside tables |
| `--color-head` | `#f1f4f8` | `--head` | Table header background (lists use `#f2f5f9`) |
| `--color-tot` | `#f6f8fb` | `--tot` | Totals strip, ghost hover |
| `--color-row-hover` | `#edf4ff` | — | Table row hover (invoice bar hover `#eaf3fb`, tree hover `#eef5fc`) |
| `--color-row-zebra` | `#fafbfd` | — | Even list rows (invoice rows `#f8fafc`) |

### 2.2 Invoice and document specifics

| Tailwind token | Hex | Used for |
|---|---|---|
| `--color-docno-bg` | `#edf4ff` | Document-number field background |
| `--color-docno-ink` | `#173b73` | Document-number text, net-total text |
| `--color-docno-border` | `#a8c3f1` | Document-number field border |
| `--color-qty-bg` | `#fdfbc4` | Quantity input highlight |
| `--color-wh-bg` | `#2459a9` | Warehouse badge (white text) |
| `--color-gift-row` | `#fff5d9` | Gift line rows |
| `--color-row-focus` | `#1a73c8` | 2 px underline on the focused invoice row |
| `--color-total-card` | `#f4f7fb` | Total cards background |
| `--color-net-bg` | `#eaf2ff` | Net-total card background |
| `--color-net-border` | `#aac4f2` | Net-total card border |
| `--color-save` | `#0b8f54` | Invoice "حفظ" button (white text) |
| `--color-flash-bg` | `#edf4ff` | Info banner background (edit mode, notices) |
| `--color-flash-border` | `#b8d4ff` | Info banner border |
| `--color-flash-ink` | `#173b73` | Info banner text |
| `--color-danger` | `#b42318` | Errors, delete text, danger button text |
| `--color-danger-border` | `#efc3bf` | Danger button border |
| `--color-danger-soft` | `rgba(186,26,26,.08)` | Danger hover tint |

### 2.3 Accent set (tiles, hubs, document types)

| Purpose | Hex |
|---|---|
| Rep mobile tiles — مبيعات | `#0b62b4` |
| Rep mobile tiles — مرتجع | `#c0392b` |
| Rep mobile tiles — سند قبض | `#17875f` (success green) |
| Rep mobile tiles — الفواتير | `#8e44ad` |
| Rep mobile tiles — كشف حساب | `#1d6f8c` |
| Rep mobile tiles — الجرد | `#d68910` (warning amber) |
| Hub icon default (voucher/invoice hubs) | `#3a86d8` |
| Document-type palette (cycling) | `#3a86d8`, `#8a8f98`, `#a05cb8`, `#d9534f`, `#4cae7c`, `#e0a030` |
| Original invoice-type blue (legacy) | `#0b62b4` |

---

## 3. Colour tokens — brand & print (green/gold)

Used by **all printed documents** (A4 and thermal), the logo/watermark, report headers, and the brand name. Kept as a separate token namespace so screen and print never bleed into each other.

| Tailwind token | Hex | Legacy var | Used for |
|---|---|---|---|
| `--color-brand-band` | `#14403A` | `--band`, `--green`, `--brown` | Print titles, company name, table lines accent, voucher frame |
| `--color-brand-soft` | `#0F6B56` | `--green` | Secondary brand green |
| `--color-brand-ink` | `#F1E8CE` | `--band-ink` | Text on green (legacy chrome) |
| `--color-brand-gold` | `#B8934A` | `--brass` | Gold line under company name, ornaments, net-total underline |
| `--color-brand-gold-dark` | `#8a6d33` | `--gold-dark` | Gold text on light |
| `--color-brand-gold-soft` | `#F4ECD8` | `--brass-bg` | Discount row background |
| `--color-brand-subrow` | `#FAF6EA` | — | Subtotal / gift sub-row in printed invoices |
| `--color-brand-paper` | `#F2F5F1` / `#FBFEFC` | `--bg`, `--cream` | Legacy chrome/page tint |
| `--color-brand-head` | `#E8EEEA` | `--head` | Print table header background |
| `--color-brand-line` | `#D3DCD6` | `--line` | Print borders |
| `--color-brand-line-strong` | `#B9C9C1` | — | Print table borders, header rules |
| `--color-brand-ink-text` | `#15241F` | `--ink` | Print body text |
| `--color-brand-disc-ink` | `#8a1f1f` | — | Discount text on print |
| `--color-brand-watermark` | `#000000` at 7 % opacity | `.wm{opacity:.07}` | Logo watermark behind printed invoices |
| `--color-brand-muted` | `#5A6B64` | `--muted` | Print meta labels |

**Dark brand tokens** (`#0E1614`, `#15201D`, `#0B2A26`, `#C9A55C`, `#E5EEEA`, `#92A59D`, `#4FC1AB`) exist in the legacy base stylesheet under `prefers-color-scheme: dark`, but the screen ERP layer forces `color-scheme: light`. **v1 is light-only**; dark mode is out of scope and these tokens stay parked.

---

## 4. Typography

| Role | Family | Size / weight | Notes |
|---|---|---|---|
| UI body | **IBM Plex Sans Arabic** (fallback Tahoma, Arial, sans-serif) | 14 px / 1.55 | All screens, tables, forms, buttons |
| UI headings (`h1`) | IBM Plex Sans Arabic | 25 px / 700, `#172b4d` | Screen titles |
| UI headings (`h2`) | IBM Plex Sans Arabic | 17 px / 700, `#253b57` | Section titles |
| KPI value | IBM Plex Sans Arabic | 19 px / 700 (16 px mobile) | KPI cards |
| Field label (invoice) | IBM Plex Sans Arabic | 12 px / 700, `#526174` | `.erp-f label` |
| Small / notes | IBM Plex Sans Arabic | 12–13 px | `.note`, `.muted` |
| Print title (company) | **Amiri** (fallback Traditional Arabic, serif) | 40 px / 700, `#14403A` | Invoice / voucher header |
| Print document title | Amiri | 24 px / 700, `#14403A` | "فاتورة مبيعات", "سند قبض" |
| Print body | IBM Plex Sans Arabic | 12.5–13 px / 1.5, `#15241F` | Tables, info grid |
| Thermal 80 mm | Tahoma, Arial, sans-serif | 11–12 px, `#000` | Width 72 mm inside 80 mm paper |
| Login brand title | Amiri | 34 px, `#14403A` (legacy card) | Login card |

- **Font loading:** self-host both families with `@fontsource/ibm-plex-sans-arabic` (400/500/600/700) and `@fontsource/amiri` (400/700). No runtime request to Google Fonts (the legacy app's network dependency is removed; prints stay identical offline).
- **Numbers:** Latin digits with English-US grouping and up to 2 decimals (`Intl.NumberFormat('en-US')`), matching legacy `fmt`. Currency symbols/abbreviations: `$` and `ل.س`.

---

## 5. Layout, breakpoints, and shape

### 5.1 Breakpoints

| Context | Rule | Behaviour |
|---|---|---|
| Desktop | width > 720 px and height > 520 px | Full top bar (brand + menu + user + sub-nav + ribbon), content max-width 1440 px |
| Mobile | `(max-width: 720px)`, or `(max-height: 520px) and (pointer: coarse)` | Compact header; primary sub-nav becomes fixed bottom tab bar; rep home tiles; invoice entry uses compact form + fixed action bar |

### 5.2 Shell metrics

| Element | Value |
|---|---|
| Top bar | Sticky, navy `#172b4d`, 3 px `#4d83df` bottom border, padding `10px max(18px, calc((100vw - 1440px)/2 + 28px))`, gap 14 px, shadow `0 3px 12px #172b4d12` |
| Brand box | 19 px / 700, white; logo height 36–38 px |
| Top-bar buttons | Height 36 px, radius 8 px, transparent bg, 1 px `#ffffff45` border, white text; "＋ فاتورة جديدة" is solid white with navy text |
| Sub-nav tabs | 13 px, padding 10×13 px, radius `7px 7px 0 0`, inactive `#dce6f5`, active white with `#ffffff12` bg and 3 px `#8bb4ff` underline |
| Ribbon (command strip) | Top hairline `#ffffff24`, buttons `#ffffff12` bg, 1 px `#ffffff38` border, radius 7 px |
| Page wrap | `max-width 1440px`, padding `28px 32px 48px`; mobile `20px 14px 112px` |
| Panel | White, 1 px `#dce3ea`, radius 10 px, padding 18 px, margin-bottom 16 px, shadow `0 2px 5px #172b4d06` |
| Mobile bottom nav | Fixed, white, 1 px `#dce3ea` top border, 5 columns with a raised 62 px circular `#0b62b4` centre FAB; inactive `#667586`, active `#173b73` on `#e5efff`; shadow `0 -2px 10px rgba(0,0,0,.08)` |
| Invoice mobile action bar | Fixed bottom, 5 equal buttons, white bg, hairline top, save button `#0b8f54` |

### 5.3 Radii and elevation

| Token | Value | Used for |
|---|---|---|
| `--radius-field` | 6–7 px | Inputs, selects, invoice header fields |
| `--radius-button` | 8 px | Buttons (legacy base 5–6 px; ERP override 8 px wins) |
| `--radius-table` | 8 px | Table wrappers, suggestion popup |
| `--radius-card` | 9–10 px | Panels, KPI cards, home tiles, hub cards, sysdoc |
| `--radius-pill` | 14–20 px | Mobile sheet buttons, chips, bottom-sheet top corners |
| `--shadow-panel` | `0 2px 5px #172b4d06` | Panels, tiles |
| `--shadow-hover` | `0 4px 12px #172b4d0d` | Tile / card hover |
| `--shadow-bar` | `0 3px 12px #172b4d12` | Top bar |
| `--shadow-sheet` | `0 -4px 16px #172b4d12` | Mobile bottom bars/sheets |

---

## 6. Component specifications (parity targets)

| Component | Spec (screen) |
|---|---|
| **Button (primary)** | 40 px height, padding 0 24 px, radius 8 px, weight 600, bg `#2459a9`, white text; hover shadow `--m3-elev-1`; active scale .98; small variant 34 px / 0 16 px / 13 px |
| **Button (ghost)** | White bg, 1 px `#b9c5d1`, text `#34506f`, radius 8 px |
| **Button (danger)** | Transparent/white bg, 1 px `#efc3bf`, text `#b42318` |
| **Icon delete (del)** | 32 px circle, transparent, `#b42318` ×, hover `rgba(186,26,26,.1)` |
| **Input / select** | Min-height 40 px, padding 8×10 px, radius 7 px, 1 px `#b9c5d1`, white; focus: border `#2f6fed` + 2 px `#2f6fed30` ring; numeric inputs LTR (`dir="ltr"`, `text-align:left`) |
| **Panel** | See §5.2; section title `h2` inside top |
| **KPI card** | White, 1 px `#dce3ea`, 3 px top border `#2f6fed`, radius 9 px, padding 15 px, label 12 px `#667586`, value 19 px `#172b4d`, optional sub-line and `≈ $` equivalent |
| **Home tile** | White, 1 px line, 5 px top border in section colour, radius 10 px, icon 26 px, label 15 px bold, padding 20×12 px; grid `repeat(auto-fit, minmax(150px,1fr))` (2 columns on mobile) |
| **Hub card (invoice/voucher types)** | 84 px wide, column icon + 2-line label 12 px, radius 10 px, 1 px `#d6dde3`; active: bg `#e3f0ff`, border `#3a86d8` (invoice) / `#3a86d8` hub default |
| **Sysdoc frame** (vouchers, journals, entries, stock forms, account card) | White, 1 px `#dce3ea`, radius 10 px, overflow hidden; header navy `#172b4d` white text, padding 12×16 px, radius 10 px top |
| **Sysgrid** | 4-column grid (2 columns mobile), 1 px dividers, label 12 px `#526174`-style, padding 10×12 px; bare underline inputs in print-style forms |
| **Sysbar / row actions** | `#f8fafc` strip, hairline top border |
| **Table (lists)** | Wrapper 1 px `#dce3ea`, radius 8 px; `th` bg `#f1f4f8`, text `#46576b`, padding 10×12 px; zebra `#fafbfd`; hover `#edf4ff`; cell padding 10×12 px |
| **Invoice grid** | Dense editable table; header bg `#f1f4f8`; qty cell `#fdfbc4`; gift rows `#fff5d9`; read-only total column; focused row 2 px `#1a73c8` underline; code + name merged into one compound cell (code 62 px + name flexible) on mobile |
| **Totals cards** | Horizontal cards, min-width 150 px, height 88 px, bg `#f4f7fb`, 1 px `#dce3ea`, radius 8 px, padding 10 px; net card bg `#eaf2ff`, border `#aac4f2`, text `#173b73`, 2 px `#2f6fed` bottom border on print |
| **Suggestion popup** | White, 1 px `#dce3ea`, radius 8–10 px, shadow, max 100 items; active row bg `#e5efff`; customer results grouped by parent-account header (`#eef5f8` bg, `#1d6f8c` text, 11 px bold) |
| **Flash banner** | `#edf4ff` bg, 1 px `#b8d4ff`, `#173b73` text, radius 6–8 px, padding 8×12 px |
| **Tabs (chips)** | Small buttons; active solid `#2459a9` white; inactive ghost; pill radius 14 px on mobile |
| **Dialog / bottom sheet** | Desktop centred card radius 12 px on `rgba(0,0,0,.45)` scrim; mobile bottom sheet with 20 px top radius, 2-column button grid `#f1f4f8` |
| **Toast / notice** | Fixed bottom (above mobile nav), white card with border, 15 s auto-dismiss for print fallback notice |
| **Accounts tree row** | 38 px min-height, hairline `#f0f3f7`, hover `#eef5fc`, selected `#cce8ff`, code badge `#0b62b4` white, indent 22 px per depth |

---

## 7. Print and thermal templates

Printed output is the **green/gold brand layer**. Each document prints from its own dedicated print route (no `document.write` iframes in the rebuild).

| Template | Page rule | Key styling |
|---|---|---|
| Sales invoice / return — A4 | `@page { size: A4; margin: 12mm }` | Company header with Amiri 40 px `#14403A`, gold ornament line `#B8934A`, logo 64 px, info grid, table header `#E8EEEA` with `#B9C9C1` borders, gift/discount sub-rows `#FAF6EA` / `#F4ECD8` text `#8a1f1f`, totals box 320 px with gold net underline, signature lines 40 % width, watermark 7 % |
| Receipt / payment voucher — A4 | A4, 12 mm margin | Double gold frame `.rc` (`2px double #B8934A`, padding 22 px), Amiri title 28 px, info table, amount in words, company info line, three signature blocks |
| Voucher — thermal 80 mm | `@page { size: 80mm auto; margin: 3mm }` | 72 mm body, Tahoma 11–12 px, dashed rules, logo 14 mm grayscale, compact tables 9–10 px |
| Invoice — thermal 80 mm | Same | Title 13 px bordered, items table, net row 14 px bold, note + amount lines, "شكراً" footer |
| Journal / entry / statement | `@page { size: A4 landscape; margin: 10mm }` | Masthead, statement table, running balance column, signature row |
| Stock movement / stock balance / ledger / rep report | A4, 10–12 mm margin | Same masthead and table style; `.repblock` keeps blocks unbroken across pages |
| Account card (print) | A4 | Al-Ameen-style card frame (`#9aa7a0` border, `#f8faf8` tint) |

- Print fonts are the same self-hosted families (Amiri + IBM Plex Sans Arabic); nothing is fetched at print time.
- **Invoices print in two labelled copies** on separate pages: **نسخة الزبون** (customer copy) first, then **نسخة المندوب** (rep copy) — both for A4 and thermal (legacy `INV-19` / `PRT-01`; label style: centred, 13 px, bold, 4 px bottom margin).
- Thermal mode toggle in the top bar makes every document print at 80 mm (legacy behaviour, kept as a per-device preference).
- PDF: "طباعة → حفظ كملف PDF" from the print route produces text-based Arabic PDFs; optional server-side PDF (same templates) is decision D-09.

---

## 8. Tailwind v4 theme (implementation target)

```css
/* apps/web/src/styles/theme.css */
@import "tailwindcss";

@theme {
  /* Screen UI — ERP modern */
  --color-band: #172b4d;
  --color-band-2: #253b57;
  --color-primary: #2459a9;
  --color-primary-soft: #e5efff;
  --color-primary-soft-ink: #173b73;
  --color-accent: #2f6fed;
  --color-accent-line: #4d83df;
  --color-accent-underline: #8bb4ff;
  --color-bg: #f3f5f8;
  --color-surface: #ffffff;
  --color-surface-high: #f5f7fa;
  --color-ink: #202b38;
  --color-ink-muted: #667586;
  --color-ink-label: #526174;
  --color-ink-ghost: #34506f;
  --color-ink-th: #46576b;
  --color-line: #dce3ea;
  --color-line-strong: #b9c5d1;
  --color-outline: #aebbc9;
  --color-outline-soft: #e1e7ee;
  --color-head: #f1f4f8;
  --color-tot: #f6f8fb;
  --color-row-hover: #edf4ff;
  --color-row-zebra: #fafbfd;
  --color-docno-bg: #edf4ff;
  --color-docno-ink: #173b73;
  --color-docno-border: #a8c3f1;
  --color-qty-bg: #fdfbc4;
  --color-gift-row: #fff5d9;
  --color-net-bg: #eaf2ff;
  --color-net-border: #aac4f2;
  --color-save: #0b8f54;
  --color-flash-bg: #edf4ff;
  --color-flash-border: #b8d4ff;
  --color-danger: #b42318;
  --color-danger-border: #efc3bf;

  /* Brand & print — green/gold */
  --color-brand-band: #14403a;
  --color-brand-green: #0f6b56;
  --color-brand-ink: #f1e8ce;
  --color-brand-gold: #b8934a;
  --color-brand-gold-dark: #8a6d33;
  --color-brand-gold-soft: #f4ecd8;
  --color-brand-subrow: #faf6ea;
  --color-brand-paper: #f2f5f1;
  --color-brand-cream: #fbfefc;
  --color-brand-head: #e8eeea;
  --color-brand-line: #d3dcd6;
  --color-brand-line-strong: #b9c9c1;
  --color-brand-ink-text: #15241f;
  --color-brand-disc-ink: #8a1f1f;

  --font-sans: "IBM Plex Sans Arabic", Tahoma, Arial, sans-serif;
  --font-title: "Amiri", "Traditional Arabic", "Noto Naskh Arabic", serif;
  --font-thermal: Tahoma, Arial, sans-serif;

  --radius-field: 7px;
  --radius-button: 8px;
  --radius-table: 8px;
  --radius-card: 10px;
  --radius-pill: 14px;

  --shadow-panel: 0 2px 5px rgb(23 43 77 / 0.024);
  --shadow-hover: 0 4px 12px rgb(23 43 77 / 0.05);
  --shadow-bar: 0 3px 12px rgb(23 43 77 / 0.07);
  --shadow-sheet: 0 -4px 16px rgb(23 43 77 / 0.07);
}
```

Use `dir="rtl"` on `<html>` and Tailwind logical utilities (`ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*`, `text-start`, `text-end`) so the layout stays RTL-native.

---

## 9. Rules for the rebuild

1. **Tokens only.** Components reference Tailwind theme tokens; no raw hex values in JSX.
2. **Keep both layers.** Screen stays navy/blue; print stays green/gold. Do not merge them into one palette.
3. **Keep the Arabic copy.** Screen titles, field labels, button text, print phrases and confirmation wording are preserved unless the lead approves a copy change.
4. **Screen parity first.** Every legacy screen maps to a route with the same sections, tables, totals and actions. New spacing/focus polish must not move controls or rename sections.
5. **Focus and accessibility additions are allowed** (visible focus ring, 44 px mobile targets, aria labels); they must not change the palette.
6. **Print parity is pixel-reviewed.** Print templates are compared against legacy print output for the same invoice/voucher fixtures before sign-off.
7. **Mobile parity.** Desktop shell, mobile bottom tab bar, rep home tiles, compact invoice entry, and fixed invoice action bar all carry over.
8. **No Google Fonts at runtime.** Fonts are bundled; print waits only for local fonts and images.
9. **Dark mode is parked.** Light-only in v1, as rendered today.
10. **Any colour, font, or layout change needs the project lead's approval** and an entry in `docs/DECISIONS.md`.

---

## 10. Legacy reference

- Rendered legacy source: `index.html` (root, pre-rebuild) — screen tokens live in `<style id="erp-modern-overrides">`, brand tokens in the `:root` "نمط المسابقة" block, print styles in `PRINT_BASE_CSS`, `A4_CSS`, `THERMAL_CSS` (inside the inline script).
- Component inventory and behaviour bugs to avoid: `docs/LEGACY_AUDIT.md`.
- Rebuild architecture and phases: `docs/REBUILD_PLAN.md`.
