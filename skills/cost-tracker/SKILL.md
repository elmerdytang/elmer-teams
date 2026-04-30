---
name: cost-tracker
description: Captures, organizes, and maintains a running cost structure for the current brand. Use this skill whenever costs are mentioned, a new expense is introduced, overhead needs to be updated, or a cost structure needs to be built from scratch. Trigger for phrases like "how much does it cost to run", "what are my fixed costs", "add this expense", "what's my overhead", "cost per job", "cost per machine hour", "monthly burn", or any time a business decision requires knowing what things actually cost. Also trigger automatically before running pricing-calculator or profitability-analyzer — you cannot price correctly without accurate costs. Always calls brand-context-loader first.
---

# Cost Tracker

Builds and maintains accurate cost structures for the current brand. This is the foundation skill — nothing financial works correctly without it.

---

## Step 0: Load brand context

Call `brand-context-loader` first. Extract:
- **Currency** — from `brand.md → Pricing Rules → Currency`
- **Business units** — if the brand has more than one, ask which unit this cost applies to before proceeding
- **Industry type** — inferred from `brand.md → Identity → What we actually sell` (matches one of the 7 types in Step 4 below)

If any of these are missing or `_TBD_`, ask the user to fill them in before continuing.

---

## Step 1: Intake

Accept costs in any form:
- **Verbal** — "I pay [amount]/month rent, [amount] electricity"
- **List** — paste a list of expenses
- **File** — uploaded spreadsheet or receipt summary
- **Partial** — fill what's known, flag what's missing

If the brand has multiple business units and unit isn't specified, ask:
> "Which business unit is this cost for?"

Then proceed.

---

## Step 2: Cost Classification

Classify every cost into one of four buckets:

```
FIXED COSTS — same every month regardless of volume
  Examples: rent, salaries, software subscriptions, loan amortization, insurance

VARIABLE COSTS — change based on output or jobs
  Examples: materials, consumables, packaging, shipping, commission

SEMI-FIXED COSTS — fixed in blocks, scale at thresholds
  Examples: additional staff when volume hits X, second machine when capacity maxes

ONE-TIME COSTS — capital expenditure or setup costs
  Examples: machine purchase, software setup, leasehold improvements
```

---

## Step 3: Cost Structure Output

After capturing costs, output a structured breakdown. Use the currency declared in `brand.md`:

```
COST STRUCTURE — {{brand.name}} [ / {{business_unit}} if applicable ]
As of: [Date]
Currency: {{currency}}
════════════════════════════════════════

FIXED COSTS (Monthly)
  Rent / Space              {{currency}} __,___
  Staff / Labor             {{currency}} __,___
  Software & Subscriptions  {{currency}} __,___
  Loan / Amortization       {{currency}} __,___
  Utilities (base)          {{currency}} __,___
  ─────────────────────────────────
  Total Fixed               {{currency}} __,___

VARIABLE COSTS (Per Job / Per Unit)
  Materials                 {{currency}} ___
  Consumables               {{currency}} ___
  Packaging                 {{currency}} ___
  Shipping / Delivery       {{currency}} ___
  Commission                {{currency}} ___
  ─────────────────────────────────
  Total Variable/unit       {{currency}} ___

ONE-TIME / CAPEX
  [Item]                    {{currency}} __,___
  Monthly amortization      {{currency}} __,___ (over X months)

════════════════════════════════════════
DERIVED METRICS
  Monthly Fixed Burn:       {{currency}} __,___
  Cost Per Job (at X jobs): {{currency}} ___
  Cost Per Machine Hour:    {{currency}} ___
  Break-Even Jobs/Month:    ___
════════════════════════════════════════
```

---

## Step 4: Industry-Typed Cost Drivers

Based on the brand's industry type (from `brand.md`), surface the relevant cost drivers. Ask about each one explicitly — they're the most commonly missed costs for that industry.

### Custom job-based production (laser, CNC, print-on-demand, bespoke manufacturing)
- Machine depreciation (acquisition cost ÷ useful life in months)
- Consumables: replacement parts, lens, tool wear, tube life
- Material cost per substrate type
- Tool maintenance schedule (preventive + reactive)
- Reject / scrap rate (% of materials wasted)

### Live / onsite services (event engraving, pop-up catering, mobile services)
- Transport cost per event (vehicle, fuel, toll)
- Setup / teardown time (labor hours)
- On-site infrastructure (generator, tent, table, extension cords)
- Per-event supplies (gloves, cleaning, swag)
- Insurance per event (if applicable)

### SaaS / recurring retainer
- Hosting and infrastructure (cloud, CDN, monitoring)
- Software subscriptions the service depends on
- Developer time per feature (even owner-time — cost it)
- Support time per client per month
- Onboarding cost per new client (time + materials)
- Churn replacement cost (CAC divided across retention)

### B2B service onboarding (implementation + handoff)
- Implementation hours (scoping, setup, training)
- Onboarding materials (docs, templates, training videos)
- Client success / support time in first N months
- Tools / licenses activated per client

### Equipment leasing / rental
- Acquisition cost per unit + useful life assumption
- Monthly depreciation
- Maintenance reserve (% of acquisition cost per year)
- Insurance (if applicable)
- Loss / damage provision
- Net cost per unit per month = basis for minimum lease rate

### Specialized freelancing / consulting
- Tool subscriptions (platform, SaaS, licenses)
- Time per project (hours × target hourly rate)
- Revision cycles (add buffer, default 20%)
- Platform fees (Upwork, Fiverr, Stripe)
- Currency conversion losses (if paid in foreign currency)

### Commodity services (laundry, utilities, per-kilo / per-unit)
- Utilities per cycle (water, electricity, gas)
- Consumables per unit (detergent, softener, packaging)
- Labor cost per shift
- Equipment amortization per cycle
- Overhead share (rent, management) per unit sold

---

## Step 5: Flag Missing Costs

If any standard cost is missing, flag it:

```
⚠️  MISSING DATA
────────────────────────────────────────
The following costs are unset and may affect accuracy:
  - [Cost category] for [business unit / industry type]
  - [Cost category]
  - [Cost category]

These should be added before running pricing or profitability analysis.
────────────────────────────────────────
```

---

## Behavior Rules

- **Always cost in the brand's declared currency.** If the brand transacts in multiple currencies (e.g., domestic + USD for international freelancing), flag each cost with its currency and consolidate at the end using the current exchange rate declared in `brand.md`.
- **Cost the owner's own time.** If the owner is doing the work themselves, assign an hourly rate (read from `brand.md → People → Owner → hourly_rate` if declared, else ask). Invisible labor is the most dangerous blind spot in owner-operated businesses.
- **Depreciate capital equipment.** Never treat a machine purchase as a one-time loss — spread it over useful life.
- **Flag assumptions.** If a cost is estimated, mark it clearly so it gets updated with real data.
- **Update, don't replace.** When costs change, note the old value and the new one with a date.
- **Respect business-unit boundaries.** If the brand has multiple units, keep cost structures separate — don't average across units.
