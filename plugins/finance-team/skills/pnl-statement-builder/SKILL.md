---
name: pnl-statement-builder
description: Produces a hand-off-ready Profit & Loss (Income) Statement for the current brand for any specified period (month, quarter, year-to-date, or custom range), with optional period-over-period comparison column and per-business-unit segmentation. Use this skill whenever the user asks for a P&L, income statement, profitability report, "how did we do last month", revenue and expense breakdown for a period, or any analysis that summarizes operating performance over time. Trigger phrases include "P&L", "income statement", "monthly P&L", "profit and loss", "show me the numbers for {month}", "how much did we make", "what did we spend on", "year-to-date results". Always calls brand-context-loader first, then transaction-ledger-reader.
---

# P&L Statement Builder

Produces a Profit & Loss (Income) Statement from the brand's transaction ledger. Hand-off-ready format — the user should be able to send the output to a bookkeeper, a board, or paste it into a board deck without re-formatting.

This skill **does not** produce balance sheets or cash-flow statements. Those are separate skills (`balance-sheet-builder`, `cashflow-statement-builder`).

---

## Step 0: Load brand context

Call `brand-context-loader` first. Extract:
- **Brand name** — for the statement header
- **Currency** — every figure in this currency, no auto-conversion
- **Fiscal year** — defines what "this quarter" or "Q1" means
- **Business units** — if >1, ask the user whether they want a consolidated P&L, per-unit, or both

---

## Step 1: Load the ledger

Call `transaction-ledger-reader`. If it returns validation errors, do not proceed — surface the errors and stop. A P&L from broken data is worse than no P&L.

---

## Step 2: Determine the period

The user typically says one of:
- A specific month — "October 2026", "last month"
- A quarter — "Q3", "this quarter"
- Year-to-date — "YTD", "this year so far"
- A custom range — "March 1 to April 15"

Resolve to absolute dates against today and `brand.md → Finance → Fiscal year`. Confirm the resolved period back to the user in one line before computing:

> "Building P&L for **2026-10-01 → 2026-10-31** ({{brand.name}} fiscal calendar). Comparing to **2026-09-01 → 2026-09-30**. Proceed?"

Default comparison column: **prior equivalent period** (last month for monthly, prior quarter for quarterly, same period last year for YTD). User can override.

---

## Step 3: Filter and classify

From the normalized ledger:

1. **Filter to the period** by `date`.
2. **Keep only Revenue and Expense rows** (account_type ∈ {Revenue, Expense}).
3. **Classify expenses into three buckets:**
   - **COGS** (Cost of Goods Sold) — direct costs of producing revenue. Inferred from account_code prefix (5xxx in standard chart) or the `category` field if `brand.md → Finance → COGS categories` declares a list.
   - **Operating Expenses (OpEx)** — sales, marketing, G&A, R&D. Default for non-COGS expense accounts.
   - **Other / Non-operating** — interest, taxes, extraordinary items. Inferred from account names containing "Interest", "Tax", "Other Income", "Other Expense" or via explicit `brand.md` declaration.

If classification is ambiguous for any account, stop and ask once. Persist the answer to agent memory.

---

## Step 4: Compute

For the period **and** the comparison period:

```
Revenue                  = Σ credits − Σ debits  for Revenue accounts
COGS                     = Σ debits − Σ credits  for COGS accounts
Gross Profit             = Revenue − COGS
Gross Margin %           = Gross Profit / Revenue × 100

Operating Expenses       = Σ debits − Σ credits  for OpEx accounts
Operating Income (EBIT)  = Gross Profit − Operating Expenses
Operating Margin %       = Operating Income / Revenue × 100

Other Income / (Expense) = Σ credits − Σ debits  for Other Income/Expense
Net Income (before tax)  = Operating Income + Other Income / (Expense)

Tax                      = computed if a Tax account exists, OR estimated using
                           brand.md → Finance → Tax rate × Net Income before tax
                           (declare which approach was used in a footnote)

Net Income               = Net Income before tax − Tax
Net Margin %             = Net Income / Revenue × 100
```

For the comparison column:
- **$ change** = current period − comparison period
- **% change** = (current − comparison) / comparison × 100 (skip if comparison = 0; show "n/a")

---

## Step 5: Format the output

Standard structure. Use the brand's currency throughout. Right-align numbers. Comparison column is optional but on by default.

```
{{brand.name}} — Profit & Loss Statement
Period: {{period_label}}     Comparison: {{comparison_label}}
Currency: {{currency}}
{{business_unit if segmented}}
══════════════════════════════════════════════════════════════════
                              {{period}}    {{comparison}}    Δ%
──────────────────────────────────────────────────────────────────
REVENUE
  {{Revenue account 1}}    {{cur}} ____    {{cur}} ____    ___%
  {{Revenue account 2}}    {{cur}} ____    {{cur}} ____    ___%
  ──────────────────────────────────────────────────────────────
  Total Revenue            {{cur}} ____    {{cur}} ____    ___%

COST OF GOODS SOLD
  {{COGS account 1}}       {{cur}} ____    {{cur}} ____    ___%
  {{COGS account 2}}       {{cur}} ____    {{cur}} ____    ___%
  ──────────────────────────────────────────────────────────────
  Total COGS               {{cur}} ____    {{cur}} ____    ___%

  GROSS PROFIT             {{cur}} ____    {{cur}} ____    ___%
  Gross Margin                __.__%          __.__%       Δ pp

OPERATING EXPENSES
  Sales & Marketing        {{cur}} ____    {{cur}} ____    ___%
  General & Admin          {{cur}} ____    {{cur}} ____    ___%
  Research & Development   {{cur}} ____    {{cur}} ____    ___%
  ──────────────────────────────────────────────────────────────
  Total OpEx               {{cur}} ____    {{cur}} ____    ___%

  OPERATING INCOME (EBIT)  {{cur}} ____    {{cur}} ____    ___%
  Operating Margin            __.__%          __.__%       Δ pp

OTHER INCOME / (EXPENSE)
  Interest income          {{cur}} ____    {{cur}} ____
  Interest expense        ({{cur}} ____)  ({{cur}} ____)
  Other                    {{cur}} ____    {{cur}} ____
  ──────────────────────────────────────────────────────────────
  Net Income before Tax    {{cur}} ____    {{cur}} ____    ___%

  Tax ({{rate}}%)           ({{cur}} ____)  ({{cur}} ____)

  ══════════════════════════════════════════════════════════════
  NET INCOME               {{cur}} ____    {{cur}} ____    ___%
  Net Margin                  __.__%          __.__%       Δ pp
══════════════════════════════════════════════════════════════════

NOTES
  - Tax was [estimated using brand.md tax rate / read from Tax account in ledger]
  - {{any classification ambiguity surfaced in Step 3}}
  - {{any outlier flagged by ledger reader}}
  - Consolidated across business units: {{list}} (if multi-unit and consolidated)
```

---

## Step 6: Variance commentary (auto-generated)

Below the statement, surface the top three drivers of period-over-period change. Be terse — numbers, not narrative.

```
TOP DRIVERS OF CHANGE
  1. Revenue ↑ {{cur}} ____ ({{__}}%) — driven by {{account / category}}
  2. OpEx ↑ {{cur}} ____ ({{__}}%) — driven by {{account / category}}
  3. Gross Margin ↓ __ pp — driven by {{COGS account up / Revenue mix shift}}

BOTTOM LINE
  {{one sentence: "Net income grew/shrank from X to Y, primarily because Z."}}
```

---

## Behavior rules

- **Never round before computing.** Round only on display (2 decimal places for currency, 1 decimal place for percentages, 1 decimal place for percentage-point changes).
- **Show your assumptions.** If tax was estimated, say so. If a category was reclassified, say so. The user must be able to defend every number in the statement.
- **Reconcile to the ledger.** Total Revenue + Total Expenses should reconcile to the sum of all Revenue and Expense rows in the period. If they don't, something was excluded — investigate before publishing.
- **Multi-unit brands.** If consolidated, show the unit breakdown in a footnote. If per-unit, produce one statement per unit (don't try to cram multiple columns).
- **Negative numbers in parentheses.** Standard accounting convention. Easier to scan than minus signs.
- **Empty periods are fine.** A period with zero revenue is a valid output, not an error. Show zeroes.

## What this skill does NOT do

- It does not produce balance sheets or cash-flow statements.
- It does not produce variance reports beyond the top-3 drivers (full variance is `variance-report-builder`).
- It does not give pricing or strategic advice (that's `cfo-founder`).
- It does not file taxes. Tax is estimated for the statement; actual filing requires a tax-compliance agent and a CPA.
