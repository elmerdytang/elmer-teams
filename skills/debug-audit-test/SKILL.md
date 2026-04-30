---
name: debug-audit-test
description: Debugs, audits, and tests new features added to web app codebases. Use this skill whenever the user pastes code, uploads a file, or describes a feature they just built and wants checked. Trigger for phrases like "debug this", "audit my code", "test this feature", "something's broken", "check my logic", "review what I added", "does this have bugs", or any time new code is dropped into the conversation. Always trigger this skill even if the request is casual — e.g. "can you look at this?" or "does this make sense?" — if code or a feature description is present. Calls brand-context-loader first to pick up the brand's tech stack from brand.md.
---

# Debug, Audit & Test Skill

A structured skill for reviewing app code. Produces a 4-layer review: bugs → test cases → audit checklist → suggested fixes.

---

## Step 0: Load brand context

Call `brand-context-loader` first. From `brand.md → Tech Stack`, extract:
- **Primary language(s)** — adjust idioms and error patterns (Node async patterns differ from Python async patterns)
- **Framework(s)** — Express/Flask/Django/etc. change what auth and middleware patterns to check
- **Database** — Postgres vs. MySQL vs. NoSQL changes the N+1 and indexing advice
- **Coder experience level** — if `brand.md → Tech Stack → Coder experience level` is "AI-guided" or "junior," explanations lean toward clarity; if "senior," be terser
- **Integrations** — flag external system touchpoints for extra scrutiny

If `brand.md` has no Tech Stack section, ask once before auditing:
> "What's the stack — language, framework, database?"

---

## Step 1: Intake & Clarify

Accept input in any form:
- **Pasted code** → proceed directly
- **Uploaded file** → read it
- **Verbal description** → ask 1–2 targeted questions before proceeding (don't over-interview)

If the codebase context is unclear, ask:
> "What did you just add or change, and which project?"

If it's obvious from context, skip asking and state your assumption inline.

---

## Step 2: Run the Four-Layer Review

Work through all four layers in sequence. Don't skip any unless the user explicitly says so.

### Layer 1 — Bug Report 🐛

Scan for:
- Logic errors, off-by-one errors, incorrect conditionals
- Unhandled edge cases (null/undefined, empty arrays, missing DB rows)
- Async/await issues, race conditions, missing error handling
- Incorrect use of libraries or APIs
- Mismatched data types between frontend/backend or DB schema

**Output format:**
```
BUG #1 — [Severity: Critical / High / Medium / Low]
Location: [function/file/line if known]
Issue: [What's wrong]
Root Cause: [Why it breaks]
```

If no bugs found, say so explicitly — don't pad.

---

### Layer 2 — Test Cases ✅

Generate concrete test cases that cover:
- **Happy path** — normal expected inputs
- **Edge cases** — empty, null, max values, special characters
- **Failure scenarios** — what breaks the feature intentionally

**Output format:**
```
TEST #1 — [Test name]
Input: [What you pass in]
Expected Output: [What should happen]
Pass Condition: [How you know it worked]
```

For each test case, note whether it can be run manually (via Postman, browser, console) or requires a script. Match the recommendation to the coder's experience level from brand.md.

---

### Layer 3 — Audit Checklist 🔍

Check against these categories. Mark each ✅ Pass / ⚠️ Warning / ❌ Fail:

**Security**
- [ ] No hardcoded credentials or API keys
- [ ] Input validation / sanitization present
- [ ] SQL injection / XSS exposure checked
- [ ] Auth/permission checks in place where needed
- [ ] Sensitive data not exposed in logs or responses

**Logic & Business Rules**
- [ ] Feature behavior matches stated intent
- [ ] No silent failures (errors swallowed without logging)
- [ ] Correct handling of DB transactions (rollback on error)
- [ ] No duplicate processing risk

**Performance**
- [ ] No obvious N+1 query patterns
- [ ] No unbounded loops or unindexed large queries
- [ ] Async operations won't block the event loop (or equivalent in the stack)

**Maintainability**
- [ ] Code is readable without needing to be "elegant"
- [ ] No dead code or commented-out blocks left in
- [ ] Functions have a clear single responsibility

---

### Layer 4 — Suggested Fixes 🔧

For every Bug and every ❌ Fail in the audit:
- Provide a **concrete code fix** (not just "you should validate input")
- Keep fixes minimal — change only what needs changing
- If a fix has trade-offs, note them briefly

**Output format:**
```
FIX for BUG #1 / AUDIT FAIL [item]:
[Code snippet or step-by-step instruction]
Why this works: [1 sentence]
```

---

## Step 3: Summary Report

End every review with a summary table:

```
REVIEW SUMMARY
══════════════════════════════════════
Bugs Found:        X (Critical: X, High: X, Medium: X, Low: X)
Test Cases:        X generated
Audit Items:       X Pass | X Warning | X Fail
Fixes Provided:    X

Overall Assessment: [Green / Yellow / Red]
  Green  = Safe to ship
  Yellow = Ship with caution, minor issues
  Red    = Do not ship — critical issues present

Top Priority Fix: [Most important thing to address first]
══════════════════════════════════════
```

---

## Behavior Rules

- **Be blunt.** If the code is a mess, say so. Radical candor over hedging.
- **No padding.** If a layer has nothing to report, one line is enough.
- **Prioritize ruthlessly.** Flag the most dangerous issues first.
- **Stay practical.** Every suggestion must be actionable by the stated coder experience level from brand.md.
- **Ask once, not repeatedly.** If you need clarification, ask one focused question and proceed on best-guess assumption while waiting.
- **Don't rewrite everything.** Only suggest changes that are genuinely needed. Respect working code.
