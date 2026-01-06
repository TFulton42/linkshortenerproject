# Authentication Guidelines

## Overview

This project uses **Clerk** exclusively for all authentication and user management. No other authentication methods or custom auth solutions should be implemented.

## Core Principles

- **Clerk Only**: All authentication must be handled through Clerk
- **No Custom Auth**: Never implement custom authentication logic
- **Modal-Based Flow**: Sign in and sign out should always launch as modals
- **Route Protection**: Enforce authentication requirements at the route level

## Route Protection

### Protected Routes

- **`/dashboard`**: Requires user to be logged in
  - Use Clerk's middleware or `auth()` helper to protect this route
  - Redirect unauthenticated users to sign-in modal

### Redirect Logic

- **Home page (`/`)**: If user is logged in, redirect to `/dashboard`
- This ensures authenticated users land directly in the application

### Implementation Pattern

```tsx
// In layout.tsx or middleware.ts
import { auth } from '@clerk/nextjs/server';
import { redirect } from 'next/navigation';

// For /dashboard protection
const { userId } = await auth();
if (!userId) {
  redirect('/'); // or trigger sign-in modal
}

// For home page redirect
const { userId } = await auth();
if (userId) {
  redirect('/dashboard');
}
```

## Sign In/Sign Out Flow

### Modal-Based Authentication

Always use Clerk's modal components for authentication flows:

```tsx
import { SignInButton, SignOutButton } from '@clerk/nextjs';

// Sign In Modal
<SignInButton mode="modal">
  <button>Sign In</button>
</SignInButton>

// Sign Out Modal
<SignOutButton mode="modal">
  <button>Sign Out</button>
</SignOutButton>
```

### Never Use

- Dedicated sign-in/sign-out pages (`/sign-in`, `/sign-out`)
- Custom authentication forms
- Third-party auth libraries (NextAuth, Auth0, etc.)

## User Data Access

Use Clerk's hooks and server functions to access user data:

### Client Components

```tsx
'use client';
import { useUser } from '@clerk/nextjs';

const { user, isLoaded, isSignedIn } = useUser();
```

### Server Components

```tsx
import { currentUser, auth } from '@clerk/nextjs/server';

// Get full user object
const user = await currentUser();

// Get just userId
const { userId } = await auth();
```

## Environment Variables

Required Clerk environment variables in `.env.local`:

```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_...
CLERK_SECRET_KEY=sk_...
```

## Middleware Configuration

Configure Clerk middleware in `middleware.ts`:

```tsx
import { clerkMiddleware } from '@clerk/nextjs/server';

export default clerkMiddleware();

export const config = {
  matcher: [
    '/((?!_next|[^?]*\\.(?:html?|css|js(?!on)|jpe?g|webp|png|gif|svg|ttf|woff2?|ico|csv|docx?|xlsx?|zip|webmanifest)).*)',
    '/(api|trpc)(.*)',
  ],
};
```

## Common Patterns

### Conditional UI Based on Auth State

```tsx
import { SignedIn, SignedOut } from '@clerk/nextjs';

<SignedOut>
  <SignInButton mode="modal">Sign In</SignInButton>
</SignedOut>

<SignedIn>
  <UserButton />
</SignedIn>
```

### Protecting API Routes

```tsx
import { auth } from '@clerk/nextjs/server';

export async function GET() {
  const { userId } = await auth();
  
  if (!userId) {
    return new Response('Unauthorized', { status: 401 });
  }
  
  // Handle authenticated request
}
```

## Do's and Don'ts

### ✅ Do

- Use Clerk's built-in components and hooks
- Always launch auth flows as modals
- Protect routes using Clerk's auth helpers
- Store user relationships by Clerk's `userId`

### ❌ Don't

- Implement custom authentication logic
- Create custom sign-in/sign-out pages
- Use any other auth library or service
- Store passwords or authentication tokens manually
- Redirect to separate auth pages (use modals instead)

## Database Integration

When storing user-related data, reference Clerk's `userId`:

```tsx
// schema.ts example
export const links = pgTable('links', {
  id: serial('id').primaryKey(),
  userId: text('user_id').notNull(), // Clerk user ID
  originalUrl: text('original_url').notNull(),
  // ... other fields
});
```

---

**Last Updated**: January 5, 2026
