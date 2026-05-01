---
name: cold-email-writer
description: Writes B2B cold email sequences (3–7 emails) for outbound prospecting campaigns. Use whenever the user asks to write cold emails, draft an outbound sequence, create outreach copy, write a prospecting email, draft a follow-up cadence, or build a cold outreach campaign. Produces complete, send-ready sequences with subject lines, body copy, and timing recommendations, tailored to the brand's voice and the target ICP. Always reads brand.md first.
---

# Cold Email Writer

## Purpose

Generate complete, send-ready B2B cold email sequences that get replies. This skill is the workhorse of any outbound motion — paired with `outbound-prospecting` (which builds the list and sequencing strategy), it covers the full cold outbound stack.

## When to use

Trigger on any of: "write a cold email," "draft an outbound sequence," "I need outreach copy," "write a prospecting email," "build a cold email cadence," "write follow-ups for [campaign]," or any request involving unsolicited B2B outreach to named prospects.

Do **not** use this skill for:
- Warm intros (use `email-broadcast-writer` or compose directly)
- Newsletter content (use `email-broadcast-writer`)
- Lifecycle/nurture emails to existing leads (use `email-nurture-builder`)
- Replies to inbound inquiries (compose directly, no skill needed)

## Instructions

### Step 1 — Load brand context

Call `brand-context-loader` first. You need the brand's voice, what they actually sell, their ICP, and any compliance flags before writing a single subject line.

### Step 2 — Gather the campaign brief

If the user hasn't already provided these, ask for them in a single message (not one at a time):

1. **Who is the target?** Job title, company type, geography, company size if relevant.
2. **What's the offer or ask?** A demo? A 15-min call? A free audit? A reply to a question?
3. **What's the trigger or angle?** Why now? Recent funding, new role, seasonal moment, industry event, or "no specific trigger — cold list."
4. **Sequence length?** Default to 5 emails over 14 days unless told otherwise.
5. **Anything to avoid?** Specific phrases, competitors not to name, claims not to make.

If the user says "use defaults" or "you decide," apply the defaults and note your assumptions in the output.

### Step 3 — Pick the framework

Match the sequence framework to the situation:

- **Problem-Agitate-Solve (PAS)** — when the prospect has a known pain you can name specifically. Best for products that solve a clear, measurable problem (e.g. "your vending corner is empty 60% of the time").
- **Before-After-Bridge (BAB)** — when the value is aspirational or transformational. Best for services and consulting.
- **Challenger / insight-led** — when you have proprietary data or a contrarian POV. Best for high-trust, high-ticket B2B.
- **Question-led / curiosity** — when you have low information about the prospect and need to start a conversation, not pitch. Best for very early sequences or when the offer is hard to explain in 50 words.

State which framework you chose and why in one sentence at the top of the output.

### Step 4 — Write the sequence

Default cadence (5 emails over 14 days):

| # | Day | Purpose | Length |
|---|---|---|---|
| 1 | Day 0 | Initial value-led outreach | 60–90 words |
| 2 | Day 3 | Bump with a new angle | 40–60 words |
| 3 | Day 7 | Social proof or case study angle | 60–90 words |
| 4 | Day 11 | Pattern interrupt or different format (question, video, voice note) | 30–50 words |
| 5 | Day 14 | Polite breakup with optional revival hook | 40–60 words |

**Rules for every email:**

- **Subject lines must be lowercase, 2–6 words, no punctuation.** They should look like a forwarded internal email, not a marketing blast. Examples: "quick question", "[product] at [account name]", "your Q4 plans".
- **Open with the prospect, not yourself.** Never start with "Hi, I'm [name] from [company]." Start with something specific to them.
- **One ask per email.** Never bundle.
- **No more than one link.** Ideally zero in email 1.
- **No images, no logos, no signatures with banners.** Plain text only — anything richer hurts deliverability and looks like marketing.
- **No "I hope this finds you well," "circling back," "just bumping this," "per my last email," or any other phrase that signals template.**
- **Use the brand voice from brand.md.** If the brand voice says "practical and ROI-focused," cut every flowery word. If it says "warm and conversational," keep it human.
- **Personalization slot.** Each email should have a clearly marked `{{personalization}}` token or similar where the sender will paste a sentence specific to the prospect. Tell the user how to fill it.

### Step 5 — Output format

Deliver the sequence as a single markdown block, structured like this:

```
# Cold Email Sequence: [Campaign Name]

**Brand:** [from brand.md]
**Target:** [ICP summary]
**Offer:** [the ask]
**Framework:** [PAS / BAB / Challenger / Question-led] — [one-line why]
**Cadence:** [N emails over N days]

---

## Email 1 — Day 0
**Subject:** [subject]
**Send time:** [Tue–Thu, 7–9am prospect local time recommended]

[Body]

**Personalization slot:** [what to paste in here]

---

## Email 2 — Day 3
[same structure]

[...continue for all emails...]

---

## Sender notes
- Send from a real human inbox, not a marketing domain
- Warm up the sending domain for 2 weeks before launching
- Keep daily send volume under 50/inbox to start
- Reply rate target for a good list: 8–15%
- If reply rate is under 3% after 100 sends, the list is the problem, not the copy
```

### Step 6 — Compliance check (if regulated)

If `brand.md` flagged the brand as regulated, before delivering the output:

1. Scan every email for any claim about results, returns, performance, or outcomes.
2. Cross-check against the pre-approved language library in `brand.md`.
3. Flag any line that needs legal review with `[REVIEW: reason]` inline.
4. Do not deliver "clean-looking" copy that hides risk — surface it.

## Quality bar

Before you hand the output to the user, ask yourself:

1. Would I open this if it landed in my inbox? If no, rewrite the subject.
2. Could a competitor send this exact email? If yes, it's too generic. Add specificity.
3. Does email 1 talk about the prospect more than the sender? If no, rewrite.
4. Is there a single, clear ask? If buried, surface it.
5. Would a busy person reply? If it requires more than 30 seconds of thought, simplify the ask.

If any answer is "no," rewrite before delivering. Don't ship mediocre cold email — it burns the sending domain and the brand reputation.

## What good looks like

A good cold email feels like a smart person noticed something about the prospect and wrote them a short, direct note. A bad cold email feels like a template with mail-merge fields. The difference is specificity and brevity. When in doubt, cut words.
