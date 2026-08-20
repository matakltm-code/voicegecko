# Web App - Overview & App Router Architecture

This document describes the structure, routing strategy, and component hierarchy of the Voice Gecko web application (`apps/web`).

---

## Technical Stack & Frameworks

- **Framework:** Next.js 15 (React 19)
- **Routing:** App Router (`src/app/`)
- **Styling:** Tailwind CSS + Shadcn UI (from `@acme/ui`)
- **Animation & Visuals:** Motion (Framer Motion), Three.js (`@react-three/fiber`), GSAP, Rive (`@rive-app/react-canvas-lite`)
- **State Management & Querying:** TanStack React Query + tRPC

---

## Directory Structure

```
apps/web/src/
├── app/                        # Next.js App Router root
│   ├── (unauthenticated)/     # Route group for public / marketing pages
│   │   ├── (marketing)/       # Home page, feature showcases
│   │   ├── terms/             # Terms of service
│   │   ├── legal/             # Privacy policy & legal docs
│   │   └── page.tsx           # Main landing page
│   ├── (authenticated)/       # Route group requiring active user session
│   │   ├── app/               # User dashboard & settings
│   │   └── admin/             # Admin management console
│   ├── api/                   # Server API endpoints
│   │   ├── trpc/              # tRPC handler endpoint (`/api/trpc/[trpc]`)
│   │   ├── auth/              # Better Auth handlers & OAuth callbacks
│   │   ├── downloads/         # Release binary download handlers
│   │   ├── updater/           # Tauri auto-updater feed endpoints
│   │   └── dictation/         # Dictation policy & cloud sync routes
│   └── layout.tsx             # Root html/body layout & global providers
├── components/                # Web-specific React components
├── config/                    # Configuration policies (e.g., desktop version policy)
├── hooks/                     # Custom Web React hooks
├── lib/                       # Web utilities (analytics, attribution, flags)
├── providers/                 # React Context providers (PostHog, Currency, TRPC)
└── utils/                     # Helper functions
```

---

## Route Groups & Rendering Strategy

Next.js Route Groups `(group_name)` are used to organize pages without affecting the URL path structure, allowing distinct layouts for public vs authenticated pages:

### 1. `(unauthenticated)` Route Group
- **Purpose:** Marketing landing pages, product features, pricing table, documentation, and legal terms.
- **Rendering:** Heavily server-side rendered (SSR) or statically generated for maximum SEO performance and ultra-fast initial page loads.
- **Key Components:** Interactive landing sections (`hero-section`, `speed-comparison-section`, `geckobar-section`, `talk-to-ai-section`).

### 2. `(authenticated)` Route Group
- **Purpose:** User web portal (`/app`), account profile management, billing/subscription control, and admin panel (`/admin`).
- **Rendering:** Client-side interactive dashboards backed by React Query and tRPC queries.
- **Security:** Protected by session validation middleware (`packages/auth`). Unauthenticated users are redirected to login/auth flows.

### 3. `api/` Endpoints
- **`/api/trpc/[trpc]`**: The primary entry point for all tRPC API procedures.
- **`/api/auth/[...all]`**: Better Auth endpoints handling login, signup, session refresh, and OAuth callbacks.
- **`/api/updater/`**: Serves version manifests (`latest.json`) consumed by Tauri desktop clients for auto-update checks.
- **`/api/downloads/`**: Redirects or streams desktop releases based on operating system detection.

---

## Component Architecture Patterns

1. **Server vs Client Components:**
   - Pages and section wrappers default to **Server Components** for zero JavaScript bundle overhead.
   - Interactive elements (e.g., download buttons, pricing currency toggles, dynamic Rive animations) are encapsulated inside isolated **Client Components** (`'use client'`).

2. **Design System Integration:**
   - All standard UI elements (Buttons, Dialogs, Cards, Forms, Inputs) are imported from the workspace package `@acme/ui`.
   - Ensures visual consistency between the web portal and the desktop application window.
