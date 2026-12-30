# Media public contract

`@nuxt-layers/media` · contract version 1 · capability `Media` · status: **target contract, not implemented**

## 0. Status, authority and reading rules

This document is the public contract of the Media artefact. It derives from the [Media conceptual design](RESOURCES.md#governing-architecture) and the governing architecture. A consumer, a host, a test double and an implementation rely on this document alone: no private source, database table or provider detail is part of it.

| Subject | Status |
|---|---|
| Implementation | None. The repository holds no code, package manifest, migration or release |
| Every interface below | Target behaviour. "Must", "is" and "returns" state obligations of a conforming implementation |
| Storage-facing facet ([§13.6](#136-consumed-storage-facet)) | Published earlier as "target compatibility 1"; retained unchanged and included in contract version 1 |

Signatures are TypeScript. Field lists are exhaustive for this version: a producer sends no other field, and a consumer ignores fields added by a later compatible version. "Refused" means no intended change happened. "Unknown" means the effect is not established and must be looked up before any retry. Values named `*Ref`, cursors, grants and tokens are opaque: do not parse, build or compare them except for equality.

## 1. Purpose and boundary

Media makes supported files safe, accessible, reusable and accountable through their lifecycle. It owns media records and whether they may be used; [Storage](#13-provided-and-consumed-contracts) owns the bytes.

| Media owns | Media does not own |
|---|---|
| Asset identity, descriptive and accessibility metadata, rights and consent claims | Byte placement, integrity, physical removal and storage usage (Storage) |
| Revisions, renditions and their manifests | Principals, groups, memberships, authentication (Identity, Authentication) |
| Safety and disclosure state, enforcement | Grants, roles and permission decisions (Authorisation) |
| Allowance admission, upload and processing state | Commercial entitlement and charges (Subscription, Billing) |
| Reference admission (use reservations) and retirement | Threat detection (Content Security); reports, cases and appeals (Moderation) |
| Its own receipts, jobs, events and source evidence | Business references, publication, captions in context (the consuming artefact) |

Supported formats: JPEG, PNG, WebP, AVIF and HEIC (HEVC-coded HEIF) still images; PDF; UTF-8 plain text, CSV and Markdown. Excluded: video, audio, SVG, HTML, animated or multi-image files, office binaries, archives, other attachments, OCR, document editing, business-data ingestion, DRM and fetching remote addresses.

## 2. Installation and composition

The package is an optional Nuxt 4 layer over a framework-independent core. None of these entry points exists yet.

| Entry point | Exports | Runs in |
|---|---|---|
| `@nuxt-layers/media` | Nuxt layer: HTTP routes, tasks, optional presentation | Host `extends` |
| `@nuxt-layers/media/contracts` | Every type in this document, a Zod 4 schema `<Type>Schema` for each serialisable type, error catalogue, event, permission and setting declarations. No schema for functions or runtime handles | Server, browser |
| `@nuxt-layers/media/server` | `composeMedia`, `migrateMediaDatabase`, `MediaCompositionError`, service and port types | Server |
| `@nuxt-layers/media/client` | `createMediaClient`, `useMedia` | Browser, server rendering |
| `@nuxt-layers/media/presentation` | Components, semantic classes, messages | Browser, server rendering |
| `@nuxt-layers/media/testing` | `createMediaSubstitute` ([§15](#15-test-substitutes)) | Tests and development only |
| `@nuxt-layers/media/i18n/en-GB.json`, `/tailwind.css`, `/capability` | Locale catalogue, style sources, capability declaration | Build |

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: ['@nuxt-layers/media'],
  media: { presentation: true, routeBase: '/media' },  // both optional; these are the defaults
})
```

The host composes the core exactly once, in a server plugin. Composition needs no Nuxt: a non-Nuxt host calls the same function.

```ts
function composeMedia(ports: MediaPorts, options?: MediaOptions): Promise<MediaRuntime>
function migrateMediaDatabase(input: { pool: PoolLike; runtimeRole: string }): Promise<readonly string[]>

interface MediaOptions {
  presentation?: boolean          // default true; false removes components and pages only
  http?: boolean                  // default true
  routeBase?: string              // default '/media'; page routes only, the API stays under /api/media
  apiOrigins?: readonly string[]  // allowed origins for mutations; default: the request origin only
}

interface MediaRuntime {
  service: MediaService                               // §5
  deliver(context: MediaContext, request: Request): Promise<Response>   // §8, for non-Nuxt hosts
  events: MediaEventSource                            // §11
  tasks(): readonly MediaTask[]                       // §12
  contributions: MediaContributions                   // §13
  readiness(): Promise<Readiness>
  shutdown(): Promise<void>      // stop admission, fence leases, persist jobs, release transient resources
}

type ModeState = 'ready' | 'degraded' | 'unavailable' | 'disabled'
type Readiness = Record<'read'|'intake'|'release'|'delivery'|'maintenance', ModeState>

class MediaCompositionError extends Error {
  readonly code: 'missing-port' | 'invalid-option' | 'incompatible-contract' | 'schema-mismatch' | 'invalid-settings'
  readonly subject: string        // port, option or setting name; never a value or secret
}
```

`composeMedia` rejects with `MediaCompositionError` for a missing required port, an incompatible provider version, an unmigrated or newer schema, or invalid settings. A port whose mode is not used may be omitted. An unhealthy provider does not reject composition: the affected mode reports `unavailable` and refuses work. Host integration, ports and adapters stay within 50 lines.

## 3. Ports the host supplies

Ports are Media-owned receiving interfaces. They describe what Media needs; they are not assertions that a provider already exports these signatures. The host binds each to the provider's published contract without adding business logic. Every port call carries the context's correlation, deadline and abort signal. A thrown error, rejection, timeout or malformed answer from a port is treated as `unavailable`, never as permission.

```ts
interface MediaPorts {
  database: { pool: PoolLike; runtimeRole: string }   // PostgreSQL 18, schema `media`, row-level security
  storage: { files: MediaFilesV2 }                    // storageFor('media'), §13.6
  access: MediaAccessPort
  directory: MediaDirectoryPort
  callers: { resolve(request: Request): Promise<MediaCaller | 'unavailable'> }
  safety: MediaSafetyPort
  clock: { now(): Promise<{ instant: Instant; quality: 'qualified' | 'unqualified' }> }
  identifiers: { uuid(version: 4 | 7): UUID }
  digests: { sha256(body: AsyncIterable<Uint8Array>): Promise<string> }
  errors: { normalise(input: NormaliseInput): MediaError }   // Error Normalisation
  attachments: { validateName(name: string): { name: string } | 'invalid' }   // File Library rules
  processing: MediaProcessingPort
  audit?: { submit(event: MediaAuditEvent): Promise<'accepted' | 'refused' | 'unknown'> }  // required where policy mandates custody
  entitlements?: MediaEntitlementPort                 // required in entitled mode
  constraints?: MediaConstraintPort                   // required for each applicable Privacy, Legal, Moderation or Workflow mode
  configuration?: MediaConfigurationPort              // required in governed settings mode
  references?: Readonly<Record<string, MediaReferenceSource>>   // one per consuming source owner
  sharing?: { request(context: MediaContext, request: ShareProcedureRequest): Promise<ProcedureReceipt | 'unavailable'> }
  publish?: { event(event: MediaEvent): Promise<'accepted' | 'refused' | 'unknown'> }   // distributed relay mode
  diagnostics?: { submit(record: MediaLogRecord): void }
  cache?: MediaCachePort
}

interface MediaCaller {
  installationId: UUID; tenantId: UUID
  kind: 'person' | 'service' | 'public'
  principalId?: UUID                                  // absent only when kind is 'public'
  assurance?: { level: 'aal1' | 'aal2' | null; methods: readonly string[]; phishingResistant: boolean
    authenticatedAt: Instant }
}

interface MediaAccessPort {
  authorise(input: { caller: MediaCaller; permission: MediaPermission; purpose: string; correlationId: UUID
    resource: { owner: 'media'; type: 'items'|'originals'|'allowances'|'enforcement'|'jobs'; id?: UUID
      tenantId: UUID; groupId: UUID } }): Promise<AccessDecision>
}
type AccessDecision =
  | { outcome: 'allow'; policyRevision: string; sourceRevisions: readonly string[]
      obligations: readonly string[]; validUntil: Instant }
  | { outcome: 'deny' }
  | { outcome: 'step-up'; requirement: { level: 'aal2'; phishingResistant: boolean; maxAgeSeconds: number } }
  | { outcome: 'unavailable' }

interface MediaDirectoryPort {
  group(input: { tenantId: UUID; groupId: UUID; principalId?: UUID; correlationId: UUID }): Promise<
    | { state: 'active'; dataRegion: string; personalOf?: UUID; standing: 'good' | 'refused'; revision: string }
    | { state: 'absent' } | { state: 'unavailable' }>
}

interface MediaSafetyPort {
  requestAssessment(input: { material: Material; scope: MediaScope; policyRevision: string
    checks: readonly ('malicious-file'|'harmful-content'|'privacy-risk')[]
    read: () => Promise<AsyncIterable<Uint8Array>>   // scoped, bounded, valid only during the call
    operationId: UUID }): Promise<{ outcome: 'accepted'; assessmentRef: string } | { outcome: 'refused'|'unknown' }>
  getEligibility: import('@nuxt-layers/content-security/contracts').StorageEligibilityFacet['getEligibility']
}
interface Material { owner: 'media'; type: 'revision' | 'rendition'; id: UUID; revision: UUID
  sha256: string; size: number; contentType: string }

interface MediaProcessingPort {   // isolated, network-disabled, non-privileged, bounded workers
  run(input: { jobId: UUID; leaseGeneration: number; limits: ProcessingLimits; profile: string
    source: () => Promise<AsyncIterable<Uint8Array>>; declared: FileDeclaration }): Promise<ProcessingResult>
}
interface ProcessingLimits { maxBytes: number; maxPixels: number; maxPages: number; wallSeconds: number
  memoryBytes: number; outputBytes: number }
type ProcessingResult =
  | { outcome: 'produced'; facts: ContentFacts
      renditions: readonly { purpose: RenditionPurpose; width?: number; height?: number; page?: number
        mime: string; body: AsyncIterable<Uint8Array> }[] }
  | { outcome: 'rejected'; code: 'unsupported-format' | 'invalid-content' | 'size-limit' }
  | { outcome: 'failed'; transient: boolean }
```

The processing implementation is part of the Media package; the port exists so that the host provides its isolated execution environment ([infrastructure requirements](infrastructure-requirements.json)) and so that tests substitute it. Production composition refuses a processing adapter that is not isolated.

```ts
interface MediaEntitlementPort {
  allowance(input: { tenantId: UUID; groupId: UUID; at: Instant }): Promise<
    | { status: 'current'; limitBytes: number; limitObjects: number; maxImageBytes?: number
        cleanedOriginal: boolean; revision: string; validUntil: Instant }
    | { status: 'none' }           // explicitly not an entitled group: installation defaults apply
    | { status: 'unavailable' }>   // refuse new allocations; never delete
}

interface MediaConstraintPort {
  current(input: { tenantId: UUID; groupId: UUID; assetId?: UUID
    action: 'intake'|'disclose'|'share'|'delete'|'erase'|'export' }): Promise<
    | { status: 'clear'; revision: string; validUntil: Instant }
    | { status: 'held'; kind: 'hold'|'preservation'|'disclosure'|'approval-required'; ref: string; revision: string }
    | { status: 'unknown' }>       // unknown blocks the action
  verifyInstruction(input: InstructionRef & { assetId: UUID; expectedVersion: number }): Promise<'current'|'denied'|'unavailable'>
}
interface InstructionRef { authorityRef: string; evidenceRef: string; policyRevision: string; procedureRef?: string }

interface MediaConfigurationPort {
  effective(input: { tenantId: UUID; groupId?: UUID; keys: readonly MediaSettingKey[] }): Promise<
    | { status: 'current'; revision: string; validUntil: Instant; values: Readonly<Record<string, unknown>> }
    | { status: 'unavailable' }>
}

interface MediaReferenceSource {
  verify(input: { referenceId: string; assetId: UUID; revisionId?: UUID; reservationId: UUID
    audience: Audience; scope: MediaScope }): Promise<
    | { state: 'present' | 'absent'; sourceVersion: string; observedAt: Instant }
    | { state: 'unknown' }>
}

interface MediaCachePort {   // optional; only immutable manifests and authorised public renditions
  get(key: string): Promise<Uint8Array | null>
  set(key: string, value: Uint8Array, ttlSeconds: number): Promise<void>
  purge(prefix: string): Promise<'purged' | 'unknown'>
}
```

`ShareProcedureRequest` is `{ assetId: UUID; grantee: { kind: 'principal'|'group'; id: UUID }; permissions: readonly ('items:view'|'items:download')[]; expiresAt?: Instant }`. `ProcedureReceipt` is `{ procedureRef: string; state: 'pending'|'granted'|'refused' }`. Media never creates a grant or membership itself. `PoolLike` is a `pg`-compatible connection pool.

## 4. Data contract

`UUID` is a canonical lower-case RFC 9562 string. `Instant` is an RFC 3339 UTC string ending in `Z`. All sizes are bytes; MB is 1,000,000 bytes. Absent optional fields are omitted or `null`, never an empty string. Unknown is always explicit.

```ts
type UUID = string; type Instant = string
interface MediaScope { installationId: UUID; tenantId: UUID; groupId: UUID }
interface MediaContext { caller: MediaCaller; scope: { installationId: UUID; tenantId: UUID; groupId?: UUID }
  correlationId: UUID; deadline: Instant; signal?: AbortSignal }

type AssetKind = 'image' | 'pdf' | 'text' | 'csv' | 'markdown'
type SourceMime = 'image/jpeg'|'image/png'|'image/webp'|'image/avif'|'image/heic'
  |'application/pdf'|'text/plain'|'text/csv'|'text/markdown'
type AssetState = 'pending'|'ready'|'archived'|'held'|'revoked'|'erasing'|'erased'
type RevisionState = 'processing'|'held'|'rejected'|'ready'|'superseded'|'revoked'
type Visibility = 'private'|'group'|'public'
type RenditionPurpose = 'preview'|'web'|'cleaned-original'|'document'
type Audience = 'group' | 'public'

interface FileDeclaration { filename: string; mime: SourceMime; bytes: number; sha256: string }  // sha256: 64 lower-case hex
interface MediaMetadata {
  title?: string                 // ≤200 characters
  description?: string           // ≤2,000
  language?: string              // BCP 47
  alt?: string                   // images: ≤500; required unless decorative
  decorative?: boolean           // images: true forbids alt
  credit?: string                // ≤500; required when rights.ownWork is false
  rights: RightsClaim            // required
  consent?: ConsentClaim
}
interface RightsClaim { ownWork: boolean; source?: string; licence?: string; restrictions?: string }  // each ≤500
interface ConsentClaim { identifiableUnder18: boolean; guardianConsentConfirmed?: boolean }

interface Asset {
  id: UUID; scope: MediaScope; createdBy?: UUID; kind: AssetKind; filename: string
  metadata: MediaMetadata; visibility: Visibility; state: AssetState
  activeRevisionId?: UUID; publicRef?: string; version: number; createdAt: Instant; updatedAt: Instant
}
interface Revision {
  id: UUID; assetId: UUID; ordinal: number; state: RevisionState; sourceMime: SourceMime; sourceBytes: number
  sourceSha256: string; facts?: ContentFacts; accessibility: 'declared'|'unknown'|'verified'
  policyRevision: string; assessment: 'pending'|'favourable'|'unfavourable'|'unknown'
  renditions: readonly Rendition[]; createdAt: Instant
}
interface ContentFacts { width?: number; height?: number; pages?: number; lines?: number
  rows?: number; columns?: number }
interface Rendition { purpose: RenditionPurpose; mime: string; bytes: number; sha256: string
  width?: number; height?: number; page?: number; epoch: number }
```

`filename` is NFC, at most 255 UTF-8 bytes, validated by the common File Library rules and never a storage path. A rendition carries no object key or address. Web images are WebP at widths 480, 960 and 1920, never upscaled, equal widths produced once. `publicRef` is an opaque random (v4-strength) value present only while the asset has public visibility; it is not derived from `id`.

### 4.1 Limits

Upper bounds, not a promise to accept: a file that cannot fit the allowance or be processed safely is refused. Settings may only tighten them. Acceptance never rests on extension, declared type or signature alone.

| Subject | Limit |
|---|---|
| Image input | 10 MB (25 MB for an entitled group); ≤50 megapixels; ≤16,384 pixels per axis; one still frame |
| PDF | 25 MB; 200 pages; 100,000 indirect objects; 250 MB expanded streams; ≤16 megapixels per page raster |
| TXT, CSV, Markdown | 5 MB, UTF-8 without NUL; ≤100,000 lines; ≤64 KiB per line; CSV ≤100 columns, ≤16 KiB per cell, ≤100,000 records |
| Processing | ≤60 s per image or text job; ≤120 s per PDF job; ≤512 MiB worker memory; 4 concurrent workers per installation, 2 per group by default |
| Output | ≤25 MB per rendition; ≤100 MB retained per revision |
| Queries | Page size default 50, maximum 100; ≤50 references per resolve or import; search prefix ≤200 characters; export ≤10,000 records per job |
| Admission | Default 100 MB and 1,000 objects per group; 2 open transfers per principal, 10 per group; 20 prepare calls per minute per principal |
| Requests | JSON body ≤256 KiB; idempotency key ≤128 characters |

### 4.2 Results, receipts and reads

```ts
type MediaResult<T> =
  | { outcome: 'completed'; value: T; receipt?: Receipt }
  | { outcome: 'accepted'; receipt: Receipt; value?: T }      // durable; not yet complete
  | { outcome: 'refused'; error: MediaError }                 // nothing intended changed
  | { outcome: 'unknown'; error: MediaError; receipt?: Receipt }   // look up before retrying

interface Receipt { operationId: UUID; targetId?: UUID; sourceVersion?: number
  outcome: 'accepted'|'completed'|'refused'|'partial'|'unknown'; state: string; reason?: string
  recordedAt: Instant; updatedAt: Instant; jobId?: UUID }

interface Page<T> { items: readonly T[]; cursor?: string; asOf: Instant
  completeness: 'complete' | 'partial' }

type MediaError = import('@nuxt-layers/error-normalisation/contracts').Projection   // §10
```

A cursor is bound to scope, filter, order and snapshot, expires, and is refused as `invalid-input` when altered or stale. Hidden items are never counted.

## 5. Service operations

Every operation takes a trusted `MediaContext` and one input, and resolves to a `MediaResult`; it does not throw for an expected failure. Scope named by a client is only intent: Media resolves the real tenant and group of each target and authorises against those.

```ts
type Command = { idempotencyKey: string }
type Versioned = Command & { id: UUID; expectedVersion: number }

interface MediaService {
  // intake
  prepareUpload(c, i: Command & { groupId: UUID; file: FileDeclaration; metadata: MediaMetadata
    replaces?: { assetId: UUID; expectedVersion: number } }): R<PreparedUpload>
  getUpload(c, i: { id: UUID }): R<Upload>
  transferContent(c, i: { id: UUID; body: AsyncIterable<Uint8Array> }): R<Upload>
  claimUpload(c, i: Command & { id: UUID; sha256: string }): R<{ assetId: UUID; revisionId: UUID; jobId: UUID }>
  cancelUpload(c, i: Versioned): R<Upload>
  importInventory(c, i: Command & { manifest: ImportManifest }): R<readonly ImportOutcome[]>

  // library
  listAssets(c, i: AssetQuery): R<Page<Asset>>
  getAsset(c, i: { id: UUID }): R<AssetDetail>
  listRevisions(c, i: { id: UUID; cursor?: string }): R<Page<Revision>>
  updateMetadata(c, i: Versioned & { metadata: Partial<MediaMetadata> & { filename?: string } }): R<Asset>
  setVisibility(c, i: Versioned & { visibility: Visibility; approval?: InstructionRef }): R<Asset>
  requestShare(c, i: Command & Omit<ShareProcedureRequest, 'assetId'> & { id: UUID }): R<ProcedureReceipt>
  archiveAsset(c, i: Versioned): R<Asset>
  restoreAsset(c, i: Versioned): R<Asset>
  deleteAsset(c, i: Versioned): R<{ dispositionId: UUID }>

  // use and delivery
  reserveUse(c, i: Command & { id: UUID; sourceOwner: string; referenceId: string; audience: Audience
    revisionId?: UUID }): R<UseReservation>
  getUse(c, i: { id: UUID }): R<UseReservation>
  confirmUse(c, i: Command & { id: UUID; sourceVersion: string }): R<UseReservation>
  releaseUse(c, i: Command & { id: UUID; sourceVersion?: string }): R<UseReservation>
  resolveAssets(c, i: { references: readonly ResolveReference[] }): R<readonly Resolution[]>
  getPreview(c, i: { id: UUID; revisionId?: UUID; rendition?: 'preview'; page?: number }): R<Content>
  deliver(c, i: { id: UUID; revisionId?: UUID; width?: 480|960|1920; epoch?: number; publicRef?: string
    range?: string }): R<Content>
  downloadDocument(c, i: { id: UUID; revisionId?: UUID; range?: string }): R<Content>
  downloadOriginal(c, i: { id: UUID; revisionId?: UUID; range?: string }): R<Content>

  // enforcement
  applyRestriction(c, i: Versioned & { type: RestrictionType; instruction: InstructionRef
    reasonCode: string; effectiveAt?: Instant; reviewAt?: Instant }): R<Restriction>
  releaseRestriction(c, i: Versioned & { instruction: InstructionRef }): R<Restriction>
  requestErasure(c, i: Versioned & { instruction: InstructionRef }): R<{ dispositionId: UUID; jobId: UUID }>
  getDisposition(c, i: { id: UUID }): R<Disposition>

  // jobs, allowances, export, operations
  getJob(c, i: { id: UUID }): R<Job>
  cancelJob(c, i: Versioned): R<Job>
  retryJob(c, i: Versioned): R<Job>
  getUsage(c, i: { groupId: UUID }): R<Usage>
  listCleanup(c, i: { groupId: UUID; cursor?: string; limit?: number }): R<Page<Asset>>
  setAllowance(c, i: Command & { groupId: UUID; expectedRevision: number; limitBytes: number
    limitObjects: number; expiresAt?: Instant; instruction: InstructionRef }): R<Usage>
  exportInventory(c, i: Command & ExportRequest): R<{ jobId: UUID }>
  getExport(c, i: { id: UUID }): R<ExportResult>
  getSourceMeasures(c, i: { groupId: UUID; from: Instant; to: Instant; measures: readonly MeasureName[] }): R<Measures>
  getOperationalStatus(c, i: {}): R<OperationalStatus>
  runMaintenance(c, i: Command & { kind: MaintenanceKind; groupId?: UUID; limit?: number }): R<{ jobId: UUID }>
}
// (c is always `c: MediaContext`; R<T> is Promise<MediaResult<T>>)
```

### 5.1 Operation types

```ts
interface PreparedUpload { transferId: UUID; assetId: UUID; version: number; expiresAt: Instant
  maxBytes: number
  grant: { mode: 'signed'; url: string; method: 'PUT'; headers: Readonly<Record<string,string>> }
       | { mode: 'mediated'; url: string; method: 'PUT' } }   // mediated url is /api/media/uploads/:id/content
interface Upload { transferId: UUID; assetId: UUID; version: number; expiresAt: Instant
  state: 'open'|'received'|'claimed'|'cancelled'|'expired'|'rejected'|'uncertain'; receipt: Receipt }
interface AssetDetail extends Asset { revisions: readonly Revision[]
  restrictions: readonly { type: RestrictionType; effectiveAt: Instant }[] }   // no reasons or evidence
interface AssetQuery { groupId: UUID; kind?: AssetKind; state?: AssetState; createdBy?: UUID
  createdFrom?: Instant; createdTo?: Instant; prefix?: string   // literal title or filename prefix
  order?: 'created'|'updated'|'title'|'size'; direction?: 'asc'|'desc'; cursor?: string; limit?: number }
interface UseReservation { id: UUID; assetId: UUID; revisionId?: UUID; sourceOwner: string; referenceId: string
  audience: Audience; state: 'reserved'|'confirmed'|'released'|'uncertain'; expiresAt: Instant; version: number }
interface ResolveReference { assetId: UUID; revisionId?: UUID; purpose: 'preview'|'web'|'document'
  audience: Audience; publicRef?: string; width?: 480|960|1920 }
type Resolution =
  | { available: true; assetId: UUID; revisionId: UUID; kind: AssetKind; url: string; mime: string; bytes: number
      width?: number; height?: number; alt?: string; decorative?: boolean; credit?: string; validUntil: Instant }
  | { available: false; assetId: UUID; kind?: AssetKind }      // neutral: no reason, metadata or source
interface Content { mime: string; bytes: number; filename?: string; disposition: 'inline'|'attachment'
  etag: string; range?: { start: number; end: number; total: number }
  cache: 'public' | 'private'; body: AsyncIterable<Uint8Array> }
type RestrictionType = 'hold'|'disclosure-prohibition'|'preservation'|'removal'|'erasure'
interface Restriction { id: UUID; assetId: UUID; type: RestrictionType; state: 'active'|'released'
  effectiveAt: Instant; reviewAt?: Instant; version: number }
interface Disposition { id: UUID; assetId: UUID; state: 'pending'|'active-copies-removed'|'completed'|'held'|'uncertain'
  revocationEpoch: number; cachePurge: 'pending'|'confirmed'|'unknown'
  backups: { state: 'pending'|'expired'|'unknown'; expectedExpiry?: Instant }
  completedAt?: Instant; evidenceRef?: string }
interface Job { id: UUID; targetId: UUID; kind: 'process'|'reconcile'|'purge'|'export'|'maintenance'
  state: 'queued'|'running'|'retry-wait'|'cancel-requested'|'completed'|'failed'|'cancelled'|'uncertain'
  attempt: number; dueAt?: Instant; progress?: number; outcome?: 'completed'|'refused'|'partial'|'unknown'
  errorCode?: string; version: number }
interface Usage { groupId: UUID; limitBytes: number; limitObjects: number; usedBytes: number; usedObjects: number
  reservedBytes: number; reservedObjects: number; source: 'default'|'entitlement'|'override'
  revision: number; observedAt: Instant; reconciliation: 'current'|'pending'|'unknown' }
interface ImportManifest { schemaVersion: 1; groupId: UUID
  entries: readonly { entryId: string; transferId: UUID; sha256: string; provenance?: string }[] }  // ≤50
interface ImportOutcome { entryId: string; result: MediaResult<{ assetId: UUID }> }
interface ExportRequest { groupId: UUID; format: 'json'|'csv'; kind?: AssetKind; state?: AssetState
  fields?: readonly ('metadata'|'revisions'|'rights'|'renditions')[] }
interface ExportResult { jobId: UUID; state: Job['state']; records?: number; continuation?: string
  content?: Content }
type MeasureName = 'assets'|'bytes-retained'|'bytes-staged'|'bytes-reserved'|'objects'|'allowance-utilisation'
  |'accepted'|'rejected'|'held'|'processing-duration'|'deliveries'|'removal-backlog'|'purge-backlog'
interface Measures { asOf: Instant; completeness: 'complete'|'partial'
  values: readonly { measure: MeasureName; unit: string; value: number | null; denominator?: number
    dimensions?: Readonly<Record<string,string>>; coverage: 'complete'|'partial'|'unknown' }[] }
interface OperationalStatus { readiness: Readiness; queuedJobs: number; oldestJobAgeSeconds: number
  uncertainOperations: number; reconciledAt?: Instant }
type MaintenanceKind = 'reconcile'|'retention'|'cleanup-candidates'|'expire'
```

### 5.2 Intake, processing and release

1. **Prepare** checks the caller, group, permission, format, declared size and digest, metadata, rights, policy, entitlement and capacity, then atomically reserves the declared bytes plus the planned rendition budget and object count. A refusal reserves nothing. A replacement requires the current asset version.
2. **Transfer**: the client sends the exact declared bytes to the grant. A `mediated` grant is used when a direct grant cannot enforce the declared bound. A grant expires with the transfer (at most 900 s) and is never stored or logged.
3. **Claim** verifies the stored bytes, digest, size and type independently. A mismatch rejects the transfer (`checksum-mismatch` or `invalid-content`); an uncertain storage answer leaves it `uncertain` for reconciliation. A successful claim creates one candidate revision and one durable job atomically and returns `accepted`.
4. **Process** strips location, device and embedded metadata from image renditions, honours orientation, and rejects truncated, encrypted, malformed, polyglot or unsupported input, decompression bombs, external references and executable content. PDF scripts, actions, attachments and external loads are rejected. Text is never executed; CSV cells are never evaluated and are neutralised when exported for spreadsheets.
5. **Assess**: every upload needs a malicious-file assessment; group or public exposure also needs the harmful-content and privacy-risk checks that policy requires. Missing, stale, inconclusive or disputed evidence leaves the revision `held`.
6. **Commit** rechecks ownership, policy, allowance, assessments and stored objects, records renditions and charge, releases the unused reservation and emits events in one transaction. A replacement keeps the previous ready revision active until the new one is ready.

The uncleaned source is never delivered. A cleaned full-resolution private original is kept only when enabled and entitled; otherwise staged image bytes are deleted after derivation or rejection, unless qualified preservation requires them (they are then charged).

### 5.3 Lifecycle

| From | Event | To |
|---|---|---|
| — | claim | `pending` |
| `pending` | candidate qualifies | `ready` |
| `pending`, `ready`, `archived` | hold or unfavourable or unknown evidence | `held` |
| `ready` | `archiveAsset` | `archived` (not offered for new use; existing uses continue) |
| `archived` | `restoreAsset` after policy recheck | `ready` |
| `held` | qualified release **and** all other restrictions and safety pass | previous state |
| any live | revocation | `revoked` (no delivery) |
| `revoked` | authorised reinstatement with current eligible bytes | `ready` |
| any | deletion admitted or erasure | `erasing` |
| `erasing` | active copies confirmed removed, backup obligations recorded | `erased` (terminal) |

A candidate revision moves `processing` → `ready`, `rejected` or `held`; a rejected revision never becomes ready without a new assessment and permitted processing. A preservation restriction blocks byte deletion but never requires disclosure. Restores from backup never bring back erased or restricted content: delivery stays off until manifests, restrictions and the erasure ledger are reconciled.

### 5.4 Use reservations and deletion

A consumer that stores a reference to an asset reserves it **before** committing its own record, then confirms or releases:

```ts
const r = await media.reserveUse(ctx, { idempotencyKey, id: assetId, sourceOwner: 'publisher',
  referenceId: documentId, audience: 'public' })
if (r.outcome !== 'completed') return              // do not create the reference
await saveMyRecord(assetId)                        // the consumer's own transaction
await media.confirmUse(ctx, { idempotencyKey: key2, id: r.value.id, sourceVersion })  // or releaseUse
```

A reservation needs a `ready` asset with valid accessibility metadata and rights, the consumer's own edit authority and `items:use`. `sourceOwner` must have a registered `MediaReferenceSource`; an unknown source is refused. A reservation expires only for admission: an expired unconfirmed reservation is verified with its source and is never assumed absent. Confirm and release are idempotent and grant no delivery.

`deleteAsset` first blocks new reservations, settles pending ones and verifies recorded uses with their sources. Any use `present` or `unknown` refuses with `in-use`; a preservation restriction refuses with `preservation-hold`. Media never deletes a consumer's record. Assets unused for 90 days are listed by `listCleanup`, never deleted automatically. Mandatory takedown and erasure override references and stop delivery at once.

### 5.5 Idempotency, concurrency, timeouts and recovery

- Every retriable command takes an idempotency key, scoped to caller, scope and operation, kept at least 24 hours and until any active work is terminal. The same key and intent returns the original receipt; a different intent is refused with `idempotency-conflict`. A replayed receipt never re-discloses data the caller may no longer see.
- Mutations take `expectedVersion`; a stale value is refused with `version-conflict` carrying the current version only if the caller may see it.
- Concurrent preparations never overcommit the allowance; concurrent replacements leave exactly one committed revision, charge and event.
- A call that passes its `deadline` or is aborted before its durable commit is refused; after it, the work continues and is found through the receipt or job. Cancellation fences publication of results and reconciles side effects.
- Transient processing failures retry after 30 s, 2 min, 10 min, 30 min and 2 h (at most five). Malformed content is never retried. Leases last at most 2 minutes; a stale worker cannot publish.
- Reconciliation runs every 5 minutes and retention and cleanup evaluation daily. Expiry is evaluated when an operation runs, whatever the scheduler does. Missed runs coalesce; irreversible effects are never repeated. There is no distributed atomicity: provider effects are reconciled from receipts and compensated.

## 6. Permissions and assurance

Media declares these permissions to Authorisation (owner `media`); Authorisation decides them, and roles and assignments remain its own. Group ownership never implies tenant administration.

| `MediaPermission` | Action | Risk | Notes |
|---|---|---|---|
| `media.items:view` | Read library, preview, delivery | low | |
| `media.items:upload` | Intake, metadata, replacement, import | low | Rights and allowance |
| `media.items:use` | Associate eligible media | low | Consumer edit authority also required |
| `media.items:share` | Visibility or grant request | high | Procedure and policy |
| `media.items:archive` | Archive, restore | medium | |
| `media.items:delete` | Retirement, cleanup list | medium | Reference and hold checks |
| `media.items:download` | Document attachment | medium | |
| `media.originals:download` | Cleaned private image | medium | Stronger policy where sensitive |
| `media.items:export` | Inventory export | high | Scope and purpose |
| `media.allowances:view` | Usage and measures | low | |
| `media.allowances:manage` | Allowance or exception | high | Delegated operator, expiry, evidence |
| `media.enforcement:review` | Assessment and disposition status | high | Separately granted |
| `media.enforcement:apply` | Hold, revocation and release | high | Instruction authority and procedure |
| `media.enforcement:erase` | Irreversible disposition | critical | Qualified authority and approval |
| `media.jobs:manage` | Jobs, operations, maintenance | high | Services authenticate |

High and critical actions require a current risk decision and recent AAL2; critical and privileged platform administration require phishing-resistant authentication within 15 minutes unless an approved equivalent treatment applies. Every operation rechecks standing and permission at execution; no cached decision, client identifier or address is authority. Required approval is verified against the exact intent and policy revision. No route bypasses a required procedure.

## 7. HTTP API

Base path `/api/media`. Each route runs the same service operation with the same checks. JSON in and out except streamed bytes. The caller, tenant and scope come from the host's `callers` port, never from the body. Mutations require a same-origin request (or a configured origin) and, for retriable commands, the `Idempotency-Key` header, which supplies `idempotencyKey`. `expectedVersion` travels in the body (the query for `DELETE`); `:id` supplies `id`; query parameters supply read inputs.

| Method and path | Operation | Permission |
|---|---|---|
| `POST /uploads` | prepareUpload | items:upload |
| `GET /uploads/:id` | getUpload | items:upload |
| `PUT /uploads/:id/content` | transferContent | items:upload |
| `POST /uploads/:id/claim` | claimUpload | items:upload |
| `POST /uploads/:id/cancel` | cancelUpload | items:upload |
| `GET /items` | listAssets | items:view |
| `GET /items/:id` | getAsset | items:view |
| `GET /items/:id/revisions` | listRevisions | items:view |
| `PATCH /items/:id` | updateMetadata | items:upload |
| `POST /items/:id/visibility` | setVisibility | items:share |
| `POST /items/:id/shares` | requestShare | items:share |
| `POST /items/:id/uses` | reserveUse | items:use |
| `GET /uses/:id` | getUse | items:use |
| `POST /uses/:id/confirm` | confirmUse | items:use |
| `POST /uses/:id/release` | releaseUse | items:use |
| `POST /resolve` | resolveAssets | items:view or verified public audience |
| `GET /items/:id/preview` | getPreview | items:view or verified public audience |
| `GET /items/:id/content` | deliver | items:view or verified public audience |
| `GET /items/:id/download` | downloadDocument | items:download |
| `GET /items/:id/original` | downloadOriginal | originals:download |
| `POST /items/:id/archive`, `/restore` | archiveAsset, restoreAsset | items:archive |
| `DELETE /items/:id` | deleteAsset | items:delete |
| `POST /items/:id/restrictions` | applyRestriction | enforcement:apply |
| `POST /restrictions/:id/release` | releaseRestriction | enforcement:apply |
| `POST /items/:id/erasure` | requestErasure | enforcement:erase |
| `GET /dispositions/:id` | getDisposition | enforcement:review |
| `GET /jobs/:id`, `POST /jobs/:id/cancel`, `/retry` | getJob, cancelJob, retryJob | originating operation's permission or jobs:manage |
| `GET /usage` | getUsage | allowances:view |
| `GET /cleanup` | listCleanup | items:delete |
| `POST /allowances/:groupId` | setAllowance | allowances:manage |
| `POST /exports`, `GET /exports/:id` | exportInventory, getExport | items:export |
| `POST /imports` | importInventory | items:upload |
| `GET /measures` | getSourceMeasures | allowances:view |
| `GET /operations/status` | getOperationalStatus | jobs:manage |
| `POST /operations/maintenance` | runMaintenance | jobs:manage (service caller) |

Success bodies are `{ outcome: 'completed' | 'accepted', value?, receipt? }`. An `unknown` result answers 503 and keeps its `receipt` as a problem member. Status: 200 or 201 for a confirmed read or creation, 202 for accepted work, 204 for a confirmed empty result. Errors are RFC 9457 `application/problem+json` carrying the `MediaError` projection members and `status` ([§10](#10-errors)). A status code alone establishes no business outcome. There are no public routes for events, source verification, Storage reconciliation or scheduled handlers.

## 8. Delivery

- Every request, including `HEAD`, `Range` and conditional requests, passes the same current checks before any status or cache handling. Valid bounded ranges return 206; invalid ones 416, only after authorisation.
- Private bytes are streamed through the Media route. No reusable bearer address is issued for private content.
- Anonymous delivery requires all of: public visibility or a confirmed public association, a current `public` context, the matching `publicRef`, and a `preview` or `web` rendition. An asset ID alone never suffices; originals are never public.
- Public responses may be cached for at most 60 s (`media.public-cache-ttl-seconds`) with epoch-versioned addresses; protected responses are `private, no-store`. Hold or revocation advances the epoch, stops new delivery immediately and reports purge separately. Copies already downloaded cannot be recalled.
- Responses set an explicit type, `X-Content-Type-Options: nosniff`, a safe `Content-Disposition` (RFC 6266) and a sandboxing policy. PDF, text, CSV and Markdown originals are attachments only; nothing executes.
- Unavailable, revoked, erased and concealed content is answered identically (404, or `available: false` from `resolveAssets`), without reason, former metadata or source.
- `resolveAssets` returns one entry per input, in input order.

## 9. Configuration

Keys use Configuration's lower-case hyphenated grammar. Configuration owns revisions and change procedure; Media owns validation and application. Precedence: legal and security ceiling, installation profile, stricter group setting, then an entitlement or approved override within capacity. A scoped value may only tighten; an unsafe value is refused, not clamped. Without the configuration port, the defaults below apply only under an explicitly local or default profile. Missing or invalid settings refuse affected changes. No secrets are settings.

| Key | Default | Range and scope |
|---|---|---|
| `media.allowed-formats` | all supported | Installation ceiling; group may restrict |
| `media.image-max-bytes` / `media.entitled-image-max-bytes` / `media.max-pixels` | 10,000,000 / 25,000,000 / 50,000,000 | ≤ §4.1; operator |
| `media.pdf-max-bytes` / `media.pdf-max-pages` / `media.text-max-bytes` | 25,000,000 / 200 / 5,000,000 | ≤ §4.1; operator, group may tighten |
| `media.default-allowance-bytes` / `media.default-allowance-objects` | 100,000,000 / 1,000 | Installation default within capacity |
| `media.keep-cleaned-original` | false | Group, only if entitled |
| `media.public-enabled` / `media.document-download-enabled` | false / false | Installation or group; tightening revokes affected delivery |
| `media.transfer-ttl-seconds` / `media.public-cache-ttl-seconds` | 900 / 60 | 60–900 / 0–60 |
| `media.workers` / `media.group-workers` / `media.open-transfers` | 4 / 2 / 10 | 1–32 / 1–8 / 1–50; installation ≥ group |
| `media.retention-days` / `media.cleanup-candidate-days` | 30 / 90 | ≤30 unless qualified / 90–365; assets are never auto-deleted |
| `media.presentation` | true | Host; no effect on server enforcement |

An allowance reduction stops new allocations and deletes nothing.

## 10. Errors

Error Normalisation schema 1, source `media`. Code `media.<token>`, message key `media.errors.<token>`. Severity is `warning` for expected refusals and `error` for provider, internal and uncertain failures. Nothing exposes hidden assets, object keys, grants, parser detail, rights evidence or file contents. Only the permitted limit and current version may appear as parameters.

| Token(s) | Category | Retry | HTTP |
|---|---|---|---|
| `unauthenticated` | unauthenticated | after sign-in | 401 |
| `forbidden`, `insufficient-assurance` | forbidden | after a changed decision or step-up | 403 |
| `not-found` (absent or concealed) | not_found | no | 404 |
| `invalid-input`, `invalid-content`, `checksum-mismatch`, `rights-required`, `accessibility-required`, `unsupported-operation` | invalid | not unchanged | 400 |
| `unsupported-format` | invalid | not unchanged | 415 |
| `size-limit` | invalid | not unchanged | 413 |
| `quota-exceeded`, `rate-limited` | throttled | after capacity or time | 429 |
| `expired-transfer`, `version-conflict`, `idempotency-conflict` | conflict | with new valid intent | 409 |
| `pending`, `held`, `in-use`, `preservation-hold` | conflict | after a qualified state change | 409 |
| `rejected`, `revoked` | forbidden | no | 403; 404 on delivery routes |
| `dependency-unavailable`, `policy-unavailable` | unavailable | after safe reconciliation | 503 |
| `processing-failed` | internal | after recovery | 503 |
| `outcome-unknown` | unavailable | unknown: read the receipt first | 503 |
| `unexpected-error` | unclassified | unknown | 503 |

## 11. Events, audit and logs

```ts
type MediaEventType = `media.asset.${'claimed'|'ready'|'revised'|'held'|'archived'|'restored'|'revoked'|'erased'}`
  | 'media.allowance.changed' | 'media.use.confirmed' | 'media.use.released' | 'media.disposition.changed'
interface MediaEvent { schemaVersion: 1; eventId: UUID; type: MediaEventType; tenantId: UUID; groupId: UUID
  targetId: UUID; version: number; occurredAt: Instant; correlationId: UUID
  from?: string; to?: string; reasonCode?: string; delta?: { bytes: number; objects: number } }
interface MediaEventSource {
  subscribe(handler: (event: MediaEvent) => Promise<void>): () => void
  replay(context: MediaContext, input: { after?: string; limit?: number }): Promise<MediaResult<Page<MediaEvent>>>
}
```

Events are written to a transactional outbox and delivered at least once. Consumers deduplicate on `eventId`, order per target by `version`, and on a gap query the current state. An event never confers access. Media applies incoming policy, standing, safety, moderation, entitlement and reference changes by source revision; a duplicate or older change never re-enables access.

`MediaAuditEvent` carries actor or service, assurance, resource and version, action, scope, time, outcome, policy or approval reference and correlation. Actions, prefixed `media.audit.`: `upload-claimed`, `revision-ready`, `metadata-changed`, `visibility-changed`, `share-requested`, `access-denied`, `original-downloaded`, `document-downloaded`, `allowance-changed`, `restriction-applied`, `restriction-released`, `archive-changed`, `deletion-requested`, `erasure-applied`, `purge-reconciled`, `exported`, `operator-intervention`. Mandatory evidence is recorded with the effect; where independent custody is a precondition the action waits or is refused. Protective revocation is never delayed by an audit outage.

`MediaLogRecord` is `{ code; severity; at: Instant; correlationId; resourceId?; operation; stage?; durationMs?; attempt?; errorCode? }` with codes `media.log.` `transfer-failed`, `parser-rejected`, `processing-timeout`, `storage-unavailable`, `assessment-unavailable`, `job-retried`, `reconciliation-gap`, `outbox-backlog`, `purge-pending`, `configuration-invalid`, `job-completed`, `readiness-changed`, `unexpected-error`. No content, credentials, signed addresses, filenames, personal claims or scanner findings are logged.

## 12. Scheduled and background work

`tasks()` returns the handlers a host runs or registers with Scheduler:

```ts
interface MediaTask { name: 'media:process'|'media:reconcile'|'media:retention'|'media:relay'
  cadence: { everySeconds: number } | 'daily' | 'on-demand'
  run(input: { correlationId: UUID; deadline: Instant; limit: number }): Promise<{ processed: number; remaining: boolean }> }
```

Each run is leased per scope, safe to run concurrently and safe to repeat. Unattended operation needs a scheduler binding; without one, the maintenance mode reports `disabled` and `runMaintenance` remains available.

## 13. Provided and consumed contracts

`contributions` exposes the following. Each is optional for the consumer; none changes Media's rules.

```ts
interface MediaContributions {
  permissions: readonly MediaPermissionDeclaration[]        // Authorisation registration (§6)
  settings: readonly MediaSettingDeclaration[]              // Configuration declarations (§9)
  errors: MediaErrorCatalogue                               // §10
  auditEvents: readonly MediaAuditDefinition[]              // Audit registration (§11)
  publisherAssets: PublisherAssetResolver                   // §13.1
  attachments: MediaAttachmentFacet                         // §13.2
  storageEvidence: MediaStorageEvidenceFacet                // §13.6
  privacy: import('@nuxt-layers/privacy/contracts').SourceOwnerPort          // §13.3
  report: import('@nuxt-layers/reporting/contracts').ReportSource            // §13.4
  location: import('@nuxt-layers/location/contracts').SourceOwnerPort        // §13.4
  search: MediaSearchProjection                             // §13.5
}
```

A declaration type is the provider's published declaration shape for that owner; Media supplies values and no second model.

### 13.1 Publisher assets

```ts
interface PublisherAssetResolver {
  resolve(input: { siteId: string; assetIds: readonly string[] }):
    Promise<Readonly<Record<string, { url: string; width?: number; height?: number } | null>>>
}
```

This matches Publisher's published `assets.resolve` port. The host supplies a mapping from `siteId` to a Media scope. Every requested identifier is a key; the value is `null` when unknown, not an eligible image, not publicly deliverable or unavailable. `url` is an `https:` address or a site path to the revocable delivery route. Documents are always `null` here.

Publisher's port does not reserve use. Each non-null answer is therefore recorded as an **unreserved use** by `publisher`: ordinary deletion is refused with `in-use` until Publisher can confirm absence through a `MediaReferenceSource`. Archive, restriction, revocation and erasure are unaffected. This adapter is removed for a source once it reserves and confirms use; it is not a second association contract.

### 13.2 Attachment references (File Library)

```ts
interface MediaAttachmentFacet {
  toReference(c: MediaContext, i: { assetId: UUID; revisionId?: UUID }):
    Promise<MediaResult<import('@nuxt-layers/file-library/contracts').AttachmentRef>>
  eligibility(c: MediaContext, i: { reference: AttachmentRef; audience: Audience }):
    Promise<MediaResult<{ eligible: boolean; validUntil: Instant }>>
}
```

A reference has `parent = { owner: 'media', resourceType: 'library', resourceId: <groupId>, scope: { kind: 'tenant', tenantId, groupId } }`, `attachmentId = <assetId>`, `revision = <revisionId>` only when pinned, and metadata `{ name, contentType, size, sha256 }` of the source. It is structural data, never proof of access or bytes: check `eligibility`, then reserve use (`§5.4`) and download through Media. Non-image documents carry no invented dimensions.

### 13.3 Privacy source owner

Media is a cooperating source owner: coverage states which data it holds (asset records, provenance, claims, renditions); access, export, correction, restriction and erasure tasks run through the same operations, holds and receipts as this contract. Uploader provenance is redacted on a qualified erasure without erasing unrelated assets. Requests about depicted people act only on qualified instructions; there is no biometric identification. Unknown or partial coverage is reported as such.

### 13.4 Reporting and Location

The report source gives scoped inventory and the `MeasureName` measures with units, denominators, observation time and coverage, and no file contents or personal metadata. The Location source owner answers eligibility and `open`, `view` or `download` intent for a Media resource after current authorisation; it never exposes an object address.

### 13.5 Search projection

`MediaSearchProjection` is `{ list(c, i: { cursor?: string; limit?: number }): Promise<MediaResult<Page<SearchDocument>>>; authorise(c, i: { ids: readonly UUID[] }): Promise<readonly UUID[]> }`, where `SearchDocument` is `{ id: UUID; version: number; tenantId: UUID; groupId: UUID; kind: AssetKind; title?: string; description?: string; language?: string; withdrawn: boolean }`. Results must be passed to `authorise` before disclosure. Search publishes no contract yet; this shape is reconciled when it does.

### 13.6 Consumed Storage facet

```ts
type MediaFilesV2 = Pick<import('@nuxt-layers/storage/contracts').StorageService,
 'put'|'signUpload'|'multipart'|'claim'|'get'|'head'|'copy'|'signDownload'|'publicUrl'|
 'restrict'|'releaseRestriction'|'remove'|'release'|'disposalStatus'|'operationStatus'|'usage'>
```

The host injects `storageFor('media')` at Storage compatibility 2 and registers the `media` source (the nine source types plus rendition types, its quota policy and policy revision). Media resolves the exact personal or organisational group and data region, current source authority, allowance, candidate revision, expected digest, size and type, and a durable command key. Storage is the only physical byte reservation ledger: Media's rendition budget is a planning bound, never a second reservation or charge. Pending or unknown results leave candidates fenced and are reconciled with the original operation and key; a failed commit requests release with disposal authority. Storage never depends on Media.

Storage verifies the facts Media attests. Media provides `storageEvidence`, which the host composes into Storage's `AuthorityBinding` for Media-issued references:

```ts
type MediaStorageEvidenceFacet = Pick<import('@nuxt-layers/storage/contracts').AuthorityBinding,
  'verify' | 'verifyEligibility' | 'verifyDisposal' | 'verifyEvidence'>
```

It answers `current` only for an exact match of scope, resource, revision, digest, size, type, stage, purpose and unexpired, unrevoked decision; otherwise `denied` or `unavailable`. `requiredAllowances` and `verifyAllowance` remain the deployment's. Because Storage is composed with this facet and Media is composed with Storage, the host binds the facet lazily; neither package imports the other's implementation.

### 13.7 Relationships

| Provider → consumer | Purpose | Authoritative owner of the information | On failure or unavailability |
|---|---|---|---|
| Storage → Media | Staged transfer, integrity, placement, delivery, deletion, usage, quota admission | Storage: bytes and physical usage | Content stays inaccessible and reserved; no local fallback |
| Identity, Authentication, Authorisation → Media | Standing, caller assertion, decisions | Each provider | Refuse |
| Content Security → Media | Assessment of exact digests | Content Security: findings | Revision stays `held` |
| Clock, UUID Generator, Cryptographic, Error Normalisation → Media | Time, identifiers, digests, errors | Each provider | Refuse the affected allocation, expiry or commit |
| File Library → Media | Attachment values and validation | File Library: validation rules | Refuse the attachment exchange |
| Configuration, Subscription → Media | Settings, entitlement | Each provider | No expansion; no new entitled allocation |
| Privacy, Legal Compliance, Moderation, Workflow → Media | Constraints, instructions, approvals | Each provider | Hold or refuse the affected action |
| Audit, Logging, Scheduler, Message Queue ↔ Media | Custody, diagnostics, schedules, relay | Audit: custody; Media: outbox and jobs | Durable local evidence; no false completion |
| Media → Publisher, Gallery, Content Editor, Location and others | Selection, resolution, delivery | Media: eligibility; consumer: its reference | Neutral unavailable; uncertainty blocks deletion |
| Media → Reporting, Search, Caching | Source data and events | Media | Optional; never stale authority |

Moderation receives only the authorised opaque asset reference from the report control and owns the case; its decisions return as instructions. Consumers never read Media's tables, keys or private modules.

## 14. Presentation

Components use only this contract's client, the [Theme Manager semantic theme and UI components](RESOURCES.md#related-public-contracts), and host navigation. Page routes, under `routeBase`: `/media` (personal library) and `/media/:groupId`. With `media: { presentation: false }` there are no components or pages and every operation still works.

| Component | Props | Events |
|---|---|---|
| `MediaLibrary` | `groupId` | `open(assetId)` |
| `MediaPicker` | `groupId`, `kinds?: AssetKind[]`, `multiple?: boolean`, `audience: Audience` | `select(refs: AttachmentRef[])`, `cancel()` |
| `MediaUploadDialog` | `groupId`, `replaces?: { assetId, expectedVersion }` | `uploaded(assetId)`, `ready(assetId)`, `cancel()` |
| `MediaAssetDetail` | `assetId` | `changed(asset)`, `deleted(assetId)` |
| `MediaUsage` | `groupId` | `open(assetId)` |
| `MediaEnforcement` | `assetId` | `changed(restriction)` |
| `MediaOperations` | — | — |
| `MediaImage` | `assetId`, `audience`, `publicRef?`, `revisionId?`, `alt?` (overrides the default), `sizes?` | `unavailable()` |
| `MediaReportButton` | `assetId`, `publicRef?` | `report(reference)` |

Slots: `MediaLibrary` and `MediaPicker` offer `empty` and `item({ asset })`; `MediaImage` offers `unavailable`. A picker returns references, not authority: the host still reserves use. `ready` is emitted only after release, never on claim.

```ts
function createMediaClient(options?: { baseUrl?: string; fetch?: typeof fetch }): MediaClient
function useMedia(): MediaClient   // server rendering forwards the request's headers
type MediaClient = { [K in keyof MediaService]: (input: Parameters<MediaService[K]>[1],
  options?: { signal?: AbortSignal }) => ReturnType<MediaService[K]> }
```

The client sends the same HTTP requests, returns the same results (a network failure after sending a mutation is `unknown`), and returns delivery operations as streamed `Content`. `useMedia` clears data, selections and grants when the group changes.

All screens show loading, empty, denied, stale or unavailable, pending and error states with truthful progress; keyboard, touch and screen-reader operation, focus restoration, confirmations and responsive light and dark layouts meet WCAG 2.2 AA. Text comes from `i18n/en-GB.json`, namespaces `media.{library,picker,upload,asset,usage,enforcement,operations,state,action,validation,errors}.*`, with locale fallback to en-GB. Help topics in `help/`: `media.library`, `picker`, `upload`, `rights`, `accessibility`, `revisions`, `sharing`, `download`, `allowances`, `retirement`, `enforcement`, `operations`, `errors` (each prefixed `media.`). User metadata is never translated silently.

## 15. Test substitutes

A consumer can be built before Media exists, against the types above. `createMediaSubstitute(seed)` will be an in-memory `MediaService` with deterministic identifiers and clock; until it is published, a consumer writes its own to these rules. A substitute is for tests and development and is never wired in production: it must refuse to start when `NODE_ENV` is `production`.

A conforming substitute:

1. Keeps tenants and groups separate; a foreign identifier returns `not-found`.
2. Asks an injectable access function for every operation; its default denies.
3. Moves a claimed upload to `pending` and requires an explicit `settle(assetId, 'ready'|'held'|'rejected')`.
4. Enforces versions, idempotency keys, allowance reservation and the §5.3 transitions.
5. Refuses deletion while a use is reserved, confirmed or uncertain.
6. Returns neutral unavailability for held, revoked and erased assets.
7. Can inject `dependency-unavailable` and `outcome-unknown` for any operation.

Scenarios every substitute and implementation must pass:

| Given | When | Then |
|---|---|---|
| A caller of group A | reads group B's asset | refused `not-found` |
| 10 bytes of allowance left | two prepares of 8 bytes run together | one succeeds, one `quota-exceeded` |
| A claimed upload, assessment pending | it is resolved | `available: false` |
| A completed prepare | it is repeated with the same key and intent | same transfer |
| The same key | a different size is sent | `idempotency-conflict` |
| Version 3 | an update expects 2 | `version-conflict` |
| A confirmed use | `deleteAsset` | `in-use` |
| A source answering `unknown` | `deleteAsset` | `in-use` |
| A public image | it is revoked, then delivered | 404 and no reason |
| An image without alt and not decorative | prepare | `accessibility-required` |

## 16. Security, privacy and data

Media's records live only in its own `media` schema, with separate migration and runtime roles and row-level security; bytes live only in Storage. Every record belongs to one installation and tenant and, where relevant, one group. There is no cross-group deduplication or digest lookup. Ordinary cross-tenant access is impossible; authorised installation-level investigation names its target tenant. Sharing across tenants means a new asset through normal intake. Rights and consent entries are claims, not evidence of compliance; Media collects no more personal data than they need. Backups follow the approved protection policy with media copies retained at most 30 days unless a qualified hold applies. Governing standards are listed in [RESOURCES.md](RESOURCES.md).

## 17. Consumer obligations

1. Supply a trusted caller and context; never forward client-claimed identity or scope as trusted.
2. Treat `accepted` as not done, `unknown` as needing a receipt lookup, and re-resolve after `validUntil`.
3. Reserve before storing a reference; confirm or release; implement `verify` truthfully, answering `unknown` when unsure.
4. Do not store delivery addresses, grants or object keys; store asset and revision identifiers or an `AttachmentRef`.
5. Do not derive access from an identifier, reference, address or event.
6. Provide alternative text suited to your context where the default is not.
7. Keep your own publication and business records; Media never deletes them.

## 18. Compatibility and versioning

The capability version is `1`; the package follows semantic versioning from `0.x` while unimplemented. Additions that old consumers can ignore (operations, optional fields, event types, error tokens, measures) are compatible. Removing or retyping a field, operation, route or event, tightening accepted input beyond a documented limit or changing a meaning needs a new contract version, a migration path and notice of deprecation. Unknown versions are refused, not guessed. Migrations preserve identifiers, restrictions and source events. `MediaFilesV2` keeps its published name and members.

## 19. Acceptance

An implementation conforms when the design's acceptance gates are evidenced against this contract: every format with valid and invalid fixtures; revision, concurrency and idempotency behaviour; restrictions, deletion and erasure including restore; allowance under contention; every operation and route with normal, invalid, denied and unknown outcomes and no cross-tenant leakage; fail-closed behaviour for each required dependency; on the reference environment (10,000 assets per group, 20 concurrent users) list and detail p95 ≤500 ms, resolve of 50 p95 ≤1 s and a 10 MB image processed p95 ≤30 s; an independent consumer using only this document; WCAG 2.2 AA journeys; and a licence and software bill of materials review of every deployed codec and delegate.

## 20. Open reconciliations

None of these prevents consuming this contract; each must be settled before the affected mode is enabled.

| Subject | Position |
|---|---|
| Content Security assessment request | Compatibility-1 target supplied by Content Security; see source screening cooperation below. Existing receiving shape retained. |
| Publisher asset use | Publisher does not reserve use; the [§13.1](#131-publisher-assets) adapter applies |
| Subscription media entitlement | No published facet for Media; `MediaEntitlementPort` is Media's receiving shape |
| Moderation, Search, Workflow, IAM Integration | Contracts absent, partial or not yet declared; receiving shapes above apply |
| Metadata | Contract 1 (target) published. Optional shared vocabulary uses `MetadataService.validateSelection`; assignments held by Metadata need Media registered as a source. Media defines no vocabulary behaviour of its own yet |
| HEIC (HEVC) decoding | The design requires HEIC with a permissively licensed chain; a suitable decoder and its patent position are unverified. This gates release; no format may be dropped without owner approval |

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for source record and event identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## Content Security source screening cooperation (compatibility 1)

This additive target binding applies only where the source design mandates screening; no claim of operational availability or new source business API. The source composes Content Security's `@nuxt-layers/content-security/contracts` type-only declarations `SourceInspectionPort`, `Scope`, `Material`, `Grant`, `ContentSecurityService`, `ContentSecurityEvent` and `SourceNotice` (or structurally conforming projections); actual service is injected, not a private or reverse package import. The source registers its scoped grant contribution at composition. `open(c,{scope,material,grant,deadline})` verifies exact owner, revision, bytes, recipient/purpose, authority, applicability and expiry; returns only the authorised bounded immutable stream or failure. `release(c,grant)` revokes/disposes only actual temporary source access, returns confirmed receipt or unknown; no invented remote erasure. Direct ephemeral input cannot promise async reopen unless current qualified immutable custody exists. No normal admission or preview before applicable successful check. Source independently gates both stages using requestAssessment/getEligibility, requires satisfied, complete, current, no indicator and unexpired evidence for exact input; applies its own authorisation, business, moderation and procedure conditions before commitment. Reject changed revision or policy and all stale/unsupported/unknown mandatory checks. Subscribe only to authorised committed assessment/invalidation facts; deduplicate eventId, reconcile sequence gaps via listInvalidations and current query, emit authenticated scope-bound change/deletion/revocation notices and fence immediately. No runtime cycle or private table. Media binds owner='media', type='revision'|'rendition', exact id/revision/sha256/size/contentType to Content Security Scope/Material; actual MediaScope tenant/group and trusted MediaContext supply authority. Each derivative is assessed independently. Existing MediaSafetyPort is preserved; checks is advisory selection only and cannot lower mandatory matrix; read callback is valid only during call and must supply an independently authorised isolated snapshot/reopenable source grant for asynchronous work. If unavailable return refused/unknown rather than accepted. Map Content Security accepted receipt.jobId or committed assessment.id to assessmentRef, never verdict. Keep getEligibility exact StorageEligibilityFacet signature and use its existing ./contracts import. Mapping a Media callback cannot fabricate durable grants or skip admission/exposure.
