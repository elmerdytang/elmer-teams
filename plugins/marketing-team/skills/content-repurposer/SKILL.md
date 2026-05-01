---
name: content-repurposer
description: Takes one piece of content (newsletter edition, video, podcast episode, blog post, long-form essay) and turns it into multiple format-specific outputs across channels (social posts, email snippets, video scripts, carousel decks, quote graphics, short clips). Use whenever the user asks to repurpose content, turn a newsletter into social posts, break a video into clips, multiply one piece of content, "I wrote a thing — what else can we do with it," or extract content from a long-form asset. Outputs a complete repurposing plan with channel-specific drafts. Always reads brand.md first.
---

# Content Repurposer

## Purpose

Most solopreneur content brands have the same problem: they make one good piece of content per week (a newsletter, a podcast, a video) and then it dies. Meanwhile, that one piece could feed an entire week of social posts, a follow-up email, a quote graphic, three short clips, and a LinkedIn essay — if someone took the time to break it down.

This skill is that someone. It takes one input asset and produces a complete repurposing plan, channel by channel, in the brand voice.

## When to use

Trigger on: "repurpose this," "turn this into social posts," "what else can we do with this newsletter," "break this video into clips," "I wrote a long thing — help me multiply it," "extract content from this," "make social from this," "turn this podcast into a carousel," or any request involving multiplying one source piece into many derivative pieces.

Do **not** use this skill for:
- Writing original content from scratch (use the appropriate writer skill)
- Editing or improving the source piece (work on it directly)
- Translating between languages

## Instructions

### Step 1 — Load brand context

Call `brand-context-loader` first. Voice consistency across formats is the entire point of this skill.

### Step 2 — Read the source piece in full

The user must provide the source content — a newsletter draft, a video transcript, a blog post, a podcast outline. Read it completely. Do not skim. The whole skill depends on actually understanding what the source says.

If the source isn't provided, ask for it. Don't invent.

### Step 3 — Gather the brief

Ask in a single message:

1. **Which channels are we repurposing for?** Possible: LinkedIn post, LinkedIn carousel, X/Twitter thread, Instagram feed post, Instagram carousel, Instagram Reel script, TikTok script, YouTube Short script, Facebook post, Threads post, follow-up email, lead magnet teaser, blog post excerpt, quote graphic, podcast trailer. Default if not specified: LinkedIn post, Instagram carousel, X thread, follow-up email, and 3 quote graphics.
2. **What's the goal?** Drive traffic back to the source, build awareness, build authority, sell something specific. Affects CTAs.
3. **Any specific takeaways the user wants emphasized?** The source piece may have 5 ideas — the user might want to highlight 2.
4. **Any moments to skip?** Compliance-sensitive lines, in-jokes that don't travel, tangents.
5. **Frequency / schedule?** Are these all going out this week, or spaced across two weeks? Affects pacing recommendations.

### Step 4 — Extract the building blocks

Before producing any drafts, do a structured extraction from the source:

- **Core argument** — the single big idea, in one sentence
- **Key claims** — the 3–5 specific points the source makes
- **Stories or anecdotes** — narrative moments worth lifting verbatim
- **Quotable lines** — sentences that stand on their own as graphics or pull-quotes
- **Data points** — numbers, statistics, or specific facts
- **Objections addressed** — counterarguments the source handles
- **Action / CTA** — what the source asks the reader to do

These building blocks are what every channel draft pulls from. State them at the top of the output so the user can sanity-check that you understood the source before reading the drafts.

### Step 5 — Match channels to blocks

Different channels need different blocks. Don't just copy-paste the source into every format.

- **LinkedIn post (long)** — best for: core argument + 1 story + 1 takeaway. 1200–1500 characters. Conversational tone, line breaks every 1–2 sentences for skimmability.
- **LinkedIn carousel** — best for: 5–8 numbered claims, one per slide. First slide = hook. Last slide = CTA.
- **X thread** — best for: argument broken into 6–10 short tweets, each 200–270 chars. First tweet = hook (must work alone). Last tweet = CTA + link back to source.
- **Instagram feed post** — best for: a single quotable line on a graphic + a caption that contextualizes. Caption length 150–300 words.
- **Instagram carousel** — best for: 6–10 slides, visual + 1 sentence each. Slide 1 = hook. Slide 10 = CTA.
- **Instagram Reel / TikTok / YouTube Short script** — best for: hook (3 sec) + payoff (15–45 sec) + CTA. Pull from the source's most counterintuitive or visceral moment.
- **Threads / Bluesky** — best for: a tighter version of the X thread. 4–6 posts.
- **Facebook post** — best for: similar to LinkedIn long-form but more personal. 200–400 words.
- **Follow-up email** — best for: a shorter, sharper version of the source aimed at people who didn't open the original. New subject line, fresh hook, same core takeaway.
- **Quote graphic** — best for: pulling the 3 most quotable lines for designer handoff. Specify text only — visual direction comes from the creative-director agent.
- **Lead magnet teaser** — best for: turning a strong source piece into the seed for a downloadable. Identifies what the long-form asset would be.
- **Blog post excerpt** — best for: a 2–3 paragraph teaser with a "read more" link.
- **Podcast trailer** — best for: extracting the one moment that would make someone hit play on the full episode.

### Step 6 — Write the channel-specific drafts

For each channel selected, produce a complete, send-ready draft. Apply these rules across all formats:

- **Hooks earn the next sentence.** First line / first slide / first tweet / first 3 seconds — all the same job.
- **Voice match.** Read the source piece's tone and the brand voice from `brand.md`. The repurposed pieces should sound like the same writer wrote them, not like a social media intern reformatted them.
- **Each piece must stand alone.** A reader who never sees the source must be able to get value from the derivative piece. "Read the full post here" cannot be the only payoff.
- **One CTA per piece.** Even content-led pieces need an ask — even if it's just "what do you think" or "share if this resonated."
- **No banned filler.** Same list as the copywriter skill — strip "unlock," "leverage," "elevate," etc.

### Step 7 — Sequence and schedule

Don't dump everything at once. Recommend a publishing sequence:

- **Day 0:** Original source piece publishes (newsletter, video, podcast)
- **Day 1:** LinkedIn long-form post (drives traffic back)
- **Day 2:** X thread or Threads post
- **Day 3:** Instagram carousel
- **Day 4:** Quote graphic + caption
- **Day 5:** Reel / Short script (this can be same day as the source if production is fast)
- **Day 7:** Follow-up email to non-openers of the original

Adjust based on what was selected. The principle: spread the channels across the week so the same audience sees the idea multiple times in multiple forms — that's where the compounding effect comes from.

### Step 8 — Compliance check (if regulated)

For regulated brands, scan every derivative piece. Compliance rules apply to social posts the same way they apply to long-form. A claim that's safe inside a 1,200-word newsletter (with disclaimers) can become non-compliant when extracted as a 1-sentence graphic. Flag risky lines with `[REVIEW: reason]`.

### Step 9 — Output format

```
# Content Repurposing Plan: [Source piece title]

**Brand:** [from brand.md]
**Source piece:** [title and format]
**Channels selected:** [list]
**Goal:** [from brief]
**Recommended publish schedule:** [days]

---

## Building blocks extracted from source

- **Core argument:** [one sentence]
- **Key claims:** [3–5 bullets]
- **Stories / anecdotes:** [list]
- **Quotable lines:** [list — verbatim]
- **Data points:** [list]
- **Objections addressed:** [list]
- **Original CTA:** [what the source asks]

---

## Channel drafts

### LinkedIn post (long)
[Full draft]

**CTA:** [the ask]

---

### X thread
1/ [first tweet — must work alone as hook]
2/ [tweet]
3/ [tweet]
…
[final tweet with CTA + link back]

---

### Instagram carousel
- **Slide 1 (hook):** [text]
- **Slide 2:** [text]
- **Slide 3:** [text]
…
- **Slide N (CTA):** [text]

**Caption:** [draft]

---

[Continue for every channel selected]

---

## Quote graphics (text only — design handoff)

1. "[Quotable line]"
2. "[Quotable line]"
3. "[Quotable line]"

**Design direction:** [hand off to the creative-director agent]

---

## Publish schedule

- Day 0: [piece]
- Day 1: [piece]
- Day 2: [piece]
…

---

## Open questions
- [Things the user couldn't answer]
```

## Quality bar

Before delivering:

1. **Does each derivative piece stand on its own without the source?** If a piece only makes sense if you've read the original, rewrite it.
2. **Do the pieces sound like the same writer wrote the source?** If the voice drifts, fix it.
3. **Did the building blocks extraction actually capture what the source said?** Read both side by side.
4. **Is there a clear hook on every piece?** Slide 1, tweet 1, line 1 of every post — they all carry the same burden.
5. **Is the publish schedule realistic for the user's actual workflow?** Don't recommend 7 pieces in 5 days if the user posts twice a week.
6. **No banned filler?** Strip it.

## What good looks like

A good repurposing plan turns one piece of content into a week of distribution without making any of the derivative pieces feel like leftovers. Each one earns its own attention, each one points back to the source naturally, and the brand voice stays consistent across all of them. A bad repurposing plan is the same paragraph copy-pasted into Instagram, LinkedIn, and X with different emoji — which is what most brands ship, and why most repurposed content doesn't perform.
