# Supabase Client Setup — Complete Code

This is the complete, production-ready code for setting up the three Supabase clients in `lib/supabase/`. Copy these verbatim and adapt.

---

## File: `lib/supabase/client.ts`

The browser client, for use in client components.

```typescript
import { createBrowserClient } from '@supabase/ssr';
import type { Database } from './database.types';

export function createClient() {
  return createBrowserClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}
```

---

## File: `lib/supabase/server.ts`

The server client, for use in server components, server actions, and route handlers.

```typescript
import { createServerClient } from '@supabase/ssr';
import { cookies } from 'next/headers';
import type { Database } from './database.types';

export async function createClient() {
  const cookieStore = await cookies();

  return createServerClient<Database>(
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
            // The `setAll` method was called from a Server Component.
            // This can be ignored if you have middleware refreshing
            // user sessions.
          }
        },
      },
    }
  );
}
```

---

## File: `lib/supabase/admin.ts`

The service role client. Bypasses RLS. Use sparingly.

```typescript
import { createClient as createSupabaseClient } from '@supabase/supabase-js';
import type { Database } from './database.types';

/**
 * Service role client — bypasses RLS.
 *
 * USE ONLY FOR:
 * - Cron jobs (missed checklist sweeps, weekly AI reports)
 * - Invitation acceptance flow (reads user_invitations before auth)
 * - Admin backend operations that cannot be expressed in RLS
 *
 * NEVER:
 * - Import in a client component
 * - Expose its queries to unauthenticated users
 * - Use as a workaround when RLS "doesn't work"
 */
export function createAdminClient() {
  const serviceRoleKey = process.env.SUPABASE_SERVICE_ROLE_KEY;
  if (!serviceRoleKey) {
    throw new Error('SUPABASE_SERVICE_ROLE_KEY is not set');
  }

  return createSupabaseClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    serviceRoleKey,
    {
      auth: {
        autoRefreshToken: false,
        persistSession: false,
      },
    }
  );
}
```

---

## File: `middleware.ts` (project root)

Refreshes sessions on every navigation.

```typescript
import { type NextRequest, NextResponse } from 'next/server';
import { createServerClient } from '@supabase/ssr';

export async function middleware(request: NextRequest) {
  let response = NextResponse.next({
    request,
  });

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll();
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value }) =>
            request.cookies.set(name, value)
          );
          response = NextResponse.next({
            request,
          });
          cookiesToSet.forEach(({ name, value, options }) =>
            response.cookies.set(name, value, options)
          );
        },
      },
    }
  );

  // IMPORTANT: do not write code between here and `supabase.auth.getUser()`
  // It could cause issues with session refresh.
  const {
    data: { user },
  } = await supabase.auth.getUser();

  // Optional: redirect unauthenticated users away from protected routes
  const isAuthPage = request.nextUrl.pathname.startsWith('/sign-in') ||
                     request.nextUrl.pathname.startsWith('/accept-invite');

  if (!user && !isAuthPage && !request.nextUrl.pathname.startsWith('/api/cron')) {
    return NextResponse.redirect(new URL('/sign-in', request.url));
  }

  return response;
}

export const config = {
  matcher: [
    /*
     * Match all request paths except for:
     * - _next/static (static files)
     * - _next/image (image optimization files)
     * - favicon.ico
     * - api/cron (cron endpoints authenticate via their own secret)
     * - Image files (svg, png, jpg, jpeg, gif, webp)
     */
    '/((?!_next/static|_next/image|favicon.ico|api/cron|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
  ],
};
```

---

## File: `lib/auth/current-user.ts`

Cached current-user helper.

```typescript
import { cache } from 'react';
import { redirect } from 'next/navigation';
import { createClient } from '@/lib/supabase/server';
import type { Database } from '@/lib/supabase/database.types';

type UserRole = Database['public']['Enums']['user_role'];

export type CurrentUser = {
  id: string;
  email: string;
  fullName: string;
  role: UserRole;
  buildingIds: string[];
};

export const getCurrentUser = cache(async (): Promise<CurrentUser | null> => {
  const supabase = await createClient();

  const {
    data: { user },
  } = await supabase.auth.getUser();

  if (!user) return null;

  const { data: profile, error: profileError } = await supabase
    .from('users')
    .select('id, email, full_name, role, is_active')
    .eq('id', user.id)
    .single();

  if (profileError || !profile || !profile.is_active) return null;

  const { data: buildings, error: buildingsError } = await supabase
    .from('user_buildings')
    .select('building_id')
    .eq('user_id', user.id);

  if (buildingsError) return null;

  return {
    id: profile.id,
    email: profile.email,
    fullName: profile.full_name,
    role: profile.role,
    buildingIds: buildings?.map((b) => b.building_id) ?? [],
  };
});

export async function requireUser(): Promise<CurrentUser> {
  const user = await getCurrentUser();
  if (!user) redirect('/sign-in');
  return user;
}

export async function requireRole(
  ...roles: UserRole[]
): Promise<CurrentUser> {
  const user = await requireUser();
  if (!roles.includes(user.role)) redirect('/');
  return user;
}

export async function requireAdmin(): Promise<CurrentUser> {
  return requireRole('admin');
}

export async function requireBuildingAccess(
  buildingId: string
): Promise<CurrentUser> {
  const user = await requireUser();
  if (!user.buildingIds.includes(buildingId)) redirect('/');
  return user;
}
```

---

## Example: protected route group layout

```typescript
// app/(admin)/layout.tsx
import { requireAdmin } from '@/lib/auth/current-user';

export default async function AdminLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  await requireAdmin();

  return (
    <div className="min-h-screen bg-slate-50">
      <nav>{/* Admin nav */}</nav>
      <main>{children}</main>
    </div>
  );
}
```

Every page under `(admin)` is protected automatically. Same pattern for `(maintenance)` and `(security)`.

---

## Example: sign-in page

```typescript
// app/sign-in/page.tsx
'use client';

import { useState } from 'react';
import { createClient } from '@/lib/supabase/client';

export default function SignInPage() {
  const [loading, setLoading] = useState(false);
  const supabase = createClient();

  async function handleSignIn() {
    setLoading(true);
    await supabase.auth.signInWithOAuth({
      provider: 'google',
      options: {
        redirectTo: `${window.location.origin}/auth/callback`,
      },
    });
  }

  return (
    <main className="flex min-h-screen items-center justify-center">
      <div className="w-full max-w-sm rounded-lg bg-white p-8 shadow">
        <h1 className="text-2xl font-semibold text-slate-900">
          Sign in
        </h1>
        <button
          onClick={handleSignIn}
          disabled={loading}
          className="mt-6 w-full rounded-md bg-slate-900 py-2.5 text-white hover:bg-slate-800 disabled:opacity-50"
        >
          {loading ? 'Redirecting…' : 'Continue with Google'}
        </button>
      </div>
    </main>
  );
}
```

---

## Example: auth callback handler

```typescript
// app/auth/callback/route.ts
import { NextResponse } from 'next/server';
import { createClient } from '@/lib/supabase/server';

export async function GET(request: Request) {
  const { searchParams, origin } = new URL(request.url);
  const code = searchParams.get('code');
  const next = searchParams.get('next') ?? '/';

  if (code) {
    const supabase = await createClient();
    const { error } = await supabase.auth.exchangeCodeForSession(code);
    if (!error) {
      return NextResponse.redirect(`${origin}${next}`);
    }
  }

  return NextResponse.redirect(`${origin}/sign-in?error=oauth_failed`);
}
```

---

## Example: sign-out server action

```typescript
// app/actions/sign-out.ts
'use server';

import { redirect } from 'next/navigation';
import { createClient } from '@/lib/supabase/server';

export async function signOut() {
  const supabase = await createClient();
  await supabase.auth.signOut();
  redirect('/sign-in');
}
```

---

## Package.json dependencies (minimal)

```json
{
  "dependencies": {
    "@supabase/ssr": "^0.5.0",
    "@supabase/supabase-js": "^2.45.0",
    "next": "^15.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "zod": "^3.23.0"
  },
  "devDependencies": {
    "@types/node": "^22.0.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "supabase": "^1.200.0",
    "tailwindcss": "^3.4.0",
    "typescript": "^5.6.0"
  }
}
```
