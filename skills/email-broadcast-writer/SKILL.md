---
name: email-broadcast-writer
description: Writes one-off email broadcasts — newsletter editions, campaign emails, announcement blasts, promotional sends, and any single email sent to a list segment at a scheduled time. Use whenever the user asks to write a newsletter, write a broadcast, write this week's email, draft an announcement, write a promo email, write a launch email, write a campaign send, or send something to the list. Outputs a complete, send-ready broadcast with subject lines, preview text, body copy, and CTA. Always reads brand.md first. Distinct from email-nurture-builder which writes automated sequences.
---

# Email Broadcast Writer

## Purpose

A broadcast is a single email sent to a list (or segment) at a scheduled moment. It's what most people picture when they hear "email marketing" — the weekly newsletter, the launch announcement, the sale email, the founder note. Unlike nurture sequences (which run on autopilot), broadcasts are written fresh each time and tied to something happening right now.

This skill is the workhorse for any brand with a regular content cadence.

## When to use

Trigger on: "write a newsletter," "write this week's email," "write a broadcast," "draft an announcement," "write a promo email," "write a launch email," "write a campaign send," "write a holiday email," "send something to the list," or any request involving a single email going to a list segment.

Do **not** use this skill for:
- Automated sequences (use `email-nurture-builder`)
- Cold outbound to people who didn't opt in (use `cold-email-writer`)
- Transactional emails (operational, not marketing)
- One-to-one replies

## Instructions

### Step 1 — Load brand context

Call `brand-context-loader` first. The brand voice is everything in broadcasts — readers can spot a generic newsletter in two seconds.

### Step 2 — Gather the brief

Ask in a single message:

1. **What's the broadcast for?** Recurring newsletter edition, product launch, sale, event, announcement, founder note, content roundup, urgent update.
2. **What's the one thing the reader should take away?** If you can't say it in one sentence, the broadcast isn't ready to write.
3. **What action do you want them to take?** Read a post, buy a product, register for an event, reply, share, or just absorb the message. Be specific.
4. **Who's getting it?** Whole list, a specific segment, customers only, leads only. Different segments need different tone and context.
5. **What's the news, hook, or story?** Broadcasts work best when tied to something real — a current event, a customer story, a personal observation, a product release, a date-anchored moment.
6. **Any assets to reference?** Blog posts, products, landing pages, past emails, case studies. The CTA usually points to one of these.
7. **Length preference?** Short (under 200 words), medium (200–500), long (500+). Default is medium for newsletters, short for promos and announcements.
8. **Compliance flags?** Especially relevant for regulated brands.

### Step 3 — Pick the broadcast type

Match structure to purpose:

- **Personal essay / founder note** — opens with a story or observation, weaves in a lesson, ends with a soft CTA. Best for: building trust, founder-led brands, content-driven brands.
- **Curated roundup** — 3–5 items the reader should know about. Best for: weekly newsletters, industry digests, content-heavy brands. Lower writing burden, lower distinctiveness.
- **Single insight** — one specific lesson or framework, fully explored. Best for: educational brands, B2B thought leadership, expertise-driven content.
- **Direct promo** — straight to the offer, urgency, CTA. Best for: sales, launches, time-bound promotions. Use sparingly — a list that gets only promos churns.
- **Announcement** — short, clear, single message. Best for: launches, schedule changes, big news.
- **Storytelling** — narrative-led, tells a customer story or founder story. Best for: case study delivery, building emotional resonance, anniversary or milestone moments.

State the chosen type in one line.

### Step 4 — Write the broadcast

Apply these rules:

- **Subject line is everything.** Spend disproportionate effort here. Generate 5 options, deliver the best 3 in the output.
   - Lowercase, conversational, 4–8 words
   - Curiosity > clickbait
   - Specific > clever
   - Avoid: "Newsletter #47," "Weekly update," "[Brand Name] Newsletter," anything with "🚀" or "✨"
   - Test it: would you open this from a friend?
- **Preview text is the second subject line.** It's the first ~90 characters visible in the inbox after the subject. Use it — don't waste it on "view this email in your browser."
- **First sentence earns the second sentence.** Never start with "Hi everyone" or "Hope you're having a great week."
- **One main idea per broadcast.** Even roundup formats should have a thematic spine.
- **Write to one person.** Second person, conversational, like a letter.
- **Voice match.** Read `brand.md → Voice & Tone` and obey strictly.
- **Cut every word that isn't doing work.** Newsletters are read in inboxes between meetings. Brevity is respect.
- **One primary CTA.** Even content-led broadcasts should have one clear ask — even if it's "reply and tell me what you think."
- **Sign off as a real person**, by name (read from `brand.md → People → Owner` or the declared byline). Always.

### Step 5 — Subject line generation

This deserves its own section because subject lines determine open rate, and open rate determines everything downstream.

Generate **5 subject line options**, each pulling a different lever:

1. **Direct** — says exactly what the email is about. Plain, clear, low risk.
2. **Curiosity** — opens a loop the reader has to open the email to close.
3. **Question** — asks the reader something they have an opinion on.
4. **Specific number / detail** — uses a concrete number, name, or fact.
5. **Pattern interrupt** — breaks email convention. A confession, a contrarian claim, an unusual phrase.

Deliver the top 3 in the final output and recommend one as primary.

### Step 6 — Compliance check (if regulated)

If `brand.md → Compliance` declares the brand as regulated, scan for performance claims, results promises, and required disclaimers. Use only language from the pre-approved library. Flag risky lines with `[REVIEW: reason]`. Regulated industries (financial services, health, legal) — every claim about returns or outcomes needs the standard disclaimer or it can't ship.

### Step 7 — Output format

```
# Email Broadcast: [Edition / Campaign Name]

**Brand:** [from brand.md]
**Type:** [chosen type] — [one-line why]
**Send date:** [target send date]
**Segment:** [who receives this]
**Single takeaway:** [the one thing the reader should leave with]
**Primary CTA:** [the one action]

---

## Subject line options

1. **[Recommended]** [subject] — [lever: direct / curiosity / etc.]
2. [subject] — [lever]
3. [subject] — [lever]

**Preview text:** [first ~90 characters visible in inbox]

---

## Body

[Full email copy]

[Sign off — real human name from brand.md]

**CTA button or link:** [verb-led copy] → [destination]

---

## Send notes

- **From name:** [real human, not brand]
- **Reply-to:** [real inbox]
- **Recommended send time:** [day + time, in subscribers' timezone]
- **Tracking:** [UTMs for any links]
- **A/B test recommendation:** [which subject lines to test if list size allows]

---

## Open questions
- [anything the user couldn't answer]
```

## Quality bar

Before delivering:

1. **Could you read the whole broadcast in under 90 seconds?** If longer, cut. (Long-form essays are an exception, but be deliberate.)
2. **Does the first sentence make you want to read the second?** If no, rewrite the opener.
3. **Is the takeaway unmistakable?** If a reader skims, do they still get the point?
4. **Is there one clear CTA?** If buried or doubled, fix.
5. **Does it sound like the brand voice from brand.md, or could it be from any newsletter?** If generic, rewrite.
6. **Are the subject lines openable?** Read them out loud. Would you click?
7. **No banned filler words?** ("unlock," "leverage," "elevate," etc.)

## What good looks like

A good broadcast is a short, specific, well-written message from a real person about something that matters right now. It earns the open with a great subject line, earns the read with a strong first sentence, delivers the takeaway, and asks for one clear action. A bad broadcast is a corporate newsletter nobody opens, full of "exciting updates" and "team highlights" and three competing CTAs. The single biggest difference between the two is restraint — say one thing, say it well, ask for one action, sign off.
