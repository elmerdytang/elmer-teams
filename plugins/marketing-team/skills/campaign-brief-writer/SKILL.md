---
name: campaign-brief-writer
description: Writes complete campaign briefs that align strategy, audience, message, deliverables, timeline, budget, and success metrics before any creative work begins. Use whenever the user asks to plan a campaign, write a brief, kick off a shoot, scope a launch, plan a seasonal push, or "we need a brief for this." Outputs a creative brief that's ready to hand to the creative-director, content-engine, demand-gen, and performance-analyst agents. Always reads brand.md first.
---

# Campaign Brief Writer

## Purpose

A campaign brief is the one-page document that turns a business goal into executable creative work. Without one, every downstream asset — the photo shoot, the video, the copy, the landing page, the email sequence — drifts in its own direction, and the campaign ships as a pile of unrelated pieces that don't add up to anything.

This skill writes the brief. It's the upstream contract that every execution skill and agent reads before producing anything.

## When to use

Trigger on: "plan a campaign," "write a campaign brief," "brief for [project]," "kick off a launch," "we need a brief for this," "brief the shoot," "plan the [holiday / season / launch] push," "what's our campaign strategy," or any request to scope creative work across multiple channels.

This is the **first step of any multi-channel campaign.** Run it before invoking photo-shotlist-director, video-shotlist-director, landing-page-builder, email-nurture-builder, or any execution skill. If a user tries to skip straight to execution, flag it:

> "Before we produce the [asset], let's write a brief — it'll keep the shoot, the copy, and the landing page pointing at the same thing."

## Instructions

### Step 1 — Load brand context

Call `brand-context-loader` first. From `brand.md`, surface:
- Voice & tone
- Positioning + messaging pillars (if defined)
- ICP / personas
- Business units (if the campaign targets a specific unit)
- Compliance flags
- Escalation rules — especially around spend caps and claims

### Step 2 — Gather the brief

Ask in a single message:

1. **What's the business objective?** Not "awareness" — something measurable. Sales for a specific product, qualified leads for a service, registrations for an event, reactivations of dormant customers, etc.
2. **What's the target?** A specific persona from `brand.md` ideally. Include size of the audience if known.
3. **What's the insight?** The one non-obvious thing about the target that makes this campaign work. The strategic spine. If the user can't articulate it in one sentence, workshop it with them before writing the brief.
4. **What's the single idea or message?** One big idea per campaign. Not 3, not 5. If there are multiple ideas, the brief isn't ready yet.
5. **What deliverables are in scope?** Photo shoot, video, carousel, blog post, landing page, email sequence, paid ads, PR, organic social, physical collateral. Be specific — a brief with "maybe video, maybe not" is a brief with a hole.
6. **What's the timeline?** Launch date, internal milestones, review gates.
7. **What's the budget?** Creative production, paid media, tools. If unknown or constrained, state it.
8. **What are the success metrics?** Tied to the objective. Numeric. Reviewed by performance-analyst post-campaign.
9. **What are the guardrails?** Things the campaign can't do — competitor names we can't use, claims we can't make, compliance constraints, visual no-gos, voice constraints from `brand.md`.
10. **Anchor campaigns for reference?** Past campaigns that worked (or didn't) that this one should echo or avoid.

### Step 3 — Write the brief

Structure is non-negotiable. Every section must be filled or explicitly marked `_TBD_` with a note on when it'll be answered and by whom.

### Step 4 — Sanity-check the brief

Before delivering, stress-test:

- **Could another brand run this exact campaign?** If yes, the strategic insight isn't specific enough — rewrite.
- **Does every deliverable trace back to the single idea?** If a deliverable is in scope but doesn't serve the idea, remove it.
- **Is the success metric actually measurable with the brand's current analytics?** If performance-analyst won't be able to report on it, revise or add the tracking requirement.
- **Are the guardrails specific enough that a designer or copywriter couldn't accidentally violate them?** Vague guardrails don't hold.
- **Could you brief a freelancer from this document alone without a meeting?** If no, add what's missing.

### Step 5 — Output format

```
# Campaign Brief: [Campaign Name]

**Brand:** [from brand.md]
**Business unit:** [if applicable]
**Brief owner:** [who approved this — usually the brand owner]
**Date drafted:** [date]
**Status:** Draft | Approved | In-flight | Complete

---

## 1. Business objective
[One sentence. Measurable.]

**Success metric(s):**
- [Metric 1 — numeric target, measurement window]
- [Metric 2 — numeric target, measurement window]

---

## 2. Target audience
- **Persona:** [from brand.md if defined, else fresh description]
- **Size:** [TAM / SAM / list size / etc.]
- **Current state:** [what they know / feel / do about the brand today]
- **Desired state:** [what they should know / feel / do after this campaign]

---

## 3. Strategic insight
[One sentence. The non-obvious thing about the audience that makes this campaign work.]

---

## 4. Single idea
[One sentence. The message or concept the entire campaign expresses.]

**Proof points:**
- [Evidence that supports the idea — facts, stories, numbers]
- [etc.]

---

## 5. Deliverables in scope

| Deliverable | Owner | Due | Status |
|---|---|---|---|
| [e.g. Hero video — 30s] | creative-director → video-shotlist-director | [date] | [Not started / In progress / Complete] |
| [Landing page] | demand-gen → landing-page-builder | [date] | |
| [Email sequence — 4 touches] | content-engine → email-nurture-builder | [date] | |
| [Organic social — 8 posts] | content-engine → content-repurposer | [date] | |
| [Paid ads — creative + copy] | demand-gen → direct-response-copywriter | [date] | |

Deliverables explicitly **NOT** in scope:
- [What we're deliberately not doing — prevents scope creep]

---

## 6. Timeline

| Milestone | Date | Owner |
|---|---|---|
| Brief approved | [date] | [brand owner] |
| Creative concepts ready for review | [date] | creative-director |
| Production starts | [date] | creative-director |
| Assets delivered | [date] | creative-director |
| Launch | [date] | demand-gen |
| Mid-campaign review | [date] | performance-analyst |
| Post-mortem | [date] | performance-analyst |

---

## 7. Budget

- **Creative production:** [amount / currency]
- **Paid media:** [amount / currency]
- **Tools / licenses:** [amount / currency]
- **Total:** [amount / currency]

Escalation required if total exceeds: [from brand.md → Escalation rules]

---

## 8. Guardrails

**Brand voice must:**
- [from brand.md → Voice & Tone]

**The campaign must NOT:**
- [Specific claim types banned]
- [Visual / tonal no-gos]
- [Competitor names / references banned]
- [from brand.md → Compliance if regulated]

**Required disclaimers (if regulated):**
- [from brand.md → Compliance]

---

## 9. References

- **Anchor campaigns (ours):** [what worked before — link / description]
- **Anchor campaigns (others):** [external inspiration — with critical note on what we're borrowing vs. avoiding]
- **Relevant past performance:** [from performance-analyst if available]

---

## 10. Handoffs

Once approved, this brief is the upstream input for:
- `creative-director` — translates into concepts + shoot direction
- `content-engine` — produces long-form assets + email
- `demand-gen` — produces landing page + ads + nurture
- `performance-analyst` — tracks success metrics end-to-end

---

## Open questions

- [Things the user couldn't answer yet]
- [Decisions that need escalation before production]
```

## Quality bar

Before delivering:

1. **Is the single idea truly one idea?** If section 4 has "and," "plus," or a semicolon, it's two ideas — kill one.
2. **Is the objective measurable with current analytics?** If not, add a tracking requirement as part of scope.
3. **Does every deliverable clearly serve the single idea?** If not, cut it.
4. **Are the guardrails specific enough?** "Stay on brand" is not a guardrail. "Do not use the words X, Y, Z" is.
5. **Would a freelancer you'd never met be able to execute from this brief?** If no, it's not ready.
6. **Does the brief address escalation thresholds?** Spend caps, claims, timelines — all from `brand.md`.

## What good looks like

A good campaign brief is a one-page contract between the brand and its creative team. It picks one audience, one insight, one idea, and organizes every deliverable around them. Every person on the campaign can read the brief and know what to make and why. A bad brief is a wishlist: three objectives, five audiences, seven "key messages," an unclear budget, and a launch date with no milestones. The difference between the two usually isn't talent — it's focus.
