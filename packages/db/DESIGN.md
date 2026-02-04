# @saytan/db

Effect wrapper around Drizzle ORM for PostgreSQL.

## Purpose

Makes Drizzle a first-class Effect citizen. Connection pooling managed as an Effect resource, queries return typed errors instead of throwing, transactions compose with Effect's concurrency model.

PostgreSQL only. No other databases supported.

## Wraps

- **Drizzle ORM** — Query builder and schema definition
- **PostgreSQL driver** — Connection management and pooling

## Key Exports

```typescript
// Database service (Effect Layer)
export class DatabaseService extends Context.Tag("DatabaseService")<DatabaseService, { ... }> {}
export function DatabaseLive(config: DatabaseConfig): Layer<DatabaseService>

// Typed errors
export class DatabaseError extends Data.TaggedError("DatabaseError") { ... }
export class ConnectionError extends Data.TaggedError("ConnectionError") { ... }
export class QueryError extends Data.TaggedError("QueryError") { ... }

// Query helpers
export function query<T>(fn: (db: DrizzleInstance) => Promise<T>): Effect<T, QueryError, DatabaseService>
export function transaction<T>(fn: (tx: DrizzleTransaction) => Promise<T>): Effect<T, QueryError, DatabaseService>
```

## Dependencies

- **@saytan/*:** core
- **External:** effect, drizzle-orm, postgres (pg driver)

## Status

Not yet implemented. Design phase.
