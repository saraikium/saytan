# saytan

An opinionated architecture for building production applications on JavaScript, designed for AI-assisted development.

Each package provides the design, types, and interfaces for a specific concern. Point your AI at it, fill in the blanks, or use the implementations we've already written. Copy what you need — the code is yours.

## How to use

Browse the packages below. Pick what you need. Copy the code into your project.

**Monorepo:** Copy the package directory (e.g., `packages/db/`) into your monorepo with its own `package.json`.

**Single repo:** Copy the `src/` files into your app (e.g., `src/lib/db/`). No `package.json` needed.

Dependencies are yours to install — each package README.md tells you exactly what to add.

## Tech Stack

- **[TanStack Start](https://tanstack.com/start)** — Full-stack framework (SolidJS + React)
- **[Effect-TS](https://effect.website/)** — Type-safe error handling, services, concurrency
- **[Drizzle ORM](https://orm.drizzle.team/)** — PostgreSQL only
- **[OpenTelemetry](https://opentelemetry.io/)** — Tracing, metrics, logging
- **[SST](https://sst.dev/)** — Deployment and infrastructure
- **[Cloudflare](https://developers.cloudflare.com/)** — Edge runtime, Durable Objects, app protection
- **[Stripe](https://stripe.com/)** — Payments

## Packages

| Package | Description | README | Design |
|---------|-------------|--------|--------|
| `core` | Foundation — config, base errors, shared Effect utilities | — | [DESIGN.md](packages/core/DESIGN.md) |
| `db` | Effect wrapper around Drizzle + PostgreSQL | [README.md](packages/db/README.md) | [DESIGN.md](packages/db/DESIGN.md) |
| `telemetry` | Effect wrapper around OpenTelemetry | — | [DESIGN.md](packages/telemetry/DESIGN.md) |
| `auth` | Authentication and authorization | — | [DESIGN.md](packages/auth/DESIGN.md) |
| `storage` | Object storage (S3 / Cloudflare R2) | — | [DESIGN.md](packages/storage/DESIGN.md) |
| `email` | Transactional email | — | [DESIGN.md](packages/email/DESIGN.md) |
| `queue` | Background jobs and scheduled tasks | — | [DESIGN.md](packages/queue/DESIGN.md) |
| `cache` | Key-value caching (Redis / Cloudflare KV) | — | [DESIGN.md](packages/cache/DESIGN.md) |
| `payments` | Stripe wrapper | — | [DESIGN.md](packages/payments/DESIGN.md) |
| `realtime` | Real-time via Cloudflare Durable Objects | — | [DESIGN.md](packages/realtime/DESIGN.md) |
| `notifications` | Multi-channel notification delivery | — | [DESIGN.md](packages/notifications/DESIGN.md) |
| `infra` | SST deployment infrastructure | — | [DESIGN.md](packages/infra/DESIGN.md) |

## For AI

See [llms.txt](llms.txt) for a machine-readable overview. Each package has a `DESIGN.md` with the full spec — read that to understand or implement the code.

## License

MIT
