# Vision

saytan is an opinionated architecture for building production applications on JavaScript.

Most frameworks sell working code. saytan sells decisions. The types, contracts, file structure, and wiring between best-in-class libraries — that's the hard part everyone spends their first week on anyway. saytan provides that from day one.

Every new project starts the same way: pick a framework, wire up a database, set up auth, add logging, configure tracing, figure out how these five great libraries actually work together. saytan eliminates that. You get a production-grade structure with the right tools already connected. Implementations exist where they exist. Where they don't, you fill in the function body — the signature, types, and context are already there.

The framework matures over time. Gaps get filled as the author ships real production apps on it. An early adopter writes three function bodies today; six months later those ship as defaults and they just upgrade.

## Principles

**Opinionated. Fully.** saytan picks tools and commits to them — all the way down to the infrastructure. TanStack Start. Drizzle. Effect-TS. OpenTelemetry. SST for deployment. Cloudflare for edge and real-time. PostgreSQL for data. No plugin systems for swapping ORMs. No adapter layers for alternative routers. No "bring your own cloud." The opinions come from real production use, not committee design.

**Standalone packages.** Every `@saytan/*` package works on its own. `@saytan/db` should be useful to someone who never touches the rest of the framework. If someone likes one piece, they use one piece. Adoption happens bottom-up even though the framework is designed top-down.

**Production-first.** Nothing ships until it works in a real app. The author uses saytan in production. Features are driven by real needs, not hypothetical use cases.

**Don't reinvent.** If a great library exists, use it. saytan adds value at the application layer — the glue, the defaults, the models, the config — not at the runtime or protocol level.

**Built for one person, generalized when it makes sense.** Everything is built for the author's own needs first. If a piece becomes reusable — great, extract it into a package. But nothing gets built "just in case" someone else might want it.

## Stack

### Base layer (external, built on top of)

| Tool | Role |
|------|------|
| TanStack Start | Full-stack framework (Solid + React) |
| Drizzle ORM | Database toolkit |
| Effect-TS | Type-safe errors, services, schemas, concurrency |
| OpenTelemetry | Tracing, metrics, logging |
| SST (Ion) | Deployment and infrastructure |
| Cloudflare | Edge runtime, Durable Objects, app protection |
| PostgreSQL | Database. The only supported database. |
| SolidJS / React | UI (user's choice, TanStack abstracts this) |

### Infrastructure opinions

- **PostgreSQL only.** No MongoDB, no MySQL, no SQLite in production. If you need another database, write your own adapter — saytan won't help you there unless the author personally needs it.
- **SST for deployment.** Leverages the best of every cloud platform without vendor lock-in gymnastics.
- **Cloudflare for edge/real-time.** Durable Objects for collaboration, Workers for edge logic, app protection for security. Use the platform's strengths directly instead of abstracting them away.

### Application layer (what saytan builds)

- Database setup, migrations, base models
- Schema validation (Effect Schema)
- Telemetry, tracing, structured logging
- Auth (future)
- Payments (future)
- Long-running jobs (future)
- Notifications (future)

## Target

saytan covers ~80% of use cases. The ones that match the author's work: SaaS products, internal tools, web applications with users, data, and integrations. It's not for static sites, CMSs, or highly specialized domains.

---

# Development Methodology

## Design-first, implement last

saytan is built top-down. We don't write code and figure out the design later. We design first, at every level:

1. **Package level** — Define what the package does, what it exports, how it relates to other packages. Write a `DESIGN.md` in the package root.
2. **Directory level** — Each directory has a clear purpose. The file structure communicates architecture.
3. **File level** — Every file has a reason to exist. Define what it exports before writing the implementation.
4. **Function/class/schema level** — Signatures, types, and docstrings are written first. The contract is the design. Implementation fills in the body.

The skeleton *is* the product at first. Someone reading the codebase should understand the entire design from the types, signatures, and documentation alone — even before implementation exists.

### Why this matters

- **AI can reason about it.** Well-structured, well-documented code with clear contracts is trivial for AI to implement. The hard part is design, not code.
- **The structure is valuable on its own.** Even with `throw new Error("not implemented")` everywhere, the codebase communicates what a production app needs and how the pieces fit together.
- **Implementation becomes mechanical.** When the function signature, types, docstring, and context are all defined, writing the body is the easy part.

### What this looks like in practice

Each package contains a `DESIGN.md` that describes:
- Purpose and scope
- Public API surface (exports)
- Dependencies on other `@saytan/*` packages
- External library dependencies and why they were chosen

Source files are created with full type signatures and documentation before implementation. A function might look like this for days or weeks before the body is written:

```typescript
/**
 * Creates a configured Drizzle database instance connected to PostgreSQL.
 * Uses connection pooling with sensible defaults for production use.
 *
 * @param config - Database configuration (connection string, pool size, etc.)
 * @returns A configured Drizzle instance ready for queries
 */
export function createDatabase(config: DatabaseConfig): DrizzleInstance {
  throw new Error("not implemented");
}
```

That's not incomplete code. That's a design artifact. The implementation comes when it's needed.

---

# v1 — 30-Day Scope

v1 is the smallest thing that's production-useful. It proves the stack works end-to-end and provides real value on the first `bun install`.

## What v1 delivers

### `@saytan/db`
- Pre-configured Drizzle setup for PostgreSQL
- Connection management with sensible defaults
- Base models exported and ready to extend (users, sessions, etc.)
- Migration tooling wired up

### `@saytan/schema`
- Effect Schema definitions matching the base DB models
- Validation helpers for common patterns
- Shared types between server and client

### `@saytan/telemetry`
- OpenTelemetry tracing pre-configured
- Structured logging setup
- Request/response tracing for TanStack Start
- Database query tracing (Drizzle integration)

### `@saytan/core`
- Ties the above packages together
- Configuration system
- Framework initialization

## What v1 does NOT include

- Auth (v2)
- Payments (v2+)
- Job queues (v2+)
- Notifications (v2+)
- UI components
- CLI/scaffolding tool
- SST deployment templates (v2 — get the libraries right first)

## Success criteria

v1 is done when you can:
1. `bun add @saytan/core` in a TanStack Start project
2. Get a connected Postgres database with base models
3. See traces and structured logs without configuration
4. Validate request data with Effect Schemas that match your DB models
