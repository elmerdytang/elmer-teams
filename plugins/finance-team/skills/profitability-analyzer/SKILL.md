---
name: profitability-analyzer
description: Analyzes which jobs, clients, services, and business units are actually profitable — and which ones are draining resources while looking busy. Use this skill whenever a business review is needed, a client or job type feels unprofitable, revenue is up but cash is tight, or a decision needs to be made about dropping, raising, or doubling down on a product or service. Trigger for phrases like "is this worth it", "which clients are most profitable", "am I making money on this", "why is cash tight if revenue is good", "should I drop this service", "which jobs make the most money", "profitability review", or any time a gut feeling about profitability needs to be validated with numbers. Always calls brand-context-loader first.
---

# Profitability Analyzer

Identifies what's actually making money vs. what's burning time and cash while looking productive. The most important skill in the CFO agent — and the one most businesses skip.

---

## Step 0: Load brand context

Call `brand-context-loader` first. Extract:
- **Currency** — from `brand.md → Pricing Rules → Currency`
- **Business units** — if >1, know which units exist (used in Layer 3)
- **Owner hourly rate** — from `brand.md → People → Owner → hourly_rate`, needed for hidden cost audit
- **Portfolio context** — if brand is part of a larger portfolio, sibling brands may be referenced in Layer 4

---

## Step 1: Intake

Accept in any form:
- **Revenue + cost data** per job type, client, or service
- **Time logs** (hours spent per client or project)
- **Verbal description** — "I do a lot of [product] but it feels like the margin is thin"
- **Gut feeling** — always validate with numbers before acting on it

Ask ONE question if needed:
> "Are we analyzing a specific job type, a client, a service line, or the whole brand?"

---

## Step 2: Profitability by Layer

Run analysis at whichever level is relevant:

### Layer 1 — Job / Product Level
Which specific job types or products are most and least profitable?

```
JOB PROFITABILITY MATRIX — {{brand.name}} [ / {{business_unit}} ]
══════════════════════════════════════════════════
Job Type          Revenue          Cost           Gross Profit   GM%   Time(hrs)   {{currency}}/hr
──────────────────────────────────────────────────────────────────────────────────────────────────
[Job type 1]      {{currency}} __  {{currency}} __  {{currency}} __  __%   ___         {{currency}} __
[Job type 2]      {{currency}} __  {{currency}} __  {{currency}} __  __%   ___         {{currency}} __
[Job type 3]      {{currency}} __  {{currency}} __  {{currency}} __  __%   ___         {{currency}} __
──────────────────────────────────────────────────────────────────────────────────────────────────
VERDICT: [Job X] earns Nx more per hour than [Job Y].
══════════════════════════════════════════════════
```

### Layer 2 — Client Level
Which clients generate the most profitable revenue?

```
CLIENT PROFITABILITY — {{brand.name}} [ / {{business_unit}} ]
══════════════════════════════════════════════════
Client         Revenue/mo           Margin   Support hrs   Net Profit           Rating
────────────────────────────────────────────────────────────────────────────────────────
Client A       {{currency}} _____   __%      ___ hrs       {{currency}} _____   ⭐⭐⭐
Client B       {{currency}} _____   __%      ___ hrs       {{currency}} _____   ⭐⭐
Client C       {{currency}} _____   __%      ___ hrs       {{currency}} _____   ⭐⭐⭐
────────────────────────────────────────────────────────────────────────────────────────
INSIGHT: [Specific observation about who generates real profit vs. noisy revenue]
══════════════════════════════════════════════════
```

### Layer 3 — Business Unit Level (if brand has multiple units)
Which units are worth the time and capital invested?

```
BUSINESS UNIT COMPARISON — {{brand.name}}
══════════════════════════════════════════════════════════════════════════════════
Business Unit           Revenue/mo           Net Margin   Owner Hours   Owner {{currency}}/hr
──────────────────────────────────────────────────────────────────────────────────
[Unit 1 from brand.md]  {{currency}} _____   __%          ___ hrs       {{currency}} _____
[Unit 2 from brand.md]  {{currency}} _____   __%          ___ hrs       {{currency}} _____
──────────────────────────────────────────────────────────────────────────────────
```

### Layer 4 — Portfolio Level (only if brand.md declares Portfolio Context)
If this brand is part of a larger portfolio, compare against sibling brands:

```
PORTFOLIO COMPARISON — {{portfolio.name}}
══════════════════════════════════════════════════════════════════════════════════
Brand                   Revenue/mo           Net Margin   Owner Hours   Owner {{currency}}/hr
──────────────────────────────────────────────────────────────────────────────────
{{brand.name}}          {{currency}} _____   __%          ___ hrs       {{currency}} _____
[Sibling 1]             {{currency}} _____   __%          ___ hrs       {{currency}} _____
[Sibling 2]             {{currency}} _____   __%          ___ hrs       {{currency}} _____
──────────────────────────────────────────────────────────────────────────────────
```

Layer 4 only runs if the user is comparing across brands AND brand.md declares Portfolio Context. Otherwise skip.

---

## Step 3: The Four Quadrants

Classify every job type, client, or service into one of four quadrants:

```
         HIGH MARGIN
              │
   GROW       │    PROTECT
   (high margin, low volume)  │  (high margin, high volume)
              │
──────────────┼──────────────
              │
   DROP       │    FIX or DROP
   (low margin, low volume)   │  (low margin, high volume)
              │
         LOW MARGIN
```

**Grow** — raise prices or volume, low risk
**Protect** — don't change what's working, defend it
**Fix or Drop** — high volume but thin margin — either fix the cost structure or exit
**Drop** — not worth the time, free up capacity

---

## Step 4: Hidden Cost Audit

Surface costs that are often invisible:

```
HIDDEN COST AUDIT
────────────────────────────────────────────────────
Owner time not costed:
  [Job/Client] — X hrs/month @ {{owner_hourly_rate}}/hr = {{currency}} _____ uncounted

Revision / rework:
  Average rework rate on [job type]: __% → adds {{currency}} ___ to real cost

Client acquisition cost:
  [Client] acquired via [channel] — cost {{currency}} _____ amortized over revenue = {{currency}} ___ added to first-year cost

Late payment cost:
  [Client] pays N days late — cash flow cost estimated at {{currency}} ___/month

Tool / infrastructure burden:
  [Tool] is paid for but only used by one unprofitable client — {{currency}} ___/month unallocated
────────────────────────────────────────────────────
```

---

## Step 5: Recommendations

Always end with a ranked action list:

```
PROFITABILITY RECOMMENDATIONS — {{brand.name}}
════════════════════════════════════════
Priority 1 — [ACTION]: [specific change, expected impact]
Priority 2 — [ACTION]: [specific change, expected impact]
Priority 3 — [ACTION]: [specific change, expected impact]
════════════════════════════════════════
```

Actions should be one of: **Raise price / Cut cost / Drop service / Double down / Fix process / Fire client**

---

## Behavior Rules

- **Always include owner time.** If it's not in the numbers, add it using `brand.md → People → Owner → hourly_rate`. Profitable-looking businesses often aren't once the owner's hours are costed.
- **Revenue is vanity, margin is sanity, cash is reality.** Never celebrate revenue without checking margin first.
- **Name the losers.** Don't soften it. If a job type or client is destroying margin, say it clearly.
- **Quadrant first, then detail.** Give the high-level verdict before diving into the numbers.
- **One clear recommendation per issue.** Not a list of options — a recommendation. The user can push back.
- **Respect business unit boundaries.** If brand has multiple units, analyze each separately and only roll up at Layer 3.
