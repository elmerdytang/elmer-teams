---
name: db-schema-migration
description: Designs relational database schemas (PostgreSQL, MySQL, SQLite), generates migration scripts, and audits existing schemas for indexing, relations, naming, and performance issues. Use this skill whenever the user mentions tables, columns, database design, migrations, schema changes, foreign keys, or data modeling. Trigger for phrases like "I need a table for", "how should I store this", "add a column", "write a migration", "is my schema good", "design the DB for", "what indexes do I need", or any time a new feature needs data storage. Calls brand-context-loader first to pick up the database engine and conventions from brand.md.
---

# DB Schema & Migration Designer

Designs and audits database schemas. Opinionated on defaults, flexible on engine.

---

## Step 0: Load brand context

Call `brand-context-loader` first. From `brand.md → Tech Stack`, extract:
- **Database engine** — PostgreSQL, MySQL, SQLite, or other. Determines default ID strategy (UUID vs. auto-increment) and timestamp syntax.
- **Key integrations** — if the brand syncs data with an external system (ERP, CRM, accounting software), those integrations drive schema decisions (see Step 7)

If `brand.md` has no Tech Stack section, ask:
> "What database engine are you using, and is this a greenfield schema or adding to an existing one?"

---

## Step 1: Intake

Accept input in any form:
- **Feature description** (verbal) → extract entities and relationships, state assumptions clearly
- **Existing schema** (pasted SQL or file) → audit it
- **Both** → design additions that fit the existing structure

If context is thin, ask ONE question:
> "What does this feature need to store, and what does it need to look up quickly?"

Then proceed. Don't over-interview.

---

## Step 2: Entity & Relationship Mapping

Before writing any SQL, map out:

```
ENTITIES
────────────────────────────────
[Entity Name]
  Fields: [list key fields]
  Unique identifier: [PK]

RELATIONSHIPS
────────────────────────────────
[Entity A] → [Entity B]: one-to-many / many-to-many / one-to-one
Join table needed: yes / no
```

State any assumptions (e.g. "I'm assuming one asset belongs to one location at a time").

---

## Step 3: Schema Design

Output clean, ready-to-run SQL matching the brand's database engine.

**PostgreSQL template:**
```sql
CREATE TABLE table_name (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  -- fields here
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**MySQL template:**
```sql
CREATE TABLE table_name (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  -- fields here
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

**Opinionated defaults always applied:**
- UUID PKs for PostgreSQL (better for distributed systems and external references like QR codes)
- Auto-increment INT for MySQL (simpler, wider tool support)
- `created_at` / `updated_at` on every table, no exceptions
- Soft deletes via `deleted_at TIMESTAMPTZ` (nullable) — never hard delete client data
- Snake_case naming throughout
- Foreign keys always explicitly declared

Override defaults only if `brand.md` or the existing schema demands it.

---

## Step 4: Index Recommendations

After schema, always include indexes:

```sql
-- Example
CREATE INDEX idx_assets_client_id ON assets(client_id);
CREATE INDEX idx_assets_qr_code ON assets(qr_code);
CREATE UNIQUE INDEX idx_assets_serial ON assets(serial_number) WHERE deleted_at IS NULL;
```

Flag any field that will be:
- Filtered in WHERE clauses
- Used in JOIN conditions
- Used in ORDER BY on large tables
- Used as a lookup key (external IDs, reference codes, client IDs)

---

## Step 5: Migration Script

Generate a versioned migration file, not just raw CREATE TABLE.

**Format (JavaScript / db-migrate style):**
```javascript
// migrations/20240101_add_assets_table.js
exports.up = async (db) => {
  await db.runSql(`
    CREATE TABLE assets (
      ...
    );
  `);
  await db.runSql(`CREATE INDEX ...`);
};

exports.down = async (db) => {
  await db.runSql(`DROP TABLE IF EXISTS assets;`);
};
```

**Format (Python / Alembic):**
```python
# migrations/versions/20240101_add_assets.py
def upgrade():
    op.create_table('assets', ...)
    op.create_index('idx_assets_client_id', 'assets', ['client_id'])

def downgrade():
    op.drop_table('assets')
```

**Format (raw SQL files):**
```
001_create_assets.sql
002_add_location_column.sql
```

Always include a `down` / rollback path. Non-negotiable.

---

## Step 6: Schema Audit (if reviewing existing schema)

Check each table against this list. Mark ✅ Pass / ⚠️ Warning / ❌ Fail:

**Structure**
- [ ] Primary key defined on every table
- [ ] Foreign keys declared (not just implied by column name)
- [ ] No nullable columns that should be required
- [ ] No columns storing multiple values (comma-separated lists = red flag)

**Naming**
- [ ] Consistent snake_case
- [ ] Tables are plural nouns (assets, not asset)
- [ ] No ambiguous names (data, info, misc)

**Indexes**
- [ ] FK columns are indexed
- [ ] Frequently queried fields are indexed
- [ ] No over-indexing on write-heavy tables

**Data Integrity**
- [ ] No raw text for fields that should be enums or references
- [ ] Timestamps on all tables
- [ ] Soft delete pattern in place (or explicitly decided against)

**Multi-tenancy (if applicable)**
- [ ] Client/tenant isolation enforced at schema level (client_id / tenant_id on relevant tables)
- [ ] Queries cannot accidentally cross tenants

---

## Step 7: External System Integration Notes

When designing schemas that sync with external systems (ERP like SAP or NetSuite, CRM like Salesforce or HubSpot, accounting like QuickBooks or Xero), read `brand.md → Tech Stack → Key integrations` and flag:

- **Fields that map to external document types** — store external IDs as nullable reference columns (`external_id`, or more specific like `sap_doc_entry`, `salesforce_contact_id`)
- **Staging tables for sync queues** — don't sync inline; queue changes and drain them
- **Reconciliation metadata** — `last_synced_at`, `sync_status` (pending / synced / failed), `sync_error`
- **Idempotency** — external systems often retry; schema should support safe re-sync

---

## Behavior Rules

- **Ship-ready SQL only.** No pseudocode, no "you should add a field for X" without showing it.
- **Opinionated defaults.** UUIDs over serial IDs for PostgreSQL. Soft deletes always. Timestamps always. Override only when the brand demands it.
- **Flag risks early.** If a schema decision will hurt at scale (e.g. storing JSON blobs instead of normalized tables), say so upfront.
- **Fit the existing pattern.** Don't redesign what's working — extend it cleanly.
- **Rollback always included.** Every migration has a down path.
