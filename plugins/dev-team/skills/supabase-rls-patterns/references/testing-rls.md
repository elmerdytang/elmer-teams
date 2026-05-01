# Testing RLS Policies

RLS policies are security boundaries. Treat their tests like you'd treat authentication tests — non-negotiable, run on every CI build, fail the build if they regress.

---

## The three things every RLS test must prove

1. **A user WITH the right role/building access CAN perform the allowed action** (positive test)
2. **A user WITHOUT the right role/building access CANNOT perform it** (negative test)
3. **A user in a DIFFERENT building cannot see or modify rows in THIS building** (cross-building isolation test)

If any of these three is missing for a policy, the test suite is incomplete.

---

## Setup: creating test users

RLS tests need multiple users with different roles, across different buildings. Set up a fixture that creates:

```typescript
// tests/fixtures/rls-users.ts
import { createClient } from '@supabase/supabase-js';

export type TestUser = {
  id: string;
  email: string;
  role: 'maintenance' | 'security' | 'admin';
  buildingIds: string[];
  client: ReturnType<typeof createClient>;
};

export async function createTestUsers() {
  const admin = await makeUser('admin@test.example.com', 'admin', [BUILDING_A, BUILDING_B]);
  const security = await makeUser('sec@test.example.com', 'security', [BUILDING_A]);
  const maintenance = await makeUser('maint@test.example.com', 'maintenance', [BUILDING_A]);
  const otherBuildingMaintenance = await makeUser('maint2@test.example.com', 'maintenance', [BUILDING_B]);

  return { admin, security, maintenance, otherBuildingMaintenance };
}

async function makeUser(email: string, role: string, buildingIds: string[]) {
  // Use the Supabase admin API to create the auth user, then insert into users table,
  // then insert into user_buildings. Return a client signed in as that user.
  // ...
}
```

Each test user's `client` uses their own JWT so `auth.uid()` inside policies returns their ID.

---

## Test pattern: own-record access

```typescript
describe('checklist_submissions RLS', () => {
  let users: TestUsers;
  let submissionByMaintenance: string;

  beforeAll(async () => {
    users = await createTestUsers();

    // Maintenance creates a submission
    const { data, error } = await users.maintenance.client
      .from('checklist_submissions')
      .insert({
        template_id: TEMPLATE_ID,
        building_id: BUILDING_A,
        asset_id: ASSET_ID,
        submitted_by: users.maintenance.id,
        primary_photo_url: 'https://test/photo.jpg',
      })
      .select()
      .single();

    expect(error).toBeNull();
    submissionByMaintenance = data!.id;
  });

  it('maintenance CAN read their own submission', async () => {
    const { data, error } = await users.maintenance.client
      .from('checklist_submissions')
      .select()
      .eq('id', submissionByMaintenance)
      .single();
    expect(error).toBeNull();
    expect(data).toBeTruthy();
  });

  it('maintenance CANNOT read another maintenance user’s submission', async () => {
    const { data, error } = await users.otherBuildingMaintenance.client
      .from('checklist_submissions')
      .select()
      .eq('id', submissionByMaintenance)
      .maybeSingle();
    // RLS returns empty result, not an error
    expect(data).toBeNull();
  });

  it('security CAN read all submissions in their building', async () => {
    const { data, error } = await users.security.client
      .from('checklist_submissions')
      .select()
      .eq('id', submissionByMaintenance)
      .single();
    expect(error).toBeNull();
    expect(data).toBeTruthy();
  });

  it('admin CAN read all submissions in their building', async () => {
    const { data, error } = await users.admin.client
      .from('checklist_submissions')
      .select()
      .eq('id', submissionByMaintenance)
      .single();
    expect(error).toBeNull();
    expect(data).toBeTruthy();
  });
});
```

---

## Test pattern: cross-building isolation

```typescript
describe('cross-building isolation', () => {
  it('admin of building A cannot read assets in building B', async () => {
    // Create asset in building B using a building B admin
    const { data: assetB } = await buildingBAdmin.client
      .from('assets')
      .insert({ building_id: BUILDING_B, name: 'Test', /* ... */ })
      .select()
      .single();

    // Building A admin tries to read it
    const { data, error } = await buildingAAdmin.client
      .from('assets')
      .select()
      .eq('id', assetB.id)
      .maybeSingle();

    expect(data).toBeNull();
  });
});
```

---

## Test pattern: write gated by role

```typescript
it('maintenance CANNOT create an asset', async () => {
  const { error } = await users.maintenance.client
    .from('assets')
    .insert({
      building_id: BUILDING_A,
      name: 'Unauthorized creation',
      asset_type: 'Generator',
      qr_code_payload: 'test-qr-001',
    });

  // Supabase returns a Postgres error code for RLS violation
  expect(error).toBeTruthy();
  expect(error!.code).toBe('42501'); // insufficient_privilege
});

it('admin CAN create an asset in their building', async () => {
  const { data, error } = await users.admin.client
    .from('assets')
    .insert({
      building_id: BUILDING_A,
      name: 'Test Asset',
      asset_type: 'Generator',
      qr_code_payload: 'test-qr-002',
    })
    .select()
    .single();

  expect(error).toBeNull();
  expect(data).toBeTruthy();
});

it('admin CANNOT create an asset in a building they don’t have access to', async () => {
  const { error } = await buildingAAdmin.client
    .from('assets')
    .insert({
      building_id: BUILDING_B, // Admin only has access to A
      name: 'Cross-building asset',
      asset_type: 'Pump',
      qr_code_payload: 'test-qr-003',
    });

  expect(error).toBeTruthy();
});
```

---

## Test pattern: admin-only financial data

```typescript
describe('maintenance_logs visibility', () => {
  let logId: string;

  beforeAll(async () => {
    // Admin creates a log
    const { data } = await users.admin.client
      .from('maintenance_logs')
      .insert({
        asset_id: ASSET_ID,
        log_type: 'outsourced',
        work_date: '2026-04-01',
        description: 'Test repair',
        cost: 15000,
        logged_by: users.admin.id,
      })
      .select()
      .single();
    logId = data!.id;
  });

  it('maintenance CANNOT read maintenance_logs', async () => {
    const { data } = await users.maintenance.client
      .from('maintenance_logs')
      .select()
      .eq('id', logId)
      .maybeSingle();
    expect(data).toBeNull();
  });

  it('security CANNOT read maintenance_logs', async () => {
    const { data } = await users.security.client
      .from('maintenance_logs')
      .select()
      .eq('id', logId)
      .maybeSingle();
    expect(data).toBeNull();
  });

  it('admin CAN read maintenance_logs in their building', async () => {
    const { data, error } = await users.admin.client
      .from('maintenance_logs')
      .select()
      .eq('id', logId)
      .single();
    expect(error).toBeNull();
    expect(data).toBeTruthy();
  });
});
```

---

## Test pattern: approval workflow transitions

```typescript
describe('service_report approval workflow', () => {
  let reportId: string;

  beforeEach(async () => {
    // Maintenance submits a report
    const { data } = await users.maintenance.client
      .from('service_reports')
      .insert({
        building_id: BUILDING_A,
        equipment_name: 'Generator',
        location: 'Basement',
        issue: 'Not starting',
        submitted_by: users.maintenance.id,
        status: 'pending_approval',
        submitted_at: new Date().toISOString(),
      })
      .select()
      .single();
    reportId = data!.id;
  });

  it('maintenance CANNOT approve their own service report', async () => {
    const { error } = await users.maintenance.client
      .from('service_reports')
      .update({ status: 'approved', approved_by: users.maintenance.id })
      .eq('id', reportId);
    // Either the update is rejected outright, or the row stays unchanged
    const { data } = await users.admin.client
      .from('service_reports')
      .select('status')
      .eq('id', reportId)
      .single();
    expect(data!.status).not.toBe('approved');
  });

  it('admin CAN approve', async () => {
    const { error } = await users.admin.client
      .from('service_reports')
      .update({
        status: 'approved',
        approved_by: users.admin.id,
        approved_at: new Date().toISOString(),
      })
      .eq('id', reportId);
    expect(error).toBeNull();
  });
});
```

---

## Verifying the test actually tests RLS

**The trick:** temporarily drop the policy and run the test. If the test still passes, it's not actually testing RLS. Only when the test fails without the policy is it a real RLS test.

```sql
-- In a dev database
DROP POLICY logs_admin_all ON maintenance_logs;
```

Run `pnpm test maintenance-logs-rls`. The "maintenance cannot read" test should now fail. Recreate the policy and it should pass.

This verification is cheap and catches the "policy exists but test is wrong" failure mode.

---

## Integration with CI

Add a CI step that runs RLS tests against a fresh ephemeral Supabase:

```yaml
# .github/workflows/ci.yml
- name: Start Supabase
  run: supabase start

- name: Apply schema
  run: supabase db reset

- name: Run RLS tests
  run: pnpm test:rls
  env:
    SUPABASE_URL: http://localhost:54321
    SUPABASE_ANON_KEY: ${{ env.LOCAL_ANON_KEY }}
    SUPABASE_SERVICE_ROLE_KEY: ${{ env.LOCAL_SERVICE_KEY }}
```

Running RLS tests in CI on every PR catches accidental regressions before they ship.

---

## When a new table is added

The PR that adds a new table MUST include:
1. CREATE TABLE statement
2. ALTER TABLE ... ENABLE ROW LEVEL SECURITY
3. At least one policy (even if it's "admin only for now")
4. At least 3 tests: positive, negative, cross-building

PR reviewers: reject PRs that skip any of these four.
