# @saytan/auth

Authentication and authorization as an Effect service.

## Purpose

Provides session management, token handling, and auth provider integrations wrapped in Effect. Typed errors for auth failures, middleware for TanStack Start routes, and composable permission checks.

Specific auth library (lucia, better-auth, or custom) TBD — will be decided when this package moves to implementation.

## Key Exports

```typescript
// Auth service (Effect Layer)
export class AuthService extends Context.Tag("AuthService")<AuthService, { ... }> {}
export function AuthLive(config: AuthConfig): Layer<AuthService>

// Session management
export function getSession(request: Request): Effect<Session | null, AuthError, AuthService>
export function createSession(userId: string): Effect<Session, AuthError, AuthService>
export function invalidateSession(sessionId: string): Effect<void, AuthError, AuthService>

// Typed errors
export class AuthError extends Data.TaggedError("AuthError") { ... }
export class UnauthorizedError extends Data.TaggedError("UnauthorizedError") { ... }
export class ForbiddenError extends Data.TaggedError("ForbiddenError") { ... }
```

## Dependencies

- **@saytan/*:** core
- **External:** effect, auth library TBD

## Status

Not yet implemented. Design phase. Auth library not yet chosen.
