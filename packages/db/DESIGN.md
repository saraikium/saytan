# @saytan/db

A thin Effect wrapper around Drizzle ORM for PostgreSQL.

## Why this exists

Drizzle is great. It gives you type-safe SQL, a clean query builder, and schema definitions. But it's Promise-based. When you use Effect for the rest of your app — error handling, dependency injection, resource management — Drizzle becomes the odd one out. You end up with `Effect.tryPromise` calls everywhere, ad-hoc error handling, and no clean way to manage the database connection lifecycle.

This package solves that by wrapping Drizzle in Effect idioms:

- The database connection pool is an **Effect scoped resource** — acquired when your app starts, released when it shuts down, guaranteed to clean up even on crashes.
- Queries return **`Effect<T, DatabaseError>`** instead of `Promise<T>` — errors are typed, composable, and show up in traces.
- The database is an **Effect service** — injected via the dependency system, not imported as a global. Testing is trivial (swap the real DB for a test one).

This is a thin wrapper. You still write Drizzle queries. You still define Drizzle schemas. This package just makes Drizzle play nicely with Effect.

## The pattern: wrapping external libraries in Effect

This package follows the Effect team's recommended pattern for wrapping third-party libraries (as demonstrated in the Effect Days workshops). The core idea:

1. Define a service using `Effect.Service` — combines the tag and default implementation in one class.
2. Expose a generic `use` function that gives callers access to the raw client but wraps the result in Effect with typed errors.
3. Use `Effect.fn` for named functions so they show up in traces and stack traces.
4. Use `Schema.TaggedError` for errors so they get encoding/decoding for free.
5. Return `as const` to preserve exact types.

### How `Effect.Service` works

`Effect.Service` replaces the older `Context.Tag` + manual `Layer` pattern. It combines the service tag, default implementation, and layer in one class declaration.

```typescript
class MyService extends Effect.Service<MyService>()("MyService", {
  // Implementation strategy: one of succeed | sync | effect | scoped
  effect: Effect.gen(function*() {
    // Build and return the service implementation
    return { /* methods */ } as const
  })
}) {}
```

This gives you:
- `MyService` — the service tag (use `yield* MyService` to access it in an Effect)
- `MyService.Default` — an auto-generated `Layer` that uses the implementation above
- With `accessors: true`, static methods that delegate to the service (e.g., `MyService.use(...)`)

The four implementation strategies:

| Strategy | Use case |
|----------|----------|
| `succeed` | Static, already-constructed value |
| `sync` | Lazy synchronous construction |
| `effect` | Async construction, needs other services |
| `scoped` | Has lifecycle (acquire/release) — **this is what we use for database connections** |

### The `use` pattern

The key insight from the Effect team's OpenAI wrapper: expose a generic `use` function that gives callers the raw client and wraps the promise.

```typescript
const use = Effect.fn("OpenAi.use")(<A>(
  f: (client: OpenAI, signal: AbortSignal) => Promise<A>
): Effect.Effect<A, OpenAiError> =>
  Effect.tryPromise({
    try: (signal) => f(client, signal),
    catch: (cause) => new OpenAiError({ cause })
  })
)
```

This pattern means:
- Callers get full access to the underlying library's API
- Every call is automatically wrapped in Effect with typed errors
- Every call gets the abort signal for cancellation support
- `Effect.fn` names the function for tracing

We apply this same pattern to Drizzle.

## Service definition

```typescript
import { Config, Effect, Schema } from "effect"
import { drizzle } from "drizzle-orm/postgres-js"
import type { PostgresJsDatabase } from "drizzle-orm/postgres-js"
import postgres from "postgres"

export class Database extends Effect.Service<Database>()("@saytan/Database", {
  scoped: Effect.gen(function*() {
    const connectionString = yield* Config.string("DATABASE_URL")
    const poolSize = yield* Config.number("DATABASE_POOL_SIZE").pipe(
      Config.withDefault(10)
    )

    // Acquire the postgres.js connection pool.
    // Effect.acquireRelease guarantees sql.end() is called on shutdown,
    // even if the app crashes or the fiber is interrupted.
    const sql = yield* Effect.acquireRelease(
      Effect.sync(() =>
        postgres(connectionString, {
          max: poolSize,
          idle_timeout: 20,
          connect_timeout: 10,
        })
      ),
      (sql) => Effect.promise(() => sql.end())
    )

    // Create the Drizzle instance from the connection pool.
    const client = drizzle(sql)

    // Generic query wrapper. Gives callers the raw Drizzle instance,
    // wraps the result in Effect with typed errors and abort signal support.
    const use = Effect.fn("Database.use")(<A>(
      f: (db: PostgresJsDatabase) => Promise<A>
    ): Effect.Effect<A, DatabaseError> =>
      Effect.tryPromise({
        try: () => f(client),
        catch: (cause) => mapDatabaseError(cause),
      })
    )

    // Transaction wrapper. Same as `use` but inside a Drizzle transaction.
    const transaction = Effect.fn("Database.transaction")(<A>(
      f: (tx: Parameters<Parameters<PostgresJsDatabase["transaction"]>[0]>[0]) => Promise<A>
    ): Effect.Effect<A, DatabaseError> =>
      Effect.tryPromise({
        try: () => client.transaction(f),
        catch: (cause) => mapDatabaseError(cause),
      })
    )

    return { client, use, transaction } as const
  })
}) {}
```

### Why `scoped` instead of `effect`

The database connection pool has a lifecycle — it's created on startup and must be closed on shutdown. `scoped` tells Effect to manage this lifecycle. When the scope closes (app shutdown, test teardown, etc.), `Effect.acquireRelease` guarantees `sql.end()` runs. This prevents connection leaks.

### Why config comes from `Config` instead of function arguments

The OpenAI example reads config via `Config.redacted("OPENAI_API_KEY")`. We do the same. `Config.string("DATABASE_URL")` reads from environment variables by default. This means:
- Config is resolved at layer construction time, not import time
- Config can be overridden in tests without touching environment variables
- Sensitive values can use `Config.redacted` to prevent accidental logging

Users who want to pass config explicitly can override the default layer:

```typescript
const MyDatabaseLayer = Layer.scoped(
  Database,
  Effect.gen(function*() {
    // Custom config, not from environment
    const sql = yield* Effect.acquireRelease(
      Effect.sync(() => postgres("postgres://custom:5432/mydb")),
      (sql) => Effect.promise(() => sql.end())
    )
    const client = drizzle(sql)
    // ... same use/transaction definitions
    return { client, use, transaction } as const
  })
)
```

## Error types

```typescript
export class DatabaseError extends Schema.TaggedError<DatabaseError>()(
  "DatabaseError",
  {
    message: Schema.String,
    cause: Schema.Defect,
  }
) {}

export class ConnectionError extends Schema.TaggedError<ConnectionError>()(
  "ConnectionError",
  {
    message: Schema.String,
    cause: Schema.Defect,
  }
) {}

export class QueryError extends Schema.TaggedError<QueryError>()(
  "QueryError",
  {
    message: Schema.String,
    cause: Schema.Defect,
  }
) {}

export class ConstraintError extends Schema.TaggedError<ConstraintError>()(
  "ConstraintError",
  {
    message: Schema.String,
    constraint: Schema.String,
    cause: Schema.Defect,
  }
) {}
```

### Why `Schema.TaggedError` instead of `Data.TaggedError`

`Schema.TaggedError` gives you everything `Data.TaggedError` does plus:
- Automatic encoding/decoding (serialize errors across network boundaries)
- Schema validation on error construction
- Works with Effect's schema ecosystem

### Error mapping

PostgreSQL errors have a `code` field (see https://www.postgresql.org/docs/current/errcodes-appendix.html). The `mapDatabaseError` function inspects the error and returns the right type:

```typescript
const mapDatabaseError = (error: unknown): DatabaseError => {
  // postgres.js errors have a `code` property from PostgreSQL
  if (error && typeof error === "object" && "code" in error) {
    const pgError = error as { code: string; constraint_name?: string; message?: string }

    // Connection errors: class 08
    if (pgError.code.startsWith("08")) {
      return new ConnectionError({
        message: pgError.message ?? "Connection failed",
        cause: error,
      })
    }

    // Constraint violations: class 23
    if (pgError.code.startsWith("23")) {
      return new ConstraintError({
        message: pgError.message ?? "Constraint violation",
        constraint: pgError.constraint_name ?? "unknown",
        cause: error,
      })
    }

    // Everything else is a query error
    return new QueryError({
      message: pgError.message ?? "Query failed",
      cause: error,
    })
  }

  // Non-Postgres errors (shouldn't happen, but be safe)
  return new DatabaseError({
    message: String(error),
    cause: error,
  })
}
```

This mapping is the core value of the error layer. Application code becomes:

```typescript
const createUser = (email: string) =>
  Database.use((db) =>
    db.insert(usersTable).values({ email }).returning()
  ).pipe(
    Effect.catchTag("ConstraintError", (e) =>
      Effect.fail(new EmailAlreadyExistsError({ email }))
    )
  )
```

No string parsing. No try-catch. Just tagged errors and pattern matching.

## PostgreSQL driver

**Choice: `postgres` (postgres.js)**

- Modern, actively maintained, built for TypeScript
- Built-in connection pooling (no separate pool library needed)
- Works in Node.js, Bun, and Deno
- Works with serverless (Neon, Supabase) via their connection poolers
- Drizzle has first-class support for it (`drizzle-orm/postgres-js`)
- Lightweight — no native bindings, pure JavaScript

The driver is an implementation detail. Users interact with Drizzle's query builder, not the driver directly.

## Exports

### From `src/index.ts`

```typescript
// The service (use `yield* Database` to access, `Database.Default` for the layer)
export { Database } from "./service"

// Error types
export {
  DatabaseError,
  ConnectionError,
  QueryError,
  ConstraintError,
} from "./errors"

// Error mapping utility (exposed for custom layer implementations)
export { mapDatabaseError } from "./mapping"
```

### What is NOT exported

- The postgres.js driver — internal detail
- Drizzle itself — users install Drizzle directly for schemas and queries
- Migration utilities — Drizzle Kit handles that
- Config types — `Config.string("DATABASE_URL")` is self-documenting

## File structure

The source files that make up this package:

```
src/
├── index.ts        # Public exports
├── service.ts      # Database service definition (Effect.Service)
├── errors.ts       # DatabaseError, ConnectionError, QueryError, ConstraintError
└── mapping.ts      # mapDatabaseError — maps Postgres error codes to typed errors
```

Four source files. Each has one job. Config is handled by Effect's `Config` module, so no separate config file.

In a **monorepo**, these live inside a package directory (e.g., `packages/db/src/`) with their own `package.json` and `tsconfig.json`. In a **single repo**, they go wherever your app keeps shared code (e.g., `src/lib/db/`).

## Dependencies

Users install these themselves — this is copied source code, not an npm package:

```bash
bun add effect drizzle-orm postgres
```

- **`effect`** — The Effect runtime.
- **`drizzle-orm`** — The ORM. This package wraps it but doesn't re-export it. Users need Drizzle in their own project to define schemas and write queries.
- **`postgres`** — The PostgreSQL driver (postgres.js). Used internally to create connections.

## What this package does NOT do

- **Schema definition** — That's Drizzle. Define tables with `pgTable`, relations with `relations`.
- **Migrations** — That's Drizzle Kit. Run `drizzle-kit generate` and `drizzle-kit migrate`.
- **Query building** — That's Drizzle's query builder. This package just runs those queries through Effect.
- **Connection string management** — That's your deployment config. Set `DATABASE_URL` in your environment.

## Example: full usage

```typescript
import { Effect } from "effect"
import { Database } from "@saytan/db"
import { pgTable, text, uuid, timestamp } from "drizzle-orm/pg-core"

// 1. Define your schema (plain Drizzle — nothing from @saytan/db)
const usersTable = pgTable("users", {
  id: uuid("id").defaultRandom().primaryKey(),
  email: text("email").notNull().unique(),
  name: text("name").notNull(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
})

// 2. Write queries using the Database service
const getAllUsers = Database.use((db) =>
  db.select().from(usersTable)
)

const createUser = (email: string, name: string) =>
  Database.use((db) =>
    db.insert(usersTable).values({ email, name }).returning()
  ).pipe(
    Effect.map((rows) => rows[0]),
    Effect.catchTag("ConstraintError", () =>
      Effect.fail(new Error("Email already exists"))
    )
  )

const transferCredits = (fromId: string, toId: string, amount: number) =>
  Database.transaction((tx) =>
    tx.update(accountsTable)
      .set({ credits: sql`credits - ${amount}` })
      .where(eq(accountsTable.userId, fromId))
      .then(() =>
        tx.update(accountsTable)
          .set({ credits: sql`credits + ${amount}` })
          .where(eq(accountsTable.userId, toId))
      )
  )

// 3. Wire it up — Database.Default reads DATABASE_URL from environment
const main = Effect.gen(function*() {
  const users = yield* getAllUsers
  console.log(users)
}).pipe(
  Effect.provide(Database.Default)
)

Effect.runPromise(main)
```

## Status

Design phase. This document is the spec. Next steps:

1. Read and understand this design
2. Create source files with type signatures and stubs
3. Write tests against the types
4. Implement (fill in function bodies)
