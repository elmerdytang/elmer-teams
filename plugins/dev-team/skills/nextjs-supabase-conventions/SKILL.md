---
name: nextjs-supabase-conventions
description: Build features in any Next.js (App Router) + Supabase codebase following battle-tested conventions for the three-client pattern, middleware setup, server actions, and the auth/session quirks unique to this stack. Use this skill whenever writing or reviewing Next.js code, creating routes, writing server actions, setting up Supabase clients, handling authentication sessions, debugging "session not found" or "cookies not writable" errors, adding new pages or API routes, or picking between server and client components. Always consult this before writing your first line of code in a new file — Next.js + Supabase has many subtle gotchas that look right but fail at runtime. Conditional skill — only applies when brand.md → Tech Stack declares Next.js + Supabase.
---

# Next.js + Supabase Conventions

This skill encodes the battle-tested patterns for Next.js (App Router) + Supabase that keep a codebase consistent and avoid the many subtle runtime failures unique to this stack.

---

## Step 0: Confirm stack applicability

Call `brand-context-loader` first. Read `brand.md → Tech Stack`. This skill applies only if:
- Framework includes **Next.js (App Router)** — not Pages Router
- Database / auth uses **Supabase**

If either is missing, surface a one-line message: "This skill is for Next.js + Supabase projects; the current brand uses {{stack}}. Skipping these conventions and applying the generic patterns from the cto-founder toolkit instead." Then stop.

The example file paths and table names in this skill (e.g. `app/dashboard/assets/page.tsx`) are illustrative — adapt to the brand's actual schema.

---

## Stack invariants

- **Next.js 14+ with App Router** — NOT Pages Router. Never mix.
- **TypeScript strict mode.** No `any` without an inline comment justifying it.
- **Server Components by default.** Use `"use client"` only when genuinely required (see Section: Picking server vs. client).
- **pnpm** for package management.
- **Tailwind CSS** for styling — no CSS modules, no CSS-in-JS.
- **Supabase SSR package** (`@supabase/ssr`) for all auth/session handling — NOT the old `@supabase/auth-helpers-nextjs` which is deprecated.

---

## The three Supabase clients — use the right one

This is the single most common source of bugs in Next.js + Supabase apps. There are THREE distinct clients, each for a different context:

### 1. Browser client (client components)

Used in files with `"use client"`. Reads cookies via the browser.

```typescript
// lib/supabase/client.ts
import { createBrowserClient } from '@supabase/ssr';

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}
```

Usage:
```typescript
'use client';
import { createClient } from '@/lib/supabase/client';

export function SubmitButton() {
  const supabase = createClient();
  // ...
}
```

### 2. Server client (server components, server actions, route handlers)

Reads cookies via Next.js `cookies()` helper. Honors RLS with the user's session.

```typescript
// lib/supabase/server.ts
import { createServerClient } from '@supabase/ssr';
import { cookies } from 'next/headers';

export async function createClient() {
  const cookieStore = await cookies();

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll();
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            );
          } catch {
            // setAll was called from a Server Component.
            // This can be ignored if middleware is refreshing sessions.
          }
        },
      },
    }
  );
}
```

Usage:
```typescript
// app/dashboard/page.tsx (server component by default)
import { createClient } from '@/lib/supabase/server';

export default async function DashboardPage() {
  const supabase = await createClient();
  const { data, error } = await supabase.from('assets').select();
  // ...
}
```

### 3. Service role client (server-side only, for admin/cron work)

Bypasses RLS entirely. Use ONLY for:
- Cron jobs (missed-checklist sweeps, weekly AI reports)
- Invitation acceptance flow (reads `user_invitations` before user has a session)
- Explicit admin backend operations that can't be expressed in RLS

```typescript
// lib/supabase/admin.ts
import { createClient } from '@supabase/supabase-js';

export function createAdminClient() {
  return createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    {
      auth: {
        autoRefreshToken: false,
        persistSession: false,
      },
    }
  );
}
```

**CRITICAL rules for service role:**
- Never import `lib/supabase/admin.ts` in a client component.
- Never use it in a route handler that accepts user input without validating the caller is authorized (usually a cron secret header).
- Always prefer fixing an RLS policy over reaching for service role.

---

## Middleware — non-negotiable setup

Supabase sessions are stored in cookies. Cookies must be refreshed on navigation. Without middleware, sessions silently expire and users get mysteriously logged out.

```typescript
// middleware.ts (at project root)
import { type NextRequest, NextResponse } from 'next/server';
import { createServerClient } from '@supabase/ssr';

export async function middleware(request: NextRequest) {
  let response = NextResponse.next({ request });

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll();
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value }) => request.cookies.set(name, value));
          response = NextResponse.next({ request });
          cookiesToSet.forEach(({ name, value, options }) =>
            response.cookies.set(name, value, options)
          );
        },
      },
    }
  );

  // Refresh session
  await supabase.auth.getUser();

  return response;
}

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico|api/cron|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
  ],
};
```

---

## Picking server vs. client components

**Default to server components.** Only use `"use client"` when you need:

- **Interactivity:** `onClick`, `onChange`, form state
- **Browser APIs:** `localStorage`, `window`, `navigator`, `getUserMedia` (camera)
- **React hooks:** `useState`, `useEffect`, `useContext`
- **Real-time subscriptions:** Supabase Realtime listeners
- **Third-party libraries that require browser context**

**Things that are fine in server components:**

- Data fetching (`await supabase.from(...).select()`)
- Rendering HTML based on that data
- Server-side auth checks
- Redirects (`redirect()` from `next/navigation`)

**The right pattern for most pages:** server component that fetches data, passes it as props to a client component that handles interactivity.

```typescript
// app/dashboard/assets/page.tsx (server)
import { createClient } from '@/lib/supabase/server';
import { AssetsList } from './assets-list';

export default async function AssetsPage() {
  const supabase = await createClient();
  const { data: assets } = await supabase.from('assets').select();
  return <AssetsList initialAssets={assets ?? []} />;
}
```

```typescript
// app/dashboard/assets/assets-list.tsx (client)
'use client';
import { useState } from 'react';

export function AssetsList({ initialAssets }: { initialAssets: Asset[] }) {
  const [filter, setFilter] = useState('');
  // interactive UI here
}
```

---

## Mutations: use server actions

For any write operation (creating a submission, approving a report, inviting a user), use **server actions**. Not API routes. Not `supabase.from(...).insert()` from a client component.

```typescript
// app/actions/submit-checklist.ts
'use server';

import { createClient } from '@/lib/supabase/server';
import { revalidatePath } from 'next/cache';
import { z } from 'zod';

const SubmitChecklistSchema = z.object({
  templateId: z.string().uuid(),
  buildingId: z.string().uuid(),
  primaryPhotoUrl: z.string().url(),
  latitude: z.number().min(-90).max(90),
  longitude: z.number().min(-180).max(180),
  responses: z.array(z.object({
    itemId: z.string().uuid(),
    status: z.enum(['ok', 'issue_found', 'not_applicable']),
    notes: z.string().optional(),
  })),
});

export async function submitChecklist(input: z.infer<typeof SubmitChecklistSchema>) {
  const validated = SubmitChecklistSchema.parse(input);
  const supabase = await createClient();

  const { data: { user } } = await supabase.auth.getUser();
  if (!user) throw new Error('Unauthorized');

  const { data: submission, error } = await supabase
    .from('checklist_submissions')
    .insert({
      template_id: validated.templateId,
      building_id: validated.buildingId,
      submitted_by: user.id,
      primary_photo_url: validated.primaryPhotoUrl,
      latitude: validated.latitude,
      longitude: validated.longitude,
      has_issues: validated.responses.some(r => r.status === 'issue_found'),
    })
    .select()
    .single();

  if (error) throw error;

  // Insert responses
  const { error: responsesError } = await supabase
    .from('checklist_responses')
    .insert(validated.responses.map(r => ({
      submission_id: submission.id,
      item_id: r.itemId,
      status: r.status,
      notes: r.notes,
    })));

  if (responsesError) throw responsesError;

  revalidatePath('/dashboard');
  return submission;
}
```

**Why server actions over API routes:**
- Type-safe end to end (Zod validates input, TypeScript infers return type)
- Automatic CSRF protection
- Co-located with the feature code
- Simpler to test

**Reserve API routes for:**
- Webhooks (Stripe, Resend, Semaphore delivery callbacks)
- Cron endpoints invoked by external schedulers
- File upload endpoints (multipart/form-data)
- Third-party integrations that require a specific URL format

---

## Error handling

Every Supabase call returns `{ data, error }`. Handle both.

```typescript
// BAD
const { data } = await supabase.from('assets').select();
return data;

// GOOD
const { data, error } = await supabase.from('assets').select();
if (error) {
  console.error('Failed to fetch assets:', error);
  throw new Error('Could not load assets'); // user-friendly message
}
return data ?? [];
```

**User-facing error messages:** human-readable, no stack traces, no SQL error codes leaked.
**Server logs:** include full error details for debugging.
**Production:** pipe server errors to Sentry (or equivalent) — planned for Phase 2.

---

## Type generation from Supabase

Don't hand-write types for tables. Generate them from the schema:

```bash
# After every schema change
pnpm supabase gen types typescript --local > lib/supabase/database.types.ts
```

Then import:
```typescript
import type { Database } from '@/lib/supabase/database.types';

type Asset = Database['public']['Tables']['assets']['Row'];
type AssetInsert = Database['public']['Tables']['assets']['Insert'];
type AssetUpdate = Database['public']['Tables']['assets']['Update'];
```

Parameterize clients with the Database type:
```typescript
createServerClient<Database>(url, key, { /* ... */ });
```

This gives you full autocomplete and catches schema mismatches at compile time.

---

## Auth patterns

### Getting the current user (server component)
```typescript
const supabase = await createClient();
const { data: { user } } = await supabase.auth.getUser();
if (!user) redirect('/sign-in');
```

### Getting the current user's role and building access
Don't query `users` and `user_buildings` directly — that's RLS-heavy. Instead, cache the role in a React context or a memoized server-side helper:

```typescript
// lib/auth/current-user.ts
import { cache } from 'react';
import { createClient } from '@/lib/supabase/server';
import { redirect } from 'next/navigation';

export const getCurrentUser = cache(async () => {
  const supabase = await createClient();
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) return null;

  const { data: profile } = await supabase
    .from('users')
    .select('id, email, full_name, role, is_active')
    .eq('id', user.id)
    .single();

  if (!profile || !profile.is_active) return null;

  const { data: buildings } = await supabase
    .from('user_buildings')
    .select('building_id')
    .eq('user_id', user.id);

  return {
    ...profile,
    buildingIds: buildings?.map(b => b.building_id) ?? [],
  };
});

export async function requireUser() {
  const user = await getCurrentUser();
  if (!user) redirect('/sign-in');
  return user;
}

export async function requireAdmin() {
  const user = await requireUser();
  if (user.role !== 'admin') redirect('/');
  return user;
}
```

`cache()` from React dedupes the call across a single request, so calling `getCurrentUser()` in multiple places in one page load only hits the DB once.

### Role-based route protection
Use Next.js route groups per role:

```
app/
├── (maintenance)/      — protected by layout that calls requireRole('maintenance')
├── (security)/         — protected by layout that calls requireRole('security')
└── (admin)/            — protected by layout that calls requireAdmin()
```

Each group's `layout.tsx` performs the role check once.

---

## Common pitfalls (read before you hit them)

1. **"Cookies can only be modified in a Server Action or Route Handler"** — You're trying to set a cookie from a server component. Use middleware or a server action instead.

2. **"Session not found" on refresh** — Middleware isn't set up or not matching the route. Check `middleware.ts` config matcher.

3. **Infinite redirect loop on sign-in page** — Your sign-in page has a guard that redirects authenticated users away, but something is re-triggering the session. Put the sign-in page OUTSIDE any protected route group.

4. **RLS policies "work in Supabase SQL editor but not in the app"** — The SQL editor runs as postgres superuser, bypassing RLS. Test with the anon client and a real user session.

5. **"Cannot read properties of null" on user data** — You forgot to check the `error` path or the user isn't actually authenticated. Always handle the null case.

6. **Changes to `.env.local` not taking effect** — Next.js only reads env vars at dev server startup. Restart after changes.

7. **Server action returns data but UI doesn't update** — You forgot `revalidatePath()` or `revalidateTag()` to invalidate the Next.js cache.

8. **"Hydration failed" errors** — You're using `Date.now()`, `Math.random()`, or similar in a server component that renders differently on client hydration. Move the logic to a client component or use `suppressHydrationWarning`.

---

## Reference files

- `references/client-setup.md` — Step-by-step setup of the three Supabase clients with complete code for `lib/supabase/`.

Read it when:
- First setting up the project
- Onboarding a new developer to the codebase
- Debugging auth/session issues
