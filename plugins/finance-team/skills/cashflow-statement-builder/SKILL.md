---
name: cashflow-statement-builder
description: Produces a hand-off-ready Cash Flow Statement (indirect method) for the current brand for any specified period, showing Operating, Investing, and Financing cash flows with reconciliation from net income to ending cash. Use this skill whenever the user asks for a cash flow statement, "where did the cash go", cash burn analysis, runway calculation inputs, or any analysis explaining the difference between net income and actual cash movement. Trigger phrases include "cash flow statement", "CFS", "where did the money go", "operating cash flow", "free cash flow", "cash burn for the month", "why is the bank balance down". Always calls brand-context-loader first, then transaction-ledger-reader. Requires balance-sheet-builder data at start and end of period.
---

# Cash Flow Statement Builder

Produces a Cash Flow Statement using the **indirect method**: starts with Net Income, adjusts for non-cash items and working-capital changes to derive Operating Cash Flow, then layers Investing and Financing activities to arrive at Net Change in Cash.

The indirect method is the standard for accrual books. It's harder to misread than the direct method and is what bookkeepers, boards, and lenders expect. This skill does not produce direct-method statements.

---

## Step 0: Load brand context

Call `brand-context-loader` first. Extract: brand name, currency, fiscal year, business units, beginning balances.

If `Ledger format = simple-sheet` (single-entry) or `bank-statement` (cash-only), produce a **cash-basis simplified statement** instead and warn loudly:

> "Your ledger format is `{{format}}`. A real cash flow statement (indirect method) needs a double-entry ledger with balance-sheet accounts. I can produce a simplified cash-basis statement showing inflows/outflows by category, but it won't have the Operating/Investing/Financing classification you'd hand to a bank or board."

For double-entry ledgers (`quickbooks-online`, `custom`), proceed with full indirect method.

---

## Step 1: Load dependencies

In order:

1. `transaction-ledger-reader` — must validate cleanly
2. `pnl-statement-builder` for the period — to get Net Income, Depreciation, Amortization
3. `balance-sheet-builder` at **period start − 1 day** and at **period end** — to compute working capital changes

If any of these fail, stop and report. CFS reconciles three statements; all three must be sound.

---

## Step 2: Determine the period

Same rules as P&L. Confirm back to the user before computing. Default comparison: prior equivalent period.

---

## Step 3: Compute Operating Cash Flow

Indirect method formula:

```
Net Income (from P&L)
  + Depreciation expense (non-cash)
  + Amortization expense (non-cash)
  + Other non-cash charges (stock comp, write-offs)
  − Increase in Accounts Receivable     (cash tied up in customer credit)
  + Decrease in Accounts Receivable     (collected cash)
  − Increase in Inventory               (cash tied up in stock)
  + Decrease in Inventory               (sold off stock)
  − Increase in Prepaid Expenses
  + Decrease in Prepaid Expenses
  + Increase in Accounts Payable        (bought on credit, conserved cash)
  − Decrease in Accounts Payable        (paid down vendors)
  + Increase in Accrued Expenses
  − Decrease in Accrued Expenses
  + Increase in Deferred Revenue        (collected cash for future delivery)
  − Decrease in Deferred Revenue
═════════════════════════════════════════
= Net Cash from Operating Activities
```

Working-capital changes are computed as **(Ending balance − Beginning balance)** for each working-capital account, then signed appropriately per the table above.

---

## Step 4: Compute Investing Cash Flow

From transactions in the period that hit non-current asset accounts:

```
  − Purchases of Property & Equipment   (capex outflow)
  + Sale of Property & Equipment        (disposal proceeds)
  − Purchases of Intangibles
  + Sale of Investments
  − Purchases of Investments
═════════════════════════════════════════
= Net Cash from Investing Activities
```

For ledgers without explicit non-current asset detail, derive from the change in the BS line: ΔProperty & Equipment − Depreciation = net capex during the period. Surface the derivation in Notes.

---

## Step 5: Compute Financing Cash Flow

From transactions in the period that hit liability and equity accounts:

```
  + Proceeds from new loans
  − Loan principal repayments
  + Owner contributions / equity raises
  − Owner draws / dividends / distributions
  − Interest paid (if classified as financing per brand convention; default is operating)
═════════════════════════════════════════
= Net Cash from Financing Activities
```

The interest classification is a brand convention. Default is operating (US GAAP common practice). If `brand.md → Finance → Interest classification` declares "financing", reclassify accordingly.

---

## Step 6: Reconcile to ending cash

```
Net Cash from Operating Activities          {{cur}} ____
+ Net Cash from Investing Activities        {{cur}} ____
+ Net Cash from Financing Activities        {{cur}} ____
═════════════════════════════════════════
= Net Change in Cash                        {{cur}} ____
+ Cash at Beginning of Period               {{cur}} ____
═════════════════════════════════════════
= Cash at End of Period                     {{cur}} ____

CHECK: Cash at End of Period must equal Cash account balance on the period-end Balance Sheet.
```

If the check fails (within ±0.01 rounding), stop and investigate. The most common causes:

- A working-capital account changed but wasn't included
- A non-cash charge was missed (or double-counted)
- The beginning cash balance is wrong
- A bank/cash transaction was miscategorized in the ledger

Never silently plug. Report and ask.

---

## Step 7: Format the output

```
{{brand.name}} — Cash Flow Statement (Indirect Method)
Period: {{period_label}}     Comparison: {{comparison_label}}
Currency: {{currency}}
══════════════════════════════════════════════════════════════════
                              {{period}}    {{comparison}}
──────────────────────────────────────────────────────────────────
OPERATING ACTIVITIES
  Net Income                {{cur}} ____    {{cur}} ____
  Adjustments for non-cash items:
    Depreciation            {{cur}} ____    {{cur}} ____
    Amortization            {{cur}} ____    {{cur}} ____
  Changes in working capital:
    (Increase)/Decrease in AR        {{cur}} ____    {{cur}} ____
    (Increase)/Decrease in Inventory {{cur}} ____    {{cur}} ____
    (Increase)/Decrease in Prepaid   {{cur}} ____    {{cur}} ____
    Increase/(Decrease) in AP        {{cur}} ____    {{cur}} ____
    Increase/(Decrease) in Accrued   {{cur}} ____    {{cur}} ____
    Increase/(Decrease) in Def. Rev. {{cur}} ____    {{cur}} ____
  ──────────────────────────────────────────────────────────────
  Net Cash from Operations  {{cur}} ____    {{cur}} ____

INVESTING ACTIVITIES
  Capital Expenditure       ({{cur}} ____)  ({{cur}} ____)
  Asset Disposals            {{cur}} ____    {{cur}} ____
  ──────────────────────────────────────────────────────────────
  Net Cash from Investing   {{cur}} ____    {{cur}} ____

FINANCING ACTIVITIES
  Loan Proceeds              {{cur}} ____    {{cur}} ____
  Loan Repayments           ({{cur}} ____)  ({{cur}} ____)
  Owner Contributions        {{cur}} ____    {{cur}} ____
  Owner Distributions       ({{cur}} ____)  ({{cur}} ____)
  ──────────────────────────────────────────────────────────────
  Net Cash from Financing   {{cur}} ____    {{cur}} ____

══════════════════════════════════════════════════════════════════
NET CHANGE IN CASH          {{cur}} ____    {{cur}} ____
+ Cash, Beginning           {{cur}} ____    {{cur}} ____
══════════════════════════════════════════════════════════════════
CASH, ENDING                {{cur}} ____    {{cur}} ____

RECONCILIATION
  Cash per Balance Sheet (period end)  {{cur}} ____
  Difference                            {{cur}} ____   ← MUST be 0.00

KEY METRICS
  Free Cash Flow (Operating − Capex)   {{cur}} ____
  Cash Conversion (Op CF / Net Income)  {{__.__}}x

NOTES
  - Interest classified as: [operating / financing] per brand convention
  - {{any derivation explained, e.g. capex from BS delta}}
  - {{reconciliation note}}
```

---

## Behavior rules

- **Never produce a CFS that doesn't reconcile to ending cash.** Stop and investigate first.
- **Indirect method only.** This skill does not produce direct-method CFS.
- **Free Cash Flow = Operating CF − Capex.** Standard definition. If the user wants a different FCF definition (e.g. before working capital), ask once and persist.
- **Multi-unit brands.** Eliminate intercompany cash transfers if declared in `brand.md`.
- **Refuse cleanly on incompatible formats.** Don't pretend a `bank-statement`-only ledger can produce a real indirect CFS.

## What this skill does NOT do

- It does not produce direct-method cash flow statements.
- It does not forecast cash flows — that's a future `forecast-builder` skill.
- It does not compute runway — that's a future `runway-calculator` skill (which uses CFS as input).
- It does not give strategic advice — that's `cfo-founder`.
