---
name: landing-page-builder
description: Builds complete landing page specifications — structure, section-by-section copy, CTAs, social proof placement, mobile considerations, and conversion logic. Use whenever the user asks to build a landing page, write a landing page, design a landing page, create a sales page, plan a campaign page, write a squeeze page, build a lead capture page, build a demo request page, or spec a page for Webflow/Framer/WordPress/Shopify/Unbounce. Outputs a complete page spec ready to hand to a developer, designer, or no-code builder. Always reads brand.md first and calls copywriter-direct-response for the actual copy.
---

# Landing Page Builder

## Purpose

Build the full specification for a high-converting landing page: the section-by-section structure, the copy in each section, the CTA placement, the social proof strategy, and the mobile considerations. The output is a build-ready spec, not a finished page — the user (or their developer / no-code tool) builds the actual page from the spec.

This skill is one of the highest-leverage things in the marketing library. A single good landing page can run for months and convert thousands of visitors. A bad one burns ad budget silently.

## When to use

Trigger on: "build a landing page," "write a landing page," "spec a sales page," "I need a page for [campaign]," "create a demo request page," "make a squeeze page," "design a lead capture page," "page for [product]," or any request involving a single-purpose conversion page.

Do **not** use this skill for:
- Multi-page websites or homepages (different beast — homepages serve many audiences)
- Blog posts or content pages (no conversion focus)
- Landing pages where the asset has already been built and the user wants tweaks (work on the asset directly)

## Instructions

### Step 1 — Load brand context

Call `brand-context-loader` first. The brand voice and ICP determine tone, proof type, and CTA language.

### Step 2 — Gather the page brief

Ask in a single message:

1. **What's the single goal of this page?** Email signup, demo booking, purchase, free trial, lead form, content download. **One goal only.** Pages with multiple goals convert worse on every goal.
2. **Who is this page for?** ICP from `brand.md` if available, or a specific segment if narrower.
3. **What's the offer?** What does the visitor get if they convert? Be concrete.
4. **What's the traffic source?** Cold paid ads, warm email list, organic search, referral. The colder the traffic, the more the page has to explain.
5. **Existing proof assets?** Testimonials, case studies, customer logos, press mentions, results numbers, screenshots. List what exists.
6. **Length preference?** Short page (above-the-fold + form), medium (5–7 sections), long-form sales letter (10+ sections). When in doubt, longer pages convert better for cold traffic and high-consideration purchases.
7. **Where will the page be built?** Webflow, Framer, Shopify, WordPress, Unbounce, raw code. Affects how the spec is structured.
8. **Constraints?** Brand requirements, regulatory disclaimers, things to avoid.

### Step 3 — Pick the page archetype

Match the structure to the goal and traffic temperature:

- **Lead capture (squeeze) page** — short, single-form, one big promise, minimal distractions. Best for cold-to-warm lead magnets.
- **Demo request page** — medium, focused on benefit + proof + form. Best for B2B SaaS, services, high-touch sales.
- **Long-form sales page** — 10+ sections, walks the reader through every objection. Best for high-ticket products, info products, courses, premium services.
- **Product detail page (DTC)** — image-heavy, fast above-the-fold, reviews dominant, sticky add-to-cart. Best for ecommerce.
- **Webinar / event registration page** — date and time prominent, speaker credibility, agenda, single registration form.

State the chosen archetype in one line and why.

### Step 4 — Build the section structure

Use this default skeleton and adapt to the archetype:

1. **Hero block** (above the fold)
   - Headline (call `copywriter-direct-response` for variants)
   - Subhead
   - Primary CTA button
   - Hero visual direction (what should appear — call `photo-shotlist-director` or `video-shotlist-director` if assets need to be created)
   - Trust strip (logos, ratings, "as seen in," etc.)

2. **Problem / pain section**
   - Names the problem the visitor is feeling
   - 2–4 sentences max
   - No CTA here — building tension

3. **Solution introduction**
   - Introduces the offer as the answer
   - One sentence summary + 3 supporting bullets
   - First in-body CTA (link or button)

4. **How it works**
   - 3–5 step explanation
   - Visual direction (icons, screenshots, diagram)
   - Removes friction by demystifying

5. **Benefits / outcomes**
   - 3–6 specific outcomes the visitor will get
   - Outcomes are not features — "save 5 hours per week" not "automated reporting"
   - Numbers wherever possible

6. **Social proof section**
   - 2–4 testimonials with name, role, photo if possible
   - Specific quotes — generic praise is filtered out by readers
   - Customer logos if B2B
   - Aggregate numbers if relevant ("trusted by 500+ property managers")

7. **Objection handling / FAQ**
   - 5–8 questions covering the real objections (not softball questions)
   - Top objection should always be addressed: price, trust, timing, complexity, "is this for me"
   - This section often outperforms the rest of the page in attention time

8. **Risk reversal**
   - Guarantee, free trial, money-back, no-credit-card
   - Removes the last friction point
   - Make the guarantee specific and unmissable

9. **Final CTA block**
   - Restates the offer one more time
   - Primary CTA button
   - Single sentence urgency or scarcity if real (don't fake scarcity — readers smell it)

For long-form sales pages, add: founder story section, detailed feature breakdown, comparison table vs. alternatives, bonus stack.

For DTC product pages, restructure: hero with image carousel + price + add-to-cart, reviews block early, product details, lifestyle/use cases, FAQ, related products.

### Step 5 — CTA strategy

CTAs are not a section — they're a layer. Apply this rule:

- **Primary CTA in hero** (above the fold)
- **Secondary CTA after solution intro** (text link or smaller button)
- **CTA after social proof**
- **Final CTA in the closing block**

For pages longer than 5 sections, sticky header CTA on scroll. Mobile sticky bottom CTA always.

All CTAs go to the **same action** — never split goals across CTAs on a single page.

### Step 6 — Mobile considerations

Most visitors will be on mobile. Specify in the brief:

- Hero image must work cropped to 9:16 or be replaced with a mobile-specific image
- Headlines must work at mobile width (5–9 words ideal)
- Forms must be short on mobile — every extra field drops conversion 5–10%
- Sticky bottom CTA on mobile, always
- Tappable buttons minimum 48px tall
- No hover states (they don't exist on touch)

### Step 7 — Form strategy

For any page with a form:

- **Ask only what you need to qualify or follow up.** Email + first name is usually enough for lead capture. Demo requests can ask for company and role.
- **Multi-step forms convert better than single long forms** for anything over 3 fields.
- **Never ask for phone number unless you'll actually call.** It cuts conversion ~30%.
- **Submit button copy is part of the offer.** "Get my free guide" beats "Submit." "Book my demo" beats "Send."
- **Privacy reassurance under the form** — one line, not a paragraph.

### Step 8 — Compliance check (if regulated)

If `brand.md` flags the brand as regulated, scan the page spec for performance claims, results promises, testimonial language, and any required disclaimers. Flag anything needing review with `[REVIEW: reason]`. For financial services especially, testimonials may need disclaimers and results may need "not typical" language — pull this from the brand's pre-approved language library.

### Step 9 — Output format

Deliver as a single markdown spec:

```
# Landing Page Spec: [Page name]

**Brand:** [from brand.md]
**Goal:** [single conversion goal]
**Reader:** [ICP]
**Offer:** [what they get]
**Traffic source:** [cold/warm/etc.]
**Archetype:** [chosen type] — [one-line why]
**Build platform:** [Webflow / Framer / etc.]
**Page length:** [short / medium / long]

---

## Section 1 — Hero
**Headline (3 variants from copywriter-direct-response):**
- A: [direct]
- B: [pain-led]
- C: [curiosity]

**Subhead:** [supporting line]
**Primary CTA button:** [verb-led copy]
**Hero visual:** [direction — image, video, illustration]
**Trust strip:** [logos / ratings / press]

---

## Section 2 — [Problem]
[Section purpose]
[Copy direction]
[Visual direction if any]

[continue for all sections]

---

## CTA layer
- Hero: [CTA]
- Mid-page: [CTA]
- After social proof: [CTA]
- Final: [CTA]
- Sticky mobile: [CTA]

All CTAs go to: [destination URL or action]

---

## Form spec
- Fields: [list]
- Submit button: [copy]
- Privacy line: [copy]
- Multi-step? [yes/no]

---

## Mobile notes
- Hero crop: [direction]
- Sticky CTA: [yes]
- Form length: [short/multi-step]
- Any mobile-specific assets needed: [list]

---

## Assets needed
- [photos to shoot — handoff to photo-shotlist-director]
- [videos to film — handoff to video-shotlist-director]
- [testimonials to gather]
- [logos to source]
- [proof numbers to verify]

---

## Open questions
- [anything the user couldn't answer]
```

## Quality bar

Before delivering:

1. **Is there one and only one conversion goal?** If multiple, kill all but one.
2. **Does the hero answer "what is this and why should I care" in under 5 seconds of reading?** If no, rewrite.
3. **Is every claim backed by something — a number, a testimonial, a screenshot?** Unsupported claims tank conversion.
4. **Does the page address the top objection explicitly?** If buried, surface it.
5. **Is the primary CTA visible on mobile above the fold?** If not, restructure.
6. **Does the page sound like the brand voice from brand.md?** If generic, rewrite copy.

## What good looks like

A good landing page spec is something a developer can build without a single follow-up question. It tells them what goes where, what each section is for, what copy to use, what assets to source, and what the page is trying to make the visitor do. A bad spec is a Figma file with vibes and no copy — which is what most founders hand their developers, and why most landing pages take three rounds to ship.
