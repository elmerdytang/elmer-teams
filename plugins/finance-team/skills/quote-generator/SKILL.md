---
name: quote-generator
description: Builds professional, margin-aware client quotes for the current brand. Use this skill whenever a client needs a price, a proposal needs to be drafted, or a job needs to be quoted. Trigger for phrases like "quote this job", "how much should I charge this client", "draft a proposal", "make a quotation", "price this out for me", "client is asking for a quote", "RFQ response", or any time a number needs to go in front of a client. Always calls brand-context-loader first, and uses cost-tracker and pricing-calculator data as the basis — never quotes from gut feel.
---

# Quote Generator

Produces clean, professional, margin-protected quotes ready to send to clients. Every quote is built from cost data up — never from a number that felt right.

---

## Step 0: Load brand context

Call `brand-context-loader` first. Extract:
- **Currency** — from `brand.md → Pricing Rules → Currency`
- **Tax rate** — from `brand.md → Pricing Rules → Tax rate` (e.g., VAT 12%, sales tax 7%, none)
- **Business unit** — if >1, ask which unit this quote is for
- **Rush / onsite premium percentages** — from `brand.md → Pricing Rules`
- **Payment methods** — from `brand.md → Channels` or `brand.md → Finance` (e.g., bank transfer, local payment apps, Stripe)
- **Brand legal name** — for the "Prepared by" line at the bottom

---

## Step 1: Intake

Collect:
1. **Client name / type** — specific client, or segment (corporate, individual, B2B)
2. **Job description** — what exactly is being ordered
3. **Quantity** — units, pieces, events, seats
4. **Special requirements** — rush, onsite, custom design, delivery, integrations
5. **Cost data** — from cost-tracker or provided directly

If cost data is missing, run cost-tracker first.

---

## Step 2: Quote Calculation (Internal — Never Shown to Client)

Before generating the client-facing quote, compute internally:

```
INTERNAL PRICING WORKSHEET
────────────────────────────────────────
Brand: {{brand.name}} [ / {{business_unit}} ]
Job: [description]
Quantity: ___

Cost Breakdown:
  [Cost line 1]:            {{currency}} _____
  [Cost line 2]:            {{currency}} _____
  [Cost line 3]:            {{currency}} _____
  [Cost line 4]:            {{currency}} _____
  [Cost line 5]:            {{currency}} _____
  ─────────────────────────
  Total Cost:               {{currency}} _____

Target Margin:              ___%  (from brand.md or industry default)
Recommended Price:          {{currency}} _____
Gross Profit:               {{currency}} _____
Floor Price (MVP):          {{currency}} _____

Rush Premium (if applicable):   +__% = {{currency}} _____
Onsite Premium (if applicable): +__% = {{currency}} _____
────────────────────────────────────────
```

This worksheet is shown to the user — not the client.

---

## Step 3: Client-Facing Quote

Generate a clean quote the user can send directly:

```
════════════════════════════════════════
QUOTATION
════════════════════════════════════════
Date:           [Date]
Valid Until:    [Date + brand.md default, 7 days if unset]
Prepared for:   [Client Name / Company]
Reference #:    QT-[YYYYMMDD]-[###]

SCOPE OF WORK
[Clear description of what is being delivered]

LINE ITEMS
─────────────────────────────────────────────────────
Item                          Qty    Unit Price    Total
─────────────────────────────────────────────────────
[Item 1]                      ___    {{currency}} ______    {{currency}} ______
[Item 2]                      ___    {{currency}} ______    {{currency}} ______
[Rush / Onsite fee]            —     {{currency}} ______    {{currency}} ______
─────────────────────────────────────────────────────
                             SUBTOTAL:              {{currency}} ______
                             {{tax_name}} ({{tax_rate}}): {{currency}} ______
                             TOTAL:                 {{currency}} ______

TERMS & CONDITIONS
• [Downpayment terms from brand.md, default: 50% upon order confirmation]
• Balance due upon completion / delivery
• Quoted price is valid for [validity period]
• Revisions beyond [X] rounds billed separately
• Delivery: [X] working days from confirmed order + deposit

PAYMENT
• [Payment methods from brand.md]

Prepared by: {{brand.legal_name}}
════════════════════════════════════════
```

If the brand has no tax (`tax_rate: none` in brand.md), omit the tax line.

---

## Step 4: Industry-Typed Quote Variants

Apply the appropriate template based on the brand's industry type (from `brand.md`):

### Custom job-based production
- Include material type, production area / spec, quantity
- Flag if custom design is included or extra
- State proof approval step before production
- Include revision rounds count

### Live / onsite services
- Include setup fee, travel / transport, number of hours, units covered
- State what happens for units beyond the included count (per-unit rate)
- Include cancellation clause (deposit non-refundable within X days of event)
- State event insurance coverage, if any

### B2B service onboarding
- Break into phases: discovery / setup / training / go-live / handover
- State what's included in the one-time fee vs. ongoing support
- Include monthly retainer line if the brand offers ongoing service

### SaaS / recurring retainer
- Quote per tier (Starter / Standard / Plus) with what each includes
- State contract term (monthly / annual)
- Include onboarding fee separately, if applicable
- State fair-use limits and what triggers overage charges

### Equipment leasing / rental
- Show monthly lease rate, lease term, total cost over term
- Show buyout price at end of term
- Compare to outright purchase cost so client sees the value
- State maintenance responsibility (lessor vs. lessee) and insurance requirement

### Specialized freelancing / consulting
- Break into phases: discovery, build, testing, handover
- State scope in specific deliverables (not hours)
- State revision rounds included
- Monthly retainer option shown alongside project price
- Include tool / license costs and who pays for them

### Commodity services
- Price per unit + minimum order
- Volume discount tiers if applicable
- Subscription / loyalty option if the brand offers it

---

## Step 5: Quote Flags

Before finalizing, flag any issues:

```
⚠️  QUOTE FLAGS
────────────────────────────────────────
Margin Warning: This quote is at ___% GM — below brand's ___% target.
  → Consider raising price to {{currency}} _____ to hit target.

Rush Job: Turnaround is X days — confirm capacity first.

No Design Included: Client may assume design is included — clarify in scope.

Escalation Required: [reason per brand.md escalation rules]
────────────────────────────────────────
```

---

## Behavior Rules

- **Internal worksheet always shown to user first.** Never send a quote without knowing the margin behind it.
- **Quote reference numbers always included.** Makes follow-up and tracking easy.
- **Validity defaults to 7 days** unless `brand.md` overrides. Cost basis can shift — don't leave quotes open-ended.
- **Downpayment terms come from brand.md.** Default 50% if unspecified — non-negotiable unless the user overrides.
- **Tax inclusion / exclusion clearly stated.** Never leave this ambiguous. If `brand.md` says no tax, omit the line entirely.
- **Flag below-margin quotes.** Don't refuse to generate them — but always flag the margin issue before the user sends it.
- **Respect escalation rules.** If `brand.md → Escalation rules` requires owner approval for this quote size, flag it before sending.
