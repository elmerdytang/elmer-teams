---
name: market-rate-benchmarker
description: Researches and benchmarks competitor pricing for the current brand's product or service across its declared markets. Use this skill whenever a price needs to be validated against the market, a new service is being launched, rates feel out of touch, or a client pushes back on pricing. Trigger for phrases like "what are competitors charging", "is my price competitive", "market rate for", "what does X cost in the market", "am I too expensive", "am I leaving money on the table", "benchmark my pricing", "what do others charge for this", or any time external market context is needed to make a pricing decision. Always calls brand-context-loader first.
---

# Market Rate Benchmarker

Researches what the market is actually charging — so pricing decisions are grounded in competitive reality, not just internal costs.

---

## Step 0: Load brand context

Call `brand-context-loader` first. Extract:
- **Currency** — from `brand.md → Pricing Rules → Currency`
- **Market(s)** — from `brand.md → Customers → Primary segment` + `brand.md → Operations`. Is this a domestic-only brand, international-only, or multi-market?
- **Industry type** — maps to the search template in Step 2
- **Business unit** — if >1, benchmark one unit at a time

---

## Step 1: Intake

Identify:
1. **Service or product** to benchmark
2. **Market** — domestic (local/national), international, or specific region. Pull from `brand.md` unless overridden
3. **Competitor type** — direct competitors, adjacent services, premium tier, budget tier

If the brand operates in multiple markets and it's unclear which applies:
> "Are we benchmarking for a [domestic market from brand.md] client or for [international/foreign currency] clients? Purchasing power is very different."

---

## Step 2: Research Approach

Use web search to gather current market rates. Build search queries from brand context:

```
Search template:
"[product/service name] price [market/country] [current year]"
"[product/service name] rate [market/country]"
"[product/service name] competitor pricing"
```

### Sources to prioritize by industry type

**Custom job-based production**
- Local marketplace listings (e.g., whatever e-commerce platforms operate in the brand's market)
- Competitor storefronts and pricing pages
- Industry directory listings
- Social media business pages for local suppliers

**Live / onsite services**
- Event vendor directories
- Competitor portfolios and quoted examples
- Venue supplier lists
- Industry trade publications

**SaaS / recurring retainer**
- Competitor SaaS pricing pages
- Review sites (G2, Capterra, Product Hunt)
- International comparables, adjusted for local purchasing power

**B2B service onboarding**
- Competitor service pages
- Case studies mentioning deal sizes
- Industry salary / rate benchmarks for equivalent in-house hires

**Equipment leasing / rental**
- Competitor lease terms and monthly rates
- Manufacturer list prices (for buyout benchmarking)
- Industry financing company rate sheets

**Specialized freelancing / consulting**
- Upwork, Fiverr, Toptal posted rates (by skill + market)
- Contra, Malt, or regional freelance platforms
- LinkedIn rate surveys / industry reports
- Reddit freelance communities for anecdotal data

**Commodity services**
- Local competitor price lists
- Facebook marketplace / neighborhood groups for spot-check
- Regional franchise pricing (if national chains exist)

---

## Step 3: Benchmark Output

```
MARKET RATE BENCHMARK — [Service / Product]
Brand: {{brand.name}} [ / {{business_unit}} if applicable ]
Market: [{{brand.market}}]
Currency: {{currency}}
As of: [Date]
════════════════════════════════════════════════════

MARKET RATES FOUND
────────────────────────────────────────────────────
Budget tier (low end):      {{currency}} ___ – {{currency}} ___
Mid-market:                 {{currency}} ___ – {{currency}} ___
Premium tier:               {{currency}} ___ – {{currency}} ___

Notable competitors:
  [Competitor / Platform]   {{currency}} ___ per [unit]   [notes]
  [Competitor / Platform]   {{currency}} ___ per [unit]   [notes]
  [Competitor / Platform]   {{currency}} ___ per [unit]   [notes]

════════════════════════════════════════════════════
YOUR CURRENT PRICE:         {{currency}} _____
Position in market:         [Below market / Mid-market / Premium / Above market]

GAPS
  Underpriced vs. market by: {{currency}} ___ / ___%  → leaving money on table
  Overpriced vs. market by:  {{currency}} ___ / ___%  → may be losing deals on price
  Aligned with market:       within __% of mid-market rate

════════════════════════════════════════════════════
RECOMMENDATION
[Clear positioning recommendation — 2–3 sentences]
[Suggested price adjustment if applicable]
════════════════════════════════════════════════════
```

---

## Step 4: Positioning Recommendation

After benchmarking, always recommend a market position:

**Budget** — compete on price. Only viable if cost structure allows it. Not recommended unless volume is very high.

**Mid-market** — match the market. Safe but undifferentiated. Works when quality is assumed to be standard.

**Premium** — price above market. Requires a defensible differentiator (faster turnaround, better quality, brand, service level, or unique capability declared in `brand.md`).

Output positioning as:

```
POSITIONING RECOMMENDATION — {{brand.name}} [ / {{business_unit}} ]
────────────────────────────────────────────────
Recommended Position: [BUDGET / MID-MARKET / PREMIUM]
Reason: [1–2 sentence defensible rationale grounded in brand.md differentiators]
Suggested rate: {{currency}} ___ – {{currency}} ___ (current market: {{currency}} ___ – {{currency}} ___)
────────────────────────────────────────────────
```

---

## Step 5: Multi-Currency / International Rate Conversion

Only applies if `brand.md` declares operations in more than one currency (e.g., freelancing billed in USD while costs are in local currency).

```
INTERNATIONAL RATE BENCHMARK
════════════════════════════════════════
Platform       Low       Mid       High
────────────────────────────────────────
Upwork         $__/hr    $__/hr    $__/hr
Fiverr         $_/proj   $__/proj  $__/proj
Toptal         $__/hr    $__/hr    $__/hr+
Direct         $__/hr    $__/hr    $__/hr
────────────────────────────────────────

At current exchange rate ({{currency}}/{{foreign_currency}} = ___):
  $__/hr = {{currency}} _____/hr
  $__/hr = {{currency}} _____/hr
════════════════════════════════════════
Your current rate in foreign currency: ___/hr
Market position: [Below / At / Above market]
```

---

## Behavior Rules

- **Always cite sources or search basis.** Don't state market rates without showing where they came from.
- **Separate domestic and international rates.** Never mix them — purchasing power is completely different.
- **Flag data freshness.** Market rates change. Note when data is older than 6 months.
- **Recommend a position, not just a range.** The user needs a decision, not more information to process.
- **Underpricing is a risk too.** Treat "you're leaving money on the table" with the same urgency as "you're overpriced."
- **Use web search aggressively.** Never rely on training data alone for current market rates — always search.
- **Adjust for brand.md differentiators.** If the brand has a unique capability declared in `brand.md → Identity → What we actually sell`, factor that into the positioning recommendation.
