# Web App - Backend, tRPC & Database Architecture

This document covers the backend architecture of Voice Gecko, detailing how API procedures, database access, schema design, and authentication are implemented.

---

## Architecture Overview

Voice Gecko uses a modular, type-safe backend architecture where core business logic is split into workspace packages:

- **`packages/api`**: Defines the tRPC router and procedure procedures.
- **`packages/db`**: Manages the PostgreSQL database connection and Drizzle ORM schema definitions.
- **`packages/auth`**: Implements session authentication and user account logic using Better Auth.

---

## 1. Database Layer (`packages/db`)

### Technology
- **Database Engine:** Neon PostgreSQL (Serverless Cloud PostgreSQL)
- **ORM:** Drizzle ORM
- **Migration Tool:** Drizzle Kit (`pnpm db:push`, `pnpm db:studio`)

### Schema Structure (`packages/db/src/schema/`)

The database consists of relational tables optimized for authentication, user profiles, and subscription state:

1. **User & Identity Tables:**
   - `user`: Stores core user profiles (`id`, `email`, `name`, `image`, `createdAt`).
   - `session`: Stores active user session tokens, expiration times, and IP address/user-agent data.
   - `account`: Manages OAuth provider connections (e.g., Google, GitHub) linked to users.
   - `verification`: Stores magic link verification tokens and OTPs.

2. **Billing & Subscriptions:**
   - `subscription`: Maps users to Stripe customer IDs, subscription IDs, plan tiers (`free`, `supporter`), status (`active`, `canceled`), and current period billing dates.

```typescript
// Example conceptual schema relationship
user (1) <---> (*) session
user (1) <---> (*) account
user (1) <---> (1) subscription
```

---

## 2. API Layer (`packages/api`)

Voice Gecko relies on **tRPC** for end-to-end type safety between the server and clients (both Next.js web components and TanStack Router desktop components).

### Router Hierarchy (`packages/api/src/root.ts`)

The root `appRouter` merges domain-specific sub-routers:

```
appRouter
├── auth        -> Login, logout, session status checks
├── user        -> Profile updates, user settings
├── billing     -> Stripe checkout link creation, portal redirect
├── dictation   -> Sync dictation settings & dictionary words
└── updater     -> Min supported version checks
```

### Context & Middleware Pipeline

Every tRPC request passes through context creation (`packages/api/src/trpc.ts`):

1. **Context Creation:**
   - Extracts authorization headers or cookies.
   - Validates session token via Better Auth (`packages/auth`).
   - Attaches `db`, `session`, and `user` objects to the request context.

2. **Procedures:**
   - `publicProcedure`: Accessible by anyone (e.g., landing page queries).
   - `protectedProcedure`: Enforces a valid `user` in context; throws `UNAUTHORIZED` if absent.

3. **Desktop Version Enforcement Middleware:**
   - Evaluates `x-desktop-version` request header sent by `apps/desktop`.
   - Compares client version against `MIN_SUPPORTED_DESKTOP_VERSION`.
   - Returns `HTTP 426 Upgrade Required` when the desktop app is outdated, instructing the user to update.

---

## 3. Authentication (`packages/auth`)

Authentication is handled by **Better Auth**, which integrates natively with Next.js App Router and Drizzle ORM.

### Authentication Features
- **Passwordless Magic Links:** Email-based authentication without requiring passwords.
- **OAuth Providers:** Single sign-on using Google or GitHub.
- **Desktop Auth Integration:** Desktop app triggers browser authentication flow; upon login, a deep link (`voicegecko://auth/callback?token=...`) passes the session token back to the Tauri desktop app.
