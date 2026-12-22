# Moontech Unit Economics Dashboard — Handover

Live dashboard: **https://haseebmalik-afk.github.io/Unit-Economics-Moontech/**
Repo: **github.com/haseebmalik-afk/Unit-Economics-Moontech** (also mirrored as a claude.ai artifact)

---

## 1. What it is, in one paragraph

A single self-contained `index.html` (HTML + CSS + JavaScript, with Chart.js loaded from a CDN). **There is no build step, no backend, and no secrets.** When the page loads in a browser it fetches everything it needs, live, from Google Sheets "Publish to web" CSV links, parses them in the browser, and renders the dashboard. It is deployed as a static page on GitHub Pages. To change the dashboard you edit `index.html` and commit; to change the *numbers* you edit the source Google Sheets (no code change needed).

Currency: all money is USD. AED figures from the sheets are converted at **1 USD = 3.6725 AED**.

---

## 2. Data sources (the live sheets)

Everything is a per-tab "Publish to web → CSV" link. Four workbooks feed the page:

| Feeds | Workbook | Tab | gid (current) |
|---|---|---|---|
| Model: targets, revenue, ARRR, unit economics, CAC targets | Unit Economics Model | Cockpit | `1996400782` |
| Model: engine inputs + unit-econ summary | Unit Economics Model | Calculations | `598339829` |
| Model: top-client concentration | Unit Economics Model | Top Clients | `77740953` |
| ROAS ladder: invoices | Receivables sheet | (receivables) | `634629514` |
| ROAS ladder: churn / on-hold | CSM - ROAS Tracker Sheet | Tracker | `793116860` |
| CAC actuals | Master PnL CAC File 2026 | Master Summary | `1662814783` |

The exact URLs live near the top of the two JS blocks in `index.html` — search for `SOURCES` (model), `LADDER_SOURCES` (receivables + tracker) and `CAC_SOURCE`.

### ⚠️ The single most important thing to know
**A published-CSV `gid` changes whenever its tab is recreated, or whenever the workbook is re-uploaded/rebuilt.** When that happens the old link returns HTTP 400 and that section of the dashboard fails ("Model failed to load", or the CAC panel falls back to a banner). This is the most common breakage.

**Fix:** get the tab's new gid and paste it into the matching URL in `index.html`, then commit.
- To find a new gid: open the workbook's published base, e.g. `…/pubhtml`, which lists every published tab, or in the sheet use **File → Share → Publish to web** and copy the per-tab CSV link.
- The CAC workbook is an uploaded **.xlsx**, so its tab gids change every time it's re-uploaded. **Recommendation: convert it to a native Google Sheet** so the links stay stable month to month.

---

## 3. ROAS Ladder

### How it's built
Source = **Receivables** (every invoice) + **ROAS tracker** (churn/on-hold). Everything keys off **Paid** invoices and **payment dates**.

Per brand, the code:
1. Groups all invoices by brand and keeps only brands with at least one **Paid** invoice **and** at least one ROAS milestone. Pure CPL / "Stage" brands are excluded (except an explicit whitelist, currently `Jetour`).
2. **Level** = the highest ROAS milestone reached across the brand's paid invoices.
3. **Net revenue** per invoice = `$ Amount` (or `Total` AED ÷ 3.6725), less VAT if the VAT cell says "included" (÷ 1.05), less refunds.
4. **ARPA** (annualised revenue per account), on a payment basis:
   - churned → total paid to date
   - CPL (whitelisted) → total paid to date
   - level ≤ 2 → ROAS spend to date
   - level ≥ 3 → latest paid invoice × 12
5. **Monthly grid** of payments from Nov-25 to the current month. "Today" is read from the receivables sheet's header `=TODAY()` cell (falls back to the browser date).
6. **Status** is derived in a fixed priority order — Churned → Too early → Inactive → At risk → Low spend → Watch → Scaling → Active → Low spend — from months active, idle months, level, and a $24,000 ARPA "Active" gate.
7. **Fleet ARPA** = the mean ARPA across qualifying brands.

### How it's updated
The ladder is **live — there is nothing to rebuild each month.** Keep the two sheets current:
- **Receivables:** add invoice rows. Columns used: `Brand Name` (or `Client Name`), `Invoice Status` (must read `Paid` to count), `ROAS- Milestone`, `Invoice Date`, `Payment receipt date`, `$ Amount` / `Total`, `VAT`, `Refunds`.
- **ROAS tracker → Tracker tab:** set a brand's **Status** to `Churned` and fill its **Churn Date** to drop it from the ladder; `On Hold` tags a brand without dropping it. **Churn is driven only by the tracker** — there is deliberately no "mark churned" control in the dashboard.

Robustness built in:
- The tracker parser finds the header row **by content** (the row containing both `Brand Name` and `Status`), so banner/preamble rows added above the headers don't break it.
- Brand names are matched case- and punctuation-insensitively between the two sheets.
- If a brand is churned in the tracker but has no matching brand in receivables, the dashboard shows a **churn-match warning** (usually a spelling mismatch) instead of silently dropping it.

---

## 4. CAC (Customer Acquisition Cost)

### How it's built
- **Actuals** come from the CAC workbook's **Master Summary** tab. It has a `MERCHANT CAC` and a `CREATOR CAC` section, each with category rows (in AED), a `Total … Cost — AED` and `Total … Cost — USD` row, plus `New Clients` / `New Creators` counts and the sheet's own per-month `CAC per New Client/Creator` rows.
- **Targets** come from the model (Cockpit): **$3,500** merchant, **$1,000** creator.
- Blended CAC = total USD acquisition cost ÷ acquisitions, Jan → latest closed month. **Variance = target − actual**, so a positive (green) number means *under* target (good).
- The parser finds the `Category` header row dynamically (preamble rows above it don't break it) and reads month columns by their `Mon-YY` headers.
- Where the sheet's `Total … Cost` row deliberately excludes a category in some months (e.g. Marketing Events), the dashboard **follows the total row** and shows the excluded amount as a separate labelled line so the table still reconciles.

### How it's updated
- Live from the CAC workbook — just keep the **Master Summary** tab current each month (category costs in AED, the total rows, and the `New Clients` / `New Creators` counts).
- If the CAC sheet can't be reached, the dashboard falls back to the model sheet's own CAC section and shows a warning banner.
- **Gotcha:** this workbook is an uploaded .xlsx, so its gid changes on every re-upload — see §2. Converting it to a native Google Sheet removes this recurring break.

---

## 5. The Model (unit-economics plan)

The Cockpit + Calculations + Top Clients tabs drive the rest of the dashboard: targets, actual vs plan revenue, ARRR, customer-equivalents, client counts, CAC targets, and the unit economics (NRR, LTV, LTV:CAC, payback, gross margin, seasonality).

Monthly update = load the latest month's actuals into the model workbook's Cockpit/Calculations tabs. Two conventions to know:
- The revenue metric is labelled **ARRR** in the model (not ARR). The dashboard uses that term.
- Active clients are split into **Commission brands + HeyMoon.ai brands = Total active clients**.

Row labels in the model drift between monthly cycles. The dashboard matches labels leniently (whitespace- and ARR/ARRR-tolerant) and, if a row is missing, that tile degrades to blank instead of crashing the page. **If a tile goes blank but the data clearly exists in the sheet, a model row was renamed** — find the new label and update the matching `ck.months('…')` / `ck.fy('…')` lookup in `index.html`.

---

## 6. Deploying a change

1. Edit `index.html`.
2. Commit to the repo's default branch (`main`).
3. GitHub Pages redeploys automatically in ~1 minute; hard-refresh the live URL to see it.

No build, no dependencies, nothing to install. To test locally, just open `index.html` in a browser — it will fetch the live sheets exactly as the deployed page does. The claude.ai artifact is only a mirror; **the repo / GitHub Pages is the source of truth.**

---

## 7. Monthly update checklist

1. **Receivables** and **ROAS tracker** kept current → the ladder updates itself.
2. **CAC → Master Summary** tab updated with the month's category costs and `New Clients`/`New Creators` counts.
3. **Model → Cockpit/Calculations** updated with the month's actuals.
4. Open the live dashboard and glance at every section. If anything reads "failed to load", shows a fallback banner, or a tile is blank, it's almost always one of the two causes below — fix in `index.html` and commit.

---

## 8. Troubleshooting — the two things that break, and the fix

| Symptom | Cause | Fix |
|---|---|---|
| "Model failed to load", or CAC shows the "sheet unreachable" banner, or a whole section is empty | A published-tab **gid changed** (tab rebuilt / workbook re-uploaded) → the old CSV link now 400s | Get the new gid from the workbook's `…/pubhtml` or Publish-to-web, update the URL in `index.html`, commit |
| A single tile/column is blank but the number is clearly in the sheet | A **row was renamed** in the source sheet | Find the new row label, update the matching `ck.months('…')` / `ck.fy('…')` / `get(r, '…')` lookup, commit |
| A churned brand still shows on the ladder (or a "churn match warning" appears) | Brand name spelled differently in the tracker vs receivables, or Status/Churn Date not set | Align the brand spelling across both sheets; set Status = `Churned` + a Churn Date in the tracker |

---

## 9. File map inside `index.html`

It's one file, but organised in clear blocks — search for these comment banners:
- `LIVE ROAS LADDER` — ladder sources, parsers, `buildLadder()`
- `LIVE CAC SHEET` — `CAC_SOURCE`, `parseCacSheet()`
- `SOURCES` / `buildData()` / `makeSheet()` — the model layer (Cockpit/Calculations/Top Clients)
- The render functions and the HTML markup follow, with the method notes shown on each tab explaining its own basis.
