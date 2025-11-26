# Shared Jobs — Design & Technical Specification

Version: 1.0
Date: 2025-11-26

## Summary

This document describes a production-ready design for a multi-tenant "Shared Jobs" feature for Allotrac. The goal is to enable one tenant (the parent/origin) to create and share jobs, templates, and workflows with other tenant(s) (children/executors) such that: the parent remains the single source-of-truth for canonical job data, while child tenants receive local job documents for execution, routing, and integrations (drivers, dispatchers, marketplaces). The system is designed for auditability, eventual consistency, robust conflict handling, and controlled permissions.

## Goals

- Allow tenants to share jobs or workflow templates with one or more other tenants.
- Ensure a single source-of-truth (parent job) with child-local job documents for execution.
- Deliver reliable real-time sync with persisted events for replay and recovery.
- Support marketplace/freight matching, subcontractors, and customer portals.
- Preserve per-tenant data separation, auditing, and permission controls.

## Key Concepts & Terminology

- Parent job (source): The canonical job document owned by the sharing tenant. Holds authoritative business data, templates, and long-lived state.
- SharedJob (metadata): A small metadata document recording sharing relationships, permissions, snapshot, and sync policy.
- Child job (local): Tenant-local job document created for executors — used for routing, allocation, driver app, and execution lifecycle.
- JobSyncEvent: Durable event record used to persist every change that must be propagated to children (and optionally back to parent in approval flows).
- Sync Agent: Background worker (or server process) that reads JobSyncEvents, publishes to Pub/Sub, and applies transformations to child DB(s).

## Data Model (proposed MongoDB / Mongoose schemas)

Note: adapt field names and types to match existing `graph-api/src/entities/jobs/types.ts` where appropriate. All schemas include tenant scoping by your existing `makeModel` pattern (adds `_tenantId`).

1) SharedJob (collection: `shared_jobs`)

`{`
  `_id: ObjectId,`
  `parentTenantId: string, // tenant id of origin`
  `parentJobId: ObjectId, // canonical job id in parent`
  `childTenantIds: [string], // tenants granted access`
  `permissions: { // optional, per-child override allowed in future`
    `default: { read: true, write: false, execute: true }`
  `},`
  `sharedSnapshot: { /* canonical snapshot of fields to copy downstream (price, items, notes, workflowTemplateId, etc) */ },`
  `workflowTemplateId?: ObjectId, // template reference from parent`
  `syncPolicy: { // optimistic defaults`
    `realtime: true, // push changes immediately`
    `persistedEvents: true, // always create JobSyncEvent`
    `allowChildUpdates: false, // whether child can propose updates back`
    `conflictResolution: 'parent-wins' // or 'last-writer' or custom`
  `},`
  `status: 'active' | 'revoked' | 'archived',`
  `createdAt, updatedAt, createdBy`
`}`

2) Child Job (collection: `jobs` in child tenant)

Child-local documents include a pointer back to the parent and a local execution state.

`{`
  `_id, // local id`
  `parentJobId: ObjectId, // parent canonical id`
  `parentTenantId: string,`
  `sharedJobId: ObjectId, // pointer to the SharedJob metadata`
  `snapshot: { /* fields copied from parent and kept in sync per policy */ },`
  `localState: { // allocation/driver/eta specific`
    `assignedDriverId?: string,`
    `route: {...},`
    `localNotes: string[],`
    `status: 'pending' | 'accepted' | 'in_progress' | 'completed' | 'cancelled'`
  `},`
  `version: number, // optimistic concurrency for child-local updates`
  `createdAt, updatedAt`
`}`

3) JobSyncEvent (collection: `job_sync_events`)

Persisted event log for auditing and recovery.

`{`
  `_id,`
  `parentJobId: ObjectId,`
  `sharedJobId: ObjectId,`
  `eventType: 'share'|'update'|'revoke'|'child-update'|'comment'|'assignment',`
  `payload: { /* delta or full snapshot */ },`
  `targetTenants: [string],`
  `status: 'pending'|'applied'|'failed',`
  `attempts: number,`
  `createdAt, processedAt`
`}`

## Sync Architecture

- On parent job create/update: create or update `SharedJob.sharedSnapshot` and write a `JobSyncEvent` with eventType `share` or `update`.
- Sync Agent consumes pending JobSyncEvents, resolves target tenants, and uses each tenant's DB connection (via `makeModel`) to apply the transformed snapshot to child tenants' `jobs` collection, creating child-local jobs if necessary.
- After successful application, the agent marks JobSyncEvent.status = `applied` (with processedAt) and publishes an event message on Pub/Sub (Redis, NATS, or another broker) for realtime subscriptions.
- If realtime is enabled, the parent GraphQL mutation also publishes a lightweight pub/sub message to speed up notifications; the persisted JobSyncEvent is still the durable source for retries and audits.
- Use exponential backoff and dead-letter tables for events that fail to apply to a child tenant (eg. schema mismatch, permission changed).

Conflict handling

- Default: `parent-wins` for any field listed in `sharedSnapshot`.
- Allow child-local fields (in `localState`) to be updated independently by child tenants (driver assignments, route telemetry).
- If `syncPolicy.allowChildUpdates` is true, child updates create `JobSyncEvent` with eventType `child-update` which can be routed back to parent for manual or automated merge.

## Permissions & Security

- Only a tenant admin with `share:job` permission may create a `SharedJob`.
- `SharedJob` includes per-tenant permissions and can be restricted to read-only for specific children.
- GraphQL middleware must enforce scoping: requests are validated against `_tenantId` and `SharedJob` membership before allowing access to child job details.
- Sensitive fields (customer PII, billing payment tokens, internal notes) should be excluded from `sharedSnapshot` unless explicitly allowed.
- All inter-tenant traffic should be authenticated and authorized by the internal service account. Use mTLS or an authenticated message broker for inter-service comms where available.

## GraphQL API Surface (high-level)

Queries

- `sharedJob(id: ID!): SharedJob` — fetch metadata (must be in caller's tenant or a tenant that the caller is a member of).
- `sharedJobs(filter: SharedJobFilter): [SharedJob]` — list shares owned by or shared with current tenant.

Mutations

- `createSharedJob(input: CreateSharedJobInput): SharedJob` — create share from parent job, returns metadata and triggers sync event.
- `updateSharedJob(id, input): SharedJob` — update snapshot or permissions; creates JobSyncEvent type `update`.
- `revokeSharedJob(id, reason): SharedJob` — mark as `revoked` and generate `revoke` event.
- `acceptSharedJob(shareId): Job` — called by child tenant to accept a share; creates child-local job and returns its ID.
- `childUpdateJob(childJobId, delta): Job` — child-local change; if policy allows, create `child-update` event for parent.

Subscriptions

- `sharedJobUpdates(shareId)` — push lightweight notifications; subscribe for UI updates. Use event payloads referencing `jobSyncEventId` and let client fetch full doc via query.

Auth considerations

- For cross-tenant calls (parent writing to child's DB) operations are performed by the Sync Agent using a service-level credential — these must be recorded in JobSyncEvent for audit.

## Migration & Backfill Plan

1) Backfill SharedJob documents for existing ad-hoc sharing: scan `jobs` for `sharedTo` or `siteIds` fields and create `shared_jobs` entries with a best-effort snapshot.
2) For previously-shared jobs that already exist in child DBs, populate `childJob.parentJobId` and `childJob.sharedJobId` so future syncs are idempotent.
3) Enable `persistedEvents` for all shares and start the Sync Agent in dry-run mode for initial period to collect telemetry and surface failures.
4) Gradually enable realtime sync for low-risk tenants; monitor failures and roll forward.

Rollback strategy

- If a bug causes bad propagation, use the JobSyncEvent log to recompute rollback events (create compensating events) or revoke shares.

## Marketplace / Freight Matching & Subcontractor Flows

- Parent posts share metadata to internal marketplace when `sharedJob.marketplaceListing = true`.
- Executor tenants can `acceptSharedJob` to create child-local jobs; acceptance may include a bid, price negotiation, or SLA acceptance.
- Support partial acceptance: allow child to accept specific job-items/lines; record partial acceptance in JobSyncEvent.
- For subcontractor tiers, allow parent to share with an aggregator tenant; aggregator can further share to subcontractors with their own SharedJob entries that reference the upstream parent.

## UI Workflows (high level)

- Parent tenant (Dispatcher): Create job → choose "Share" → pick tenants (or marketplace) → set permissions and price/terms → Save.
- Child tenant (Executor): Notification (UI or webhook) → review snapshot → Accept or Decline → on Accept, child-local job is created and visible in dispatch/driver app.
- Driver app: interacts only with child-local `jobs` collection (no cross-tenant reads), and reports status and telemetry; these may be synced back as `child-update` events if policy allows.

## Observability & Monitoring

- Metrics
  - `job_sync_events_total{status}`
  - `job_sync_event_latency_seconds` (time from creation to applied)
  - `job_sync_event_failures_total{tenant}`
- Logging
  - Emit structured logs for each JobSyncEvent processing attempt including `sharedJobId`, `parentJobId`, `targetTenant`, `attempts`, `duration`.
- Tracing
  - Use distributed tracing across write → jobSyncEvent → Sync Agent → child DB apply.
- Alerts
  - Alert on sustained backlogs in JobSyncEvent `pending` queue, or repeated `failed` events for a tenant.

## Testing Strategy

- Unit tests for transformation logic that maps parent snapshot → child job.
- Integration tests:
  - Simulate parent update and assert child-local job created/updated.
  - Failure injection (child DB unreachable) to ensure retries and dead-letter behavior.
- End-to-end: provision ephemeral tenant DBs and run Sync Agent against them.

## Rollout Plan

1) Implement `SharedJob` schema and JobSyncEvent persistence (no realtime). Deploy backend migration.
2) Run Sync Agent in dry-run (log-only) to validate mapping and surface schema issues.
3) Backfill existing shares into `shared_jobs` and mark backfill-complete once audited.
4) Enable persisted sync for a subset of tenants (canary) and verify success metrics.
5) Enable `acceptSharedJob` flow and monitor operational metrics.
6) Gradually enable realtime Pub/Sub notifications for better UX.

## Security & Compliance Notes

- Ensure minimal snapshot: share only fields necessary for execution to minimize PII exposure.
- Record an audit trail for every cross-tenant change in `job_sync_events`.
- Apply tenant-level encryption at rest as required by policy.

## Implementation Checklist (developer-facing)

- [ ] Add `shared_jobs` Mongoose model and migration.
- [ ] Add `job_sync_events` collection and persistence.
- [ ] Implement GraphQL mutations/queries/subscriptions for create/update/revoke/accept.
- [ ] Implement Sync Agent (read events → transform → apply to child tenant DBs).
- [ ] Add middleware `enforceSharedJobPermissions` to GraphQL resolvers.
- [ ] Add metrics, logging, and tracing for sync pipeline.
- [ ] Create backfill script and dry-run mode for Sync Agent.

## Meeting Prep — 5-slide summary (for Megan & Joel)

Slide 1 — Problem & Goal
- Problem: customers need to share jobs across tenants while retaining control and auditability.
- Goal: enable reliable, auditable, secure job sharing with minimal parent-owner changes.

Slide 2 — High-level Architecture
- Parent job (source) → SharedJob metadata & JobSyncEvent → Sync Agent → child job (local)
- Realtime Pub/Sub for notifications + persisted JobSyncEvent for durability

Slide 3 — Data Model & Permissions
- `SharedJob` metadata, `JobSyncEvent` durable log, `child job` local execution docs
- Permission model: share, read-only, allow-child-updates toggle

Slide 4 — Marketplace & Subcontractor Flow
- Parent lists share on marketplace, children accept with bids
- Aggregators allowed to re-share (with clear lineage tracking)

Slide 5 — Rollout & Risks
- Staged rollout: dry-run → canary tenants → full rollout
- Operational risks: event backlog, tenant DB schema mismatch, PII leakage

## Next Steps / Options for Publishing

- I can commit `docs/Shared-Jobs.md` to the repo (done). Optionally I can also:
  - Open a PR for review.
  - Create the GitHub Wiki page (requires push access to the wiki or manual paste).
  - Generate a 5-slide PPTX summarizing the design.

---

If you'd like, I can also create a short PR with tests scaffolding for the `job_sync_events` model, or generate the 5-slide deck now. Tell me which you prefer next.
