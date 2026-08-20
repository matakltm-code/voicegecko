# Voice Gecko - Project Architecture Overview

Welcome to the **Voice Gecko** Architecture Documentation. This folder serves as a comprehensive reference guide explaining how the Voice Gecko system is designed, structured, and operated across web and desktop environments.

Whether you are contributing to Voice Gecko or adapting this architecture for your own side projects, this documentation provides clear, easy-to-understand explanations of the system design patterns, technologies, data flows, and code organization.

---

## Table of Contents

1. [High-Level Architecture](#high-level-architecture)
2. [Monorepo Design & Workspace Layout](#monorepo-design--workspace-layout)
3. [Technology Stack](#technology-stack)
4. [Shared Packages Overview](#shared-packages-overview)
5. [System Data Flow](#system-data-flow)
6. [Sub-System Architecture Links](#sub-system-architecture-links)
7. [Reusability Guide for Side Projects](#reusability-guide-for-side-projects)

---

## High-Level Architecture

Voice Gecko is an open-source, privacy-first, instant voice-to-text dictation application. It consists of two main user-facing applications supported by a collection of shared domain packages:

```
+-------------------------------------------------------------------------+
|                               MONOREPO                                  |
|                                                                         |
|  +---------------------------+         +-----------------------------+  |
|  |     apps/desktop          |         |         apps/web            |  |
|  |  (Tauri v2 + Rust + React)|         |     (Next.js 15 App Router) |  |
|  +-------------+-------------+         +--------------+--------------+  |
|                |                                      |                 |
|                | (tRPC / HTTP)                        | (tRPC / HTTP)   |
|                v                                      v                 |
|  +-------------------------------------------------------------------+  |
|  |                     packages/* (Shared Modules)                   |  |
|  |  @acme/api | @acme/auth | @acme/db | @acme/payment | @acme/ui | ... |  |
|  +------------------------------------+------------------------------+  |
+---------------------------------------|---------------------------------+
                                        |
                                        v
                          +---------------------------+
                          |   Neon PostgreSQL (Cloud) |
                          +---------------------------+
```

### Key Principles

1. **Local-First Dictation:** Voice capture and speech-to-text processing occur on-device. Dictation transcripts stay strictly local in a SQLite database on the user's desktop.
2. **Modular Monorepo:** Shared logic (API routes, database models, authentication, UI components, payment handling) lives in modular packages in `packages/`, ensuring consistency between desktop and web apps without code duplication.
3. **Type Safety End-to-End:** Built with TypeScript, tRPC, and Drizzle ORM to provide strict type safety from database schemas up to frontend React components.

---

## Monorepo Design & Workspace Layout

The repository utilizes **pnpm workspaces** managed by **Turborepo** for optimal build caching and dependency management.

```
.
├── apps/
│   ├── desktop/                # Desktop application (Tauri v2 + React)
│   └── web/                    # Marketing site, user dashboard & API server (Next.js 15)
├── packages/
│   ├── api/                    # Central tRPC router definition
│   ├── auth/                   # Better Auth integration & session management
│   ├── db/                     # Drizzle ORM schemas & database client (Neon PostgreSQL)
│   ├── email/                  # Email sending templates & utilities (Resend)
│   ├── notifications/          # In-app and desktop notification wrappers
│   ├── observability/          # Logging (Pino) & telemetry (PostHog/Sentry)
│   ├── payment/                # Stripe checkout & subscription handlers
│   ├── rate-limit/             # Upstash Redis rate limiting
│   ├── ui/                     # Shared UI components (Tailwind CSS + Shadcn UI)
│   ├── utils/                  # Common JavaScript/TypeScript helper functions
│   └── validators/             # Shared Zod validation schemas
├── sidecar/
│   └── whisper-sidecar/        # .NET 8 sidecar running Whisper.net for local STT
├── docs/                       # Operational and release documentation
└── architecture/               # Architectural documentation (this directory)
```

---

## Technology Stack

| Domain | Technology | Purpose |
|---|---|---|
| **Desktop Shell** | Tauri v2 (Rust) | Native window management, system tray, global hotkeys, audio capture, clipboard insertion |
| **Desktop UI** | React 19 + TanStack Router | User interface for desktop overlays, settings, history, and word dictionaries |
| **Web Application** | Next.js 15 (App Router) | Web portal, marketing pages, blog, billing dashboard, and backend API routes |
| **Speech Engine** | Whisper.net (.NET 8 Sidecar) / Moonshine / Parakeet | On-device local speech-to-text inference |
| **Local Desktop DB** | SQLite | Local desktop storage for audio transcripts and custom dictionary words |
| **Cloud Database** | Neon (Serverless PostgreSQL) + Drizzle ORM | Primary cloud database for user accounts, billing status, and subscription state |
| **API Layer** | tRPC | End-to-end type-safe RPC API communication |
| **Authentication** | Better Auth | Web and desktop authentication & session token management |
| **Payments** | Stripe | Subscription processing and checkout flows |
| **Build System** | Turborepo + pnpm | Workspace orchestration and parallel execution |

---

## Shared Packages Overview

The `packages/` directory decouples core business domain logic from application wrappers (`apps/web` and `apps/desktop`):

- **`packages/api`**: Exposes the primary tRPC router. Combines sub-routers like auth, billing, user, and dictation policy.
- **`packages/auth`**: Configures Better Auth with social providers and email magic links, exporting client and server helpers.
- **`packages/db`**: Manages Drizzle ORM schema declarations (users, sessions, subscriptions) and exports database client singletons.
- **`packages/ui`**: Contains reusable, accessible React UI components styled with Tailwind CSS.
- **`packages/payment`**: Houses Stripe checkout creation, webhook event handlers, and subscription state helpers.
- **`packages/validators`**: Contains reusable Zod schemas used across client forms and server input validation.
- **`packages/observability`**: Unified logging using Pino and analytics tracking integrations.

---

## System Data Flow

### 1. Local Dictation Flow (Offline Capable)
1. User presses the global hotkey shortcut.
2. Tauri Rust backend starts capturing microphone audio input.
3. Upon release, audio data is sent to the local `.NET Whisper Sidecar` process via IPC/standard input.
4. Whisper sidecar performs local STT inference and returns the recognized text.
5. Desktop app formats text (applying user dictionary replacements) and injects it directly into the active application's cursor or copies it to the system clipboard.
6. Transcript is saved locally into SQLite (`apps/desktop`).

### 2. Desktop-to-Web Sync Flow
1. Desktop client connects to `apps/web` via tRPC (`packages/api`).
2. Client sends current application version in request headers.
3. Web server checks version against `MIN_SUPPORTED_DESKTOP_VERSION`. If outdated, returns `HTTP 426 Upgrade Required`.
4. User subscription state is queried from Neon PostgreSQL (`packages/db`) to unlock premium cloud options if applicable.

---

## Sub-System Architecture Links

For in-depth architectural details on each individual application layer, refer to the dedicated sub-directories:

- 🌐 **[Web Architecture Documentation](./web/README.md)**
  - Detailed breakdown of Next.js App Router setup, tRPC backend routes, Drizzle ORM database schemas, Stripe billing integration, and PostHog analytics.

- 🖥️ **[Desktop Architecture Documentation](./desktop/README.md)**
  - Detailed breakdown of Tauri v2 Rust backend, React + TanStack Router frontend, Whisper .NET sidecar process execution, audio recording, text injection, and local SQLite storage.

---

## Reusability Guide for Side Projects

This architecture is designed to be highly modular and adaptable. When building your own side projects using this blueprint:

1. **Extract `packages/` as standard modules:** You can reuse `@acme/db`, `@acme/auth`, `@acme/api`, and `@acme/ui` across multiple applications (e.g., mobile apps, web dashboards, CLI tools).
2. **Decouple heavy tasks using sidecars:** Voice Gecko isolates heavy C#/native C++ speech inference in a standalone sidecar executable (`sidecar/whisper-sidecar`). You can adopt this pattern for AI models, image processing, or data crunching.
3. **Enforce client versions early:** The `MIN_SUPPORTED_DESKTOP_VERSION` middleware pattern in tRPC prevents breaking client-server API contract changes when distributing native desktop apps.
