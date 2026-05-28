# LOYA — Digital Loyalty Platform

> B2B SaaS for physical retailers and restaurants. Replaces paper stamp cards with digital cards that live in Apple Wallet and Google Wallet. Production: [loya.nu](https://loya.nu)

This repository is a **case study** of a production system I designed and built solo. The application source is private. This README documents the architecture, the non-obvious technical decisions, and what I learned shipping it.

---

## Problem

Local cafés and restaurants rely on paper stamp cards to drive return visits. Paper cards are cheap but they have real problems:

- Customers lose them
- No data on who comes back, when, or how often
- No way to nudge a customer who hasn't visited in a while
- Designed pre-smartphone

A handful of platforms exist (Stocard, Loyverse) but they require the customer to download an app. The conversion penalty of an app install is enormous, especially for a single café.

**The bet behind LOYA:** if the digital stamp card lives directly in Apple Wallet or Google Wallet, conversion to "joined the program" goes from 5% (app install) to ~60% (one tap to add).

---

## High-level architecture

```
                       ┌──────────────────────────┐
                       │  Customer's iPhone        │
                       │  ┌────────────────────┐   │
                       │  │  Apple Wallet      │   │
                       │  │  (LOYA stamp card) │   │
                       │  └─────────┬──────────┘   │
                       └────────────│──────────────┘
                                    │ APNs push +
                                    │ Web-service callbacks
                                    │
        ┌───────────────────────────┴──────────────────────────────┐
        │                                                          │
        │                  Next.js 15 app on Vercel                │
        │  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐     │
        │  │ Dashboard   │  │  ~60 API     │  │  Apple/Google│     │
        │  │ (SSR)       │  │  routes      │  │  Wallet impl │     │
        │  └──────┬──────┘  └──────┬───────┘  └──────┬───────┘     │
        │         │                │                 │             │
        └─────────┼────────────────┼─────────────────┼─────────────┘
                  │                │                 │
                  ▼                ▼                 ▼
         ┌──────────────────────────────────────────────────────┐
         │           Supabase (Postgres 17 + Auth + RLS)        │
         │  businesses → stamp_cards → customer_stamp_cards     │
         │             → stamps (atomic via Postgres triggers)  │
         └──────────────────────────────────────────────────────┘
                  │
                  ▼
         ┌──────────────────────┐
         │  Vercel Cron (01:00) │ → recurring notifications
         │  Stripe webhooks      │ → subscription state
         │  Resend (transactional email)                
         │  Sentry (error tracking)                     
         └──────────────────────┘
```

**Stack:** Next.js 15 · TypeScript · Tailwind · Supabase (Postgres + Auth) · Vercel · Turborepo · Stripe · Resend · Sentry · Apple PassKit · Google Wallet API · Web Push (VAPID) · APNs.

---

## The four hardest problems

### 1. Stamp counting must be atomic

A customer scanning at the counter, a staff member adding a stamp manually, and a webhook from a past scan retry could all race against the same `customer_stamp_cards` row.

**The naive solution** is `UPDATE customer_stamp_cards SET current_stamps = current_stamps + 1`. That works until a card is one stamp from a reward — then two simultaneous scans both think they're the one that completed it.

**What I built instead:**
- Stamps are written into a separate `stamps` table, never updated in-place
- A Postgres trigger (`trigger_update_stamp_count`) holds a `FOR UPDATE` row-level lock on the parent card row while it recomputes the count
- The increment is wrapped in an RPC (`insert_stamp_with_rate_check`) that also enforces the minimum interval between scans and the daily cap
- `current_stamps` is mathematically constrained — it cannot exceed `total_stamps`, and `is_completed` is derived inside the trigger

The result: no race conditions, no double-counted stamps, no overflow. The application code never touches stamp counts directly.

### 2. Apple Wallet PassKit web service

Apple Wallet doesn't poll your server for updates. The protocol works the other way:

1. You send an APNs push to a "wallet push topic" (not a user — the *device + pass type* combination)
2. Apple's Wallet app on the device receives the push and calls **your** server back at a set of strictly-defined endpoints
3. Your server returns the updated pass JSON, and Wallet refreshes the card visually

The endpoints look like this:

```
POST   /api/wallet/apple/web-service/v1/devices/{deviceLib}/registrations/{passType}/{serial}
DELETE /api/wallet/apple/web-service/v1/devices/{deviceLib}/registrations/{passType}/{serial}
GET    /api/wallet/apple/web-service/v1/devices/{deviceLib}/registrations/{passType}
GET    /api/wallet/apple/web-service/v1/passes/{passType}/{serial}
POST   /api/wallet/apple/web-service/v1/log
```

Two non-obvious lessons from shipping this:

- **Apple shares IPs across all devices.** Standard rate limiting will lock out half the iPhone users in Sweden. The web-service endpoints are explicitly exempted from the middleware rate-limit.
- **There's no preview environment.** The `webServiceURL` baked into the pass file is the production URL. Apple's servers will never call your staging environment, so notification appearance and refresh behavior can only be tested against production.

The pass itself is a signed PKCS#7 zip — JSON manifest + signature using an Apple Developer Pass Type Certificate (.p12) chained against the Apple WWDR root. The signing pipeline runs in a Vercel serverless function; certs are stored as base64-encoded environment variables.

### 3. Notification text with hidden state

Apple Wallet lets the issuer customize the lock-screen notification text with a placeholder `%@`, which Apple replaces with the value of a designated field on the pass.

What businesses actually want is:

- *Sometimes:* "You have 7/10 stamps — 3 to go!" (the count should show)
- *Other times:* "We miss you! Come back this weekend" (the count should not show)

Apple's API requires `%@` to be in the message string. Otherwise the OS shows a generic fallback notification. But if you put `%@` in literally, the count shows whether the business wanted it or not.

**The workaround:** the `notification_trigger` field is set to the stamp count, but `%@` is encoded into the message using zero-width unicode characters when the admin didn't write `%@` themselves. Apple's parser sees a valid `%@`; the user sees clean text.

This took two weeks to figure out and is documented in exactly one Stack Overflow post and one Apple developer forum thread.

### 4. Notifications running across two completely different push systems

iPhone users with an installed pass get pushes through **APNs** (signed JWTs, .p8 keys, HTTP/2). Android users and web browsers get pushes through **Web Push** (VAPID keys, encrypted payloads, regular HTTP).

The rule engine doesn't care which transport gets used. The notification system has three layers:

```
notification_rules        (admin-defined: "weekly Monday 10:00 to active customers")
       │
       ▼
notification_jobs         (cron-expanded: one row per (rule × customer × scheduled time))
       │
       ▼
notification_logs         (delivery attempts: success, transport, error)
```

A Vercel cron runs daily at 01:00 UTC, scans active recurring rules, generates jobs, applies per-customer cooldowns and per-rule sending caps, then dispatches each job through the right transport based on what the customer has registered. Failed deliveries are logged but not retried automatically — Apple and Google handle their own retry semantics, and ours would just create duplicates.

---

## Key technical decisions

| Decision | Why |
|---|---|
| **Web app, no native app** | App install is the conversion-killer. Adding to Wallet is one tap. |
| **Supabase over self-hosted Postgres** | Auth, RLS, storage, edge functions in one product. As a solo developer, the saved time is worth more than the cost. |
| **Row Level Security for everything** | Every table is multi-tenant. RLS at the database level means the API can't accidentally leak data even if the route is wrong. |
| **Turborepo monorepo** | Lets `apps/web` be the main app while leaving room for future apps (admin, mobile companion) without restructuring. |
| **Migrations as source of truth** | All schema changes go through `supabase/migrations/`. Editing the Supabase dashboard directly is forbidden. |
| **Server Components by default** | Fewer round-trips, cheaper Vercel bandwidth, and the database is closer to the renderer than to the browser. |
| **Stripe + webhook reconciliation** | Subscription state lives in Stripe. We mirror it locally for queries but never trust our copy to be authoritative — webhooks reconcile on every event. |

---

## What I'd do differently

- **Staging environment from day one.** I ran a single production database against prod + preview + local for too long. Migrating to a separate staging project mid-project is painful.
- **Notification system designed before the first notification.** I bolted recurring on top of one-off, then geofence on top of recurring. A unified `notification_jobs` queue should have been the first abstraction, not the third.
- **Wallet pass design system earlier.** Pass color/logo/icon rules are unforgiving (Apple WWDR rejects bad icon backgrounds silently). A small internal "pass preview" tool would have saved a week of back-and-forth.

---

## Stack summary

**Frontend:** Next.js 15 (App Router, Server Components) · React 18 · TypeScript 5 · Tailwind 3 · TanStack Query
**Backend:** Next.js API routes · Supabase (Postgres 17, RLS, Auth, Storage, Edge Functions)
**Wallet:** passkit-generator · node-forge · Apple PassKit Web Service · Google Wallet API (JWT-signed)
**Push:** web-push (VAPID) · apn (APNs HTTP/2)
**Payments:** Stripe Checkout + Customer Portal + webhooks
**Infra:** Vercel · Turborepo · Vercel Cron · Resend · Sentry
**Validation:** Zod throughout

---

## About this case study

The application code itself is closed-source. This case study covers what I think is the interesting part — the design decisions, the failure modes I had to engineer around, and the parts where the platform constraints (Apple's protocol, Postgres concurrency, Vercel's serverless limits) shaped the architecture.

Built and shipped solo. If you want to talk about any of it: [pavelhamawand.com](https://pavelhamawand.com).
