---
name: lead-magnet-designer
description: Designs lead magnets — the free assets given in exchange for an email address. Use whenever the user asks to create a lead magnet, build a freebie, design an opt-in offer, create a downloadable, build an ROI calculator, design a quiz funnel, write a free guide, create a checklist, or come up with something to put behind an email gate. Outputs a complete lead magnet brief (concept, format, structure, and content outline) plus a delivery plan. Always reads brand.md first.
---

# Lead Magnet Designer

## Purpose

A lead magnet is the offer that gets a stranger to give you their email. It's the single most important asset in any lead generation funnel — without it, paid ads have nothing to send people to, and the email list never grows. This skill designs the lead magnet end-to-end: concept, format, structure, and the delivery plan.

## When to use

Trigger on: "create a lead magnet," "design a freebie," "build an opt-in," "what should we offer for emails," "create an ROI calculator," "build a quiz funnel," "design a free guide," "make a checklist for [audience]," "create a downloadable," or any request involving an asset given in exchange for contact info.

## Instructions

### Step 1 — Load brand context

Call `brand-context-loader` first. The lead magnet must match the brand's actual offering — a misaligned lead magnet generates leads that won't buy.

### Step 2 — Gather the brief

Ask in a single message:

1. **What does the brand sell?** Confirm from `brand.md` so the lead magnet is a logical step toward the paid offer.
2. **Who is the target?** ICP from `brand.md` if it exists. The narrower, the better.
3. **What's the single problem this lead magnet solves?** Not "general awareness" — a specific, named pain. The best lead magnets solve one micro-problem completely.
4. **What's the next step after the lead opts in?** Email nurture sequence, sales call, retargeting ads, direct purchase. The lead magnet should set up that next step.
5. **Existing assets we can repurpose?** Old blog posts, internal docs, decks, customer interviews, calculators built in spreadsheets. Often the best lead magnet already exists in raw form somewhere.
6. **Budget and time to produce?** A no-budget founder can build a checklist in an afternoon. A funded brand can commission a designed ebook. Sets ambition.
7. **Compliance constraints?** For regulated brands, what claims can the lead magnet make.

### Step 3 — Pick the format

Match the format to the audience and goal. The format matters as much as the content.

- **Checklist / cheatsheet** — fastest to produce, highest opt-in rates, lowest perceived value. Best for: top-of-funnel, broad awareness, mass list building. 1–2 pages.
- **Template / swipe file** — high perceived value because it saves work. Best for: B2B, professionals, anyone who'd otherwise have to build the thing themselves. Examples: email templates, contract templates, brief templates, spreadsheet templates.
- **Guide / mini-ebook** — meaty enough to feel valuable, short enough to actually get read. Best for: educating a market, building authority, complex topics that need explanation. 5–15 pages.
- **Calculator / interactive tool** — highest conversion to sales because it produces a personalized result. Best for: B2B with quantifiable value (ROI, savings, capacity), services with variable pricing. Hardest to build but worth it when value is numeric.
- **Quiz funnel** — high engagement, segments leads automatically by the answers. Best for: brands with multiple offers or customer types, DTC with product matching, services with multiple service tiers.
- **Mini-course (email-delivered)** — 5–7 lessons over 5–7 days. Builds trust through repeated touches. Best for: high-ticket offers, info products, anything where the buyer needs education before purchase.
- **Free audit / assessment** — highest sales conversion of any format because it's basically a sales call disguised as value. Best for: services and consulting. Doesn't scale, but converts.
- **Webinar / workshop** — combines education with a soft pitch. Best for: high-ticket programs, B2B, anything requiring 30+ minutes of context to sell.

State the chosen format in one line and why. If the user has a preferred format, push back only if it genuinely won't work for their audience.

### Step 4 — Design the concept

The concept is the title and the promise. This is what determines whether anyone opts in.

Apply these rules:

- **Specific beats broad.** "The 7-Point [Industry] Site Profitability Checklist" beats "How to Make Money With [Industry]."
- **Outcome beats topic.** "Earn [specific amount]/month from [specific place]" beats "[Topic] 101."
- **Number in the title beats no number.** "5 things," "7-step," "12-point" — numbers make it feel scoped and finishable.
- **Time-bound beats open-ended.** "in 10 minutes," "in one weekend," "this month."
- **Audience in the title beats generic.** "for property managers," "for first-time investors," "for cafe owners."

Combine these: *"The 7-Point [Industry] Profitability Checklist: figure out if your space can earn [target outcome] in 10 minutes."*

That's the kind of title that converts.

### Step 5 — Outline the content

For static formats (checklist, guide, template):

- **Promise** (1 sentence) — what the reader will know, do, or have after consuming this
- **Why this matters** (1 short paragraph) — the cost of not solving the problem
- **The actual content** — the meat. Organized as numbered steps, checklist items, or clear sections.
- **What to do next** — a soft CTA pointing to the brand's paid offer or next step
- **About the brand** (1 short paragraph) — establishes credibility without being a sales pitch

For interactive formats (calculator, quiz):

- **Inputs** — what the user enters
- **Logic** — how the result is calculated or determined
- **Output** — what the user sees as their result
- **Personalization** — how the result speaks to their specific situation
- **CTA** — what to do with the result (book a call, get a personalized report, etc.)

For multi-touch formats (mini-course, webinar):

- **Lesson/segment list** with one-line description of each
- **Hook for each lesson** — why they should open the next email or stay until minute 30
- **Soft CTA placement** — where the brand offer is introduced

### Step 6 — Design the delivery plan

How the lead magnet actually reaches the lead matters as much as the content:

- **Opt-in mechanism** — landing page form, in-app gate, popup, content upgrade in a blog post, ad-direct
- **Delivery method** — instant download, email link, redirect to a thank-you page, mailed (yes, physical mail still works for high-value B2B)
- **Confirmation email** — what the first email after opt-in says (and this matters — most brands waste it)
- **Handoff to nurture** — what happens after the lead magnet is delivered. This is where `email-nurture-builder` takes over.
- **Tracking** — what UTM, what tag, what list segment

### Step 7 — Compliance check (if regulated)

For regulated brands, scan claims and outcomes carefully. A lead magnet that promises specific financial returns, health outcomes, or guaranteed results is a legal liability. Use only language from the pre-approved library and flag anything risky with `[REVIEW: reason]`.

### Step 8 — Output format

```
# Lead Magnet Brief: [Title]

**Brand:** [from brand.md]
**Reader:** [ICP]
**Problem solved:** [single named pain]
**Next step after opt-in:** [where this lead goes]
**Format:** [chosen format] — [one-line why]

---

## Concept

**Title:** [the actual title]
**Subhead / promise:** [one sentence]
**Why this matters:** [the cost of not solving]

---

## Content outline

[For static formats: numbered structure]
[For interactive: inputs, logic, output]
[For multi-touch: lesson list]

---

## Production

- **Time to produce:** [estimate]
- **Skills/tools needed:** [Canva, Figma, spreadsheet, dev work, etc.]
- **Existing assets to repurpose:** [from brief]
- **Net new content needed:** [list]

---

## Delivery plan

- **Opt-in surface:** [landing page / popup / etc.]
- **Form fields:** [minimum needed]
- **Delivery method:** [instant / email / redirect]
- **Confirmation email copy direction:** [hook for the first email]
- **Handoff to nurture sequence:** [yes — call email-nurture-builder]
- **Tracking:** [UTM and list tag]

---

## CTAs in the asset

- **Soft CTA inside the lead magnet:** [where and what]
- **CTA on the thank-you page:** [what to ask next]

---

## Open questions
- [anything the user couldn't answer]
```

## Quality bar

Before delivering:

1. **Is the title specific enough that the right person feels seen and the wrong person self-selects out?** If too broad, narrow.
2. **Does the lead magnet solve a complete micro-problem, or does it leave the reader needing the paid offer just to use the freebie?** Both are valid, but be intentional. "Solve completely" builds trust; "leave them needing more" drives sales.
3. **Could the reader actually consume this in one sitting?** Lead magnets that don't get consumed don't convert.
4. **Is the next step after opt-in clear?** If the lead just gets the asset and disappears, the lead magnet is half-built.
5. **Does the title pass the "would you click the ad for this" test?** If not, rewrite the concept.

## What good looks like

A good lead magnet is something the audience would actually pay for, given away free in exchange for an email. It solves a specific problem completely, sets up the next step naturally, and makes the brand look like an authority worth trusting. A bad lead magnet is a generic ebook nobody downloads — or worse, downloads and never reads. The whole point of this skill is to design assets people actually want.
