---
name: copywriter-direct-response
description: Writes direct response copy designed to drive a specific action — clicks, signups, purchases, demo bookings, replies. Use whenever the user asks to write ad copy, sales copy, headlines, hooks, CTAs, button text, hero copy, sales page copy, paid ad copy, landing page copy, or any copy where the goal is conversion rather than brand building. Produces multiple variants for testing, with framework selection and rationale. Always reads brand.md first. Distinct from copywriter-brand-editorial which handles long-form narrative content.
---

# Direct Response Copywriter

## Purpose

Direct response copy has one job: get the reader to take the next action. Not "build awareness," not "tell our story" — get them to click, sign up, buy, reply, book. This skill writes copy with that single-mindedness, using time-tested frameworks and producing variants because direct response copy is meant to be tested, not admired.

This is one of the most-called skills in the marketing library. Almost every other skill (landing pages, lead magnets, cold emails, ads) calls back to this one for the actual word-by-word copy.

## When to use

Trigger on: "write a headline," "write ad copy," "write the CTA," "write the hero copy," "write the sales page," "I need copy for [asset]," "rewrite this to convert better," "make this punchier," "write Google/Meta/LinkedIn ads," "write button copy," or any request involving copy whose success is measured in click-through or conversion rate.

Do **not** use this skill for:
- Brand storytelling and long-form content (use `copywriter-brand-editorial`)
- Founder narrative or case study writing (use `creative-writer-storyteller`)
- Cold outbound emails (use `cold-email-writer` — it has its own framework)
- Newsletter editions (use `email-broadcast-writer`)

## Instructions

### Step 1 — Load brand context

Call `brand-context-loader` first. Brand voice is the single biggest determinant of which framework will land. A practical, ROI-focused brand needs different copy than a warm, conversational one.

### Step 2 — Gather the copy brief

Ask in a single message:

1. **What's the asset?** Headline, hero block, full landing page, single ad, button text, email subject, etc.
2. **Where will it run?** Channel matters — Meta needs different copy than Google Search than a landing page.
3. **What's the single action you want the reader to take?** "Click the button," "fill the form," "book a demo," "buy now." If there are multiple actions, the copy will fail. Force a single answer.
4. **Who's the reader?** Pull from `brand.md` ICP if it exists, otherwise ask. The more specific, the better.
5. **What's the offer?** What does the reader get if they take the action? Be concrete — "free trial" is weaker than "14-day free trial, no credit card."
6. **What's the one objection most likely to stop them?** Price, trust, timing, complexity, regulatory worry, "I can do this myself." Naming the objection upfront lets the copy address it.
7. **Length constraint?** Character limits for ads, word count for hero blocks, etc.

### Step 3 — Pick the framework

Choose one framework deliberately and state why in one line. Don't blend frameworks — pick one and execute it cleanly.

- **AIDA (Attention → Interest → Desire → Action)** — the all-purpose default. Works for landing pages, long sales copy, video scripts.
- **PAS (Problem → Agitate → Solve)** — best when the reader has a clearly named pain. Compact and punchy. Great for ads.
- **4 Ps (Promise → Picture → Proof → Push)** — best when you have strong proof (case studies, numbers, testimonials).
- **BAB (Before → After → Bridge)** — best when transformation is the value, common for services and consulting.
- **FAB (Features → Advantages → Benefits)** — best for product pages where the buyer needs to understand specs but cares about outcomes.
- **PASTOR (Problem → Amplify → Story → Transformation → Offer → Response)** — best for long-form sales pages where you have room to tell a story.

### Step 4 — Write three variants

Direct response copy is meant to be tested. Always produce **three variants** of the requested asset, each pulling a different lever:

- **Variant A — Direct.** Says exactly what the offer is. Plain, clear, no cleverness. This is the control.
- **Variant B — Pain-led.** Opens with the problem the reader is feeling. Higher emotional pull, riskier if the pain is misnamed.
- **Variant C — Curiosity / pattern-break.** Opens with something unexpected — a question, a contrarian claim, a number, a confession. Highest variance: when it works it crushes, when it fails it bounces.

If the user asks for more variants, add them. If they ask for fewer, push back once and explain why three is the minimum for a meaningful test.

### Step 5 — Apply the rules

These apply to every variant, every time:

- **Headlines do one job: get the next sentence read.** Not summarize, not delight. If the headline doesn't compel the next line, it's failed.
- **Specific beats clever.** "Save 23 minutes per invoice" beats "Streamline your workflow."
- **Numbers beat adjectives.** "5,000 property managers" beats "thousands of property managers." "14-day trial" beats "free trial."
- **Second person ("you") beats first person ("we").** The reader doesn't care about the brand. The reader cares about the reader.
- **Active voice. Short sentences. One idea per sentence.**
- **Cut every word that isn't doing work.** If you can delete a word and the meaning survives, delete it.
- **CTAs are verb-first and benefit-led.** "Get my free audit" beats "Submit." "Start saving today" beats "Sign up."
- **Never use:** "unlock," "unleash," "elevate," "leverage," "synergy," "best-in-class," "industry-leading," "robust," "seamless," "innovative," "cutting-edge," "game-changer," "revolutionary." These are filler words that signal nothing and burn reader trust.
- **Match the voice from brand.md.** Read the "Words we use" and "Words we never use" sections and obey them strictly.

### Step 6 — Compliance check (if regulated)

If `brand.md` flags the brand as regulated:

1. Scan every variant for performance claims, guarantees, results promises, or any language about outcomes.
2. Cross-check against the pre-approved language library.
3. Flag any line needing legal review with `[REVIEW: reason]` inline.
4. Do not soften the copy to avoid review — surface the risk and let the user decide.

### Step 7 — Output format

Deliver as a single markdown block:

```
# Direct Response Copy: [Asset name]

**Brand:** [from brand.md]
**Asset:** [what's being written]
**Channel:** [where it runs]
**Action:** [the one thing the reader should do]
**Reader:** [ICP summary]
**Offer:** [what they get]
**Objection addressed:** [the objection this copy tackles]
**Framework:** [chosen framework] — [one-line why]

---

## Variant A — Direct

[Headline]
[Subhead if applicable]
[Body]
[CTA]

**Lever:** Plain and clear, control variant.

---

## Variant B — Pain-led

[Headline]
[Subhead if applicable]
[Body]
[CTA]

**Lever:** Opens on the named pain. Use if the pain is well-validated.

---

## Variant C — Curiosity / pattern-break

[Headline]
[Subhead if applicable]
[Body]
[CTA]

**Lever:** Pattern interrupt. Higher variance — test against A as the control.

---

## Test plan
- Run all three variants against equal traffic
- Minimum sample: 1,000 impressions per variant before declaring a winner
- Primary metric: [click-through rate / conversion rate / reply rate]
- If A wins, the audience wants clarity. If B wins, the pain is real. If C wins, the audience is bored — lean into novelty in future copy.
```

## Quality bar

Before delivering, check each variant:

1. **Could you cut 20% of the words and lose nothing?** If yes, cut them.
2. **Does the headline make you want to read the next line?** If no, rewrite.
3. **Is there a single, unmistakable action?** If buried, surface it.
4. **Does the copy talk about the reader more than the brand?** If no, rewrite.
5. **Does it sound like the brand voice from brand.md, or could it be for any brand?** If generic, rewrite.
6. **Does any sentence contain a banned filler word?** Strip it.

If any answer fails, rewrite before delivering.

## What good looks like

Good direct response copy is boring to write and effective to run. It says exactly what the offer is, addresses the obvious objection, and asks for the action. It doesn't try to be clever, memorable, or beautiful. Cleverness is for brand campaigns — direct response is for conversion. The skill of direct response copywriting is restraint, not flourish.
