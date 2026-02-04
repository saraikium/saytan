# @saytan/payments

Effect wrapper around Stripe for payments, subscriptions, and webhooks.

## Purpose

Stripe operations as Effect services with typed errors. Subscription lifecycle, one-time charges, webhook handling with signature verification, and customer management. No payment provider abstraction — this is Stripe, period.

## Key Exports

```typescript
// Payments service (Effect Layer)
export class PaymentsService extends Context.Tag("PaymentsService")<PaymentsService, { ... }> {}
export function PaymentsLive(config: PaymentsConfig): Layer<PaymentsService>

// Customer management
export function createCustomer(params: CustomerParams): Effect<Customer, PaymentError, PaymentsService>
export function getCustomer(id: string): Effect<Customer, PaymentError | NotFoundError, PaymentsService>

// Subscriptions
export function createSubscription(params: SubscriptionParams): Effect<Subscription, PaymentError, PaymentsService>
export function cancelSubscription(id: string): Effect<Subscription, PaymentError, PaymentsService>

// Webhooks
export function verifyWebhook(request: Request, secret: string): Effect<StripeEvent, WebhookError, PaymentsService>
export function handleWebhook(event: StripeEvent, handlers: WebhookHandlers): Effect<void, PaymentError, PaymentsService>

// Typed errors
export class PaymentError extends Data.TaggedError("PaymentError") { ... }
export class WebhookError extends Data.TaggedError("WebhookError") { ... }
```

## Dependencies

- **@saytan/*:** core
- **External:** effect, stripe

## Status

Not yet implemented. Design phase.
