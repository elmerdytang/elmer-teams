---
name: brand-context-loader
description: Loads and parses the brand.md file at the project root to give Claude full context about the current brand — its identity, voice, business units, products, customers, channels, pricing rules, finance, operations, tech stack, portfolio context, and escalation rules. Use this skill at the start of any task that produces brand-facing work (copy, design briefs, campaigns, emails, outreach, reports, pricing, quotes) or whenever the user asks "what does this brand do," "load the brand context," "what's the voice for this brand," or any question that requires brand-specific knowledge before answering. Every other marketing, sales, content, finance, or technical skill in this plugin should call this first.
---

# Brand Context Loader

## Purpose

This skill is the foundation of the brand-agnostic plugin. Every other skill assumes a `brand.md` file exists at the project root describing the current brand. This skill reads, validates, and surfaces that context so downstream skills produce on-brand work without asking the user to repeat themselves.

## When to use

Invoke at the very start of any task where the output is brand-facing, pricing-related, or requires knowing how this specific business operates. If the user is working in a brand project folder (the presence of `brand.md` is the signal), assume this skill should run first unless the task is purely technical and unrelated to the brand (e.g., debugging an unrelated script).

Other skills in this library will explicitly say "first call brand-context-loader." Do that before generating any deliverable.

## Instructions

### Step 1 — Locate brand.md

Look for `brand.md` in the current working directory (the project root). If it doesn't exist, stop and tell the user:

> "I can't find a `brand.md` file in this project. Every brand project should have one at the root. Want me to scaffold a blank one using the standard schema?"

If the user agrees, create a blank `brand.md` using the schema in the **Schema reference** section below.

### Step 2 — Read the file in full

Read `brand.md` completely. Do not skim. The file is structured into sections; you'll need to be able to answer questions from any of them later in the task.

### Step 3 — Extract and hold the key facts

After reading, mentally (or in a brief summary at the top of your response) hold these key facts ready:

- **Brand identity** — name, one-liner, what they actually sell
- **Business units** — if the brand has more than one (e.g., a services arm + a product arm), know what each one does
- **Voice** — 3–5 personality adjectives, words to use, words to avoid
- **Audience** — primary and secondary segments
- **Channels** — where this brand actually shows up
- **Pricing rules** — currency, target margins, tax rate, premiums, discount policy
- **Tech stack** — languages, frameworks, hosting, deployment pattern (if applicable)
- **Portfolio context** — sibling brands, shared resources (if this brand is part of a larger portfolio)
- **Escalation rules** — what you can decide vs. what must go to the owner
- **Hard limits** — any spend caps, discount caps, compliance flags

### Step 4 — Handle multi-unit brands

If `brand.md` declares more than one business unit under `## Business Units`, determine which unit the current task is about:

- If the task obviously maps to one unit (e.g., "write a cold email to event planners" for a business whose only event-facing unit is "Onsite Services"), proceed with that unit.
- If ambiguous, ask the user:
  > "You have two business units — [Unit 1] and [Unit 2]. Which is this task about? (Or 'both' if it applies across the brand.)"
- For brand-wide work (positioning, voice, portfolio-level reporting), both units are in scope.

### Step 5 — Flag regulated brands

If `brand.md` declares the brand as regulated (financial services, health, legal, etc.) under a `## Compliance` or `## Regulatory` section, raise this flag for downstream skills. Any copy, claim, or public-facing output must be reviewed against the compliance rules listed in `brand.md` before it's finalized. Never invent compliance language — only use what's explicitly approved in the file.

### Step 6 — Confirm and proceed

Briefly confirm context to the user in 1–2 sentences before starting the actual task. Example:

> "Loaded context for [Brand Name] — [one-liner], voice is [3 adjectives], working in business unit [Unit Name], escalation rule says [key rule]. Proceeding with [task]."

This confirms to the user that you read the right file and gives them a chance to correct you before you produce work based on stale context.

## Schema reference

Every `brand.md` should follow this structure. If a section is empty or not applicable, leave the heading with `_TBD_` or `_N/A_` underneath rather than deleting it — the consistency matters for downstream skills.

```markdown
# Brand: [Name]

## Identity
- Legal name:
- Trading name:
- Founded:
- One-line description:
- What we actually sell:

## Voice & Tone
- Personality (3–5 adjectives):
- Words we use:
- Words we never use:
- Example of on-brand copy:

## Business Units (if applicable — otherwise delete this section)
- Unit 1 — [Name]: [one-line description]
- Unit 2 — [Name]: [one-line description]
- Shared across units: [voice / customers / channels / team]
- Unit-specific differences: [pricing tiers / audiences / compliance]

## Products / SKUs
- Source of truth (file path or system):
- Pricing tier logic:

## Customers
- Primary segment:
- Secondary segment:
- Tone shifts by segment:

## Channels
- Website:
- Email platform:
- Social handles:
- Marketplaces:

## Pricing Rules
- Currency: (e.g., ₱, $, €)
- Target gross margin:
- Minimum gross margin (floor):
- Tax rate: (e.g., VAT 12%, sales tax 7%, none)
- Rush premium:
- Onsite / mobilization premium:
- Bulk discount policy:
- Minimum order:

## Finance
- Fiscal year:
- Accounting software:
- Tax jurisdiction:
- Bank accounts (reference names only):
- Ledger location: (relative path to the canonical transaction ledger, e.g. `./finance/ledger-2026.csv` or a Google Sheet reference)
- Ledger format: (e.g. `quickbooks-online`, `simple-sheet`, `bank-statement`, `custom` — controller agent uses this to pick the right parser)

## Operations
- Suppliers (reference names):
- Fulfillment partner:
- Inventory system:
- SLA commitments:

## Tech Stack (if applicable — otherwise delete this section)
- Primary language(s):
- Framework(s):
- Database:
- Hosting / deployment target:
- Deployment pattern: (e.g., Docker + VPS, Vercel, Railway, manual deploy, staging-first)
- Key integrations: (e.g., SAP B1, Salesforce, Stripe)
- Coder experience level: (senior / mid / junior / AI-guided)
- Workflow discipline: (e.g., local stage before deploy, CI/CD auto-deploy)

## Portfolio Context (if this brand is part of a larger portfolio — otherwise delete this section)
- Portfolio name:
- Sibling brands:
- Shared resources: (team / office / admin / tools)
- Cross-sell or cross-market opportunities:

## People
- Owner:
- Key contacts (role → reference name):

## Escalation rules
- Decisions agents can make autonomously:
- Decisions that must come to the owner:
- Hard limits (spend caps, discount caps, etc.):

## Compliance / Regulatory (if applicable — otherwise delete this section)
- Regulatory body:
- Required disclaimers:
- Claims that are NOT permitted:
- Pre-approved language library:
```

## What this skill does NOT do

- It does not modify `brand.md`. If facts are wrong or missing, surface that to the user — don't silently edit.
- It does not store secrets. Bank numbers, API keys, customer PII should be referenced by name, not stored in `brand.md`.
- It does not make brand decisions. If `brand.md` is silent on something, ask the user; don't guess.
