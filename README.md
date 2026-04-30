# marketing-team

A brand-agnostic Claude Code plugin for solopreneurs running multiple brands. One installed plugin serves every brand in your portfolio — each brand has its own `brand.md` manifest that the agents and skills read when you `cd` into that brand's project folder.

---

## The idea

You own multiple brands. Each one needs marketing help — positioning, content, lead gen, pricing, reports — but hiring a marketing team per brand is impossible. The alternative: one AI team that loads whichever brand you're currently working on.

This plugin is that team. Seven specialist agents + twenty-four skills that do their real work after reading a single file: `brand.md` at the root of each project.

- Writing a cold email sequence for Brand A? `cd` into Brand A's folder, invoke `/marketing-team:demand-gen`, done.
- Running a quarterly performance review for Brand B? `cd` into Brand B's folder, invoke `/marketing-team:performance-analyst`, done.
- Pricing a new service for Brand C? `cd` into Brand C's folder, invoke `/marketing-team:cfo-founder`, done.

No copy-paste context between projects. No drift. One canonical team.

---

## Architecture

```
~/.claude/plugins/marketing-team/         (this plugin — one install, all brands)
├── .claude-plugin/plugin.json
├── agents/                               (7 agents)
└── skills/                               (24 skills)

~/Projects/Brand-A/                       (per-brand project folder)
├── brand.md                              ← the single source of truth for Brand A
├── .claude/
│   └── agent-memory/                     (accumulates over time, per-brand)
└── ...

~/Projects/Brand-B/
├── brand.md                              ← Brand B's manifest
├── .claude/agent-memory/
└── ...
```

**Every skill calls `brand-context-loader` first.** That skill reads `brand.md` from the current working directory and injects context into the session. No `brand.md` = the skill politely refuses to produce brand-facing work.

---

## The team

### Agents (7)

| Agent | Role |
|---|---|
| `brand-strategist` | Low-frequency: ICP, personas, positioning, messaging architecture. Updates brand.md. |
| `content-engine` | Workhorse: newsletters, broadcasts, nurture sequences, content repurposing |
| `creative-director` | Campaigns + shoots: briefs, concepts, photo/video direction, review |
| `demand-gen` | B2B lead funnel: outbound, lead magnets, landing pages, nurture, direct response |
| `performance-analyst` | Independent measurement: weekly rollups, monthly recaps, campaign post-mortems |
| `cfo-founder` | Financial conscience: pricing, costs, margins, quotes, market benchmarks |
| `cto-founder` | Technical leadership: API spec, schema, audits, deployment, SOPs |

### Skills (24)

**Foundation**
- `brand-context-loader` — reads brand.md at project root, surfaces context

**Strategy**
- `icp-persona-builder`, `positioning-messaging-architect`

**Content & email**
- `email-broadcast-writer`, `email-nurture-builder`, `cold-email-writer`, `content-repurposer`

**Direct response & lead gen**
- `direct-response-copywriter`, `lead-magnet-designer`, `landing-page-builder`

**Creative direction**
- `campaign-brief-writer`, `photo-shotlist-director`, `video-shotlist-director`

**Finance & ops**
- `cost-tracker`, `pricing-calculator`, `profitability-analyzer`, `quote-generator`, `market-rate-benchmarker`

**Technical**
- `api-spec-designer`, `db-schema-migration`, `debug-audit-test`, `deployment-checklist`, `sop-generator`

**Measurement**
- `marketing-analytics-reporter`

---

## How `brand.md` works

Every project has one. It's the contract between you and the team.

Minimal schema:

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
- Example of on-brand copy:

## Business Units (only if the brand has more than one)
- Unit 1 — [Name]: [one-line description]
- Unit 2 — [Name]: [one-line description]

## Products / SKUs
## Customers
## Channels
## Pricing Rules
- Currency:
- Target gross margin:
- Tax rate:
## Finance
## Operations
## Tech Stack (only if technical)
## Portfolio Context (only if part of a larger portfolio)
## People
## Escalation rules
## Compliance / Regulatory (only if regulated)
```

Full schema in [skills/brand-context-loader/SKILL.md](skills/brand-context-loader/SKILL.md).

---

## Install

### Local development (testing this plugin before publishing)

From any project folder:

```bash
claude --plugin-dir /path/to/marketing-team
```

Then invoke any agent or skill:

```
/marketing-team:brand-strategist
/marketing-team:cost-tracker
/marketing-team:demand-gen
```

Edit a skill? Run `/reload-plugins` in the Claude Code session to pick up changes without restart.

### User-level install (once, applies to every project on this machine)

Publish the plugin to a git repo and set up a personal marketplace, then:

```bash
claude plugin install marketing-team@your-marketplace --scope user
```

Setup guide below.

---

## Publishing as a plugin

Step-by-step to make this installable on any of your machines (and shareable later):

### 1. Push this folder to GitHub

```bash
cd /path/to/marketing-team
git init
git add .
git commit -m "Initial marketing-team plugin"
gh repo create marketing-team --private --source=. --push
```

### 2. Create a personal marketplace repo

A marketplace is a separate git repo that lists your plugins. Minimal setup:

```bash
mkdir ~/claude-plugins && cd ~/claude-plugins
```

Create `marketplace.json`:

```json
{
  "plugins": [
    {
      "name": "marketing-team",
      "path": "./marketing-team",
      "version": "1.0.0",
      "description": "Brand-agnostic marketing team"
    }
  ]
}
```

Add the plugin as a git submodule (or just copy it in for now):

```bash
git submodule add https://github.com/<your-user>/marketing-team ./marketing-team
git init && git add . && git commit -m "Initial marketplace"
gh repo create claude-plugins --private --source=. --push
```

### 3. Register the marketplace in your settings

Add to `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "personal": {
      "source": {
        "source": "git",
        "url": "https://github.com/<your-user>/claude-plugins"
      }
    }
  }
}
```

### 4. Install from the marketplace

```bash
claude plugin install marketing-team@personal --scope user
```

Now available in every project folder on every machine where you've installed it.

### 5. Update workflow

When you change the plugin:

```bash
# In the marketing-team repo
git commit -am "update skill X"
git push
```

Bump `version` in `.claude-plugin/plugin.json`. Then in any project:

```bash
claude plugin update marketing-team@personal
```

---

## Adding a new brand

```bash
mkdir ~/Projects/New-Brand && cd ~/Projects/New-Brand
# Scaffold brand.md using the schema (copy from skills/brand-context-loader/SKILL.md)
touch brand.md
# Fill in identity, voice, audience, pricing rules
# Done — the full team is available immediately
claude
> /marketing-team:brand-strategist
```

---

## What this plugin deliberately does NOT do

- **Does not write brand.md for you.** You (or the brand-strategist agent in conversation with you) fill it in. Agents never silently edit brand.md.
- **Does not sync brand knowledge across brands.** Memory is project-scoped. What the CFO learned about Brand A's pricing stays in Brand A's `.claude/agent-memory/`.
- **Does not replace a human marketing director for venture-scale operations.** It's built for solopreneurs and small portfolios.
- **Does not implement code for technical projects.** The cto-founder and technical skills design, audit, and document — implementation is still your job (or Claude Code's main agent, not these specialists).

---

## License

MIT.
