---
name: photo-shotlist-director
description: Produces detailed photo shotlists and creative briefs for product, lifestyle, food, event, or brand photography shoots. Use whenever the user asks to plan a photoshoot, write a shot list, brief a photographer, brief an agency on what to shoot, plan content for a shoot day, prepare for a product shoot, or figure out what visuals to capture for a campaign. Outputs a structured brief with shot-by-shot specs (composition, mood, props, must-haves) ready to hand to a photographer or creative agency. Always reads brand.md first.
---

# Photo Shotlist Director

## Purpose

This skill produces the document a photographer or creative agency needs to show up to a shoot day prepared. It does not generate images — it directs the humans (or AI tools) who do. The output is a brief, not a final asset.

This is one of the most common gaps in founder-led brands: the agency asks "what do you want us to shoot?" and the founder doesn't have a clear answer, so the agency makes assumptions and the resulting content is generic. This skill closes that gap.

## When to use

Trigger on: "what should we shoot," "plan a photoshoot," "write a shot list," "brief the photographer," "brief the agency on what to shoot," "prep for shoot day," "what visuals do we need for [campaign]," "I have a shoot next week," or any request involving directing visual content production.

Also trigger proactively when the user mentions an upcoming campaign, product launch, or content push and there's no shoot brief in the conversation yet.

## Instructions

### Step 1 — Load brand context

Call `brand-context-loader` first. The brand's voice, customer segments, and channels directly determine the visual direction. A B2B brand shoots differently than a DTC food brand.

### Step 2 — Gather the shoot brief

Ask the user these questions in a single message:

1. **What's the shoot for?** Specific campaign, evergreen content library, product launch, seasonal moment, social refresh?
2. **What channels will the assets live on?** Instagram feed, Reels, website hero, email, paid ads, print? Each has different aspect ratios and crop tolerances.
3. **What's the timeline and budget reality?** Half-day vs. full-day vs. multi-day shoot. One photographer or full crew. This sets how ambitious the shotlist can be.
4. **What's the location?** Studio, on-site at the business, outdoor, customer location, multiple locations.
5. **What products, people, or props are available?** Especially for food and product brands — what's the hero, what's the supporting cast.
6. **Any references?** Pinterest boards, competitor posts, past shoots they liked. References cut briefing time in half.
7. **What's the one shot they cannot leave the shoot without?** The hero shot. Force them to name it.

If the user can't answer some of these, that's fine — flag the gaps in the output so they can fill them before shoot day.

### Step 3 — Determine the shot count

Realistic shot counts per shoot day:

- **Half-day product shoot, single setup:** 8–15 shots
- **Half-day food shoot:** 6–10 hero dishes, 15–25 total shots with details and lifestyle
- **Full-day lifestyle shoot:** 20–40 final selects, plan for 60–80 captures
- **Event coverage:** different beast — plan moments and zones, not individual shots

Don't over-pack the shotlist. A shoot that finishes 12 great shots beats one that rushes through 30 mediocre ones.

### Step 4 — Build the shotlist

For each shot, specify:

- **Shot number and name** (e.g. "01 — Hero pastry overhead")
- **Type** (hero, supporting, detail, lifestyle, behind-the-scenes, social cutdown)
- **Aspect ratio(s)** the photographer should capture (4:5, 1:1, 9:16, 16:9 — usually shoot wide and crop later, but call out vertical-first shots explicitly)
- **Composition** (overhead, eye-level, 45°, low angle, macro)
- **Subject** (what's in frame)
- **Props and supporting elements** (what surrounds the subject)
- **Lighting mood** (bright and airy, moody and warm, studio clean, golden hour, etc.)
- **Color palette** (pull from brand.md voice section)
- **Must-have details** (steam rising, hands in frame, logo visible, no logo visible, etc.)
- **Channel destination** (where this specific shot will be used)
- **Reference image link or description** (if available)

### Step 5 — Add the supporting sections

Beyond the shot-by-shot list, every brief should include:

**Brand visual guardrails**
Pull from `brand.md` voice section. Things like:
- Color palette
- Words the brand uses (in case any text appears in-shot)
- Vibes to avoid (e.g. "no overly staged perfection — we're casual and warm")

**Logistics checklist**
- Call time
- Location address
- On-site contact
- Equipment the brand is providing (products, props, surfaces)
- Equipment the photographer is providing
- Wardrobe notes (if people are in frame)
- Permits or permissions needed

**Approval and delivery**
- Who reviews selects (and when)
- Number of finals expected
- File format and size requirements per channel
- Editing direction (color grade, retouching level)
- Usage rights (this matters — be explicit about whether the brand can use the images in paid ads, on third-party sites, in perpetuity, etc.)

**Stretch shots**
A separate list of 3–5 "if there's time" shots. Never put these in the main list — they distract from the must-haves.

### Step 6 — Output format

Deliver as a single markdown brief, structured like this:

```
# Photo Shoot Brief: [Campaign / Shoot Name]

**Brand:** [from brand.md]
**Date:** [shoot date]
**Location:** [location]
**Channels:** [where assets will live]
**Hero shot (the one we cannot leave without):** [the single most important shot]

---

## Brand visual guardrails
- Voice: [from brand.md]
- Color palette: [colors]
- Vibes we want: [3–5 words]
- Vibes to avoid: [3–5 words]
- References: [links or descriptions]

---

## Shot list

### 01 — [Shot name]
- **Type:** [hero / supporting / detail / lifestyle]
- **Aspect ratios:** [list]
- **Composition:** [angle and framing]
- **Subject:** [what's in frame]
- **Props:** [supporting elements]
- **Lighting:** [mood]
- **Must-haves:** [non-negotiables]
- **Channel:** [where this lives]
- **Reference:** [if any]

[continue for all shots]

---

## Stretch shots (if time permits)
- [shot 1]
- [shot 2]

---

## Logistics
- Call time:
- On-site contact:
- Brand provides:
- Photographer provides:
- Wardrobe:
- Permits:

---

## Approval and delivery
- Selects review by:
- Number of finals:
- File specs:
- Editing direction:
- Usage rights:

---

## Open questions for the brand owner
- [anything the user couldn't answer in the brief, listed clearly so they can fill in before shoot day]
```

## Quality bar

Before delivering the brief, check:

1. **Could a photographer who has never met this brand execute this brief without calling for clarification?** If no, add specificity.
2. **Is the hero shot unmistakably identified?** If a shoot day runs short, the hero must survive.
3. **Does every shot have a destination channel?** A shot with no channel is a shot that won't get used.
4. **Are aspect ratios called out for vertical-first shots?** Photographers default to horizontal. If you need vertical for Reels, say so explicitly.
5. **Does the brief reflect the brand voice from brand.md, or could it be for any brand?** If generic, rewrite.

## What good looks like

A good shotlist makes the photographer's job easier and the founder's review faster. It eliminates the post-shoot conversation that starts with "I thought you meant..." A bad shotlist is a list of nouns ("croissant, latte, hands") with no direction, which is what most founders send today. The whole point of this skill is to fix that.
