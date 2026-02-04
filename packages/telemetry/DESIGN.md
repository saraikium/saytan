# @saytan/telemetry

Effect wrapper around OpenTelemetry for tracing, metrics, and structured logging.

## Purpose

Provides observability as Effect services. Tracing spans compose naturally with Effect's fiber model, structured logging feeds into OpenTelemetry exporters, and everything works with zero configuration for common setups (TanStack Start request tracing, Drizzle query tracing).

## Wraps

- **OpenTelemetry SDK** — Tracing, metrics, and log pipelines
- **OpenTelemetry API** — Span creation, context propagation

## Key Exports

```typescript
// Telemetry service (Effect Layer)
export class TelemetryService extends Context.Tag("TelemetryService")<TelemetryService, { ... }> {}
export function TelemetryLive(config?: TelemetryConfig): Layer<TelemetryService>

// Tracing
export function withSpan<A, E, R>(name: string, effect: Effect<A, E, R>): Effect<A, E, R | TelemetryService>
export function addSpanAttribute(key: string, value: string | number | boolean): Effect<void, never, TelemetryService>

// Structured logging
export function log(level: LogLevel, message: string, attributes?: Record<string, unknown>): Effect<void, never, TelemetryService>
```

## Dependencies

- **@saytan/*:** core
- **External:** effect, @opentelemetry/api, @opentelemetry/sdk-node

## Status

Not yet implemented. Design phase.
