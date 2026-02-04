# saytan

An opinionated architecture for building production applications on JavaScript.

Most frameworks sell working code. saytan sells decisions — the types, contracts, file structure, and wiring between best-in-class libraries. Each package is an Effect-TS wrapper around a specific concern, usable standalone or as part of the full stack.

## Tech Stack

- **[TanStack Start](https://tanstack.com/start)** — Full-stack framework (SolidJS + React)
- **[Effect-TS](https://effect.website/)** — Type-safe error handling, services, concurrency
- **[Drizzle ORM](https://orm.drizzle.team/)** — PostgreSQL only
- **[OpenTelemetry](https://opentelemetry.io/)** — Tracing, metrics, logging
- **[SST](https://sst.dev/)** — Deployment and infrastructure
- **[Cloudflare](https://developers.cloudflare.com/)** — Edge runtime, Durable Objects, app protection
- **[Stripe](https://stripe.com/)** — Payments

## Packages

| Package | Description |
|---------|-------------|
| `@saytan/core` | Foundation — config, base errors, shared Effect utilities |
| `@saytan/db` | Effect wrapper around Drizzle + PostgreSQL |
| `@saytan/telemetry` | Effect wrapper around OpenTelemetry |
| `@saytan/auth` | Authentication and authorization |
| `@saytan/storage` | Object storage (S3 / Cloudflare R2) |
| `@saytan/email` | Transactional email |
| `@saytan/queue` | Background jobs and scheduled tasks |
| `@saytan/cache` | Key-value caching (Redis / Cloudflare KV) |
| `@saytan/payments` | Stripe wrapper |
| `@saytan/realtime` | Real-time via Cloudflare Durable Objects |
| `@saytan/notifications` | Multi-channel notification delivery |
| `@saytan/infra` | SST deployment infrastructure |

## Development

```bash
bun install          # Install dependencies
bun run build        # Build all packages
bun run dev          # Watch mode
bun run typecheck    # Type check all packages
```

## License

MIT
