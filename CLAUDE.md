# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What is saytan?

An opinionated architecture for building production applications on JavaScript, designed for AI-assisted development. It provides the design, types, interfaces, and tests — the spec that constrains AI into producing good code instead of generating whatever compiles.

**Philosophy:**
- Built for the author's own production use first. Generalize only when it makes sense.
- Opinionated all the way down: TanStack Start, Drizzle, Effect-TS, SST, Cloudflare, PostgreSQL. No alternatives supported. Use it or don't.
- Each package works standalone. Copy what you need.
- Don't reinvent low-level primitives. Build on great libraries. Add value at the application layer.

**Distribution model:** Like shadcn. Code lives in this repo. Users copy what they need into their project (manually or via `@saytan/cli`). The code becomes theirs. Only `@saytan/cli` is published to npm.

**Base layer (not built by us, built on top of):**
- TanStack Start — full-stack framework (supports both SolidJS and React)
- Drizzle ORM — PostgreSQL only. No other databases.
- Effect-TS — type-safe error handling, services, schemas
- OpenTelemetry — observability
- SST (Ion) — deployment and infrastructure
- Cloudflare — edge runtime, Durable Objects, app protection
- SolidJS or React — UI (user's choice, TanStack abstracts this)

## Development Methodology

**Design-first, implement last.** The progression for every package:

1. **DESIGN.md** — The minimum viable deliverable. Describes purpose, architecture, API surface, and implementation approach. A package with only a DESIGN.md is already consumable — someone (or an AI) can read it and implement from it.
2. **Types and interfaces** — The spec in code. Function signatures, error types, service definitions. Full docstrings. Bodies are `throw new Error("not implemented")`.
3. **Tests** — Written against the types, before implementation. The acceptance criteria.
4. **Implementation** — Fills in the function bodies. AI does this, guided by the types and tests.

A package is usable at every stage. The DESIGN.md alone gives an AI enough context to generate an implementation. Types and tests make that implementation correct.

See `docs/vision.md` for the full vision and stack decisions.

## Build & Development Commands

```bash
bun install              # Install dependencies
bun run build            # Build all packages (via Turbo)
bun run dev              # Watch mode for all packages
bun run typecheck        # Type check all packages
bun run lint             # Lint all packages
bun run clean            # Remove dist/ and node_modules
```

## Publishing

Only `@saytan/cli` is published to npm. All other packages are source code that users copy into their projects.

## Architecture

**Monorepo** using Bun workspaces (`packages/*`) with Turbo for task orchestration.

**Packages:**
- `@saytan/cli` — Published to npm. Adds packages to user projects (like shadcn).
- `@saytan/core` — Foundation. Config, base errors, shared Effect utilities.
- `@saytan/db` — Effect wrapper around Drizzle + PostgreSQL
- `@saytan/telemetry` — Effect wrapper around OpenTelemetry
- `@saytan/auth` — Authentication and authorization
- `@saytan/storage` — Object storage (S3 / Cloudflare R2)
- `@saytan/email` — Transactional email
- `@saytan/queue` — Background jobs and scheduled tasks
- `@saytan/cache` — Key-value caching (Redis / Cloudflare KV)
- `@saytan/payments` — Stripe wrapper
- `@saytan/realtime` — Real-time via Cloudflare Durable Objects
- `@saytan/notifications` — Multi-channel notification delivery
- `@saytan/infra` — SST deployment infrastructure

**Build pipeline:** Each package uses tsup to produce ESM-only output with TypeScript declarations. Dependencies are marked external and not bundled.

**TypeScript:** Strict mode, `verbatimModuleSyntax` enabled. Package tsconfigs extend the root config.

## Conventions

- ESM-only (`"type": "module"`) — no CJS output
- Bun is the package manager (v1.3.8) — use `bun` not `npm`/`yarn`/`pnpm` for installs and scripts
- New packages go in `packages/` and are automatically picked up by workspaces
- Every package has a `DESIGN.md` — this is the first and most important file
- Types and tests come before implementation
- AI fills in implementation, guided by the spec (DESIGN.md + types + tests)
