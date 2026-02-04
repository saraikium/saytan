# @saytan/queue

Background jobs, long-running tasks, and scheduled work as an Effect service.

## Purpose

Enqueue jobs, process them with retries, and schedule recurring work. Typed job definitions with Effect Schema validation. Covers both background jobs and cron-style scheduled tasks.

Queue backend TBD — likely Cloudflare Queues or BullMQ depending on deployment target.

## Key Exports

```typescript
// Queue service (Effect Layer)
export class QueueService extends Context.Tag("QueueService")<QueueService, { ... }> {}
export function QueueLive(config: QueueConfig): Layer<QueueService>

// Job definition
export function defineJob<P, R>(options: {
  name: string;
  schema: Schema<P>;
  handler: (payload: P) => Effect<R, JobError, any>;
  retries?: number;
  timeout?: Duration;
}): JobDefinition<P, R>

// Enqueue and schedule
export function enqueue<P>(job: JobDefinition<P, any>, payload: P): Effect<JobId, QueueError, QueueService>
export function schedule(job: JobDefinition<any, any>, cron: string): Effect<ScheduleId, QueueError, QueueService>

// Typed errors
export class QueueError extends Data.TaggedError("QueueError") { ... }
export class JobError extends Data.TaggedError("JobError") { ... }
```

## Dependencies

- **@saytan/*:** core
- **External:** effect, queue backend TBD

## Status

Not yet implemented. Design phase. Queue backend not yet chosen.
