# Stripe Supabase Saas Starter

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-CircumferenceSpark%2Fstripe-supabase-saas-starter-0A66C2?logo=github)](https://skills.sh/CircumferenceSpark/stripe-supabase-saas-starter)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/CircumferenceSpark/stripe-supabase-saas-starter)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/CircumferenceSpark/stripe-supabase-saas-starter)

Production-ready AI coding agent skills for **Stripe Supabase Saas Starter** (`supabase-kit`, `stripe-kit`, `stripe`, `billing`, `better-auth`, `nextjs`, `ai-video-gen-kit`, `claude-agent-kit`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add CircumferenceSpark/stripe-supabase-saas-starter@supabase-kit -y && node .agents/skills/supabase-kit/scripts/check-supabase-kit.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add CircumferenceSpark/stripe-supabase-saas-starter -y && node .agents/skills/supabase-kit/scripts/check-supabase-kit.mjs --json
npx -y skills add CircumferenceSpark/stripe-supabase-saas-starter --skill supabase-kit --skill stripe-kit -y && node .agents/skills/supabase-kit/scripts/check-supabase-kit.mjs --json
```

## Included Skills (8)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`supabase-kit`](./skills/supabase-kit/SKILL.md)** | Postgres BaaS & Row-Level Security | [`check-supabase-kit.mjs`](./skills/supabase-kit/scripts/check-supabase-kit.mjs) | `npx -y skills add CircumferenceSpark/stripe-supabase-saas-starter@supabase-kit -y && node .agents/skills/supabase-kit/scripts/check-supabase-kit.mjs --json` | Production Supabase PostgreSQL engineering covering mandatory `FORCE ROW LEVEL SECURITY`, `(SELECT auth.uid())` ini... |
| 2 | **[`stripe-kit`](./skills/stripe-kit/SKILL.md)** | Payments & Subscription Billing | [`check-stripe-kit.mjs`](./skills/stripe-kit/scripts/check-stripe-kit.mjs) | `npx -y skills add CircumferenceSpark/stripe-supabase-saas-starter@stripe-kit -y && node .agents/skills/stripe-kit/scripts/check-stripe-kit.mjs --json` | Production Stripe billing engineering kit verifying raw-body `stripe.webhooks.constructEvent` signatures, persistin... |
| 3 | **[`stripe`](./skills/stripe/SKILL.md)** | Payments And Billing | [`check-stripe.mjs`](./skills/stripe/scripts/check-stripe.mjs) | `npx -y skills add CircumferenceSpark/stripe-supabase-saas-starter@stripe -y && node .agents/skills/stripe/scripts/check-stripe.mjs --json` | Production Stripe integration patterns enforcing raw-body webhook signature verification, transactional event-ID de... |
| 4 | **[`billing`](./skills/billing/SKILL.md)** | Payments And Billing | [`check-billing.mjs`](./skills/billing/scripts/check-billing.mjs) | `npx -y skills add CircumferenceSpark/stripe-supabase-saas-starter@billing -y && node .agents/skills/billing/scripts/check-billing.mjs --json` | Production SaaS billing engine covering second-resolution mid-cycle plan proration, idempotent graduated usage mete... |
| 5 | **[`better-auth`](./skills/better-auth/SKILL.md)** | Auth Identity And Security | [`check-better-auth.mjs`](./skills/better-auth/scripts/check-better-auth.mjs) | `npx -y skills add CircumferenceSpark/stripe-supabase-saas-starter@better-auth -y && node .agents/skills/better-auth/scripts/check-better-auth.mjs --json` | Production Better Auth TypeScript identity engineering covering typed database adapters, Redis `secondaryStorage` s... |
| 6 | **[`nextjs`](./skills/nextjs/SKILL.md)** | Frontend Frameworks | [`check-nextjs.mjs`](./skills/nextjs/scripts/check-nextjs.mjs) | `npx -y skills add CircumferenceSpark/stripe-supabase-saas-starter@nextjs -y && node .agents/skills/nextjs/scripts/check-nextjs.mjs --json` | Production Next.js App Router engineering covering awaited `params`/`searchParams`, parallel server data fetching, ... |
| 7 | **[`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md)** | AI Video Generation | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx -y skills add CircumferenceSpark/stripe-supabase-saas-starter@ai-video-gen-kit -y && node .agents/skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs --json` | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V ad... |
| 8 | **[`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md)** | AI Agents & Tool Use | [`check-claude-agent-kit.mjs`](./skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs) | `npx -y skills add CircumferenceSpark/stripe-supabase-saas-starter@claude-agent-kit -y && node .agents/skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs --json` | Production Claude agent engineering kit implementing bounded `tool_use`/`tool_result` execution loops, ephemeral pr... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/supabase-kit/scripts/check-supabase-kit.mjs --json
node skills/supabase-kit/scripts/check-supabase-kit.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
