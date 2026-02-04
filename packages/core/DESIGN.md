# @saytan/core

Foundation layer for the saytan framework. Every other `@saytan/*` package depends on this. This package depends on no other `@saytan/*` package.

## Purpose

Provides the shared primitives that all other packages need: configuration management, base error types, common Effect utilities, and shared patterns. If something is used by 3+ packages, it belongs here.

## Wraps

- **Effect-TS** — Re-exports and extends Effect patterns used across the framework.

## Key Exports

```typescript
// Configuration
export class SaytanConfig { ... }
export function defineConfig(config: SaytanConfigInput): SaytanConfig

// Base error types
export class SaytanError extends Data.TaggedError("SaytanError") { ... }
export class ConfigError extends Data.TaggedError("ConfigError") { ... }

// Common Effect utilities
export function withTimeout<A, E, R>(effect: Effect<A, E, R>, duration: Duration): Effect<A, E | TimeoutError, R>
```

## Dependencies

- **@saytan/*:** None (this is the foundation)
- **External:** effect

## Status

Not yet implemented. Design phase.
