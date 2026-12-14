# Shopify & Etsy Monthly VAT Dashboard: EU OSS & 44-Country B2C Tax Return Excel Template

<img width="1920" height="790" alt="Shopify and Etsy Monthly VAT Dashboard Excel 365 Template Overview" src="https://github.com/user-attachments/assets/d6ee6f09-1f74-4805-87d6-cd1b78da29e4" />

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
![Platform: Microsoft 365 / Excel 2024](https://img.shields.io/badge/Excel-Microsoft%20365%20%7C%20Excel%202024-217346)
![Coverage: 44 Countries Built-In](https://img.shields.io/badge/Coverage-44%20Countries%20Built--In-2251FF)
![Architecture: Macro-Free .xlsx](https://img.shields.io/badge/VBA-None%20(Macro--Free)-051C2C)

A **Shopify and Etsy Monthly VAT Calculator, EU One-Stop Shop (OSS) Return Spreadsheet, and Multi-Country Tax Reconciliation Workbook (`.xlsx`)** built for **Irish and EU B2C physical goods sellers**, sole proprietors, and ecommerce bookkeepers. Paste raw monthly Shopify and Etsy CSV exports to normalize both platforms into one transaction ledger, separate VAT-inclusive checkout prices into net sales and output VAT, calculate country-level refund VAT recovery, match standard rates across **44 countries**, run **5 automated pre-filing audit checks**, and generate a country-by-country summary plus an **Accountant Review Statement**—all locally offline without VBA macros or recurring SaaS subscriptions.

**Try the workflow:** [Open the Interactive Browser Trial Experience](https://hyvoid.github.io/shopify-etsy-vat-calculator/) — Paste a single sample batch of Shopify or Etsy data in your browser to preview country breakdowns and spot immediate formatting issues. This browser trial demonstrates the core diagnostic logic; it does not include the full seven-worksheet Excel architecture, 44-country documented rate reference table, automated refund VAT recovery engine, Accountant Review Statement, or permanent local monthly archiving.

**Use the Excel workbench:** [Get the Shopify & Etsy Monthly VAT Dashboard Excel Workbook (`.xlsx`)](https://www.theseusworkshop.com/l/ytjhap?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=shopify-etsy-vat-dashboard) — Run recurring monthly, bi-monthly, or quarterly EU OSS and domestic VAT preparations offline on your own store exports while keeping sensitive sales and tax records inside your own files.

---

## Browser Demo vs. Excel Workbook at a Glance

The **Browser Demo** (hosted via GitHub Pages) is a lightweight trial experience designed to let you test single-batch country breakdowns and formatting checks before adopting the spreadsheet. The **Excel Workbook (`.xlsx`)** is the complete offline tax-preparation tool structured across seven coordinated worksheets (`Control Panel`, `Shopify Import`, `Etsy Import`, `Normalization Engine`, `VAT Calculation Engine`, `Validation Center`, and `Monthly VAT Report`).

| Capability / Component | Browser Demo (Trial Experience) | Excel Workbook (`.xlsx`) |
| :--- | :--- | :--- |
| **Best For** | Testing single-batch formatting and previewing country breakdowns online | Running recurring monthly/quarterly Shopify and Etsy VAT & EU OSS prep locally |
| **Access & Format** | Free browser walkthrough (no installation or signup required) | Local Microsoft Excel `.xlsx` workbook (available via [Theseus Workshop](https://www.theseusworkshop.com/l/ytjhap?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=shopify-etsy-vat-dashboard)) |
| **Privacy & Offline Use** | Runs in a web browser; use synthetic or anonymized sample rows only | Runs fully offline on your local computer; order CSVs and store revenue stay in your own files |
| **Save & Multi-Period Filing Archive** | Session-based trial only; not designed for historical tax working papers | Save dated local copies for every monthly, bi-monthly, or quarterly filing period |
| **Dual-Channel CSV Normalization** | Single-batch preview | Dedicated `Shopify Import` and `Etsy Import` paste tabs unified dynamically in `Normalization Engine` |
| **44-Country Documented Rate Table** | Representative rate lookup | Built-in 44-country reference (EU-27, UK, 12 Middle East, 3 North America, Brazil) matching full names and 2-letter ISO codes with legal basis, notes, and verification dates |
| **Gross-to-Net Split & Refund VAT Recovery** | Simplified preview | Automated `VAT Calculation Engine` splitting VAT-inclusive sales (with optional manual override) and crediting country-level Refund VAT |
| **5-Point Pre-Filing Validation Center** | Basic formatting check | Dedicated `Validation Center` flagging duplicate orders, missing VAT, unbalanced rows, blank/unrecognised countries, and platform tax variances |
| **Monthly Filing Report & Accountant Statement** | Basic summary output | Audit-ready `Monthly VAT Report` with country-by-country summaries and a plain-English Accountant Review Statement |
| **Formula Transparency & Macro-Free Design** | Fixed web interface | Inspectable native Excel 365 dynamic-array formulas (`VSTACK`, `HSTACK`, `CHOOSECOLS`, `MAP`, `LET`, `XLOOKUP`, `FILTER`, `TEXTJOIN`); zero VBA macros |

*Note: Current pricing, licensing, and commercial terms for the Excel workbook are listed on the [official product page](https://www.theseusworkshop.com/l/ytjhap?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=shopify-etsy-vat-dashboard).*

---

## What It Helps You Track

Combining Shopify and Etsy exports for Irish ROS or EU OSS returns breaks down when schemas differ, VAT-inclusive prices are miscalculated, or refund tax credits are missed. This workbook resolves six recurring cross-border ecommerce VAT bottlenecks:

| User Question / VAT Filing Pain Point | What the Workbook Handles | Result or Decision Supported |
| :--- | :--- | :--- |
| **How do we combine mismatched Shopify and Etsy CSV exports cleanly?** | Separates `Shopify Import` and `Etsy Import` paste zones and maps both into one unified transaction ledger inside `Normalization Engine`. | Eliminates repetitive manual column renaming and merges multi-channel orders into one consistent tax table. |
| **How do we split VAT-inclusive checkout prices into net sales and output VAT?** | Backs out statutory VAT dynamically per destination country inside `VAT Calculation Engine` (with an optional manual override column). | Prevents the gross-multiplication overpayment mistake and outputs exact **Gross Sales, Net Revenue, and Output VAT** per order and jurisdiction. |
| **How do we reclaim VAT already paid on refunded Shopify and Etsy orders?** | Isolates returned/refunded orders and calculates country-level **Refund VAT recovery** automatically. | Credits recoverable refund tax back into **Net VAT Payable** so you do not remit tax on cancelled orders. |
| **How do we match standard VAT rates across EU OSS and international destinations?** | Queries a built-in **44-country tax reference table** matching both full country names and 2-letter ISO codes (`IE`, `DE`, `FR`, etc.). | Standardizes rate lookups across EU-27, UK, 12 Middle East, 3 North America, and Brazil with documented legal basis and verification dates. |
| **How do we catch missing countries, duplicate rows, or platform tax gaps before filing?** | Runs five automated pre-filing checks inside `Validation Center` (duplicate IDs, missing VAT, unbalanced rows, blank/unmapped countries, platform tax variances). | Surfaces exact broken rows and reconciliation variances *before* numbers are submitted to tax authorities. |
| **How do we hand clean working papers to an accountant or file ROS/OSS returns?** | Consolidates validated figures into a structured country-by-country summary and plain-English **Accountant Review Statement** in `Monthly VAT Report`. | Produces traceable monthly working papers ready for domestic (e.g., Irish ROS) or EU OSS review. |

<img width="1920" height="790" alt="Shopify and Etsy Automated 44-Country VAT Reconciliation and Pre-Filing Audit Preview" src="https://github.com/user-attachments/assets/d53f149c-2873-4197-b3c6-ebb8a0f00f2a" />

---

## Quick Start Workflow

The workbook uses a four-layer one-way accounting flow—**Raw CSV Input -> Normalization Engine -> VAT Calculation Engine -> Validation Center -> Monthly VAT Report**—so you can complete monthly prep in four steps:

### Step 1: Review Global Settings & Country Rates (`Control Panel`)
Open `Control Panel` to review your reporting period parameters and the built-in 44-country standard VAT reference table (including Tax Type, Standard Rate, Legal Basis, Practical Notes, and Last Verification Date). Confirm that any recent statutory rate changes in your active destination markets are reflected before importing orders.

### Step 2: Export & Paste Raw Monthly Shopify and Etsy CSVs (`Shopify Import` & `Etsy Import`)
Download your standard monthly order/statement CSV exports from **Shopify Admin** and **Etsy Shop Manager**, and paste them directly into `Shopify Import` and `Etsy Import`. Native Excel 365 dynamic arrays expand automatically without manual row-by-row formula dragging.

### Step 3: Clear Flagged Exceptions in the 5-Point Pre-Filing Audit (`Validation Center`)
Before trusting summary totals, open `Validation Center` and resolve any flagged exceptions across the five built-in audit gates:
1. **Duplicate Order IDs** accidentally pasted across periods or overlapping exports.
2. **Missing VAT Amounts** on taxable transactions.
3. **Unbalanced Row Totals** where $\text{Net} + \text{VAT} \ne \text{Gross}$.
4. **Unrecognised or Blank Country Codes** that would otherwise drop orders out of EU OSS totals.
5. **Platform Tax Variances** where Shopify/Etsy collected tax diverges from statutory calculated VAT by more than tolerance.

### Step 4: Review Country Summaries, Accountant Statement & Archive Locally (`Monthly VAT Report`)
Once validation checks are clear, review the country-by-country breakdown and plain-English **Accountant Review Statement** in `Monthly VAT Report`. Save a dated local copy of the workbook alongside your untouched raw CSV exports for audit traceability.

> **Browser Demo vs. Full Excel Scope:** You can preview single-batch country breakdowns and formatting diagnostics in the [Interactive Browser Trial Experience](https://hyvoid.github.io/shopify-etsy-vat-calculator/). Full dual-channel CSV normalization, the documented 44-country reference table, automated refund VAT recovery, the 5-point `Validation Center`, and the `Monthly VAT Report` / Accountant Review Statement require the [Excel Workbook (`.xlsx`)](https://www.theseusworkshop.com/l/ytjhap?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=shopify-etsy-vat-dashboard).

---

## The Business Logic & Methodology

### The Industry Logic Behind Cross-Border Ecommerce VAT (and 4 Costly Blind Spots)

> **Core Principle:** Calculating VAT on a single order is straightforward arithmetic, but filing accurate multi-country ecommerce VAT requires **backing VAT out of inclusive prices**, **reclaiming refund VAT by jurisdiction**, **reconciling platform tax against statutory liability**, and **gating raw CSV anomalies before reporting**.

Independent Irish and EU B2C sellers routinely overpay tax or incur extra bookkeeping cleanup fees because of four structural blind spots:

#### 1. The "VAT-Inclusive Pricing" Blind Spot (Silently Overpaying Out of Margin)
- **What happens in practice:** A seller with VAT-inclusive EU checkout prices multiplies gross sales directly by the VAT rate (e.g., $€100 \times 23\% = €23.00$) inside a homemade spreadsheet.
- **Why the common approach fails:** When checkout prices already include VAT, the tax component must be extracted from the gross total rather than added on top:
  $$\text{Net Sales} = \frac{\text{Gross Sales}}{1 + \text{VAT Rate}}, \qquad \text{Output VAT} = \text{Gross Sales} - \text{Net Sales}$$
- **The consequence:** On a $€100$ order at $23\%$ VAT, true Output VAT is **$€18.70$**, not **$€23.00$**—a $4.3\%$ formula error that silently hands net margin directly to the tax office across every order.
- **How this workbook addresses it:** `VAT Calculation Engine` applies the inclusive extraction formula dynamically per destination country (with an optional manual override column).

#### 2. The "Forgotten Refund Tax" Blind Spot (Remitting Tax on Returned Orders)
- **What happens in practice:** A store sums gross sales from monthly exports while treating customer returns purely as a revenue reduction—ignoring jurisdiction-level **Refund VAT recovery**.
- **Why the common approach fails:** Refunding a VAT-inclusive B2C order reduces your net VAT payable by the VAT embedded in that refund:
  $$\text{Refund VAT} = \text{Refund Amount} \times \frac{\text{VAT Rate}}{1 + \text{VAT Rate}}, \qquad \text{Net VAT Payable} = \text{Output VAT} - \text{Refund VAT}$$
- **The consequence:** *Illustrative example:* Failing to reclaim refund VAT on $€1{,}000$ of cross-border returns costs roughly $€160\text{–}€200$ in unnecessary tax remittance; at scale, overlooking $€1{,}120$ in refund credits turns $€11{,}180$ net payable into $€12{,}300$ overpaid.
- **How this workbook addresses it:** `VAT Calculation Engine` isolates refunds and nets country-level Refund VAT automatically into `Monthly VAT Report`.

#### 3. The "Platform Tax = Statutory Liability" Blind Spot
- **What happens in practice:** Sellers copy the "Tax Collected" column from Shopify or Etsy straight onto their domestic or EU OSS return.
- **Why the common approach fails:** Storefront tax configurations, shipping-tax settings, rounding rules, and marketplace configurations can diverge from statutory VAT calculated on gross destination sales.

*Illustrative single-market reconciliation example (Germany — `DE`):*

| Tax Reconciliation Line Item | Illustrative Figure |
| :--- | ---: |
| **Germany (`DE`) Gross B2C Sales** | $€42{,}800$ |
| **Statutory Standard VAT Rate** | $19\%$ |
| **Tax Reported by Sales Platform** | $€6{,}750$ |
| **Calculated Statutory Output VAT** | $€6{,}832$ |
| **Unexplained Reconciliation Variance** | **$€82$ (Flagged Gap)** |

- **The consequence:** Small monthly variances compound across multiple EU markets, two platforms, and quarterly OSS filings, leading to messy year-end accountant reconciliations.
- **How this workbook addresses it:** `Validation Center` compares platform-reported tax directly against calculated statutory VAT (`ABS(platform_tax - calculated_vat) > 1`) and flags gaps for review before filing.

#### 4. The "Silent Dirty Export" Blind Spot (Blank Countries, Spelling Drift & Duplicate Rows)
- **What happens in practice:** Monthly exports contain blank shipping countries, inconsistent text (`Germany` vs. `DE`), unrecognised codes (`XX`), or overlapping date-range rows pasted twice.
- **Why the common approach fails:** Naive lookup formulas silently drop blank rows, return `#N/A`, or default unmapped codes to $0\%$ VAT without alerting the seller.
- **The consequence:** Orders vanish from EU OSS country totals or inflate declared sales without warning.
- **How this workbook addresses it:** The 44-country table matches both full names and 2-letter ISO codes, while `Validation Center` acts as a mandatory quality gate flagging blank countries, unmapped rates, duplicate IDs, and unbalanced rows before filing.

---

### Why Understanding VAT Math Is Easy — But Applying It Yourself Breaks Down

Understanding gross-to-net extraction takes a minute. Executing it cleanly every month across Shopify and Etsy inside an ad-hoc spreadsheet breaks down because six operational variables constantly interact:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Incompatible Shopify vs. Etsy Schemas** | Both platforms export different headers, date/amount layouts, and refund structures, forcing repetitive manual reformatting every month. | Isolates raw pastes in `Shopify Import` and `Etsy Import` and harmonizes both channels via `VSTACK()`, `HSTACK()`, and `CHOOSECOLS()` inside `Normalization Engine`. |
| **Country Names vs. 2-Letter ISO Codes** | Mixing `Ireland`, `IE`, `Germany`, `DE`, or unexpected destination codes breaks rigid `VLOOKUP` tables and drops orders silently. | Matches both full country names and 2-letter ISO codes dynamically via `XLOOKUP()` against the built-in 44-country reference table and flags unmapped codes. |
| **Gross-to-Net & Refund Recovery Coupling** | Tracking sales on one tab and refunds on another makes country-level net VAT payable fragile and easy to misstate. | Calculates Gross, Net, Output VAT, Refund VAT, and Net VAT Payable together by jurisdiction inside `VAT Calculation Engine`. |
| **Platform Tax vs. Statutory Reconciliation** | Copying platform tax totals blindly hides misconfigured shipping tax or storefront tax rules until an accountant audits the year. | Computes statutory VAT independently and flags material variances against platform-collected tax inside `Validation Center`. |
| **Q4 / Peak-Season Row Volume Spikes** | Manually dragging formulas down thousands of rows in November/December silently leaves bottom rows uncalculated or breaks `SUMIFS` ranges. | Uses native Excel 365 dynamic arrays (`FILTER()`, `MAP()`, `LET()`, `VSTACK()`) that auto-expand cleanly as new rows are pasted. |
| **Silent Duplicates & Unbalanced Rows** | Pasting overlapping date exports or malformed adjustments corrupts filing totals with no visible error message. | Runs 5 automated pre-filing checks (`Validation Center`) using `FILTER()` and `TEXTJOIN()` to pinpoint exact exception rows before reporting. |

---

### Everyday DIY Spreadsheets & Cloud Tax SaaS vs. This Workbook

Small ecommerce sellers typically weigh homemade spreadsheets against monthly cloud tax subscriptions. Each approach carries distinct trade-offs:

| Real-World Challenge | Common DIY Manual Spreadsheet | Cloud Tax SaaS Subscriptions | How This Workbook Handles It |
| :--- | :--- | :--- | :--- |
| **Setup & Recurring Cost** | No software fee, but requires building multi-channel schemas, rate tables, and audit checks from scratch each period. | Recurring monthly or per-order subscription fees plus API/OAuth setup and tier limits. | Local one-time `.xlsx` workbook pre-structured for Shopify and Etsy with zero recurring subscriptions. |
| **Multi-Channel Consolidation** | Manual copy-pasting and column re-alignment across Shopify and Etsy exports every month. | Automated API sync, though mapping discrepancies can be opaque when tax totals differ. | Paste raw Shopify and Etsy CSVs into two dedicated tabs; `Normalization Engine` merges them automatically. |
| **44-Country Rate Governance** | Ad-hoc rate lookups that break easily when country spellings vary. | Managed inside a closed vendor dashboard. | Built-in 44-country table (supporting names & ISO codes, legal basis, notes, and verification dates) that remains transparent and editable. |
| **Pre-Filing Audit & Privacy** | Visual spot-checking by eye; local files often lack structured error checks. | Sales and customer records hosted on third-party cloud servers. | Runs 5 automated pre-filing checks completely offline in a macro-free `.xlsx` file—while leaving final statutory filing and local tax advice firmly under your and your accountant's control. |

---

## Who Uses It & Supported Scenarios

### Intended Users
- **Independent Shopify & Etsy Store Owners:** Prepare structured monthly, bi-monthly, or quarterly domestic and EU OSS VAT figures without building complex spreadsheets from scratch.
- **Irish & EU B2C Physical Goods Sellers:** Ideal for stores selling standard-rated physical items such as adult clothing, cosmetics, skincare, accessories, home decor, and giftware.
- **Solo Founders & Lean Ecommerce Teams:** Maintain transparent, repeatable local tax working papers without recurring SaaS subscriptions.
- **Ecommerce Bookkeepers & Fractional Accountants:** Standardize Shopify and Etsy client CSV intake with automated anomaly flags and a plain-English Accountant Review Statement.

### 6-Point Fit Check
This workbook is designed specifically for sellers who answer **YES** to all six criteria:
1. **B2C Physical Goods:** You sell physical products directly to consumers on **Shopify and/or Etsy**.
2. **Irish or EU VAT Registration:** You are VAT-registered in **Ireland or another EU member state**.
3. **Standard-Rate Catalog:** Your products are taxed primarily at each destination country's **standard VAT rate**.
4. **VAT-Inclusive Pricing:** Customer checkout prices on your storefront already include VAT.
5. **Self-Filing or Accountant Prep:** You prepare your own periodic figures or deliver structured summaries to an accountant.
6. **Compatible Excel Environment:** You run **Microsoft 365** (Windows or Mac), **Excel 2024**, or **Excel for the Web** supporting modern dynamic-array functions.

### Strict Scope Boundaries — Who Should NOT Use This Version
Do **not** rely on this workbook as-is if your business falls into any of the following categories:
- **US Sellers (US Sales Tax):** US Sales Tax is added on top of net prices by state/county/city nexus rather than extracted from VAT-inclusive checkout prices.
- **India Sellers (GST):** Indian GST relies on item-level price thresholds, HSN codes, and invoice-by-invoice filing.
- **Zero-Rated or Mixed Reduced-Rate Catalogs:** If you primarily sell **children's clothing/footwear in Ireland ($0\%$ VAT)**, food, books, medical supplies, or catalogs mixing multiple reduced VAT rates within the same country (this workbook applies one standard VAT rate per country, with manual override intended only for occasional exceptions).
- **Digital Downloads, Services, B2B Reverse-Charge, or Non-EU IOSS-Only:** Not built for SaaS/digital goods, service invoicing, B2B reverse-charge transactions, or non-EU IOSS-only imports without EU registration.
- **Amazon, TikTok Shop, or eBay Primary Sellers:** Native ingestion tabs are structured specifically for **Shopify and Etsy CSV exports**; other channels require manual column remapping prior to pasting.
- **Compliance Boundary:** This workbook is a calculation, reconciliation, and pre-filing diagnostic aid—not a substitute for jurisdiction-specific legal or tax advice. Final VAT obligations depend on your registration status, product classification, marketplace deemed-supplier rules (such as Etsy/marketplace VAT collection rules where applicable), and local refund treatment. Always verify totals and flagged exceptions against your local tax authority requirements or qualified accountant before filing.

---

## Technical Details

<details>
<summary><strong>For accountants, Excel practitioners, and technical reviewers</strong></summary>

### Four-Layer Accounting Data Architecture (7 Worksheets)

The workbook separates raw CSV ingestion, schema normalization, VAT calculation, quality-assurance validation, and management reporting so raw export quirks cannot silently corrupt filing summaries:

```text
RAW CSV INPUT (Shopify Import / Etsy Import)
        |
        v
NORMALIZATION ENGINE (Unified Transaction Ledger)
        |
        v
VAT CALCULATION ENGINE (44-Country Rate Lookup + Gross-to-Net + Refund Recovery)
        |
        v
VALIDATION CENTER (5 Automated Pre-Filing Exception Checks)
        |
        v
MONTHLY VAT REPORT (Country-by-Country Filing Summary + Accountant Statement)
```

| Sheet Name | Architecture Layer | Core Accounting Purpose |
| :--- | :--- | :--- |
| `Control Panel` | Presentation & Governance | Global parameters, 44-country tax reference table, and KPI overview |
| `Shopify Import` | Data Ingestion | Direct paste area for raw Shopify order CSV exports |
| `Etsy Import` | Data Ingestion | Direct paste area for raw Etsy order/statement CSV exports |
| `Normalization Engine` | Data Engineering | Schema standardization and unified multi-channel transaction ledger |
| `VAT Calculation Engine` | Calculation | Dynamic country rate allocation, gross-to-net extraction, output VAT, and refund VAT recovery |
| `Validation Center` | Quality Assurance | Automated 5-point anomaly and platform tax variance detection |
| `Monthly VAT Report` | Output | Country-by-country filing summary and plain-English Accountant Review Statement |

**Core Design Principle:** `Validation Center` acts as a mandatory quality gate *before* figures in `Monthly VAT Report` are relied upon for filing.

### 44-Country Tax Reference Coverage

The pre-loaded rate reference table covers **44 jurisdictions**—**EU-27, UK, 12 Middle East countries, 3 North American countries (US, Canada, Mexico), and Brazil**—documenting Tax Type, Standard Rate, Legal Basis, Practical Notes, and Last Verification Date, and matching both full country names and 2-letter ISO codes. Always confirm that statutory rates match current local tax law before filing.

### Browser Trial Architecture vs. Excel Workbook

The GitHub Pages trial (`https://hyvoid.github.io/shopify-etsy-vat-calculator/`) provides a lightweight, client-side browser diagnostic demonstrating single-batch country breakdown and formatting checks. It does not replicate the seven-worksheet Excel architecture, `Normalization Engine` dual-channel assembly, documented 44-country reference table, automated refund VAT recovery engine, `Monthly VAT Report` Accountant Review Statement, or offline `.xlsx` archiving.

### Illustrative Audit & Calculation Walkthroughs

#### 1. Platform Tax Collected vs. Statutory Output VAT

| Metric | Platform Report | Calculated Statutory Liability |
| :--- | ---: | ---: |
| Gross Sales | $€50{,}000$ | $€50{,}000$ |
| Platform Tax Collected | $€7{,}600$ | — |
| Calculated Output VAT | — | $€8{,}042$ |

```excel
Net_Sales       = Gross / (1 + VAT_Rate)
Output_VAT      = Gross - Net_Sales
Net_VAT_Payable = Output_VAT - Refund_VAT
```

#### 2. Country-Level Refund VAT Recovery

| Ledger Item | Without Tax Recovery | With Tax Recovery |
| :--- | ---: | ---: |
| Sales Output VAT | $€12{,}300$ | $€12{,}300$ |
| Refund VAT Credit | $€0$ | $€1{,}120$ |
| **Net VAT Payable** | **$€12{,}300$** | **$€11{,}180$** |

```excel
Refund_VAT = Refund_Amount * VAT_Rate / (1 + VAT_Rate)
```

#### 3. Blank or Invalid Country Code Exception Gate

| Transaction ID | Destination Country | Naive DIY Result | Automated Validation Result |
| :--- | :--- | :--- | :--- |
| `TX-10025` | `DE` | Mapped ($19\%$) | Validated |
| `TX-10026` | *(BLANK)* | Silently dropped or `#N/A` | **Flagged: Missing Country** |
| `TX-10027` | `XX` | Silently taxed at $0\%$ | **Flagged: Unmapped Rate** |

```excel
err_country  = (country = "")
err_unmapped = (vat_rate = 0)
err_tax      = (ABS(platform_tax - calculated_vat) > 1)
```

### Core Modern Excel Dynamic-Array Functions Used

| Layer | Functions Used | Purpose |
| :--- | :--- | :--- |
| **Data Normalization & Ledger Assembly** | `FILTER()`, `VSTACK()`, `HSTACK()`, `CHOOSECOLS()`, `MAP()`, `LET()` | Combines Shopify and Etsy raw imports into one unified dynamic transaction table |
| **Tax Allocation & Country Aggregation** | `XLOOKUP()`, `SUMIFS()`, `MAP()` | Looks up country standard rates (names & ISO codes) and aggregates country summaries |
| **Exception Detection & Diagnostic Payloads** | `FILTER()`, `TEXTJOIN()`, `ABS()`, `IF()`, `LET()` | Isolates duplicate orders, missing VAT, unbalanced rows, unmapped countries, and tax variances |

### 5-Point Pre-Filing Validation Controls (`Validation Center`)

| Audit Check | Condition Monitored | Action Required Before Filing |
| :--- | :--- | :--- |
| **1. Duplicate Order IDs** | Identical order identifiers appearing multiple times across pasted exports | Remove overlapping date-range duplicates before summarizing |
| **2. Missing VAT Amounts** | Taxable rows lacking calculated or expected VAT output | Check destination country mapping, order values, or manual override cells |
| **3. Unbalanced Row Totals** | Rows where $\text{Net} + \text{VAT} \ne \text{Gross}$ beyond rounding tolerance | Inspect raw export formatting, negative adjustments, or custom edits |
| **4. Unrecognised / Blank Countries** | Missing destination country (`""`) or unmapped code (`vat_rate = 0`) | Populate valid country name/ISO code or verify export zero-rating treatment |
| **5. Platform Tax Variances** | $\left\lvert \text{Platform Tax} - \text{Calculated VAT} \right\rvert > 1$ | Review storefront tax settings, shipping-tax rules, or marketplace deemed-supplier handling |

### Software Compatibility Note

Because this workbook relies on modern Excel dynamic-array, lambda, and array-shaping functions (`VSTACK()`, `HSTACK()`, `CHOOSECOLS()`, `MAP()`, `LET()`, `XLOOKUP()`, `FILTER()`, `TEXTJOIN()`), **Microsoft 365 (Windows or Mac)**, **Excel 2024**, or **Excel for the Web** is required. Earlier perpetual Excel versions (including Excel 2016, Excel 2019, and perpetual Excel 2021, which does not natively support `VSTACK`, `HSTACK`, `CHOOSECOLS`, or `MAP`) are not compatible. No VBA macros or external add-ins are required (`.xlsx` format).

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report issues (including Shopify or Etsy CSV export schema changes), or follow product updates through the links below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or CSV schema change:** [Open the Shopify & Etsy VAT Calculator issue form](https://github.com/HyVoid/shopify-etsy-vat-calculator/issues/new?template=bug-report.yml) *(include your workbook version, Excel version, affected worksheet or audit check, expected vs. actual result, and reproducible steps)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling reminder: Share synthetic or adequately de-identified examples only. Do not publish raw Shopify or Etsy order exports, customer names or shipping addresses, VAT registration numbers, ROS/OSS filing credentials, bank or payout statements, or confidential store revenues in public GitHub issues or discussions. Use invented order IDs, country codes, and illustrative euro amounts. For browser-based tools, do not infer data storage, transmission, or retention behavior from the user interface alone—use synthetic data whenever uncertain.*

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Shopify & Etsy Monthly VAT Dashboard Excel Workbook](https://www.theseusworkshop.com/l/ytjhap?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=shopify-etsy-vat-dashboard)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

If your ecommerce compliance workflow connects to EU packaging regulations, multi-store Shopify P&L reconciliation, order-level channel profitability, or accounting data migration, these adjacent tools cover related workflows:

- [**eu-ppwr-compliance-tracker**](https://github.com/HyVoid/eu-ppwr-compliance-tracker) — Verifies supplier packaging declarations against EU PPWR regulatory thresholds and mass-balance tolerances prior to EU Declaration of Conformity sign-off.
- [**shopify-pnl-reconciliation-excel**](https://github.com/HyVoid/shopify-pnl-reconciliation-excel) — Reconciles multi-store Shopify sales exports, SKU and Bundle COGS, allocated multi-currency OPEX, and bank/Wise statements into a monthly P&L.
- [**ecommerce-profit-calculator-excel**](https://github.com/HyVoid/ecommerce-profit-calculator-excel) — Reconciles sales payouts, shipping costs, payment fees, and marketplace commissions across channels and currencies for order-level profitability.
- [**Reckon-IIF-Converter**](https://github.com/HyVoid/Reckon-IIF-Converter) — Converts raw CRM invoice exports into validated, import-ready accounting files to reduce migration errors.

---

## License

The files in this repository are licensed under the **Apache License 2.0**.

See the [LICENSE](LICENSE) file for the complete license text. You are free to use, modify, and distribute repository materials covered by this license in accordance with its terms. If packaged Excel deliverables downloaded via external store listings specify additional or separate terms, refer to the license documentation included with that package.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your monthly VAT preparation clearer, smoother, and more rewarding.
