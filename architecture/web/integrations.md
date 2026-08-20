# Web App - Integrations, Billing & Telemetry

This document details third-party integrations, subscription payment processing, analytics pipelines, and email messaging within Voice Gecko.

---

## 1. Billing & Subscription Engine (`packages/payment`)

Voice Gecko follows a **"Free & Open Source + Optional Support Subscription"** model ($5.99/mo). Free and paid users have access to identical on-device dictation capabilities; subscriptions fund ongoing open-source development.

```
+----------------+      1. Click Support      +------------------+
|                | -------------------------> |                  |
|  User Browser  |                            |  tRPC API Server |
|                | <------------------------- |  (packages/api)  |
+-------+--------+      2. Stripe URL         +--------+---------+
        |                                              |
        | 3. Redirect to Checkout                      | 4. Create Session
        v                                              v
+----------------+                            +------------------+
|   Stripe Hosted|                            |   Stripe API     |
|   Checkout     |                            +--------+---------+
+-------+--------+                                     |
        |                                              |
        | 5. Payment Success                           |
        v                                              |
+----------------+      6. Webhook Event               |
| Webhook Handler| <-----------------------------------+
|  (apps/web)    |
+-------+--------+
        |
        | 7. Update Subscription Status
        v
+----------------+
| Neon DB (Drizzle)
+----------------+
```

### Integration Details
- **Stripe SDK & Better Auth Integration:** Utilizes `@better-auth/stripe` and custom Stripe webhooks (`/api/auth/stripe/webhook`).
- **Checkout Workflow:**
  1. User triggers upgrade from web pricing page or desktop client.
  2. `billing.createCheckoutSession` tRPC procedure creates a Stripe Checkout session.
  3. User completes payment on Stripe's hosted interface.
  4. Stripe fires asynchronous `checkout.session.completed` webhook to `apps/web`.
  5. Webhook handler updates user's `subscription` record in Neon PostgreSQL.

### Handled Webhook Events
- `checkout.session.completed`: Provisions initial subscription and links Stripe customer ID.
- `customer.subscription.updated`: Syncs active/past_due status or plan tier changes.
- `customer.subscription.deleted`: Reverts account status back to free tier upon subscription cancellation.

---

## 2. Product Analytics & Telemetry

Privacy is a core design requirement of Voice Gecko. **Dictation transcripts and custom dictionary words are NEVER sent to analytics servers.**

### PostHog Analytics
- **Provider:** PostHog (`posthog-js` on web client, custom logger in backend).
- **Scope:**
  - Pageviews and user funnel navigation on the web site.
  - Subscription checkout conversion rates.
  - Feature usage counts (e.g., download button clicks).
- **Setup:** Initialized via `<PostHogProvider>` in `apps/web/src/providers/posthog.tsx`.

### Google Tag Manager (GTM) & Attribution Tracking
- **Scope:** Acquisition channel tracking, referral URL parameters, and conversion events.
- **Attribution Utility (`apps/web/src/lib/attribution.ts`):** Stores UTM parameters (`utm_source`, `utm_medium`, `utm_campaign`) in browser cookies upon first visit, ensuring download events are correctly attributed to marketing campaigns.

---

## 3. Email & Notification Delivery (`packages/email`)

- **Provider:** Resend
- **Email Templating:** React Email (`@react-email/components`)
- **Use Cases:**
  - Passwordless login magic links.
  - Account security alerts.
  - Subscription receipt notifications.
