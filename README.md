# Multi-Tenant SaaS Architecture with Supabase RLS, Stripe Billing & Next.js

Multi-Tenant SaaS Architecture with Supabase RLS, Stripe Billing & Next.js — production Agent Skills (supabase-kit, stripe-kit, stripe, billing, better-auth) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `CircumferenceSpark/stripe-supabase-saas-starter`
- **Skills**: 8 domain-native Agent Skills
- **Stacks**: Next.js 15 App Router / Async `params`, Tag Revalidation, `<Suspense>` Streaming & Metadata (1), PostgreSQL / Supabase RLS, (SELECT auth.uid()) InitPlan & Pinned Security Definer (1), Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing (1), Python / Usage-Based Metering, Proration Math, Entitlement State Machine & Dunning Ledgers (1), TypeScript / Anthropic Messages API, Bounded Tool Loop, Prompt Caching & Budgets (1), TypeScript / Better Auth Server Config, Secondary Storage, Organizations & 2FA Plugins (1), TypeScript / Stripe SDK, Raw-Body Webhook Signature Verification & Idempotent Sync (1), TypeScript / Stripe SDK, Webhook HMAC Verification & Idempotent Ledger Sync (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add CircumferenceSpark/stripe-supabase-saas-starter
```

List available skills or install specific skills selectively:

```bash
npx skills add CircumferenceSpark/stripe-supabase-saas-starter --list
npx skills add CircumferenceSpark/stripe-supabase-saas-starter --skill supabase-kit
npx skills add CircumferenceSpark/stripe-supabase-saas-starter --skill supabase-kit --skill stripe-kit
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`supabase-kit`](./skills/supabase-kit/SKILL.md) | Supabase Kit | Postgres BaaS & Row-Level Security | PostgreSQL / Supabase RLS, (SELECT auth.uid()) InitPlan & Pinned Security Definer | [`check-supabase-kit.mjs`](./skills/supabase-kit/scripts/check-supabase-kit.mjs) | `npx skills add CircumferenceSpark/stripe-supabase-saas-starter --skill supabase-kit` |
| 2 | [`stripe-kit`](./skills/stripe-kit/SKILL.md) | Stripe Kit | Payments & Subscription Billing | TypeScript / Stripe SDK, Raw-Body Webhook Signature Verification & Idempotent Sync | [`check-stripe-kit.mjs`](./skills/stripe-kit/scripts/check-stripe-kit.mjs) | `npx skills add CircumferenceSpark/stripe-supabase-saas-starter --skill stripe-kit` |
| 3 | [`stripe`](./skills/stripe/SKILL.md) | Stripe | Payments And Billing | TypeScript / Stripe SDK, Webhook HMAC Verification & Idempotent Ledger Sync | [`check-stripe.mjs`](./skills/stripe/scripts/check-stripe.mjs) | `npx skills add CircumferenceSpark/stripe-supabase-saas-starter --skill stripe` |
| 4 | [`billing`](./skills/billing/SKILL.md) | Billing | Payments And Billing | Python / Usage-Based Metering, Proration Math, Entitlement State Machine & Dunning Ledgers | [`check-billing.mjs`](./skills/billing/scripts/check-billing.mjs) | `npx skills add CircumferenceSpark/stripe-supabase-saas-starter --skill billing` |
| 5 | [`better-auth`](./skills/better-auth/SKILL.md) | Better Auth | Auth Identity And Security | TypeScript / Better Auth Server Config, Secondary Storage, Organizations & 2FA Plugins | [`check-better-auth.mjs`](./skills/better-auth/scripts/check-better-auth.mjs) | `npx skills add CircumferenceSpark/stripe-supabase-saas-starter --skill better-auth` |
| 6 | [`nextjs`](./skills/nextjs/SKILL.md) | Next.js | Frontend Frameworks | Next.js 15 App Router / Async `params`, Tag Revalidation, `<Suspense>` Streaming & Metadata | [`check-nextjs.mjs`](./skills/nextjs/scripts/check-nextjs.mjs) | `npx skills add CircumferenceSpark/stripe-supabase-saas-starter --skill nextjs` |
| 7 | [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | AI Video Gen Kit | AI Video Generation | Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx skills add CircumferenceSpark/stripe-supabase-saas-starter --skill ai-video-gen-kit` |
| 8 | [`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md) | Claude Agent Kit | AI Agents & Tool Use | TypeScript / Anthropic Messages API, Bounded Tool Loop, Prompt Caching & Budgets | [`check-claude-agent-kit.mjs`](./skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs) | `npx skills add CircumferenceSpark/stripe-supabase-saas-starter --skill claude-agent-kit` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`supabase-kit`](./skills/supabase-kit/SKILL.md) | Production Supabase PostgreSQL engineering covering mandatory `FORCE ROW LEVEL SECURITY`, `(SELECT auth.uid())` initPlan optimization, `SET search_path = ''` helpers, and RLS-aligned indexes. | [Architecture](./skills/supabase-kit/references/architecture-rules.md) · [Checklist](./skills/supabase-kit/references/verification-checklist.md) |
| [`stripe-kit`](./skills/stripe-kit/SKILL.md) | Production Stripe billing engineering kit verifying raw-body `stripe.webhooks.constructEvent` signatures, persisting atomic `event.id` deduplication records, syncing canonical subscription state, and enforcing idempotency keys. | [Architecture](./skills/stripe-kit/references/architecture-rules.md) · [Checklist](./skills/stripe-kit/references/verification-checklist.md) |
| [`stripe`](./skills/stripe/SKILL.md) | Production Stripe integration patterns enforcing raw-body webhook signature verification, transactional event-ID deduplication, integer minor-unit accounting, and server-authoritative entitlement reconciliation. | [Architecture](./skills/stripe/references/architecture-rules.md) · [Checklist](./skills/stripe/references/verification-checklist.md) |
| [`billing`](./skills/billing/SKILL.md) | Production SaaS billing engine covering second-resolution mid-cycle plan proration, idempotent graduated usage metering, double-entry immutable invoices, and grace-period entitlement state machines. | [Architecture](./skills/billing/references/architecture-rules.md) · [Checklist](./skills/billing/references/verification-checklist.md) |
| [`better-auth`](./skills/better-auth/SKILL.md) | Production Better Auth TypeScript identity engineering covering typed database adapters, Redis `secondaryStorage` session acceleration, strict `trustedOrigins`, per-route rate limits, and 2FA/organization plugins. | [Architecture](./skills/better-auth/references/architecture-rules.md) · [Checklist](./skills/better-auth/references/verification-checklist.md) |
| [`nextjs`](./skills/nextjs/SKILL.md) | Production Next.js App Router engineering covering awaited `params`/`searchParams`, parallel server data fetching, tag-based cache revalidation, streaming `<Suspense>` boundaries, and dynamic SEO metadata. | [Architecture](./skills/nextjs/references/architecture-rules.md) · [Checklist](./skills/nextjs/references/verification-checklist.md) |
| [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V adapters with pinned seeds, VRAM isolation, and atomic FFmpeg concat mastering. | [Architecture](./skills/ai-video-gen-kit/references/architecture-rules.md) · [Checklist](./skills/ai-video-gen-kit/references/verification-checklist.md) |
| [`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md) | Production Claude agent engineering kit implementing bounded `tool_use`/`tool_result` execution loops, ephemeral prompt caching, strict tool allowlists, and token/iteration circuit breakers. | [Architecture](./skills/claude-agent-kit/references/architecture-rules.md) · [Checklist](./skills/claude-agent-kit/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
stripe-supabase-saas-starter/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── supabase-kit/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-supabase-kit.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/supabase-kit/scripts/check-supabase-kit.mjs
node skills/supabase-kit/scripts/check-supabase-kit.mjs --json --cwd .
node skills/supabase-kit/scripts/check-supabase-kit.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Circumference Spark. See [LICENSE](./LICENSE).
