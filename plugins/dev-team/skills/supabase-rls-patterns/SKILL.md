---
name: supabase-rls-patterns
description: Write, review, and test Postgres Row-Level Security policies for any Supabase project. Use this skill whenever working on Supabase RLS policies, creating new tables, writing SQL migrations, reviewing authorization logic, debugging "permission denied" errors, or verifying role-based access control. Always consult this before adding or modifying any RLS policy, and before writing any Supabase query that touches a table with user-scoped data. Get this wrong and you have a data leak — treat any RLS work as security-critical. Conditional skill — only applies when brand.md → Tech Stack declares Supabase.
---

# Supabase RLS Patterns

A well-designed Supabase app enforces all authorization at the Postgres layer via Row-Level Security (RLS). Application code is a second line of defense, not the first. If an RLS policy is missing or wrong, a malicious or buggy client query can leak data across roles or tenants.

This skill encodes **the patterns you must follow** when writing RLS for any project on this stack.

---

## Step 0: Confirm stack applicability and load the access model

Call `brand-context-loader` first. Read `brand.md → Tech Stack` to confirm the database is Supabase. If not, stop.

Then read `brand.md → Tech Stack → Auth model` (or equivalent) to extract the brand's access model:

- **Role enumeration** — the brand's actual roles (e.g., `admin / member / viewer`, or `worker / supervisor / admin`, etc.)
- **Scope column** — the tenant or org or building or project ID column used to scope rows (e.g., `tenant_id`, `org_id`, `building_id`)
- **Sensitive tables** — admin-only data the brand identifies as off-limits to lower roles (e.g., financials, audit logs, cost data)

If any of these are missing or `_TBD_` in brand.md, ask the user to declare them before proceeding. RLS without a clear access model is dangerous.

---

## The role model — example pattern

The patterns below use an **illustrative 3-role model** to make the SQL concrete: `worker / supervisor / admin` with a tenant-scoped column called `building_id`. **Adapt to the brand's actual role enumeration and scope column from brand.md.** The principles are stack- and domain-agnostic; the names are examples.

| Example role | Typical access |
|---|---|
| `worker` (lowest) | Their own records; read-only access to scoped data they need to do work |
| `supervisor` (middle) | Read all in scope; limited writes (sign-offs, approvals) |
| `admin` (highest) | Full CRUD in scope; sees sensitive/financial data |

**Non-negotiable rules** (apply regardless of how the brand names its roles):

1. A user can be assigned to multiple scopes via a junction table. Every query must scope by the brand's scope column.
2. Sensitive data the brand declared admin-only must never be visible to lower roles — enforce at RLS, not application layer.
3. Only the highest role can INSERT, UPDATE, or DELETE in core configuration tables (workspaces, users, role assignments, configuration entities).
4. Lower roles can only read their *own* records of personal-scoped tables, not other lower-role users'. Higher roles can read all in their scope.
5. State transitions on workflow tables (approval flows, sign-off chains) must be RLS- *and* application-layer-enforced — RLS gates which rows are touchable; the application layer gates which fields and which transitions.

---

## The helper functions (use these, don't reinvent)

The schema defines three SECURITY DEFINER functions. Every RLS policy should use these instead of inlining the logic:

```sql
-- Does the current user have access to this building?
user_has_building_access(p_building_id UUID) -> BOOLEAN

-- What role does the current user have?
current_user_role() -> user_role

-- Is the current user an admin?
is_admin() -> BOOLEAN
```

**Why SECURITY DEFINER matters:** These functions run with the privileges of the function owner, not the querying user. This lets them query the `users` and `user_buildings` tables even from a policy context where the user wouldn't normally have access. Without this, you get infinite recursion or access-denied errors inside policies.

**Never:**
- Inline `SELECT role FROM users WHERE id = auth.uid()` in a policy — use `current_user_role()` instead.
- Query `user_buildings` directly from a policy — use `user_has_building_access()` instead.
- Write a function that touches RLS-protected tables without `SECURITY DEFINER`.

---

## Policy templates — use these as starting points

### Pattern 1: Building-scoped read for all roles

Use when a table has a `building_id` column and any user in that building should be able to read it (assets, areas, templates, checklist items).

```sql
CREATE POLICY <table>_select ON <table> FOR SELECT
  USING (user_has_building_access(building_id));
```

### Pattern 2: Admin-only write, building-scoped

Use when only admins can modify rows, but they must belong to a building the admin has access to (assets, inspection areas, templates).

```sql
CREATE POLICY <table>_admin_write ON <table> FOR ALL
  USING (is_admin() AND user_has_building_access(building_id))
  WITH CHECK (is_admin() AND user_has_building_access(building_id));
```

**Note both `USING` and `WITH CHECK`:** `USING` gates which rows are visible for UPDATE/DELETE. `WITH CHECK` gates what new values are allowed for INSERT/UPDATE. Always specify both for write policies, or you'll have a subtle hole.

### Pattern 3: Own-record read + role-scoped read

Use when a user should see their own records, plus security/admin should see all in their buildings (checklist submissions, job orders, service reports).

```sql
CREATE POLICY <table>_select ON <table> FOR SELECT
  USING (
    submitted_by = auth.uid()
    OR (current_user_role() IN ('security', 'admin') AND user_has_building_access(building_id))
  );
```

### Pattern 4: Role-specific insert

Use when only one role can create new rows (maintenance creates submissions, admin creates assets).

```sql
CREATE POLICY <table>_maintenance_insert ON <table> FOR INSERT
  WITH CHECK (
    submitted_by = auth.uid()
    AND current_user_role() = 'maintenance'
    AND user_has_building_access(building_id)
  );
```

### Pattern 5: Admin-only data (financials, AI)

Use for sensitive tables that no non-admin should see (maintenance logs, AI analyses).

```sql
CREATE POLICY <table>_admin_all ON <table> FOR ALL
  USING (is_admin() AND user_has_building_access(<scope_column>))
  WITH CHECK (is_admin());
```

### Pattern 6: Self-service (user sees own data only)

Use for personal data like notifications or push subscriptions.

```sql
CREATE POLICY <table>_self ON <table> FOR ALL
  USING (user_id = auth.uid())
  WITH CHECK (user_id = auth.uid());
```

### Pattern 7: Parent-scoped child records

Use when a table's access depends on its parent (checklist responses belong to submissions, photos belong to job orders).

```sql
CREATE POLICY <child_table>_select ON <child_table> FOR SELECT
  USING (EXISTS (
    SELECT 1 FROM <parent_table> p
    WHERE p.id = <child_table>.<parent_fk>
    AND <parent_access_condition>
  ));
```

---

## The workflow when adding a new table

Follow this checklist every single time:

1. **Decide the access model.** Which roles read? Which roles write? Is it building-scoped? Is any column admin-only?
2. **Write the CREATE TABLE in `schema.sql`** with a `building_id` column if it's building-scoped.
3. **Enable RLS:** `ALTER TABLE <name> ENABLE ROW LEVEL SECURITY;`
4. **Pick the policy pattern(s)** from this skill's templates.
5. **Write the policies in the same migration** as the CREATE TABLE. Never ship a table without RLS enabled and policies defined.
6. **Write an RLS test** (see `references/testing-rls.md` for patterns).
7. **Verify the test fails** when you comment out the policy, proving the test actually gates access.
8. **Update this skill** if you invented a new pattern worth reusing.

---

## Anti-patterns — things that look right but create leaks

### Anti-pattern 1: Enabling RLS without a policy

```sql
ALTER TABLE secrets ENABLE ROW LEVEL SECURITY;
-- No policies defined
```

**What happens:** With RLS enabled but no policies, the default is to deny all access — which sounds safe, but developers often respond by adding a `service_role` bypass in application code, which is worse than having explicit policies. Always define policies immediately when enabling RLS.

### Anti-pattern 2: Forgetting `WITH CHECK` on write policies

```sql
CREATE POLICY bad ON assets FOR UPDATE
  USING (is_admin() AND user_has_building_access(building_id));
-- Missing WITH CHECK
```

**What happens:** An admin can update a row in their building and change `building_id` to a building they don't have access to — creating a row they can no longer read but have modified. Always include `WITH CHECK` on UPDATE policies.

### Anti-pattern 3: Using `auth.uid()` directly in a subquery against `users`

```sql
CREATE POLICY bad ON submissions FOR SELECT
  USING ((SELECT role FROM users WHERE id = auth.uid()) = 'admin');
```

**What happens:** This causes infinite recursion because the policy on `users` is evaluated while evaluating this subquery. Use `current_user_role()` (which is `SECURITY DEFINER`) instead.

### Anti-pattern 4: Policies that silently pass through NULLs

```sql
CREATE POLICY bad ON assets FOR SELECT
  USING (user_has_building_access(building_id));
-- If building_id is NULL, the function returns false, but the check might not fire as expected.
```

**What happens:** Always make `building_id` and other scoping columns `NOT NULL` at the schema level. Don't rely on RLS to handle nulls.

### Anti-pattern 5: Mixing `FOR ALL` with inconsistent USING/WITH CHECK

```sql
CREATE POLICY bad ON logs FOR ALL
  USING (is_admin())
  WITH CHECK (true);  -- Too permissive
```

**What happens:** `FOR ALL` combines SELECT, INSERT, UPDATE, DELETE. If `WITH CHECK` is `true`, any admin can insert rows into any building, bypassing your building scope. Always match the strictness of `WITH CHECK` to `USING`.

### Anti-pattern 6: Service role used inappropriately in application code

```typescript
// BAD — bypasses all RLS
const { data } = await supabase
  .from('submissions')
  .select()
  .setAuth(SERVICE_ROLE_KEY);
```

**What happens:** Service role bypasses RLS entirely. Use the anon client for all user-facing queries. Service role is acceptable only for:
- Server-side cron jobs (missed-checklist sweeps, weekly AI reports)
- Admin backend operations that explicitly need to bypass RLS for a reason you can justify in writing

If you find yourself reaching for service role to "just make it work," stop and write the right policy instead.

### Anti-pattern 7: Checking role in application code instead of RLS

```typescript
// BAD — security relies on client logic
if (user.role === 'admin') {
  const { data } = await supabase.from('maintenance_logs').select();
}
```

**What happens:** A malicious client can skip this check. RLS policies are the **only** reliable access control. Application-layer checks are for UX (hiding buttons, preventing obviously-wrong queries) but never for security.

---

## When you see a "permission denied" error in development

This is almost always an RLS issue. Debug in this order:

1. **Confirm the user is actually authenticated.** Check `auth.uid()` returns a non-null value.
2. **Confirm the user has a row in the `users` table** with the right role and `is_active = true`.
3. **Confirm the user is assigned to the building** via `user_buildings`.
4. **Run the policy condition manually in the SQL editor** impersonating the user:
   ```sql
   SELECT user_has_building_access('<building_id>');
   SELECT current_user_role();
   ```
5. **Check for missing policies.** Run:
   ```sql
   SELECT * FROM pg_policies WHERE tablename = '<your_table>';
   ```
6. **If all else fails**, temporarily log the policy condition inside a `RAISE NOTICE` inside a function and call it — this shows what the condition evaluates to.

---

## Reference files

- `references/policy-templates.md` — Complete, copy-pasteable policy definitions for every table in the schema, organized by access pattern.
- `references/testing-rls.md` — Patterns for writing automated tests that verify RLS policies behave correctly for each role.

Read these when:
- Adding a new table (go to `policy-templates.md` to find the closest existing pattern)
- Writing RLS tests (go to `testing-rls.md` for templates)
- Reviewing a PR that touches RLS (check both files to verify the policy and test quality)

---

## The mental model to carry

**RLS is your security boundary. Application code is your UX layer.**

Every time you're about to write a Supabase query, ask:
- What role is making this query?
- Which building(s) are in scope?
- What happens if this query is made by a malicious user with a stolen session?

If the answer to the last question isn't "RLS prevents it," stop and fix RLS before writing the query.
