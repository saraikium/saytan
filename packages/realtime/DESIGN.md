# @saytan/realtime

Real-time collaboration and WebSocket communication via Cloudflare Durable Objects.

## Purpose

Typed real-time messaging, room management, and shared state via Cloudflare Durable Objects. Not a generic WebSocket wrapper — this is built specifically for Durable Objects' actor model. Ideal for collaborative tools, live cursors, presence, and synchronized state.

## Key Exports

```typescript
// Realtime service (Effect Layer)
export class RealtimeService extends Context.Tag("RealtimeService")<RealtimeService, { ... }> {}
export function RealtimeLive(config: RealtimeConfig): Layer<RealtimeService>

// Room management
export function createRoom<S>(name: string, initialState: S): Effect<Room<S>, RealtimeError, RealtimeService>
export function joinRoom<S>(name: string): Effect<RoomConnection<S>, RealtimeError, RealtimeService>

// Messaging
export function broadcast<M>(room: Room<any>, message: M): Effect<void, RealtimeError, RealtimeService>
export function send<M>(connection: RoomConnection<any>, message: M): Effect<void, RealtimeError, RealtimeService>

// Typed errors
export class RealtimeError extends Data.TaggedError("RealtimeError") { ... }
export class ConnectionClosedError extends Data.TaggedError("ConnectionClosedError") { ... }
```

## Dependencies

- **@saytan/*:** core
- **External:** effect, @cloudflare/workers-types

## Status

Not yet implemented. Design phase.
