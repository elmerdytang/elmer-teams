---
name: variance-report-builder
description: Produces line-by-line variance analysis comparing any financial statement (P&L, Balance Sheet, Cash Flow) against any comparison basis — prior month, prior year, year-to-date vs prior YTD, actuals vs budget, or any custom period. Surfaces the largest drivers of change and optionally drills down to transaction-level root causes. Use this skill whenever the user asks "what changed", "why is X up/down", "compare this month to last month", "MoM/YoY breakdown", "variance against budget", "where did the savings come from", "why did expenses spike". Trigger phrases include "variance report", "MoM analysis", "YoY comparison", "budget vs actual", "what's driving the change", "why is the number different". Always calls brand-context-loader first, then the relevant statement-builder skill for both periods being compared.
---

# Variance Report Builder

Universal variance tool. Works on any financial statement (P&L, BS, CFS) for any comparison (MoM, YoY, vs budget, vs forecast, custom). Surfaces the lines that moved the most, ranks drivers, and optionally drills into transaction-level root causes.

The point of a variance report is to answer "why did the number change?" — not just to show that it did. The output prioritizes interpretability over exhaustiveness.

---

## Step 0: Load brand context

Call `brand-context-loader` first. Extract: brand name, currency, fiscal year, business units, escalation rules (especially metric-based thresholds).

If the user wants budget variance, also extract `brand.md → Finance → Budget location`. If missing, ask:

> "I don't have a budget reference for this brand. Either point me to a budget file (CSV or Sheet with the same line structure as the P&L), or tell me to skip budget and do period-over-period only."

---

## Step 1: Identify the comparison

Comparisons fall into one of four shapes:

| Shape | Example | What's needed |
|---|---|---|
| Period-over-period | "October 2026 vs September 2026" | Two statements for two periods |
| Year-over-year | "October 2026 vs October 2025" | Two statements, same calendar slot, different years |
| Year-to-date | "YTD October 2026 vs YTD October 2025" | Two cumulative statements |
| Actuals vs budget | "October 2026 actuals vs October 2026 budget" | One statement + one budget file |

Confirm the comparison back to the user in one line. Multiple comparisons (e.g. show both MoM and YoY) are valid — produce them as side-by-side columns.

---

## Step 2: Generate the underlying statement(s)

Call the appropriate statement-builder for each side of the comparison:

- For P&L variance — call `pnl-statement-builder` for both periods
- For BS variance — call `balance-sheet-builder` for both snapshot dates
- For CFS variance — call `cashflow-statement-builder` for both periods

If any statement-builder reports an error or reconciliation failure, stop. A variance report on broken statements is misleading.

For budget variance, parse the budget file into the same line structure as the actuals statement. Match line items by account_code (preferred) or by account_name (fallback, with a warning if mappings are ambiguous).

---

## Step 3: Compute line-by-line variances

For every line item:

```
$ Variance     = Current − Comparison
% Variance     = (Current − Comparison) / |Comparison| × 100   (skip if Comparison = 0; show "n/a")
% of Total Δ   = $ Variance for line / Σ |$ Variance| across all lines × 100
```

**% of Total Δ** is the discriminator that separates small percentage swings on small numbers (noise) from material drivers (signal). Sort by it descending to find the top drivers.

---

## Step 4: Classify the variance direction

For each line, label the variance as **Favorable** (F) or **Unfavorable** (U) from the brand's perspective:

| Account Type | Increase (vs comparison) | Decrease |
|---|---|---|
| Revenue | F | U |
| COGS, OpEx, Other Expense | U | F |
| Asset (Cash, AR, Inventory) | F | U |
| Liability (AP, Loans) | U | F |
| Equity, Retained Earnings | F | U |

For budget variance, an Actual exceeding Budget on Revenue is F; on Expense is U. Same logic, different anchor.

---

## Step 5: Identify the top drivers

Surface the top **3–5 drivers** that explain the bulk of the variance. Cumulative threshold: include lines until **80% of total |$ variance|** is covered, capped at 5 lines.

For each driver, optionally drill down to root cause by querying `transaction-ledger-reader`:

- Filter to that account_code
- Sum by category, vendor (from memo), or business_unit
- Surface the largest 3 individual transactions

Drill-down is on by default for unfavorable variances exceeding the brand's escalation threshold (`brand.md → Escalation rules → Hard limits`); off by default for favorable. User can toggle.

---

## Step 6: Format the output

```
{{brand.name}} — Variance Report
Statement: {{P&L | Balance Sheet | Cash Flow}}
Compare:   {{period_a}} vs {{period_b}}
Currency:  {{currency}}
══════════════════════════════════════════════════════════════════════
                            {{period_a}}   {{period_b}}    Δ$       Δ%      F/U
──────────────────────────────────────────────────────────────────────
{{Line 1}}                  {{cur}} __    {{cur}} __    {{__}}    __%    F/U
{{Line 2}}                  {{cur}} __    {{cur}} __    {{__}}    __%    F/U
...
══════════════════════════════════════════════════════════════════════

TOP DRIVERS (explain {{___}}% of total variance)
  1. {{Line}}  {{Δ$}} ({{Δ%}}, {{F/U}})
     Root cause: {{category / vendor / individual transaction}}
     Drill-down: {{top 3 transactions if drill-down on}}
  2. {{Line}}  {{Δ$}} ({{Δ%}}, {{F/U}})
     Root cause: {{...}}
  3. {{Line}}  {{Δ$}} ({{Δ%}}, {{F/U}})
     Root cause: {{...}}

ESCALATION FLAGS
  - {{Any line crossing brand.md escalation thresholds}}
  - Examples: gross margin floor breached, expense category exceeded budget by >X%

BOTTOM LINE
  {{One sentence: "Operating income fell from X to Y, primarily because Z."}}
```

---

## Step 7: Multi-comparison output

If the user asked for multiple comparisons (e.g. MoM and YoY together), use side-by-side columns rather than multiple reports. Format:

```
                            Current   Prior Mo.   Δ MoM    Prior Yr.   Δ YoY
{{Line 1}}                  {{__}}     {{__}}      __%      {{__}}      __%
{{Line 2}}                  {{__}}     {{__}}      __%      {{__}}      __%
```

Top drivers are computed and shown for each comparison separately.

---

## Behavior rules

- **Sort by absolute $ variance**, not %. A 50% swing on a tiny line is noise; a 5% swing on the biggest line is the real story.
- **Skip lines with no movement.** Don't bury signal in zeroes. (Show them only if explicitly requested, e.g. "show me everything".)
- **Drill down on demand, not by default for routine comparisons.** Drill-down adds tokens; only worth it when a driver needs explanation.
- **Be honest about budget mapping.** If the budget file uses different line names than the actuals, surface the mapping and flag any unmatched lines.
- **Variance is interpretation.** F/U classification depends on convention; always state which convention is used (typically the brand-perspective one in the table above).
- **Always include an ESCALATION FLAGS section**, even if empty. The user should be able to scan to that section and see "no flags" at a glance.

## What this skill does NOT do

- It does not generate underlying statements — it calls the statement-builders.
- It does not forecast — variance is backward-looking.
- It does not interpret strategy ("we should cut marketing because it's overspent") — that's `cfo-founder`. This skill surfaces the data; CFO advises on the response.
- It does not produce graphs or charts — text/table output only. Charts are out of scope.
