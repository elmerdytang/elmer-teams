---
name: icp-persona-builder
description: Develops Ideal Customer Profiles (ICPs) and detailed buyer personas for a brand. Use whenever the user asks to build an ICP, create customer personas, define the target audience, figure out who the customer is, develop buyer profiles, segment the market, or "who are we actually selling to." Outputs a complete ICP document with firmographics, demographics, psychographics, jobs-to-be-done, buying triggers, and objections — written to be referenced by every downstream marketing skill. Always reads brand.md first and updates it on completion.
---

# ICP & Persona Builder

## Purpose

Every other marketing skill assumes the brand knows who it's selling to. Most brands don't — or they have a fuzzy picture in the founder's head that nobody else can see. This skill produces the document that fixes that.

A good ICP unlocks every downstream skill: cold emails get sharper, landing pages get specific, ad targeting gets tighter, lead magnets stop being generic, and the whole marketing engine stops wasting energy talking to the wrong people.

## When to use

Trigger on: "build our ICP," "create personas," "who is our customer," "define the target audience," "I need to figure out who we're selling to," "build a customer profile," "segment the market," "describe my ideal buyer," or any request involving foundational customer definition.

This is a **strategic, low-frequency skill.** Run once per brand at the start. Re-run when the brand pivots, enters a new market, or after gathering significant customer interview data. Not a weekly skill.

## Instructions

### Step 1 — Load brand context

Call `brand-context-loader` first. The existing `brand.md` may already have a Customers section — your job is to deepen and structure it, not start from scratch.

### Step 2 — Distinguish ICP from persona

Get this distinction right because it determines the deliverable:

- **ICP (Ideal Customer Profile)** is firmographic — the *type* of company or buyer. Industry, size, geography, revenue, structure, situation. Used for targeting and qualification.
- **Persona** is the *individual* inside that company who makes or influences the purchase. Their role, goals, pains, day-to-day, what they read, who they trust. Used for messaging and content.

Most brands need **one ICP + 1–3 personas inside it.** B2C brands skip the firmographic layer and go straight to personas. B2B brands always need both.

### Step 3 — Gather the brief

Ask in a single message:

1. **B2B, B2C, or both?** Determines whether you build an ICP layer or skip to personas.
2. **What does the brand actually sell?** Confirm from `brand.md`. The ICP must match the offering.
3. **Who are the brand's best existing customers?** Not the most recent, the *best* — most profitable, easiest to serve, most loyal. The ICP is built from the patterns in this group, not from aspiration.
4. **Who has the brand sold to that turned out to be a bad fit?** Anti-personas are as important as personas. They keep marketing focused.
5. **What customer interviews, support tickets, or sales call notes exist?** Even informal observations help. The richer the source data, the better the ICP.
6. **Are there segments the founder suspects but hasn't validated?** Useful to surface hypotheses to test.
7. **Geographic or regulatory constraints?** Some brands serve only certain regions or are limited by licensing.

### Step 4 — Build the ICP layer (B2B only)

For B2B brands, document:

- **Industry and sub-industry** — specific. "Property management" not "real estate."
- **Company size** — employees, revenue range, branch count, units managed, whatever metric matters in that industry.
- **Geography** — country, region, urban/suburban, specific cities if relevant.
- **Stage / maturity** — startup, scaling, established, enterprise. Affects budget and decision speed.
- **Tech stack or operational signals** — what tools they use, how they currently solve the problem (often badly).
- **Trigger events** — what just happened that makes them ready to buy. New funding, new leadership, expansion, regulatory change, contract renewal cycle, season.
- **Disqualifiers** — explicit "not these companies" criteria. Saves sales time.

### Step 5 — Build personas

For each persona (1–3 maximum — more than 3 means the brand is unfocused):

- **Persona name and role** — "Property Manager Patricia," "Cafe Owner Carlo." Naming them helps the team remember them.
- **Job title and seniority** — exactly what their LinkedIn says.
- **Demographics** — age range, location, income range if relevant. Skip if not relevant — don't fill in noise.
- **Day-to-day reality** — what their week actually looks like. Where they spend their time. What they're judged on.
- **Goals** — what they're trying to accomplish in their role or life. Both stated and unstated.
- **Pains** — what's frustrating, broken, or worrying right now. Specific, not abstract. "Tenants complain about empty vending corners" not "operational inefficiency."
- **Jobs-to-be-done** — what they're hiring a product like this to do. Use the JTBD framing: "When [situation], I want to [motivation], so I can [outcome]."
- **Buying triggers** — what makes them go from "interested" to "actively looking."
- **Objections** — the real reasons they don't buy. Price, trust, timing, complexity, internal politics, "we already have something."
- **Information sources** — where they learn, who they trust, what they read, what events they attend, who influences them. Critical for channel strategy.
- **Decision dynamics** — do they decide alone, with a partner, with a committee. Who else is in the room. (B2B especially.)
- **Anti-quote** — a sentence this persona would *never* say. Helps writers avoid off-tone copy.
- **Real quote (if available)** — something an actual customer in this segment said, verbatim. Worth more than any made-up persona.

### Step 6 — Build the anti-persona

One section, one paragraph: who is NOT the customer, and why. This is the document the team rereads when tempted to chase a bad-fit lead.

Examples:
- "We are not for hobbyist DIYers — they want free, we sell premium."
- "We are not for first-year property managers — the sale requires authority they don't yet have."
- "We are not for [excluded segment] — we serve [primary segment] only."

### Step 7 — Update brand.md

After completing the ICP and personas, surface a recommendation to the user: this content should live in `brand.md` (in the Customers section) so all other skills can reference it. Offer to draft the updated section for them to paste in. Do not modify `brand.md` automatically — surface the changes and let the user approve.

### Step 8 — Output format

```
# ICP & Personas: [Brand Name]

**Brand:** [from brand.md]
**Last updated:** [date]
**Sources:** [interviews, sales notes, observations referenced]

---

## ICP (B2B layer — skip if B2C)

- **Industry:**
- **Sub-industry:**
- **Company size:**
- **Geography:**
- **Stage:**
- **Tech / operational signals:**
- **Trigger events:**
- **Disqualifiers:**

---

## Persona 1 — [Name]

- **Role:** [job title]
- **Demographics:** [if relevant]
- **Day-to-day:** [what their week looks like]
- **Goals:** [stated + unstated]
- **Pains:** [specific frustrations]
- **Jobs-to-be-done:** [JTBD statement]
- **Buying triggers:** [what makes them act]
- **Objections:** [real reasons they don't buy]
- **Information sources:** [where they learn]
- **Decision dynamics:** [solo / committee / partner]
- **Anti-quote (would never say):** "[example]"
- **Real quote (if available):** "[verbatim from a real customer]"

[Repeat for Persona 2 and 3 if applicable]

---

## Anti-persona

[Who is NOT the customer, and why. One paragraph.]

---

## Recommended brand.md update

[A clean, paste-ready Customers section for brand.md, summarizing the ICP and personas in compact form. The full document above is the reference; this is the working summary other skills will read.]

---

## Open questions

- [Things the user couldn't answer — flagged for customer interviews or research]
```

## Quality bar

Before delivering:

1. **Is every persona based on real customers, not aspiration?** If invented, mark it as a hypothesis and recommend validation.
2. **Could the user use these personas to disqualify a bad lead?** If they're too vague to disqualify on, they're too vague to qualify on either.
3. **Does each persona have specific pains, not abstract ones?** "Inefficient" is not a pain. "Spends 6 hours a week on manual reporting" is.
4. **Is there a clear anti-persona?** Without one, the brand will drift toward "everyone."
5. **Could a copywriter write a cold email to this persona without asking follow-up questions?** If no, deepen the persona.

## What good looks like

A good ICP document is something the founder can hand to a new contractor and have them write on-target copy on day one. It names real people, real pains, real triggers — and explicitly excludes the customers the brand has learned the hard way not to chase. A bad ICP is a marketing-textbook persona with stock-photo names and aspirational demographics that nobody on the team actually uses. The whole point of this skill is to produce the former, not the latter.
