# Web Application Architecture

This directory documents the architecture of the **Voice Gecko Web Application** (`apps/web`).

The web application serves as the primary marketing site, web dashboard, user authentication service, payment portal, and backend API server for both web users and desktop app clients.

---

## Documentation Index

- 📑 **[Overview & App Router Architecture](./overview.md)**
  - Next.js 15 App Router architecture, route organization, server vs client components, layouts, and public/authenticated route groups.
- 🗄️ **[Backend, tRPC & Database Architecture](./backend_and_db.md)**
  - tRPC API layer setup, Drizzle ORM with Neon PostgreSQL, database schema design, and Better Auth authentication flow.
- 🔌 **[Integrations, Billing & Telemetry](./integrations.md)**
  - Stripe payments & subscription management, PostHog product analytics, Google Tag Manager (GTM) attribution, and email notification pipelines.

---

## Architecture Summary

```
                                  +---------------------------------------+
                                  |            Browser / Client           |
                                  +-------------------+-------------------+
                                                      |
                                                      v
                                  +---------------------------------------+
                                  |         apps/web (Next.js 15)         |
                                  |                                       |
                                  |  +---------------------------------+  |
                                  |  |   App Router / React Components  |  |
                                  |  +----------------+----------------+  |
                                  |                   |                   |
                                  |  +----------------v----------------+  |
                                  |  |  tRPC API Routes (/api/trpc)   |  |
                                  |  +----------------+----------------+  |
                                  +-------------------|-------------------+
                                                      |
                  +-----------------------------------+-----------------------------------+
                  |                                   |                                   |
                  v                                   v                                   v
    +---------------------------+       +---------------------------+       +---------------------------+
    |   packages/db (Drizzle)   |       |   packages/auth (Better)  |       |   packages/payment        |
    |      Neon PostgreSQL      |       |      Session Engine       |       |       Stripe API          |
    +---------------------------+       +---------------------------+       +---------------------------+
```

### Key Highlights

1. **Unified API & Frontend:** Built with Next.js 15 App Router, combining server-rendered web pages with type-safe API endpoints (`/api/trpc`).
2. **Shared Business Logic:** Leverages workspace packages (`@acme/api`, `@acme/db`, `@acme/auth`, `@acme/payment`, `@acme/ui`) to prevent code duplication.
3. **Desktop API Gateway:** Serves as the authentication and subscription verification backend for the desktop application.
