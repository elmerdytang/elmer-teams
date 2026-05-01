---
name: monthly-close-checklist
description: Runs the brand through a structured monthly close — the end-of-month process that locks the books, posts adjusting entries, reconciles accounts, and produces the financial-statement package for review. Use this skill at month-end, at quarter-end, at year-end, when the user says "let's close the books for {month}", "run the monthly close", "package up last month", "I need to send the bookkeeper this month's reports", or any time the user is moving from "the month is done" to "the books reflect that the month is done". This is a process skill, not an output skill — it walks through steps, prompts the user at each, and ends by invoking the statement-builder skills to produce the package. Always calls brand-context-loader first.
---

# Monthly Close Checklist

A process runbook for closing a financial period (typically a month, but works for quarter and year). The skill walks the user through pre-close preparation, locks the books, runs reconciliations, posts adjusting entries, and ends by invoking the statement-builder skills to produce the close package.

This skill is **process discipline**. The output is not a single document — it's a clean set of books and a packaged set of statements ready to hand off.

---

## Step 0: Load brand context

Call `brand-context-loader` first. Extract: brand name, fiscal year, business units, currency, accounting software, ledger location, escalation rules.

Confirm the period being closed:

> "Closing **{{brand.name}} books for {{period}}**. This is a [monthly / quarterly / annual] close. The fiscal calendar runs {{fiscal_year_start}} → {{fiscal_year_end}}. Proceed?"

If this is the **first close** for the brand, surface that this skill assumes a stable opening balance — confirm `brand.md → Finance → Beginning balances` is set before continuing.

---

## Step 1: Pre-close — all transactions posted?

Walk through the source-of-truth checklist. For each item, prompt the user yes/no and record their answer. Don't proceed until all are yes (or the user explicitly accepts a partial close):

```
PRE-CLOSE — All Transactions Posted
[ ] All sales invoices for the period are posted
[ ] All purchase invoices / bills received in the period are posted
[ ] All credit-card transactions through period-end are imported
[ ] All bank deposits through period-end are recorded
[ ] All payroll for the period is posted
[ ] All recurring journal entries are posted (rent, software, depreciation if monthly)
[ ] All cash transactions (petty cash, owner reimbursements) are entered
[ ] Any sales tax / VAT / withholding tax for the period is computed and posted
```

For multi-unit brands, run this list per unit if accounting is unit-segregated.

---

## Step 2: Reconciliations

Each line below is a separate reconciliation step. Surface them in order; don't skip ahead.

### 2a. Bank reconciliation

For each bank account in `brand.md → Finance → Bank accounts`:

1. Fetch the bank statement balance as of the close date
2. Compare to the Cash account balance in the ledger
3. Identify outstanding deposits and outstanding checks
4. Confirm: **Ledger Cash + Outstanding Deposits − Outstanding Checks = Bank Statement Balance**
5. If mismatch, find the difference (timing, missing entry, error) and resolve before proceeding

Output a one-line confirmation per account. Block close on any unresolved mismatch.

### 2b. Credit card reconciliation

Same structure as bank rec, against each credit card statement. Common gotcha: pending charges that posted after period-end but transacted before — include them in the period if the transaction date is in-period.

### 2c. Accounts Receivable aging

Pull AR balance from the ledger. Compare to expected outstanding invoices. Flag:
- Invoices >60 days overdue (consider collectability provision)
- Invoices >90 days overdue (consider write-off)
- Unapplied customer payments (cash received but not applied to invoices)

### 2d. Accounts Payable aging

Pull AP balance. Flag:
- Bills past their due date that haven't been paid
- Bills entered twice
- Vendor credits not yet applied

### 2e. Inventory reconciliation (if applicable)

For brands with physical inventory:
1. Compare ledger inventory balance to the most recent physical count or perpetual system balance
2. Investigate any variance >2% (or brand-specific tolerance from `brand.md → Operations → Inventory tolerance`)
3. Post adjusting entry for shrinkage / obsolescence if needed

### 2f. Intercompany / cross-unit reconciliation (if multi-unit)

If `brand.md` declares multi-unit accounting and intercompany activity, confirm intercompany balances reconcile across units before consolidating.

---

## Step 3: Adjusting entries

Standard period-end adjustments. Walk through each, prompt the user, post if applicable:

```
[ ] Depreciation for the period (per asset register)
[ ] Amortization for the period (intangibles, prepaid items)
[ ] Accrue unpaid expenses incurred in the period (utilities, professional fees)
[ ] Accrue unbilled revenue earned in the period
[ ] Reverse prior-period accruals that are now actual transactions
[ ] Recognize earned revenue from deferred revenue balance
[ ] Provision for bad debt (based on AR aging)
[ ] Inventory adjustment (per Step 2e)
[ ] FX revaluation (if multi-currency)
[ ] Tax provision (estimated tax for the period)
```

For each posted adjustment, capture:
- Date (period-end)
- Accounts debited and credited
- Amount
- Memo explaining the adjustment

These get appended to the ledger before the statement-builders run.

---

## Step 4: Lock the period

Once all reconciliations and adjustments are done:

1. Mark the period as closed in the accounting software (if it supports period locks)
2. Tag the ledger as the close-version (e.g. `ledger-2026-10-CLOSED.csv`)
3. Backup: copy the ledger to an archive folder dated with the close date

After the period is locked, no new transactions for that period should be posted without an explicit reopen.

---

## Step 5: Produce the close package

Invoke the statement-builder skills in order:

1. `pnl-statement-builder` for the period (with prior-period comparison)
2. `balance-sheet-builder` as of period-end (with prior period-end comparison)
3. `cashflow-statement-builder` for the period (with prior-period comparison)
4. `variance-report-builder` for MoM and (if applicable) YoY P&L variance

Confirm each statement reconciles before moving to the next:
- P&L Net Income → BS Retained Earnings rollforward
- CFS Ending Cash → BS Cash balance
- Variance report sums match the underlying statements

---

## Step 6: Package and hand off

Bundle all four statements + the reconciliation summary into a single artifact:

```
{{brand.name}} — Monthly Close Package
Period: {{period}}
Closed: {{close_date}}
Currency: {{currency}}
══════════════════════════════════════════════════════════════════

CONTENTS
  1. Profit & Loss Statement                    [✓]
  2. Balance Sheet                              [✓]
  3. Cash Flow Statement                        [✓]
  4. Variance Report (MoM, YoY)                 [✓]

RECONCILIATIONS
  Bank accounts:        {{count}} reconciled, {{count}} flagged
  Credit cards:         {{count}} reconciled, {{count}} flagged
  AR aging:             {{count}} accounts current, {{count}} flagged
  AP aging:             {{count}} bills current, {{count}} flagged
  Inventory:            {{reconciled / N/A}}

ADJUSTING ENTRIES POSTED
  {{list of all adjusting entries with amounts}}

ESCALATION FLAGS
  {{list, or "None"}}

BOTTOM LINE
  {{one sentence headline result for the period}}

ARCHIVED LEDGER
  {{path/to/ledger-2026-10-CLOSED.csv}}
```

If `brand.md` declares hand-off recipients (bookkeeper, board, lender), surface them so the user knows to send the package onward. Don't auto-send — the user reviews first.

---

## Behavior rules

- **One step at a time.** Don't dump the whole checklist; walk through each section and wait for confirmation. The user must own each step.
- **Block on unresolved reconciliation mismatches.** Closing with un-reconciled bank accounts is how books drift.
- **Surface, don't fix.** This skill identifies issues; it doesn't silently correct them. The user makes posting decisions.
- **Archive the closed ledger.** Future audits / restatements need the version that was closed.
- **Adjusting entries are always tagged in memo.** "Adjusting entry — depreciation Oct 2026" not just "depreciation".
- **A first close is harder than steady-state closes.** Beginning balances, opening adjustments, account-classification decisions all happen on the first close. Set expectations.

## What this skill does NOT do

- It does not file taxes — that's a future tax-compliance agent.
- It does not auto-post adjusting entries to external accounting software — it produces the entries; the user posts them.
- It does not produce statements directly — it invokes the statement-builders.
- It does not give strategic interpretation of the results — that's `cfo-founder` after the close package is published.
