# @saytan/cache

Caching layer as an Effect service.

## Purpose

Key-value caching with typed serialization, TTL management, and cache invalidation patterns. Backed by Redis or Cloudflare KV depending on deployment target.

## Key Exports

```typescript
// Cache service (Effect Layer)
export class CacheService extends Context.Tag("CacheService")<CacheService, { ... }> {}
export function CacheLive(config: CacheConfig): Layer<CacheService>

// Operations
export function get<T>(key: string, schema: Schema<T>): Effect<T | null, CacheError, CacheService>
export function set<T>(key: string, value: T, options?: { ttl?: Duration }): Effect<void, CacheError, CacheService>
export function invalidate(key: string): Effect<void, CacheError, CacheService>
export function invalidatePattern(pattern: string): Effect<void, CacheError, CacheService>

// Cache-aside helper
export function cached<T, E, R>(
  key: string,
  schema: Schema<T>,
  fetch: Effect<T, E, R>,
  options?: { ttl?: Duration }
): Effect<T, E | CacheError, R | CacheService>

// Typed errors
export class CacheError extends Data.TaggedError("CacheError") { ... }
```

## Dependencies

- **@saytan/*:** core
- **External:** effect, cache backend TBD (Redis client or Cloudflare KV bindings)

## Status

Not yet implemented. Design phase. Cache backend not yet chosen.
