# @saytan/email

Transactional email as an Effect service.

## Purpose

Send emails with typed errors and delivery tracking. Templating, batching, and provider abstraction — but opinionated about the provider (likely Resend or SES, TBD).

## Key Exports

```typescript
// Email service (Effect Layer)
export class EmailService extends Context.Tag("EmailService")<EmailService, { ... }> {}
export function EmailLive(config: EmailConfig): Layer<EmailService>

// Sending
export function send(email: EmailMessage): Effect<SendResult, EmailError, EmailService>
export function sendBatch(emails: EmailMessage[]): Effect<SendResult[], EmailError, EmailService>

// Types
export interface EmailMessage {
  to: string | string[];
  subject: string;
  html?: string;
  text?: string;
  from?: string;
  replyTo?: string;
}

// Typed errors
export class EmailError extends Data.TaggedError("EmailError") { ... }
export class DeliveryError extends Data.TaggedError("DeliveryError") { ... }
```

## Dependencies

- **@saytan/*:** core
- **External:** effect, email provider SDK TBD

## Status

Not yet implemented. Design phase. Email provider not yet chosen.
