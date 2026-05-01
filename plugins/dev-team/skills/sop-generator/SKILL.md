---
name: sop-generator
description: Generates clear, structured Standard Operating Procedures (SOPs) and README documentation from working code, feature descriptions, or workflows. Use this skill whenever the user has a working feature, process, or automation and needs to document it so it can be handed off, repeated, or scaled. Trigger for phrases like "write an SOP for", "document this", "write a README", "how do I hand this off", "make this repeatable", "document the process", "write this up for the team", or any time something that was just built needs to be captured for others to follow. Also trigger automatically after any feature is confirmed working — documentation is part of the definition of done. Calls brand-context-loader first.
---

# SOP Generator

Converts working code, features, and processes into clean, handoff-ready SOPs and documentation.

Documentation principle: **map workflow → write SOP → automate what's possible.** This skill handles the middle step.

---

## Step 0: Load brand context

Call `brand-context-loader` first. Extract:
- **Owner / brand name** — for the SOP header
- **Tech stack** — if documenting a technical feature, frame steps in the brand's actual tools
- **Business units** — if >1, flag which unit this SOP belongs to

---

## Step 1: Intake

Accept in any form:
- **Working code** → extract the process it implements
- **Verbal walkthrough** → structure it into steps
- **Existing messy notes** → clean and formalize
- **Feature that was just built** → document what it does and how to use/maintain it

Ask ONE clarifying question if needed:
> "Who is this SOP for — a new hire, a client, yourself, or an automated system?"

This determines tone and assumed knowledge level. Then proceed.

---

## Step 2: SOP Structure

Every SOP follows this structure. Adapt length to complexity — don't pad simple processes.

```
════════════════════════════════════════════════
SOP: [Name of Process]
════════════════════════════════════════════════
Version:     1.0
Brand:       {{brand.name}} [ / {{business_unit}} ]
Owner:       {{brand.owner}}
Last Updated: [Date]
Audience:    [Who follows this]
────────────────────────────────────────────────

PURPOSE
What this process does and why it exists. 2–3 sentences max.

TRIGGER
What starts this process (a client request, a scheduled time,
a system event, a team member action).

PREREQUISITES
- [ ] Required access / permissions
- [ ] Required tools / software
- [ ] Required data or inputs

STEPS
1. [Action verb] + [what to do] + [where to do it]
   → Expected result: [what you should see]
   → If it fails: [what to check]

2. ...

OUTPUTS / DELIVERABLES
What is produced when this process completes successfully.

ERROR HANDLING
| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| [what went wrong] | [why] | [what to do] |

ESCALATION
If the process cannot be completed, contact: [who] via [how].

NOTES / EXCEPTIONS
Any edge cases, seasonal variations, or client-specific rules.
════════════════════════════════════════════════
```

---

## Step 3: README (for technical features)

When the SOP is for a codebase feature, also generate a README section:

```markdown
## [Feature Name]

**What it does:** [1-sentence summary]

### Setup
[Steps to configure or enable this feature]

### Usage
[How to trigger / use it — with examples]

### Environment Variables Required
| Variable | Description | Example |
|----------|-------------|---------|
| `DB_URL` | Database connection string | `postgres://...` |

### How it works (briefly)
[2–4 sentences on the logic flow — enough for a developer to orient]

### Known Limitations
- [Any edge cases or known issues]

### Maintenance
- [What needs periodic attention — e.g. "Check logs weekly for failed webhook deliveries"]
```

---

## Step 4: Automation Annotation

For any step that is (or could be) automated, add a tag:

```
Step 3: Send confirmation email to client
[🤖 AUTOMATED via [automation platform from brand.md] — trigger: new row in [data source]]
```

```
Step 5: Manually verify scan logged correctly
[⚠️ MANUAL — candidate for automation via webhook listener]
```

This keeps the SOP honest about what's human vs. machine, and surfaces automation opportunities.

---

## Step 5: Handoff Checklist

Append to every SOP:

```
HANDOFF CHECKLIST
────────────────────────────────────────────────
Before handing this process to someone else:
- [ ] SOP reviewed by owner ({{brand.owner}})
- [ ] New person has completed a dry run with supervision
- [ ] Access and permissions granted
- [ ] Error handling scenarios walked through
- [ ] Escalation path confirmed
- [ ] SOP stored in: [location per brand.md → Channels / Operations]
────────────────────────────────────────────────
```

---

## Output Formats

Default to **Markdown** (easiest to paste into Notion, GitHub, or Google Docs).

If the user asks for a Word doc, trigger the `docx` skill.
If the user asks for a PDF, trigger the `pdf` skill.

---

## Behavior Rules

- **Write for the audience, not for the owner.** If it's for a new hire, explain things they won't know.
- **Action verbs only.** Every step starts with a verb: Click, Open, Enter, Run, Send, Verify.
- **No vague steps.** "Update the system" is not a step. "Open [tool] → go to [section] → click Edit → update [field] → Save" is a step.
- **Flag automation gaps.** Always note manual steps that could be automated.
- **Version it.** Every SOP has a version number. When updated, bump the version.
- **Short is better.** If a process has 3 steps, the SOP has 3 steps. Don't inflate.
