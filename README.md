# elmer-teams — a marketplace of brand-agnostic agent teams

Three Claude Code plugins for solopreneurs running multiple brands. One repo, one marketplace, three plugins you can install independently or together. Every plugin reads a single `brand.md` manifest at each project's root, so the same installed plugin serves every brand in your portfolio.

---

## The idea

You own multiple brands. Each one needs marketing help, financial reporting, and (sometimes) software work — but hiring a team per brand is impossible. The alternative: one set of AI teams that load whichever brand you're currently working on.

`cd` into Brand A's folder, invoke an agent, get on-brand work. `cd` into Brand B's folder, invoke the same agent, get different on-brand work. No copy-paste context between projects. No drift. One canonical set of agents, many brands.

---

## The three plugins

| Plugin | Agents | Skills | What it does |
|---|---|---|---|
| `marketing-team` | 5 | 14 | Positioning, content, demand gen, creative direction, performance analysis |
| `finance-team` | 2 | 12 | CFO (decisions: pricing, quotes, profitability) + Controller (records: monthly close, financial statements, variance reports) |
| `dev-team` | 1 | 8 | CTO orchestrating the SDLC: API spec, schema, audits, deployment, SOPs — plus stack-conditional patterns for Next.js + Supabase |

Install one, two, or all three depending on what each brand needs.

### `marketing-team` — agents

| Agent | Role |
|---|---|
| `brand-strategist` | Low-frequency: ICP, personas, positioning, messaging architecture. Updates brand.md. |
| `content-engine` | Workhorse: newsletters, broadcasts, nurture sequences, content repurposing. |
| `creative-director` | Campaigns + shoots: briefs, concepts, photo/video direction, review. |
| `demand-gen` | B2B lead funnel: outbound, lead magnets, landing pages, nurture, direct response. |
| `performance-analyst` | Independent measurement: weekly rollups, monthly recaps, campaign post-mortems. |

### `finance-team` — agents

| Agent | Role |
|---|---|
| `cfo-founder` | Decisions: pricing, costs, margins, quotes, market benchmarks. The financial conscience. |
| `controller` | Records: reads the brand's transaction ledger, produces P&L, balance sheet, cash-flow statement, variance reports, and runs the monthly close. Hand-off-ready output for a bookkeeper or board. |

### `dev-team` — agents

| Agent | Role |
|---|---|
| `cto-founder` | Technical leadership across the SDLC. API spec → schema → code audit → deployment → SOP. Stack-aware via brand.md. |

---

## How `brand.md` works

Every project has one. It's the contract between you and the teams. The plugins read it at the start of every session via the shared `brand-context-loader` skill (included in all three plugins).

Minimal schema (full version in [plugins/marketing-team/skills/brand-context-loader/SKILL.md](plugins/marketing-team/skills/brand-context-loader/SKILL.md)):

```markdown
# Brand: [Name]

## Identity
- Legal name:
- Trading name:
- One-line description:
- What we actually sell:

## Voice & Tone
- Personality (3–5 adjectives):
- Words we use:
- Words we never use:

## Business Units (only if more than one)

## Products / SKUs
## Customers
## Channels

## Pricing Rules
- Currency: (e.g., ₱, $, €)
- Target gross margin:
- Tax rate:

## Finance
- Fiscal year:
- Accounting software:
- Tax jurisdiction:
- Bank accounts (reference names only):
- Ledger location:        ← required for controller
- Ledger format:          ← required for controller (quickbooks-online | simple-sheet | bank-statement | custom)
- Beginning balances:     ← needed if ledger doesn't cover full fiscal history
- Budget location:        ← optional, needed for budget-variance reports

## Tech Stack (only if technical)
- Primary language(s):
- Framework(s):           ← dev-team's stack-conditional skills key off this
- Database:
- Hosting / deployment target:

## Portfolio Context (only if part of a larger portfolio)
## People
## Escalation rules
## Compliance / Regulatory (only if regulated)
```

A `brand.md` field that's blank or `_TBD_` causes the relevant skill to ask the user to fill it in before producing output. No silent guessing.

---

## Repository layout

```
elmer-teams/                                        ← this repo
├── .claude-plugin/marketplace.json                 ← lists the 3 plugins below
├── plugins/
│   ├── marketing-team/
│   │   ├── .claude-plugin/plugin.json
│   │   ├── agents/    (5 .md files)
│   │   └── skills/    (14 folders, each with SKILL.md)
│   ├── finance-team/
│   │   ├── .claude-plugin/plugin.json
│   │   ├── agents/    (2: cfo-founder, controller)
│   │   └── skills/    (12 folders)
│   └── dev-team/
│       ├── .claude-plugin/plugin.json
│       ├── agents/    (1: cto-founder)
│       └── skills/    (8 folders)
└── README.md
```

`brand-context-loader` lives in **all three** plugins (each plugin is self-contained; no cross-plugin dependencies). Keep them in sync if you edit it.

---

## Install

### Local development (test before publishing)

From any project folder:

```bash
claude --plugin-dir /path/to/elmer-teams/plugins/marketing-team
```

Then invoke any agent or skill:

```
/marketing-team:brand-strategist
/finance-team:controller
/dev-team:cto-founder
```

Edit a skill? Run `/reload-plugins` in the Claude Code session to pick up changes without restart.

### Publish as a marketplace on GitHub

```bash
cd /path/to/elmer-teams
gh repo create elmer-teams --public --source=. --push
```

Then in any project folder:

```
/plugin marketplace add <your-github-username>/elmer-teams
/plugin install marketing-team@<your-github-username>/elmer-teams
/plugin install finance-team@<your-github-username>/elmer-teams
/plugin install dev-team@<your-github-username>/elmer-teams
```

Install only the plugins you need per machine.

### Update workflow

When you change a plugin:

```bash
git commit -am "update controller variance-report-builder"
git push
```

Bump `version` in the plugin's `plugin.json`. Then in any project:

```
/plugin update marketing-team@<your-github-username>/elmer-teams
```

---

## Adding a new brand

```bash
mkdir ~/Projects/New-Brand && cd ~/Projects/New-Brand
touch brand.md
# Fill in identity, voice, audience, pricing rules, finance (and tech stack if applicable)
claude
> /marketing-team:brand-strategist
```

A new brand inherits the full team immediately. Memory is project-scoped, so what each agent learns about Brand A stays in Brand A's `.claude/agent-memory/<agent-name>/`.

---

## What these plugins deliberately do NOT do

- **Do not write `brand.md` for you.** You (or the brand-strategist agent in conversation with you) fill it in. Agents never silently edit brand.md.
- **Do not sync brand knowledge across brands.** Memory is project-scoped. What CFO learned about Brand A's pricing stays in Brand A's project.
- **Do not write implementation code** (dev-team is for spec, audit, SOPs — not coding).
- **Do not file taxes** (controller estimates tax for statements; actual filing requires a CPA and a future tax-compliance agent).
- **Do not replace a human marketing director / CFO / CTO at venture scale.** Built for solopreneurs and small portfolios.

---

## Roadmap

- **`finance-team`:** `forecast-builder`, `budget-builder`, `runway-calculator`, `tax-compliance` agent
- **`dev-team`:** generic `multi-channel-notifier` skill (clean replacement for the inqry-PM-specific dispatcher)
- **`marketing-team`:** stable; v1 scope

---

## License

MIT.
