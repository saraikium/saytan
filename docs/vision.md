# Vision

saytan is an opinionated architecture for building production applications on JavaScript, designed for AI-assisted development.

It provides the design, types, interfaces, and tests for common application concerns. The spec constrains AI into producing good code. Without it, AI generates whatever compiles. With it, AI generates code that fits a well-thought-out architecture.

Every new project starts the same way: pick a framework, wire up a database, set up auth, add logging, configure tracing, figure out how these five great libraries actually work together. saytan eliminates that. You get a production-grade structure with the right tools already connected. Point your AI at it and start building.

## Principles

**Opinionated. Fully.** saytan picks tools and commits to them — all the way down to the infrastructure. TanStack Start. Drizzle. Effect-TS. OpenTelemetry. SST for deployment. Cloudflare for edge and real-time. PostgreSQL for data. No plugin systems for swapping ORMs. No adapter layers for alternative routers. No "bring your own cloud." The opinions come from real production use, not committee design.

**AI-native.** Not "built with AI" — designed to be consumed by AI. The DESIGN.md explains intent. The types constrain the solution. The tests verify correctness. An AI with these three things produces production-grade code. Without them, it produces slop.

**Standalone packages.** Every package works on its own. Copy the db package into any project — it doesn't need the rest of saytan. If someone likes one piece, they use one piece.

**Production-first.** Nothing ships until it works in a real app. The author uses saytan in production. Features are driven by real needs, not hypothetical use cases.

**Don't reinvent.** If a great library exists, use it. saytan adds value at the application layer — the glue, the defaults, the models, the config — not at the runtime or protocol level.

**Built for one person, generalized when it makes sense.** Everything is built for the author's own needs first. If a piece becomes reusable — great, extract it into a package. But nothing gets built "just in case" someone else might want it.

## Distribution

Like shadcn. The code lives in this repo. Users copy what they need into their project — manually or via the CLI (`bunx @saytan/cli add db`). The code becomes theirs. No runtime dependency on saytan. Only `@saytan/cli` is published to npm.

Dependencies are the user's responsibility. Each package README.md lists exactly what to install.

### Monorepo usage (recommended)

Copy the package into your monorepo (e.g., `packages/db/`) with its own `package.json` and `tsconfig.json`. This is how the author uses saytan and the recommended setup for complex projects.

### Single repo usage

Copy the `src/` files into your app (e.g., `src/lib/db/`). No `package.json` needed — these are just source files alongside your app code. Since saytan is built on TanStack Start, the base directory structure is provided by the framework. Only add `package.json` files if you're using a monorepo.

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
| Stripe | Payments |
| SolidJS / React | UI (user's choice, TanStack abstracts this) |

### Infrastructure opinions

- **PostgreSQL only.** No MongoDB, no MySQL, no SQLite in production. If you need another database, write your own adapter — saytan won't help you there unless the author personally needs it.
- **SST for deployment.** Leverages the best of every cloud platform without vendor lock-in gymnastics.
- **Cloudflare for edge/real-time.** Durable Objects for collaboration, Workers for edge logic, app protection for security. Use the platform's strengths directly instead of abstracting them away.

---

# Development Methodology

## Design-first, implement last

saytan is built top-down. We don't write code and figure out the design later. We design first, at every level.

### Package maturity stages

A package progresses through these stages. It is **usable at every stage.**

**Stage 1: DESIGN.md**
The minimum viable deliverable. Describes purpose, architecture, API surface, and implementation approach. A developer or AI can read this alone and build a working implementation from it. A package with only a well-written DESIGN.md is already consumable.

**Stage 1b: README.md**
User-facing documentation. What it does, what dependencies to install, where to put the files in your project, how to use it. This is what a human or AI reads first.

**Stage 2: Types and interfaces**
The spec in code. Function signatures with full docstrings, Effect service definitions, typed errors. Bodies are `throw new Error("not implemented")`. The types constrain what any implementation (human or AI) can do.

**Stage 3: Tests**
Written against the types, before implementation. These are the acceptance criteria. When the tests pass, the implementation is correct.

**Stage 4: Implementation**
Fills in the function bodies. This is where AI does the heavy lifting, guided by the DESIGN.md, constrained by the types, verified by the tests.

### Why this works

The hard part of software is design, not code. AI is good at writing code. AI is bad at making architectural decisions. saytan provides the decisions. AI provides the code. Each does what it's good at.

### What this looks like in practice

Each package contains a `DESIGN.md` that describes:
- Purpose and scope
- Public API surface (exports)
- Dependencies on other packages
- External library dependencies and why they were chosen
- Implementation approach (how the wrapping/integration works)

Source files are created with full type signatures and documentation before implementation:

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

That's not incomplete code. That's a design artifact. An AI reading this function, its types, the DESIGN.md, and the test file can write the body in seconds.

---

# v1 Scope

v1 is about getting the glue layers right. Effect-TS wrappers around the core tools with proper error handling, resource management, and concurrency.

## v1 packages (implementation priority)

### `@saytan/core`
- Foundation layer, no `@saytan/*` dependencies
- Configuration management
- Base error types
- Shared Effect utilities

### `@saytan/db`
- Effect wrapper around Drizzle + PostgreSQL
- Connection pooling as an Effect resource
- Typed errors for database operations
- Transaction support

### `@saytan/telemetry`
- Effect wrapper around OpenTelemetry
- Structured logging
- Request/response tracing
- Database query tracing

## All packages (design phase)

All 13 packages exist in the monorepo with DESIGN.md files. Implementation priority is driven by what the author needs first for production use.
