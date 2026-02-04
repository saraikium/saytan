# @saytan/infra

SST-based deployment infrastructure definitions and helpers.

## Purpose

Pre-built SST components for deploying saytan applications. Database provisioning, Cloudflare Workers configuration, R2 buckets, queue setup — all the infrastructure a saytan app needs, defined as SST constructs. Leverage the best of every cloud platform through SST without managing raw cloud APIs.

## Key Exports

```typescript
// SST components
export function SaytanApp(config: AppConfig): SSTConfig
export function Database(config: DatabaseDeployConfig): PostgresConstruct
export function Storage(config: StorageDeployConfig): R2Construct
export function Queue(config: QueueDeployConfig): QueueConstruct
export function Worker(config: WorkerDeployConfig): CloudflareWorkerConstruct

// Environment helpers
export function getConnectionString(): string
export function getStorageBinding(): R2Bucket
```

## Dependencies

- **@saytan/*:** core
- **External:** effect, sst

## Status

Not yet implemented. Design phase. Deferred to v2 — get the libraries right first.
