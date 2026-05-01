---
name: positioning-messaging-architect
description: Develops brand positioning, value propositions, and messaging hierarchy. Use whenever the user asks to define positioning, write a value proposition, build a messaging framework, figure out how to describe what the brand does, develop the elevator pitch, build a messaging hierarchy, articulate the brand's edge, or "we don't know how to talk about ourselves." Outputs a complete positioning document with positioning statement, value props by audience, messaging pillars, and proof points — written to be referenced by every copywriting skill downstream. Always reads brand.md first and updates it on completion.
---

# Positioning & Messaging Architect

## Purpose

Positioning is the answer to two questions: *what are we, and why should anyone choose us over the alternatives?* Messaging is how you express the answer in different contexts — a one-line elevator pitch, a 30-second intro, a landing page hero, a sales deck.

Most brands skip this step and dive straight into writing copy. The result is inconsistent messaging across channels, generic value props that could apply to any competitor, and copywriters who reinvent the wheel for every asset. This skill produces the document that fixes all of that — and it's the one upstream skill that makes every copy-producing skill in the library 2x sharper.

## When to use

Trigger on: "build our positioning," "write a positioning statement," "develop value props," "build a messaging framework," "I don't know how to describe what we do," "develop the elevator pitch," "what makes us different," "build messaging pillars," or any request involving foundational brand articulation.

This is a **strategic, low-frequency skill.** Run once per brand. Re-run when the brand pivots, repositions against a new competitor, or after major customer feedback shifts.

Pairs naturally with `icp-persona-builder` — positioning and personas should be developed together or sequentially, because positioning is always *for* a specific persona.

## Instructions

### Step 1 — Load brand context

Call `brand-context-loader` first. If `icp-persona-builder` has already run, the personas should be in the Customers section — read them carefully, because positioning is downstream of "who are we for."

If no ICP exists yet, surface this: "Positioning works best after personas are defined. Want to run `icp-persona-builder` first?" Don't refuse to proceed, but flag the dependency.

### Step 2 — Gather the brief

Ask in a single message:

1. **What does the brand actually sell, in plain words?** Not the marketing version. The "explain it to your uncle" version.
2. **Who are the top 3–5 alternatives the customer might choose instead?** This includes direct competitors, indirect alternatives, "do nothing," and "build it themselves." Positioning is always relative.
3. **What does the brand do better than those alternatives?** Be specific — "better quality" doesn't count. Faster, cheaper, more local, more specialized, more compliant, easier to use, fewer steps?
4. **What does the brand do *worse* than those alternatives?** Honest answer required. Strong positioning embraces tradeoffs. A brand that's "better at everything" is positioning at nothing.
5. **What's the founder's actual conviction?** What does the founder believe about the market that competitors don't? This is often the seed of differentiated positioning.
6. **What proof exists?** Numbers, case studies, credentials, awards, customer counts, performance data. Positioning without proof is wishful thinking.
7. **Any positioning constraints?** Regulatory limits, brand commitments, things the brand has publicly said it stands for or against.

### Step 3 — Write the positioning statement

Use this template (Geoff Moore's classic, still the best):

> **For** [target customer]
> **who** [statement of need or opportunity],
> **the** [product/brand name]
> **is a** [product category]
> **that** [statement of key benefit — the compelling reason to choose].
> **Unlike** [primary competitive alternative],
> **our brand** [statement of primary differentiation].

This is internal documentation — it's not customer-facing copy. Its job is to align the team. Customer-facing language comes in step 5.

Stress-test it:
- Could a competitor copy this verbatim? If yes, the differentiation is weak — rewrite.
- Does it pick a fight with someone? If no, it's too safe — rewrite.
- Does it exclude someone? If no, it's too broad — rewrite.

A good positioning statement is uncomfortable. It commits to being one thing for one kind of customer at the expense of others.

### Step 4 — Build value propositions by persona

If multiple personas exist, build a value proposition for each. A single one-size-fits-all value prop is almost always weaker than persona-specific ones.

Format for each value prop:

- **For [persona name]**, the brand helps them **[outcome]** by **[mechanism]** so they can **[end benefit]**.
- **Unlike [the alternative this persona is currently using]**, [the differentiator that matters to *this* persona specifically].
- **The proof is [proof point]**.

Different personas weight benefits differently. A property manager cares about ROI; a tenant cares about convenience. Same product, two value props.

### Step 5 — Develop messaging pillars

Pick **3 (max 4) messaging pillars** — the recurring themes the brand returns to in every channel. Pillars are the thematic spine of the brand's voice over time.

For each pillar:

- **Pillar name** — a short label
- **What it means** — one sentence
- **Why it matters to the customer** — one sentence
- **Proof points** — specific facts, numbers, examples that support it
- **Sample messages** — 2–3 ways this pillar shows up in copy (a tagline, a headline, a social hook)

Pillars are reused for *years*. They're not campaign themes — they're the consistent foundation under all campaigns. Pick them carefully.

### Step 6 — Write the messaging hierarchy

The same positioning needs to express itself differently at different lengths. Produce all of these:

- **One-word essence** — the single word the brand stands for. (Example: Volvo = safety. FedEx = overnight.)
- **One-line tagline** — 5–8 words, customer-facing.
- **One-sentence elevator pitch** — 15–25 words, used when meeting someone new.
- **30-second pitch** — 60–80 words, used in a sales call opener.
- **2-minute pitch** — 250–350 words, used in a sales deck or about page.

Each level should be derivable from the level above. If they sound like different brands, the positioning isn't coherent.

### Step 7 — Surface the tradeoffs

End the document with an explicit "what we're choosing not to be" section. List 3–5 specific things the brand is choosing *against*. Examples:

- "We are not the cheapest option, and we don't compete on price."
- "We are not for traders — we don't help with timing the market."
- "We are not full-service — we do one thing and refer out the rest."

This section is what prevents the brand from drifting back into vagueness. Pin it to the wall.

### Step 8 — Update brand.md

Surface a recommendation: this content should live in `brand.md` (in a new Positioning section, or expanded inside Identity). Offer to draft the updated section for the user to paste in. Do not modify `brand.md` automatically.

### Step 9 — Output format

```
# Positioning & Messaging: [Brand Name]

**Brand:** [from brand.md]
**Last updated:** [date]
**Personas referenced:** [from icp-persona-builder if available]

---

## Positioning statement (internal)

For [target customer]
who [need],
the [brand]
is a [category]
that [key benefit].
Unlike [alternative],
our brand [differentiation].

**Stress-test results:**
- Could a competitor copy this? [no, because…]
- Does it pick a fight? [yes, with…]
- Does it exclude someone? [yes, it excludes…]

---

## Value propositions by persona

### For [Persona 1]
[Value prop in template format]

### For [Persona 2]
[Value prop]

[etc.]

---

## Messaging pillars

### Pillar 1 — [Name]
- **Meaning:** [one sentence]
- **Why it matters:** [one sentence]
- **Proof points:** [list]
- **Sample messages:** [2–3 examples]

[Repeat for pillars 2 and 3]

---

## Messaging hierarchy

- **One word:** [word]
- **Tagline (5–8 words):** [tagline]
- **Elevator pitch (1 sentence):** [pitch]
- **30-second pitch:** [pitch]
- **2-minute pitch:** [pitch]

---

## What we are choosing NOT to be

- [Tradeoff 1]
- [Tradeoff 2]
- [Tradeoff 3]

---

## Recommended brand.md update

[Clean, paste-ready Positioning section for brand.md]

---

## Open questions

- [Things the user couldn't answer]
```

## Quality bar

Before delivering:

1. **Could a competitor lift this positioning verbatim?** If yes, it's not differentiated — rewrite.
2. **Does the positioning embrace at least one tradeoff?** If it tries to be everything to everyone, it's not positioning — it's a wishlist.
3. **Are the messaging pillars distinct from each other?** If two pillars say roughly the same thing, collapse them.
4. **Does each level of the messaging hierarchy sound like the same brand?** If they drift, fix the upper levels first.
5. **Are the proof points specific and verifiable?** Numbers, names, dates — not adjectives.

## What good looks like

A good positioning document makes the founder's brand sharper, not blurrier. It picks a fight, excludes the wrong customers, and gives every copywriter a clear answer to "what does this brand stand for." A bad positioning document is a list of inoffensive value props that could apply to any competitor in the category — which is what most brands have, and why most brands sound the same.
