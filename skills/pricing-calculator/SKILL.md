---
name: pricing-calculator
description: Computes prices, markups, gross margins, break-even volumes, and minimum viable prices for any product or service. Use this skill whenever a price needs to be set, validated, or defended. Trigger for phrases like "what should I charge", "is this price right", "what's my margin on this", "how many jobs to break even", "what's the minimum I can charge", "price this job for me", "should I raise my rates", or any time a quote is being built or a pricing decision is being made. Always run brand-context-loader first, and cost-tracker first if cost data is not already in context — pricing without costs is guesswork.
---

# Pricing Calculator

Computes defensible, margin-aware prices for the current brand. Never prices from gut feel — always from costs up.

---

## Step 0: Load brand context

Call `brand-context-loader` first. Extract:
- **Currency** — from `brand.md → Pricing Rules → Currency`
- **Target gross margin** — from `brand.md → Pricing Rules → Target gross margin` (override default below if set)
- **Minimum gross margin (floor)** — from `brand.md → Pricing Rules → Minimum gross margin`
- **Business units** — if >1, ask which unit this price is for
- **Industry type** — inferred from `brand.md → Identity`, maps to Step 4 logic

---

## Step 1: Intake

Need three inputs to price anything:
1. **Cost basis** — from cost-tracker output or pasted directly
2. **Target margin** — from `brand.md` if declared, or ask the user, or use the industry default table below
3. **Context** — what is being priced (job, product, service, subscription)

If cost data is missing, trigger cost-tracker first.

### Default margin targets by industry type

If `brand.md` does not declare a target margin, use these as a starting point:

| Industry type                             | Min GM | Target GM |
|-------------------------------------------|--------|-----------|
| Custom job-based production               |  45%   |    60%    |
| Live / onsite services                    |  55%   |    70%    |
| B2B service onboarding (one-time)         |  50%   |    65%    |
| SaaS / recurring retainer                 |  70%   |    80%    |
| Equipment leasing / rental                |  40%   |    55%    |
| Specialized freelancing / consulting      |  65%   |    80%    |
| Commodity services                        |  35%   |    50%    |

Override these if the brand's `brand.md` provides different targets, or if the user provides a different target for this specific price.

---

## Step 2: Core Pricing Formulas

### Markup → Price
```
Selling Price = Cost ÷ (1 - Target Gross Margin)

Example: Cost = {{currency}} 500, Target GM = 60%
Price = 500 ÷ (1 - 0.60) = {{currency}} 1,250
```

### Margin Check (given a price)
```
Gross Margin = (Price - Cost) ÷ Price × 100

Example: Price = {{currency}} 1,200, Cost = {{currency}} 500
GM = (1,200 - 500) ÷ 1,200 × 100 = 58.3%
```

### Minimum Viable Price
```
MVP = Total Variable Cost per Unit + (Monthly Fixed Cost ÷ Minimum Monthly Volume)

This is the floor — below this, you lose money on every sale.
```

### Break-Even Volume
```
Break-Even = Monthly Fixed Costs ÷ (Price - Variable Cost per Unit)

The number of jobs/units you must sell just to cover fixed costs.
```

### Hourly Rate (freelancing / time-based services)
```
Minimum Hourly Rate = (Monthly Income Target + Monthly Expenses) ÷ Billable Hours

Billable Hours = Working days × hours per day × utilization rate (typically 70%)
```

---

## Step 3: Pricing Output

```
PRICING ANALYSIS — [Job / Product / Service Name]
Brand: {{brand.name}} [ / {{business_unit}} if applicable ]
Currency: {{currency}}
════════════════════════════════════════════════════

INPUT
  Cost per unit / job:          {{currency}} _____
  Monthly fixed cost share:     {{currency}} _____
  Total cost basis:             {{currency}} _____
  Target gross margin:          ___%

OUTPUT
  Minimum viable price:         {{currency}} _____   (break-even — do not go below)
  Recommended price:            {{currency}} _____   (at target margin)
  Gross margin at recommended:  ___%
  Gross profit per job:         {{currency}} _____

BREAK-EVEN
  Jobs needed per month:        ___  (at recommended price)
  Jobs needed per month:        ___  (at minimum price)

SENSITIVITY
  At {{currency}} ____:   GM = ___%   ({{currency}} ___ profit/job)
  At {{currency}} ____:   GM = ___%   ({{currency}} ___ profit/job)
  At {{currency}} ____:   GM = ___%   ({{currency}} ___ profit/job)

════════════════════════════════════════════════════
RECOMMENDATION
[Clear price recommendation with rationale — 2 sentences max]
```

---

## Step 4: Industry-Typed Pricing Logic

Based on the brand's industry type (from `brand.md`), apply the pricing patterns below. If the brand spans multiple types (e.g., a custom-production unit + a leasing unit), price each one by its relevant pattern.

### Custom job-based production
- Base price = material cost + machine time cost + labor + markup
- Machine time cost = (monthly machine depreciation + electricity) ÷ monthly hours
- Bulk discount threshold: only discount when volume covers fixed cost share first
- Never discount below minimum viable price

### Live / onsite services
- Premium over standard job price: **+30–50%** for logistics, exclusivity, setup — read brand.md for the exact premium if declared
- Minimum per-event fee covers transport + setup regardless of unit count
- RFQ for high-volume events: price per unit × volume - bulk discount (if margin holds)

### B2B service onboarding (one-time)
- Onboarding fee = hours to set up × hourly rate + any materials
- Consider whether the onboarding fee is a loss-leader to secure a recurring retainer

### SaaS / recurring retainer
- Monthly retainer = ongoing support hours × rate + infrastructure cost share
- Tier pricing: Starter / Standard / Plus — each tier priced so higher tiers have higher absolute margin, not just higher revenue
- Factor in: CAC, expected churn, LTV — the price must make LTV > 3× CAC to be sustainable

### Equipment leasing / rental
- Minimum monthly lease = (machine cost ÷ lease term) + maintenance reserve + target margin
- Buyout price = remaining book value + margin
- Sanity check: lessee's cost over full term vs. buying outright — lease must be justified

### Specialized freelancing / consulting
- Project pricing: scope hours × hourly rate + tool subscription cost share
- Retainer pricing: estimated monthly hours × rate (with 20% buffer built in)
- International pricing: if `brand.md` declares multi-currency operations, quote in client's currency at current rate
- Onboarding fee for complex integrations: justified by complexity, number of workflows, integrations required

### Commodity services
- Price per unit = (variable cost per unit) ÷ (1 - target margin)
- Minimum load pricing: floor price regardless of volume to cover fixed cycle cost

---

## Step 5: Price Increase Analysis

When asked "should I raise my prices":

```
PRICE INCREASE ANALYSIS
────────────────────────────────────────
Current price:        {{currency}} _____  (GM: __%)
Proposed price:       {{currency}} _____  (GM: __%)

Volume needed to maintain current revenue at new price:
  ___ jobs/month (vs ___ currently)

Volume you can afford to lose and still come out ahead:
  ___ jobs/month (___ % of current volume)

Verdict: [Raise / Hold / Needs more data]
Reason: [1–2 sentences]
────────────────────────────────────────
```

---

## Behavior Rules

- **Always show the minimum viable price.** The client needs to know the floor, not just the recommendation.
- **Show sensitivity.** Always include 3 price points so the trade-offs are visible.
- **Cost the owner's own time.** If they're doing the work, it has a cost. Price it accordingly.
- **No round-number pricing without math.** If {{currency}} 1,000 is the answer, show why — not just because it's a round number.
- **Flag margin compression.** If a quote is being built below target margin, say so explicitly before finalizing.
- **Respect brand.md overrides.** If `brand.md → Pricing Rules` sets specific targets, use those over the default industry table.
