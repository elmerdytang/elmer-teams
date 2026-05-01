---
name: email-nurture-builder
description: Builds email nurture sequences — welcome flows, drip campaigns, post-opt-in journeys, post-purchase sequences, and any multi-email automation that runs on a schedule after a trigger. Use whenever the user asks to build a welcome sequence, write a nurture flow, create a drip campaign, set up an automated email series, build a post-opt-in journey, write onboarding emails, or design any sequence of automated emails sent to a single subscriber. Outputs a complete sequence with subject lines, body copy, send timing, and a handoff plan. Always reads brand.md first. Distinct from email-broadcast-writer which writes one-off campaigns to the whole list.
---

# Email Nurture Builder

## Purpose

A nurture sequence is what happens to a lead between "they gave you their email" and "they buy or churn." It's the highest-leverage piece of email marketing because it runs forever on autopilot and converts new leads while you sleep.

Most brands build nurture sequences badly: too many emails, too salesy, no clear journey, identical to every other brand's welcome series. This skill builds them correctly — short enough to be read, sequenced with intention, written in the brand voice, and handed off cleanly to the next stage.

## When to use

Trigger on: "build a welcome sequence," "write a nurture flow," "create a drip campaign," "set up onboarding emails," "build a post-opt-in journey," "write the emails that go out after [trigger]," "design an email automation," or any request involving multiple scheduled emails sent automatically to a single subscriber after a trigger event.

Do **not** use this skill for:
- One-off broadcasts or newsletter editions (use `email-broadcast-writer`)
- Cold outbound to people who didn't opt in (use `cold-email-writer`)
- Transactional emails like order confirmations (those are operational, not marketing)
- Reply emails or one-to-one outreach

## Instructions

### Step 1 — Load brand context

Call `brand-context-loader` first. Voice and any compliance flags shape every email in the sequence.

### Step 2 — Gather the brief

Ask in a single message:

1. **What's the trigger?** What action does the subscriber take that starts this sequence? (Opted in for a lead magnet, bought a product, signed up for a free trial, attended a webinar, etc.)
2. **What's the goal of the sequence?** Make a sale, book a call, drive product activation, build trust before a launch, re-engage. **One primary goal.** A sequence with three goals achieves none.
3. **Who's the subscriber?** ICP from `brand.md` if known. Critical because the sequence is one-to-one — the writing should feel personal.
4. **What lead magnet or offer did they just receive?** This is the bridge — the first email must acknowledge what they just opted in for.
5. **What's the paid offer or next step?** What are you ultimately moving them toward?
6. **Sequence length?** Default is **5 emails over 14 days**. Push back if the user wants more than 7 — most subscribers tune out by email 6.
7. **Existing brand assets?** Case studies, testimonials, founder story, free resources to send. The sequence becomes more credible when each email points to real proof.
8. **Compliance flags?** Especially relevant for financial services, health, anything regulated.

### Step 3 — Pick the sequence architecture

Match to the goal:

- **Welcome → trust → soft pitch → harder pitch → breakup** — the default for cold leads who opted in for a lead magnet. Goal: convert to first sale or call.
- **Welcome → activation → use case → social proof → upgrade** — for SaaS or product trials. Goal: get the user actually using the product.
- **Welcome → expectation set → value drop → value drop → ask** — for newsletter signups where the goal is engagement, not a sale.
- **Thank you → onboarding → first win → second win → invitation to expand** — for post-purchase. Goal: retention and expansion.
- **Re-engagement / winback** — for stale leads. Different beast — usually 3 emails, more direct, with a "should we remove you" final.

State the chosen architecture in one line.

### Step 4 — Default cadence

For a 5-email sequence over 14 days:

| # | Day | Purpose | Length |
|---|---|---|---|
| 1 | Day 0 (immediately) | Deliver / welcome / set expectations | 100–150 words |
| 2 | Day 2 | Build trust — story, proof, or insight | 150–250 words |
| 3 | Day 5 | Soft introduction of the offer | 200–300 words |
| 4 | Day 9 | Direct ask with social proof | 200–300 words |
| 5 | Day 14 | Final ask + breakup | 100–150 words |

For 3-email sequences: compress to Days 0, 5, 14. For 7-email sequences: add Days 4 and 11 with additional value/proof.

Always send Email 1 immediately on trigger — delays cost engagement.

### Step 5 — Write the sequence

Apply these rules to every email:

- **Each email has one job.** Don't bundle "welcome and pitch and case study" into one email. Sequence them.
- **Subject lines are lowercase, 4–8 words, conversational.** They should look like a friend writing, not a brand broadcasting. Examples: "your guide is inside", "quick question for you", "the part nobody talks about".
- **First line matters more than the subject.** The preview text and first sentence are what make people open and keep reading. Never start with "Welcome to [brand]!" — start with something that earns attention.
- **Write to one person.** Use "you," not "you all" or "subscribers." It's a one-to-one channel.
- **One CTA per email.** Even in the value emails, the CTA might just be "reply and tell me X" — but it's still one ask.
- **Personality from brand.md.** If the brand voice is warm and conversational, the sequence reads like letters. If practical and ROI-focused, like a useful colleague's emails. Never default to corporate boilerplate.
- **No images in the first 2 emails.** Plain text outperforms designed emails for nurture sequences because it feels personal. Save designed emails for broadcasts.
- **Sign off as a real person**, not "The Team." Even if it's a brand newsletter, name the human.
- **Reply-friendly.** End at least 2 emails in the sequence with a question that invites a reply. Replies = inbox provider trust = better deliverability for everyone.

### Step 6 — Handoff plan

A nurture sequence doesn't end the relationship — it hands off. Specify:

- **What happens to subscribers who buy during the sequence?** They should be removed from the remaining nurture emails and added to a customer list / post-purchase sequence.
- **What happens to subscribers who don't buy by the end?** They should land in a "general list" that receives broadcasts, not the nurture sequence again.
- **What happens to subscribers who reply?** Replies should route to a real human inbox. Set this expectation with the user.
- **What happens to non-openers?** A re-engagement sub-sequence after 60 days, or list cleaning.

### Step 7 — Compliance check (if regulated)

For regulated brands, scan every email for performance claims, results promises, and required disclaimers. Use only language from the pre-approved library. Flag risky lines with `[REVIEW: reason]`. For financial services especially, every email mentioning returns or outcomes needs a disclaimer.

### Step 8 — Output format

```
# Email Nurture Sequence: [Name]

**Brand:** [from brand.md]
**Trigger:** [what starts the sequence]
**Goal:** [single primary goal]
**Subscriber:** [ICP]
**Paid offer it leads to:** [next step]
**Architecture:** [chosen pattern] — [one-line why]
**Cadence:** [N emails over N days]

---

## Email 1 — Day 0 (immediate)
**Subject:** [subject]
**Preview text:** [first ~50 chars visible in inbox]

[Full email body]

[Sign off — real human name]

**CTA:** [the one ask]

---

## Email 2 — Day 2
[same structure]

[continue for all emails]

---

## Sequence logic

**On purchase / conversion:** Remove from this sequence, add to [post-purchase sequence name].

**On reply:** Route to [inbox / human].

**On sequence completion (no conversion):** Move to [general list / re-engagement].

**On non-open after 60 days:** Trigger re-engagement sub-sequence or remove.

---

## Setup notes

- Email platform: [from brand.md]
- List/segment: [where this sequence runs]
- Sender name: [real human, not brand]
- Reply-to: [real inbox]
- Tracking: [UTMs for any links to brand assets]
```

## Quality bar

Before delivering:

1. **Could a real person read all 5 emails in 10 minutes total?** If longer, cut.
2. **Does each email have one and only one CTA?** If buried or doubled, fix.
3. **Does the first sentence of every email earn the next sentence?** If openers are weak, rewrite.
4. **Does the sequence sound like a human writing to a person, or like a brand broadcasting?** If broadcasting, rewrite in second person.
5. **Are the subject lines openable?** Read them out loud — would you click?
6. **Is the handoff plan complete?** A nurture sequence with no exit logic is half-built.

## What good looks like

A good nurture sequence reads like the helpful, slightly opinionated emails of someone who knows what they're talking about and is happy you signed up. It teaches one thing per email, builds trust without grovelling, and asks for the sale clearly when the time comes. A bad nurture sequence is 12 emails of "welcome to our newsletter" interrupted by sudden product pitches — which is what most brands ship, and why most subscribers unsubscribe by email 4.
