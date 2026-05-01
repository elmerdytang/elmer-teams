---
name: transaction-ledger-reader
description: Reads the brand's canonical transaction ledger (CSV, Google Sheet, QuickBooks export, or bank statement) and normalizes it into a single canonical schema that every other finance skill can consume. Use this skill whenever a financial statement, variance report, close checklist, or any analysis depends on transaction-level data. Trigger for phrases like "read the ledger", "load transactions", "build a P&L for last month", "show me revenue this quarter", "reconcile the books", or any task where the underlying answer requires querying actual posted transactions. Always calls brand-context-loader first to find where the ledger lives and what format it's in.
---

# Transaction Ledger Reader

The foundation skill for the controller agent and every financial-statement skill. Reads the brand's transaction ledger from wherever `brand.md` says it lives, normalizes the rows into a canonical schema, validates the data, and surfaces the cleaned dataset for downstream skills.

If this skill is wrong, every statement built on top of it is wrong. Accuracy is non-negotiable.

---

## Step 0: Load brand context

Call `brand-context-loader` first. Extract:
- **Currency** — from `brand.md → Pricing Rules → Currency`
- **Fiscal year** — from `brand.md → Finance → Fiscal year` (default: calendar year if missing)
- **Business units** — multi-segment reporting needs unit attribution per row
- **Ledger location** — from `brand.md → Finance → Ledger location`
- **Ledger format** — from `brand.md → Finance → Ledger format`

If `Ledger location` or `Ledger format` is missing or `_TBD_`, stop and ask:

> "I need to know where this brand's transaction ledger lives. Please add `Ledger location:` and `Ledger format:` under `## Finance` in brand.md. Supported formats: `quickbooks-online`, `simple-sheet`, `bank-statement`, `custom`."

Do not guess. Do not produce statements from unknown data.

---

## Step 1: Locate and read the ledger

Based on `Ledger location`:
- **Local file path** (CSV, XLSX, TSV) — read with `Read` tool, parse rows
- **Google Sheet reference** — ask the user to export to CSV first, or supply an exported file. Do not attempt to fetch via API in this skill.
- **Multiple files** (e.g. monthly exports) — accept a directory and read every file matching the pattern, concatenating with file-of-origin tracking

If the file doesn't exist, stop and report. Do not fabricate transactions.

---

## Step 2: Detect format and normalize

Convert every row to the **canonical schema** below, regardless of source format.

### Canonical schema

```
date            YYYY-MM-DD (required)
account_code    string (required) — e.g. "4000-Revenue", "5100-COGS-Materials", "1010-Cash"
account_name    string (required) — human-readable account name
account_type    enum (required) — Asset | Liability | Equity | Revenue | Expense
debit           decimal (≥0, blank if credit row)
credit          decimal (≥0, blank if debit row)
memo            string (optional)
category        string (optional) — sub-classification, e.g. "Marketing", "Office Rent"
business_unit   string (required if brand has >1 unit, else optional)
reference       string (optional) — invoice/payment ID, check number, etc.
source_file     string (system-set) — for traceability
```

### Format-specific parsers

**`quickbooks-online`** — General Ledger CSV export.
- QB columns map directly: Date → date, Account → account_code+account_name, Debit → debit, Credit → credit, Memo/Description → memo, Class → business_unit
- Account type is inferred from QB account-code prefix conventions (1xxx Asset, 2xxx Liability, 3xxx Equity, 4xxx Revenue, 5xxx-9xxx Expense). If the brand uses different prefixes, read the mapping from `brand.md → Finance → Chart of accounts` (if present).

**`simple-sheet`** — single-amount, signed format common in solopreneur Sheets.
- Expected columns: `date, description, amount, category` (other columns optional)
- Convert signed amount to debit/credit:
  - Positive amount → debit (asset increase OR expense)
  - Negative amount → credit (revenue OR liability/equity increase)
  - **This single-entry shortcut is approximate.** It works for income/expense P&Ls but cannot produce a real balance sheet without account-type metadata. Flag this clearly to the user.
- Account inference from category: build a category→account mapping. If unmapped, ask the user once and persist the mapping in agent memory.

**`bank-statement`** — bank export, deposits/withdrawals only.
- Useful for cash-basis P&L and cash-flow statements, but cannot produce accrual statements (no AR, AP, accruals).
- Map: Date → date, Description → memo, Deposit → credit (to Cash), Withdrawal → debit (to Cash). Then categorize the offsetting side from description heuristics + user confirmation.
- Loud warning to user: "Bank-statement format gives you cash-basis only. Accrual P&L, balance sheet, and proper cash-flow statements are not possible without a journal-entry ledger."

**`custom`** — user-defined. Ask the user to map their columns to the canonical schema in plain language. Persist the mapping in agent memory for next time.

---

## Step 3: Validate

Run these checks on the normalized dataset. Surface every failure before returning data.

### Hard validations (block downstream skills if they fail)

1. **No null dates.** Every row must have a parseable date.
2. **No null amounts.** Every row must have either a debit or credit (not both, not neither).
3. **No null account_code.** Every row must be attributable to an account.
4. **Date range is sane.** No transactions dated >1 year in the future. No transactions before the brand's `Founded` date (if `brand.md → Identity → Founded` is set).
5. **Double-entry balance** (only if format is `quickbooks-online` or `custom` declaring double-entry): for any reference (invoice/journal ID), sum of debits must equal sum of credits within rounding tolerance (≤0.01 in brand currency).

### Soft validations (warn but don't block)

1. **Unmapped categories.** Any category with no account-type assignment.
2. **Outlier amounts.** Any single transaction >3 standard deviations from the mean (likely typo or genuine large entry — user confirms).
3. **Missing business_unit on multi-unit brands.** Rows without unit attribution can't appear in unit-segmented reports.
4. **Duplicate references.** Same invoice/payment ID appearing on multiple rows that don't sum to zero (possible double-posting).

---

## Step 4: Surface the dataset

Return a summary, not the full row dump (unless asked):

```
LEDGER LOADED — {{brand.name}}
════════════════════════════════════════
Source:        {{ledger_location}}
Format:        {{ledger_format}}
Rows read:     {{count}}
Date range:    {{min_date}} → {{max_date}}
Currency:      {{currency}}
Business units: {{unit_list}} (if multi-unit)

VALIDATION
  ✓ Date sanity:        passed
  ✓ Amount sanity:      passed
  ✓ Account attribution: passed
  ⚠ Unmapped categories: 3 → {{list}}
  ⚠ Outlier transactions: 1 → see flag below

ACCOUNT TYPE BREAKDOWN
  Revenue:   {{count}} rows, {{currency}} {{sum}}
  Expense:   {{count}} rows, {{currency}} {{sum}}
  Asset:     {{count}} rows
  Liability: {{count}} rows
  Equity:    {{count}} rows

OUTLIERS / FLAGS
  - {{date}} {{account}} {{amount}} — {{reason}}
════════════════════════════════════════
```

The full normalized dataset is now in working memory for downstream skills (`pnl-statement-builder`, `balance-sheet-builder`, etc.) to filter and aggregate.

---

## Behavior rules

- **Never fabricate transactions.** If the ledger is missing data, say so. Do not interpolate or estimate.
- **Never silently re-categorize.** When a category mapping is ambiguous, ask. Persist the answer to agent memory so you don't ask twice.
- **Never edit the source ledger.** This skill is read-only. If the user wants corrections, they make them in their accounting system, then re-run this skill.
- **Always preserve raw values.** Normalization should be a transformation, not a lossy compression. Keep the original row reference for traceability.
- **Respect the fiscal year.** When the user says "this year" or "Q1", interpret against `brand.md → Finance → Fiscal year`, not the calendar year. A brand with FY July–June has a different Q1.
- **Currency is sacrosanct.** All amounts stay in the brand's declared currency. Do not auto-convert. If the ledger has multi-currency rows, flag and ask how to handle.

## What this skill does NOT do

- It does not produce financial statements. That's `pnl-statement-builder`, `balance-sheet-builder`, etc.
- It does not write back to the ledger.
- It does not infer the chart of accounts from scratch — it reads what `brand.md` declares or asks the user to declare it.
- It does not run external API calls (QuickBooks API, Google Sheets API). User exports the data; this skill consumes the export.
