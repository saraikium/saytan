# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What is saytan?

An opinionated architecture for building production applications on JavaScript. Most frameworks sell working code — saytan sells decisions. It provides the types, contracts, file structure, and wiring between best-in-class libraries. Where implementations exist, they work. Where they don't yet, you fill in the function body — the signature, types, and context are already there. The framework matures as gaps get filled through real production use.

**Philosophy:**
- Built for the author's own production use first. Generalize only when it makes sense.
- Opinionated all the way down: TanStack Start, Drizzle, Effect-TS, SST, Cloudflare, PostgreSQL. No alternatives supported. Use it or don't.
- Each package (`@saytan/*`) works standalone outside the framework.
- Don't reinvent low-level primitives. Build on great libraries. Add value at the application layer.
- Build top-down: design first, implement last.

**Base layer (not built by us, built on top of):**
- TanStack Start — full-stack framework (supports both SolidJS and React)
- Drizzle ORM — PostgreSQL only. No other databases.
- Effect-TS — type-safe error handling, services, schemas
- OpenTelemetry — observability
- SST (Ion) — deployment and infrastructure
- Cloudflare — edge runtime, Durable Objects, app protection
- SolidJS or React — UI (user's choice, TanStack abstracts this)

**Application layer (what saytan provides):**
- Pre-configured database setup, models, and schemas
- Telemetry, tracing, and logging out of the box
- Auth, payments, long-running jobs, notifications (future)

## Development Methodology

**Design-first.** We design packages top-down before writing implementation:
1. Package purpose and scope (`DESIGN.md` in each package)
2. Directory structure — every directory has a clear reason
3. File-level exports defined before implementation
4. Function signatures, types, and docstrings written first — bodies filled in last

A function with a full signature, types, and docstring but `throw new Error("not implemented")` as the body is a **design artifact**, not incomplete code. Implementation happens when it's needed.

See `docs/vision.md` for the full vision, stack decisions, and v1 roadmap.

## Build & Development Commands

```bash
bun install              # Install dependencies
bun run build            # Build all packages (via Turbo)
bun run dev              # Watch mode for all packages
bun run typecheck        # Type check all packages
bun run lint             # Lint all packages
bun run clean            # Remove dist/ and node_modules

# Package-specific (from packages/core/)
bun run build            # Build with tsup
bun run dev              # Watch build
bun run typecheck        # tsc --noEmit
```

## Publishing

Packages are published to both npm and JSR. Version must be updated in both `package.json` and `jsr.json` (use `bunx bumpp` to sync). See `docs/publishing.md` for full details.

```bash
cd packages/core
npm publish --access public   # npm (build first)
bunx jsr publish              # JSR (publishes from TS source, no build needed)
```

## Architecture

**Monorepo** using Bun workspaces (`packages/*`) with Turbo for task orchestration.

**Packages:**
- `@saytan/core` — Foundation. Config, base errors, shared Effect utilities. No `@saytan/*` deps.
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
- Standalone-first: every `@saytan/*` package must work independently, outside the framework
- Every package has a `DESIGN.md` describing its purpose, public API, and dependencies
