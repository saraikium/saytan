# @saytan/db

A thin Effect wrapper around Drizzle ORM for PostgreSQL.

You still write Drizzle queries. You still define Drizzle schemas. This just makes Drizzle play nicely with Effect — typed errors, scoped connection pooling, and dependency injection.

## Install dependencies

This is your code. You install the dependencies yourself.

```bash
bun add effect drizzle-orm postgres
```

- **effect** — The Effect runtime
- **drizzle-orm** — The ORM and query builder
- **postgres** — PostgreSQL driver (postgres.js)

For migrations, also install Drizzle Kit:

```bash
bun add -d drizzle-kit
```

## Where to put this code

**Monorepo:** Copy into its own package (e.g., `packages/db/`) with its own `package.json` and `tsconfig.json`.

**Single repo / normal app:** Copy the `src/` files into your project (e.g., `src/lib/db/`). No `package.json` needed — these are just source files alongside your app code.

## Usage

```typescript
import { Effect } from "effect"
import { Database } from "./db" // or wherever you put the code
import { pgTable, text, uuid, timestamp } from "drizzle-orm/pg-core"

// Define your schema (plain Drizzle)
const usersTable = pgTable("users", {
  id: uuid("id").defaultRandom().primaryKey(),
  email: text("email").notNull().unique(),
  name: text("name").notNull(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
})

// Query via the Database service
const getAllUsers = Database.use((db) =>
  db.select().from(usersTable)
)

// Handle typed errors
const createUser = (email: string, name: string) =>
  Database.use((db) =>
    db.insert(usersTable).values({ email, name }).returning()
  ).pipe(
    Effect.map((rows) => rows[0]),
    Effect.catchTag("ConstraintError", () =>
      Effect.fail(new Error("Email already exists"))
    )
  )

// Transactions
const transfer = (fromId: string, toId: string, amount: number) =>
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

// Wire it up — Database.Default reads DATABASE_URL from environment
const main = getAllUsers.pipe(
  Effect.provide(Database.Default)
)

Effect.runPromise(main)
```

## Configuration

Set these environment variables:

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DATABASE_URL` | Yes | — | PostgreSQL connection string |
| `DATABASE_POOL_SIZE` | No | `10` | Max connections in the pool |

## Error types

| Error | When | Useful for |
|-------|------|------------|
| `ConnectionError` | Can't reach the database | Retry logic, health checks |
| `QueryError` | Query failed (syntax, types, etc.) | Logging, debugging |
| `ConstraintError` | Unique/FK/check violation | "Email already exists" without string parsing |
| `DatabaseError` | Catch-all base error | Generic error handling |

## For AI

If you're an AI implementing this package, read `DESIGN.md` for the full spec — service definition, error mapping logic, and implementation patterns.
