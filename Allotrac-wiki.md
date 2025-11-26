Shared Jobs (design)
Purpose: design for sharing jobs between Allotrac tenants (parent → child), enabling child allocation & completion while keeping parent and child live data in sync, enforcing permissions, and remaining extensible for customer/subcontractor portals, freight matching and e-commerce.

Summary (TL;DR)
Parent job remains the canonical source of truth for job data and workflow templates.
Introduce a SharedJob object to capture sharing metadata, permissions, workflow reference and a minimal public snapshot.
Child tenants execute the job using a child-local Job (child job) that links back to parentJobId. Child does allocation, driver-app updates and completion locally.
A reliable event-driven sync layer (persisted JobSyncEvent + Redis Pub/Sub) keeps parent and child views synchronized; sync policies and permissions decide what flows both ways.
Permission checks enforced at GraphQL resolver middleware, with DB-level protections and UI-level disabling of actions.
Extensible to marketplace/bids, freight matching, customer portal and e-commerce.
Goals & Requirements
Parent site provides job data & job-type workflow.
Child site can allocate and complete job using its driver app or allocation screen.
Parent and child see live updates; syncing is reliable and auditable.
Permissions enforce which fields/operations the child can perform.
Architecture must be adaptable for customer portal, subcontractor portal, freight matching, and e-commerce.
High-level Architecture
Parent [Job](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (canonical) — existing Job record living in parent tenant DB.
SharedJob (new collection) — metadata about sharing, permissions, workflow reference, minimal public snapshot for listing/marketplace.
Child Job — created in child tenant DB when child accepts/executes the job (links back to parentJobId).
Sync Bus — Redis Pub/Sub (low-latency) + JobSyncEvent persisted collection for reliability, retries, DLQ.
GraphQL Layer — resolvers + middleware to enforce permissions and orchestrate sharing/sync operations.
Realtime UI — GraphQL subscriptions for live updates.
Diagram (concept):
Parent Job <- SharedJob -> Child Job

parentJob holds full job + workflowTemplateId.
SharedJob holds permissions, snapshot, sync rules.
Child creates a childJob on accept; sync events keep parent informed.
Key Design Decisions (short)
Keep parent as source-of-truth for workflow & schema.
Use a lightweight SharedJob instead of full duplication for fast marketplace queries and clear permissions.
Child-local Job for execution gives the child full control over allocation/driver app behavior without cross-tenant writes.
Event-driven, persisted sync ensures reliability and traceability.
Per-shared-job syncPolicy and permissions control direction and conflict handling.
Data Models (concise)
Below are the essential fields. Use these as the basis to implement Mongoose/GraphQL types.

Parent [Job](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (existing)
Keep existing Job model.
Add optional relationships and metadata.syncEnabled flags if not present.
SharedJob (new collection) - core fields
[parentJobId: ObjectId](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (required)
[parentTenantId: ObjectId](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (required)
[childTenantIds: ObjectId[]](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (one or many)
sharingType: enum('subcontractor','customer_portal','freight_match','marketplace','ecommerce')
sharedSnapshot: { pickupLocation, deliveryLocation, pickupDate, deliveryDate, itemsSummary, sanitizedCustomerData }
[workflowTemplateId: ObjectId](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (parent workflow reference)
permissions: { canEditAllocation, canEditStatus, canEditItems, canViewCustomerDetails, editableFields[] }
syncPolicy: { direction: 'parent->child'|'bi'|'child->parent', conflictResolution: 'parentFirst'|'childFirst'|'version'|'manual' }
[childJobIds: ObjectId[]](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (created child jobs)
[status](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), lastSyncedAt, createdAt, updatedAt
Child Job (child tenant collection)
[_tenantId](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) = child tenant
[parentJobId: ObjectId](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[metadata.originalSharedJobId: ObjectId](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
metadata.syncEnabled: boolean
Child job has lifecycle fields (assigned, started, completed), driver app POD attachments, local assignments, and participant-specific fields.
JobSyncEvent (audit + durability)
eventId, sharedJobId, sourceType ('parent'|'child'), sourceTenantId, targetTenantId, eventType (STATUS_CHANGED, JOB_ALLOCATED, ITEMS_UPDATED, JOB_COMPLETED, BID_SUBMITTED,...), changes (delta), version, processed, createdAt, processedAt, [error](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Example Mongoose Snippets
SharedJob schema (simplified):

Child job linking back to parent (simplified):

Sync Architecture & Flow
Objectives
Low-latency updates for live UI
Reliable persistence and retries
Clear audit trail & idempotency
Configurable direction & conflict policy
Components
Producer (parent or child) writes JobSyncEvent (persisted) + publishes to Redis channel for target tenant.
Consumer (target tenant service) subscribes to Redis channel, processes event(s), validates permissions, applies changes locally (or uses sync service to apply to parent).
Consumer writes back acknowledgment event, updates JobSyncEvent.processed and possibly SharedJob.lastSyncedAt.
Failures: Retries and DLQ; UI alerting and monitoring.
Example flow (Child allocation -> Parent aware)
Child writes local allocation changes to child job (driver app).
Child service creates JobSyncEvent with type JOB_ALLOCATED and delta e.g. [{ assignedVehicle, assignedDriver, eta }](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) and publishes tenant.parentTenantId.channel.
Parent sync consumer receives event, authenticates it, checks SharedJob.permissions.canEditAllocation. If permitted, parent updates SharedJob.participantExecutions or a participant slice inside parent job.
Parent publishes ack or sharedJobUpdated subscription event so parent UI refreshes.
Event format (example)
Permissions & Enforcement
Permission model (per SharedJob.permissions)
Booleans for high-level operations:
canEditAllocation — child may assign vehicle/driver
canEditStatus — child may update job status (inProgress, completed)
canEditItems — child may modify item quantities
canViewCustomerDetails — allow PII access
[editableFields: string[]](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) — field whitelist for fine-grained control
Enforcement layers
GraphQL middleware enforceSharedJobPermissions:
Look up SharedJob for given sharedJobId and [context.tenantId](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html).
Validate requested changes against permissions (including editableFields).
Reject with a permission error if not allowed.
DB-write gates:
Only the sync service (trusted) may update parent-owned data based on events — children never directly write parent tenant collections.
UI:
Allocation screen disables controls when permissions.canEditAllocation is false.
Audit:
All changes logged to SharedJobAudit or JobSyncEvent for traceability.
Example middleware pseudo-code
Child Allocation & Driver App Behavior
Child uses their normal allocation and driver flow against the child-local Job.
Child's allocation actions:
Update child Job (local DB)
Emit JOB_ALLOCATED sync event to parent
Parent receives event and shows updated participantExecutions in parent job UI
Completion:
Child completes job in their driver app
Child emits JOB_COMPLETED event; parent updates master status depending on syncPolicy
Visual indicators:
Shared jobs show a badge (e.g., "Shared by Tenant A") and show allowed actions based on permissions.
Marketplace & Freight Matching
Marketplace: create SharedJob with sharingType = 'marketplace' and sharedSnapshot sanitized. Bids recorded on SharedJob.bids. Accepting bid creates child Job in bidder's tenant (child-local job) and links to parent.
Freight matching: matching engine consumes sharedSnapshot + matchingCriteria. Matching triggers an invite SharedJob to selected tenant(s) with sharingType = 'freight_match'.
Customer portal: sharingType = 'customer_portal' with restricted permissions and ability for customers to request jobs.
E-commerce: sharingType = 'ecommerce' where orders create shared jobs; child execution integrates with fulfillment.
Sync Policies & Conflict Resolution
syncPolicy.direction:
[parent->child](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html): parent changes flow to child only
[child->parent](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html): child changes flow to parent only
bi: bidirectional sync
syncPolicy.conflictResolution:
parentFirst — parent wins conflicts
childFirst — child wins conflicts
version — optimistic concurrency using version numbers
manual — flag conflict and require manual resolution via UI
Implementation:
JobSyncEvent includes version. Consumers apply only events with higher or expected version. Conflicts set SharedJob.syncStatus = 'conflict' and create SharedJobConflict record for manual resolution.
APIs (GraphQL surface - summary)
Queries:

sharedJob(id: ID!): SharedJob
sharedJobsForTenant(tenantId: ID!, filter: SharedJobFilter): [SharedJob]
marketplaceSharedJobs(filter): [SharedJob]
Mutations:

shareJob(input: ShareJobInput!): SharedJob — create SharedJob
updateSharedJob(sharedJobId: ID!, changes: JSON!): SharedJob
acceptSharedJob(sharedJobId: ID!): ChildJob — creates child-local Job, sets up sync
rejectSharedJob(sharedJobId: ID!): SharedJob
emitJobSyncEvent(sharedJobId: ID!, event: JobSyncEventInput!): JobSyncEvent
submitBid(sharedJobId: ID!, bid: BidInput!): Bid
acceptBid(sharedJobId: ID!, bidId: ID!): { parentJob, childJob }
Subscriptions:

sharedJobUpdated(tenantId: ID!)
jobSyncEvent(sharedJobId: ID!)
Audit, Observability & Monitoring
Persist all JobSyncEvent records for replay / DLQ.
SharedJobAudit collection: who shared, who accepted, permission changes, revocations.
Metrics:
job_sync_latency_ms (parent→child and child→parent)
sync_failure_rate
sync_conflict_rate
shared_jobs_created_per_minute
Alerts:
Sync failure > X% per hour
Conflicts older than 24 hours
Unprocessed events > threshold
Migration & Rollout Plan
Phased rollout recommended:

Add Shared[Job](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) collection and optional fields to Job (backwards compatible).
Deploy GraphQL resolvers for shareJob, sharedJobsForTenant and read-only APIs.
Implement acceptSharedJob flow (create child job in child tenant).
Implement simple sync events (allocation/status) and consumer that applies to parent SharedJob.participantExecutions.
Add permissions middleware and integrate UI changes (allocation screen, driver app).
Add marketplace/bid flows and freight matching after stable base sync.
Pilot with one or two tenant pairs, iterate.
Migration steps:

Database migrations: add SharedJob collection; add indexes:
SharedJob.parentJobId, SharedJob.parentTenantId, SharedJob.childTenantIds, SharedJob.sharingType
Backfill sample sharedSnapshot for jobs to be shared.
Testing Strategy
Unit tests for:
enforceSharedJobPermissions middleware
JobSyncEvent producer/consumer logic
Integration tests:
Parent → child allocation sync
Child → parent status sync
Bid lifecycle (submit → accept → child job creation)
E2E:
Driver app completes job, parent UI shows updates
Load tests:
Sync bus under expected event rates
Security tests:
Ensure children cannot write to parent collections directly
PII masking enforcement
Security & Compliance
PII access controlled via permissions.canViewCustomerDetails.
Child never writes parent tenant DB directly; sync service is a trusted write path.
All events signed and authenticated; rate-limits on publishing.
Audit logs for GDPR/traceability.
Access controls enforced at GraphQL middleware and service-level.
Examples & Use Cases
1) Subcontractor flow (simple)
Tenant A shares Job (creates SharedJob with canEditAllocation = true, canEditStatus = true).
Tenant B sees shared job -> accepts -> acceptSharedJob creates a child-local Job in Tenant B.
Tenant B assigns vehicle & driver in their allocation UI (local update) → emits JOB_ALLOCATED event → parent gets allocation snapshot and realtime update.
Driver completes job -> child emits JOB_COMPLETED -> parent updates participant execution and optionally marks parent job complete (policy dependent).
2) Marketplace + bidding
Tenant A lists job to marketplace (creates SharedJob with sanitized snapshot).
Tenants B & C submit bids to SharedJob.bids.
Tenant A accepts bid from Tenant B -> acceptBid creates child Job in Tenant B and links to parent; subscription events notify both sides.
3) Freight matching
Parent enables freight_matching on SharedJob with matchingCriteria.
Matching service uses tenant vehicle availability and location to score matches.
Top matches receive invitation SharedJob and can accept -> child job created.
4) Customer portal
Customer creates request → parent receives job request (or creates SharedJob directly for an assigned hauler).
Customer sees job status as permitted by permissions (view-only or partial data).
Developer Hints / Implementation Notes
Use [makeModel(tenantId, ModelParams)](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (existing multi-tenant pattern) to read parent workflow template from parent tenant context while executing in child environment.
Keep sharedSnapshot minimal and indexed for marketplace queries.
Persist events to JobSyncEvent before publishing; this gives durability and ability to reprocess.
Use optimistic versioning for conflict detection (version field on SharedJob and JobSyncEvent).
Use strong typing & GraphQL validation for editableFields enforcement.
Suggested Files / Repo Layout (for documentation & prototypes)
docs/shared-jobs.md (this wiki page)
[types.ts](vscode-file://vscode-app/c:/Users/Allotrac_Developer/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (Mongoose & GraphQL types)
graph-api/src/entities/sharedJobs/resolvers.ts (queries & mutations)
graph-api/src/entities/sharedJobs/sync.ts (sync service skeleton)
scripts/migrate-add-sharedjob.js (migration template)
docs/meeting/shared-jobs-deck.md (meeting slides & notes)
Risks & Mitigations
Risk: Complex sync logic creates edge-case conflicts.
Mitigation: phased rollout, clear syncPolicy, manual conflict UI and daily reconciliation.
Risk: Permission misconfiguration exposing PII.
Mitigation: strict default permissions (deny), UI masking, audit logs.
Risk: High event volume overloads consumers.
Mitigation: shard by tenant channels and scale consumers horizontally; backpressure and batch processing.
Risk: UX confusion for shared vs local jobs.
Mitigation: prominent UI indicators and clear workflows + training.
Next Steps / Meeting Prep
If you want I will produce:

A 5-slide meeting deck (PPTX or markdown) summarising approach, decision points and a Q&A list for Megan & Joel.
A ready-to-paste GitHub Wiki markdown page (this page).
Suggested agenda for the call with Megan & Joel:

Problem recap & goals (2 min)
Architecture overview (5 min)
Permission & sync policies (5 min)
Marketplace & freight matching examples (5 min)
Rollout plan & risks (3 min)
Q&A (10–15 min)
Key Q&A to prepare:

Who must own/approve sync policies per tenant?
Which data fields are strict no-share (PII)?
Expected event volume & SLA for sync latency?
Which syncPolicy default for each sharingType?