# @saytan/storage

Effect wrapper around object storage (S3 / Cloudflare R2).

## Purpose

File uploads, downloads, and management as an Effect service. Presigned URLs, multipart uploads, and bucket operations with typed errors. Works with S3-compatible APIs — primarily targeting Cloudflare R2.

## Key Exports

```typescript
// Storage service (Effect Layer)
export class StorageService extends Context.Tag("StorageService")<StorageService, { ... }> {}
export function StorageLive(config: StorageConfig): Layer<StorageService>

// Operations
export function upload(key: string, body: ReadableStream, options?: UploadOptions): Effect<UploadResult, StorageError, StorageService>
export function download(key: string): Effect<ReadableStream, StorageError | NotFoundError, StorageService>
export function presignedUrl(key: string, expiresIn: Duration): Effect<string, StorageError, StorageService>
export function remove(key: string): Effect<void, StorageError, StorageService>

// Typed errors
export class StorageError extends Data.TaggedError("StorageError") { ... }
export class NotFoundError extends Data.TaggedError("NotFoundError") { ... }
```

## Dependencies

- **@saytan/*:** core
- **External:** effect, S3 client TBD (@aws-sdk/client-s3 or lighter alternative)

## Status

Not yet implemented. Design phase.
