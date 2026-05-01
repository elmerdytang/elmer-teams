---
name: video-shotlist-director
description: Produces detailed video shotlists and creative briefs for short-form social video, long-form YouTube, brand films, event coverage, customer testimonials, and product demos. Use whenever the user asks to plan a video shoot, write a video shot list, brief a videographer, brief an agency on what to film, plan B-roll, plan an interview shoot, prep for a video shoot day, or figure out what footage to capture for a campaign. Outputs a structured brief with A-roll setups, B-roll lists, motion direction, audio plan, and edit-aware capture notes ready to hand to a videographer or video agency. Always reads brand.md first.
---

# Video Shotlist Director

## Purpose

This skill produces the document a videographer or video agency needs to show up to a shoot day prepared. Like its photo counterpart, it doesn't generate footage — it directs the humans (or AI tools) who do. The output is a brief, not a final asset.

Video shoots fail differently than photo shoots. The most common failure isn't a missed composition — it's missing coverage (no cutaways), bad audio (which can't be fixed in post), or footage that can't be edited because nobody planned the cut. This skill is built to prevent those specific failures.

## When to use

Trigger on: "what should we film," "plan a video shoot," "write a video shot list," "brief the videographer," "plan B-roll for [campaign]," "prep for video shoot day," "I have a shoot next week" (when the context is video, not stills), "plan a customer testimonial video," "what footage do we need for the launch," or any request involving directing video production.

Distinct from `photo-shotlist-director` (still images), `video-script-shortform` (writes the script), and `video-script-longform` (writes the long-form script). Workflow: script first → shotlist from script → shoot.

If the user hasn't written the script yet, suggest running `video-script-shortform` or `video-script-longform` first, then come back to this skill.

## Instructions

### Step 1 — Load brand context

Call `brand-context-loader` first. Brand voice, customer segments, and channels determine pacing, edit style, and aspect ratio defaults.

### Step 2 — Gather the shoot brief

Ask in a single message:

1. **What's the deliverable?** A 30-second Reel, a 2-minute customer testimonial, a 10-minute YouTube explainer, event recap, brand film, product demo. Each has wildly different shot requirements.
2. **Is there a script or storyboard already?** If yes, read it. The shotlist is derived from the script, not invented from scratch.
3. **What's the primary aspect ratio?** 9:16 vertical, 1:1 square, 16:9 horizontal. This isn't a "fix in post" decision — it determines framing on set.
4. **What channels?** Reels/TikTok/Shorts, YouTube, website hero, paid ads, internal sales decks. Affects length, captions, hook discipline.
5. **Who's on camera?** The founder, a customer, a hired actor, no one (B-roll only). If it's a customer or founder, are they comfortable on camera or do they need handholding?
6. **What's the location?** Studio, customer site, event venue, outdoor, multiple locations. Multi-location shoots need a separate brief per location.
7. **Crew size?** Solo videographer with a gimbal vs. full crew with sound op, gaffer, and DP. This sets ambition.
8. **Timeline and shoot day length?** Half-day caps you at 2–3 setups. Full-day allows 4–6.
9. **References?** Specific videos they want this to feel like. Cuts briefing time in half.

### Step 3 — Determine the shot count and coverage strategy

Realistic capture targets per shoot day:

- **Half-day, single subject, single location:** 1 main A-roll setup + 15–25 B-roll clips
- **Full-day customer testimonial at customer site:** 1 interview setup + 30–50 B-roll clips of the customer's environment, the product in use, hands, faces, details
- **Full-day brand film:** 3–5 setups, 40–60 total clips, plan for a 60–90 second final cut
- **Event coverage:** Plan zones and moments, not individual shots. Aim for 80–120 short clips.
- **Product demo:** 1 main setup, 20–40 detail and angle variations

**Coverage rule:** for every A-roll line of script, plan at least 3 B-roll options that can cover it in the edit. Editors need choices, not exact matches.

### Step 4 — Build the shotlist in two parts

Video shotlists have two distinct sections that should never be merged:

#### A-roll (the spine)

The footage with the primary subject — the person speaking, the product hero, the action that drives the story. For each A-roll setup:

- **Setup number and name** (e.g. "A1 — Founder interview, kitchen")
- **Aspect ratio** (call out vertical-first explicitly)
- **Framing** (medium close-up, wide, two-shot, etc.)
- **Lens choice if known** (35mm, 50mm, 85mm — videographers care about this)
- **Lighting setup** (natural window light, three-point, single key, available light)
- **Audio plan** (lav mic, boom, on-camera shotgun — and a backup. Audio is the #1 failure point in video.)
- **Subject direction** (what the person should do, where they should look, how they should sit/stand)
- **Script reference** (which lines from the script this setup covers)
- **Backup take notes** (alt versions to capture: shorter take, alt phrasing, silent reaction shots)

#### B-roll (the cover)

Everything that isn't the primary subject. This is where most shoots underdeliver. For each B-roll clip:

- **Clip number and name** (e.g. "B07 — Hands placing pastry on tray")
- **Type** (action, detail, environment, reaction, transition, texture)
- **Duration target** (3–5 seconds is the sweet spot for editable B-roll)
- **Motion** (locked-off, slow push, slow pull, handheld follow, gimbal reveal, whip pan)
- **Subject** (what's in frame)
- **Why it exists** (which moment in the edit it covers — "covers the line about freshness")
- **Aspect ratio considerations** (if vertical, framing must work cropped)

### Step 5 — Add the supporting sections

**Audio plan**

This deserves its own section because it's the most common video shoot failure. Specify:
- Primary audio source for A-roll (lav, boom, both)
- Backup audio source
- Room tone capture (60 seconds of silence at every location — non-negotiable)
- Wild sound to capture (ambient sounds for the edit: machinery, kitchen sounds, crowd, footsteps)
- Music plan (will the edit use licensed music? voiceover only? sync sound?)

**Brand visual guardrails**

Pull from `brand.md`. Include:
- Color palette (affects grading direction)
- Pacing (snappy and energetic vs. slow and considered)
- On-screen text style (if any)
- Logo usage rules (when it appears, when it doesn't)
- Vibes to avoid

**Coverage checklist**

A short list of "did we get..." items the videographer can tick off before wrapping:
- Establishing shot of location?
- Wide, medium, and close of every key action?
- At least 3 B-roll options for every script line?
- Room tone at every location?
- Reaction shots / silent moments?
- Hands and faces (always undervalued in pre-production)?
- Vertical-safe framing on every shot if 9:16 is the deliverable?

**Logistics checklist**

- Call time
- Location address(es) and order
- On-site contact
- Power and parking
- Equipment the brand provides (props, products, talent wardrobe)
- Equipment the videographer provides (camera, audio, lights, grip)
- Wardrobe notes for on-camera talent
- Permits or permissions
- Hair/makeup if applicable

**Approval and delivery**

- Who reviews the rough cut and when
- Number of rounds of revisions included
- Final delivery format(s) and aspect ratios
- File specs per channel (codec, bitrate, frame rate)
- Captions/subtitles requirements (burned-in vs. SRT)
- Music licensing responsibility
- Usage rights (paid ads, third-party use, perpetuity — same warning as photo: get this in writing)

### Step 6 — Output format

Deliver as a single markdown brief:

```
# Video Shoot Brief: [Project Name]

**Brand:** [from brand.md]
**Deliverable:** [what's being made]
**Length:** [final cut target]
**Primary aspect ratio:** [9:16 / 1:1 / 16:9]
**Channels:** [where the final video lives]
**Shoot date:** [date]
**Location(s):** [list]
**Script status:** [linked / attached / not yet written]

---

## Brand visual guardrails
- Voice: [from brand.md]
- Pacing: [snappy / considered / cinematic]
- Color palette: [colors]
- On-screen text style: [if any]
- Vibes we want: [3–5 words]
- Vibes to avoid: [3–5 words]
- References: [links]

---

## A-roll setups

### A1 — [Setup name]
- **Aspect ratio:**
- **Framing:**
- **Lens:**
- **Lighting:**
- **Audio:**
- **Subject direction:**
- **Script reference:**
- **Backup takes:**

[continue for all A-roll setups]

---

## B-roll list

### B01 — [Clip name]
- **Type:**
- **Duration:**
- **Motion:**
- **Subject:**
- **Covers:**

[continue for all B-roll clips, grouped by location or scene if helpful]

---

## Audio plan
- Primary A-roll audio:
- Backup audio:
- Room tone: [yes — at every location]
- Wild sound to capture:
- Music direction:

---

## Coverage checklist (verify before wrapping each location)
- [ ] Establishing shot
- [ ] Wide / medium / close of every key action
- [ ] 3+ B-roll options per script line
- [ ] Room tone (60s silence)
- [ ] Reaction / silent moments
- [ ] Hands and faces
- [ ] Vertical-safe framing (if 9:16)

---

## Logistics
- Call time:
- Locations (in order):
- On-site contact:
- Brand provides:
- Videographer provides:
- Wardrobe:
- Permits:
- Hair/makeup:

---

## Approval and delivery
- Rough cut review by:
- Revision rounds included:
- Final delivery formats:
- File specs per channel:
- Captions:
- Music licensing:
- Usage rights:

---

## Open questions for the brand owner
- [gaps the user couldn't fill in the brief]
```

## Quality bar

Before delivering the brief, check:

1. **Is the audio plan explicit and has a backup?** If audio fails, the shoot fails. No exceptions.
2. **Does every script line have at least 3 B-roll options?** If no, the editor will be stuck.
3. **Is the primary aspect ratio called out on every setup?** Vertical-first shoots fail when the videographer defaults to 16:9.
4. **Is the hero moment unmistakable?** If the shoot day runs short, what survives?
5. **Could a videographer who has never met this brand execute this brief without calling for clarification?** If no, add specificity.
6. **Is "room tone at every location" in the coverage checklist?** This single item saves more shoots than any other note.

If any answer is "no," rewrite before delivering.

## What good looks like

A good video brief reads like a shooting plan, not a wish list. It tells the videographer exactly what to point the camera at, exactly what audio to capture, and exactly how the editor will use the footage. A bad video brief is a list of vibes and a script — which is what most founders send today, and why most founder-led video content gets re-shot.

The single biggest difference between this skill and `photo-shotlist-director` is the obsession with audio and coverage. Photographers can recover from a missed shot; videographers can't recover from missed audio or insufficient B-roll. Plan accordingly.
