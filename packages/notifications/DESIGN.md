# @saytan/notifications

Multi-channel notification delivery as an Effect service.

## Purpose

Unified notification API that routes to the right channel — email, push, in-app, SMS. Define a notification once, deliver it everywhere the user has opted in. Composes with `@saytan/email` for email delivery and `@saytan/realtime` for in-app notifications.

## Key Exports

```typescript
// Notification service (Effect Layer)
export class NotificationService extends Context.Tag("NotificationService")<NotificationService, { ... }> {}
export function NotificationLive(config: NotificationConfig): Layer<NotificationService>

// Define notifications
export function defineNotification<P>(options: {
  name: string;
  schema: Schema<P>;
  channels: NotificationChannel[];
  templates: { [channel in NotificationChannel]?: (payload: P) => ChannelMessage };
}): NotificationDefinition<P>

// Send
export function notify<P>(notification: NotificationDefinition<P>, userId: string, payload: P): Effect<NotifyResult, NotificationError, NotificationService>

// Channels
export type NotificationChannel = "email" | "push" | "in_app" | "sms"

// Typed errors
export class NotificationError extends Data.TaggedError("NotificationError") { ... }
```

## Dependencies

- **@saytan/*:** core (required), email (optional), realtime (optional)
- **External:** effect

## Status

Not yet implemented. Design phase.
