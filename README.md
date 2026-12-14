# Hermes: AI-Assisted Federal Contracting Platform

Hermes is an operations platform for a small federal IT contractor. It finds government solicitations, uses AI to triage and score them, drafts proposals and statements of work, and runs the subcontractor side through a secure vendor portal. Every AI output passes deterministic compliance checks, and nothing is submitted without a human sign-off.

It is the production system behind [BurgerGov](https://burgergov.com) (Burger Consulting LLC).

> Public showcase copy: business-specific documents, legal notes and operating details were removed before publishing, and the history starts fresh.

## What it does
- **Opportunity pipeline:** pulls solicitations from SAM.gov, then triages, scores and evaluates them with Claude, using structured outputs validated by Zod.
- **Proposal and SOW drafting:** AI drafts that are held for human approval. A test enforces that there is no auto-submit path.
- **Compliance as code:** FAR and SBA rules (set-asides, subcontracting limits, markup caps) are written as deterministic, tested functions. The AI is never trusted to apply them.
- **Vendor portal:** invite-only subcontractor portal with signed single-purpose links, quote submission, document upload with file-type checks, contracts and opt-out.
- **Admin console:** approvals, audit log, prospects, solicitations, vendors, users and settings.
- **Background jobs:** scheduled and event-driven workflows (morning brief, outreach, loss notifications) on Inngest.

## Security and multi-tenancy
- Tenant isolation enforced in Postgres with row-level security, plus tests that try to cross tenant boundaries
- Role-based access, TOTP two-factor login, account lockout and rate limiting
- Untrusted text is fenced off before it reaches the AI, and AI calls fail closed
- Strict security headers (CSP/HSTS) and error reporting that scrubs secrets
- SSRF protection on outbound fetches, and a gitleaks secret-scanning config

## Architecture (Turborepo + pnpm monorepo)
| Path | Role |
|---|---|
| `apps/web` | Next.js 15 / React 19 app: marketing site, admin console, vendor portal, API routes |
| `packages/db` | Drizzle ORM schema, migrations, row-level security, pgvector, seed |
| `packages/ai` | Claude client, Zod output schemas, compliance rules, triage/proposal engine |
| `packages/core` | Signed tokens, auth guard (RBAC, TOTP, tenant isolation), upload validation |
| `packages/emails` | React Email templates sent through Resend |
| `packages/inngest` | Background job definitions and logic |

**Stack:** TypeScript, Next.js, React, Auth.js (NextAuth v5), PostgreSQL (Neon) with pgvector, Drizzle, Anthropic Claude, Inngest, Resend, Tigris object storage, Sentry, deployed on Fly.io with Docker.

## Quality
- 65 test files: unit tests (Vitest), database tests against real Postgres, including many "negative" tests that prove forbidden actions fail, and end-to-end tests (Playwright)
- CI on every push: install, typecheck, lint, unit tests, build, database tests and end-to-end tests

## Run locally
```bash
pnpm install
cp .env.example .env   # fill in the values; see the comments in the file
pnpm build
pnpm test
```
Requires Node.js, pnpm 9 and a PostgreSQL database.
