---
name: balance-sheet-builder
description: Produces a hand-off-ready Balance Sheet for the current brand at any specified snapshot date, showing Assets, Liabilities, and Equity with optional comparison column (typically prior period-end). Use this skill whenever the user asks for a balance sheet, statement of financial position, "what does the brand own and owe", net worth of the business, equity position, or any analysis that requires a point-in-time view of accounts. Trigger phrases include "balance sheet", "BS as of", "show me the balance sheet", "what's our equity", "net assets", "what do we own", "outstanding liabilities at month-end". Always calls brand-context-loader first, then transaction-ledger-reader.
---

# Balance Sheet Builder

Produces a Balance Sheet (Statement of Financial Position) from the brand's transaction ledger at a snapshot date. Hand-off-ready format — should be sendable to a bookkeeper, board, or lender without re-formatting.

A balance sheet is point-in-time, not period-based. It must balance: **Total Assets = Total Liabilities + Total Equity**. If it doesn't balance, the skill stops and reports — it never silently plugs the gap.

---

## Step 0: Load brand context

Call `brand-context-loader` first. Extract:
- **Brand name** — for the header
- **Currency** — every figure in this currency
- **Fiscal year** — defines what "year-end" means
- **Business units** — if >1, ask for consolidated, per-unit, or both
- **Beginning balances** — from `brand.md → Finance → Beginning balances` if the ledger does not cover the brand's full fiscal history. Without this, the skill cannot produce an accurate BS for the first period in the ledger.

If `Ledger format = simple-sheet` or `bank-statement`, refuse to produce a balance sheet:

> "Your ledger format is `{{format}}`, which doesn't support a balance sheet. BS requires double-entry accounting with account types (Asset, Liability, Equity). Either switch to a `quickbooks-online` or `custom` double-entry ledger, or use `pnl-statement-builder` for cash-basis income reporting only."

---

## Step 1: Load the ledger

Call `transaction-ledger-reader`. If validation fails, stop and report. Specifically check:
- `account_type` is populated for every row (BS-blocking if missing)
- For double-entry: every `reference` group sums to zero (debits = credits)

---

## Step 2: Determine the snapshot date

The user typically says one of:
- A specific date — "as of October 31, 2026", "month-end October"
- A period boundary — "year-end", "Q3 close", "last month-end"
- "Today" — current date

Resolve to an absolute date. Confirm back to the user in one line:

> "Building Balance Sheet **as of 2026-10-31** ({{brand.name}} fiscal calendar). Comparing to **as of 2026-09-30**. Proceed?"

Default comparison: **prior period-end** (last month-end for monthly, prior quarter-end for quarterly, prior fiscal year-end for annual).

---

## Step 3: Compute account balances at the snapshot

For each account in the ledger, compute the balance as of the snapshot date:

```
For Asset and Expense accounts:
  balance = Σ debits − Σ credits  (transactions where date ≤ snapshot)

For Liability, Equity, and Revenue accounts:
  balance = Σ credits − Σ debits
```

Add any beginning balance from `brand.md → Finance → Beginning balances` for accounts that existed before the ledger's earliest date.

**Special handling — Retained Earnings:**

```
Retained Earnings (snapshot) =
    Beginning Retained Earnings (start of fiscal year)
  + Net Income for the fiscal year so far (through snapshot date)
  − Dividends/Distributions paid during the fiscal year
```

Net Income through snapshot is computed exactly as in `pnl-statement-builder` but for the period [start of fiscal year → snapshot date]. This is the linchpin reconciliation: BS retained earnings must equal beginning RE + YTD net income − distributions.

---

## Step 4: Classify and group

**Assets:**
- **Current Assets** — Cash, Accounts Receivable, Inventory, Prepaid Expenses, Other current (typically anything realizable within 12 months). Inferred from account_code prefix (1000–1499 in standard chart) or `brand.md → Finance → Current asset accounts` if declared.
- **Non-current Assets** — Property/Equipment (net of depreciation), Intangibles, Long-term investments. (1500–1999.)

**Liabilities:**
- **Current Liabilities** — Accounts Payable, Accrued Expenses, Short-term Loans, Current portion of long-term debt, Deferred Revenue. (2000–2499.)
- **Non-current Liabilities** — Long-term debt, Deferred tax. (2500–2999.)

**Equity:**
- Paid-in Capital / Owner's Capital
- Retained Earnings
- Current period Net Income (sometimes shown separately on monthly statements before close)

If classification is ambiguous, stop and ask once. Persist the answer to agent memory.

---

## Step 5: Format the output

```
{{brand.name}} — Balance Sheet
As of: {{snapshot_date}}     Comparison: {{comparison_date}}
Currency: {{currency}}
{{business_unit if segmented}}
══════════════════════════════════════════════════════════════════
                              {{snapshot}}    {{comparison}}    Δ
──────────────────────────────────────────────────────────────────
ASSETS

Current Assets
  Cash & Cash Equivalents   {{cur}} ____    {{cur}} ____    ____
  Accounts Receivable       {{cur}} ____    {{cur}} ____    ____
  Inventory                 {{cur}} ____    {{cur}} ____    ____
  Prepaid Expenses          {{cur}} ____    {{cur}} ____    ____
  Other Current Assets      {{cur}} ____    {{cur}} ____    ____
  ──────────────────────────────────────────────────────────────
  Total Current Assets      {{cur}} ____    {{cur}} ____    ____

Non-current Assets
  Property & Equipment      {{cur}} ____    {{cur}} ____    ____
    Less: Accumulated Depr.({{cur}} ____)  ({{cur}} ____)
  Net Property & Equipment  {{cur}} ____    {{cur}} ____    ____
  Intangibles               {{cur}} ____    {{cur}} ____    ____
  ──────────────────────────────────────────────────────────────
  Total Non-current Assets  {{cur}} ____    {{cur}} ____    ____

  TOTAL ASSETS              {{cur}} ____    {{cur}} ____    ____

LIABILITIES

Current Liabilities
  Accounts Payable          {{cur}} ____    {{cur}} ____    ____
  Accrued Expenses          {{cur}} ____    {{cur}} ____    ____
  Short-term Debt           {{cur}} ____    {{cur}} ____    ____
  Deferred Revenue          {{cur}} ____    {{cur}} ____    ____
  ──────────────────────────────────────────────────────────────
  Total Current Liabilities {{cur}} ____    {{cur}} ____    ____

Non-current Liabilities
  Long-term Debt            {{cur}} ____    {{cur}} ____    ____
  ──────────────────────────────────────────────────────────────
  Total Non-current Liab.   {{cur}} ____    {{cur}} ____    ____

  TOTAL LIABILITIES         {{cur}} ____    {{cur}} ____    ____

EQUITY
  Owner's Capital           {{cur}} ____    {{cur}} ____    ____
  Retained Earnings         {{cur}} ____    {{cur}} ____    ____
  Current Period Net Income {{cur}} ____    {{cur}} ____    ____
  ──────────────────────────────────────────────────────────────
  TOTAL EQUITY              {{cur}} ____    {{cur}} ____    ____

  ══════════════════════════════════════════════════════════════
  TOTAL LIABILITIES + EQUITY {{cur}} ____   {{cur}} ____    ____

  RECONCILIATION CHECK
  Total Assets               = {{cur}} ____
  Total L+E                  = {{cur}} ____
  Difference                 = {{cur}} ____   ← MUST be 0.00 (or within ±0.01 rounding)

══════════════════════════════════════════════════════════════════

KEY RATIOS
  Current Ratio (Curr. Assets / Curr. Liab.)  {{__.__}}
  Debt-to-Equity (Total Liab. / Total Equity) {{__.__}}
  Working Capital (Curr. Assets − Curr. Liab.) {{cur}} ____

NOTES
  - Beginning balances source: [brand.md / ledger / user-provided]
  - {{any classification ambiguity surfaced}}
  - {{any reconciliation note if difference ≠ 0}}
  - Retained Earnings rollforward: Beginning RE {{cur}} + YTD Net Income {{cur}} − Distributions {{cur}} = Ending RE {{cur}}
```

---

## Step 6: Reconciliation

Before publishing, run these checks:

1. **Total Assets = Total Liabilities + Total Equity** (within ±0.01 currency rounding). If not, stop and investigate. Common causes:
   - Beginning balances missing or wrong
   - Net Income computation inconsistent with `pnl-statement-builder`
   - Account classification missing for some rows
   - Double-entry violation in the source ledger
2. **Retained Earnings rollforward** ties out: Beginning RE + YTD Net Income − Distributions = Ending RE
3. **Cash on BS** matches the bank balance on the snapshot date (if the user provides that for a tie-out)

Surface the reconciliation as a footnote even when it succeeds — it's the proof that the statement is right.

---

## Behavior rules

- **Never plug to balance.** If the BS doesn't balance, stop and report. Adding a "balancing item" hides the real problem.
- **Show your assumptions.** Beginning balances source, classification choices, retained earnings rollforward — all in Notes.
- **Negative numbers in parentheses.** Standard accounting convention.
- **Multi-unit brands.** Consolidated or per-unit, never partial. If consolidated, eliminate intercompany balances if `brand.md → Finance → Intercompany accounts` declares them.
- **Snapshot is exclusive of the day after.** "As of October 31" means transactions through end of day Oct 31, not Nov 1.
- **Refuse on incompatible formats.** `simple-sheet` and `bank-statement` cannot produce a real BS. Don't fake one.

## What this skill does NOT do

- It does not compute Net Income — that's `pnl-statement-builder`. This skill calls or recomputes it for the YTD period.
- It does not produce cash-flow statements — that's `cashflow-statement-builder`.
- It does not give strategic advice — that's `cfo-founder`.
- It does not handle tax provisions or deferred tax in detail — that requires a tax-compliance agent and a CPA.
