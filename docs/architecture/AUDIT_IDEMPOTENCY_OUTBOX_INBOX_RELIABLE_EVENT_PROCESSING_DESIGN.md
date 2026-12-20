# Billing WhatsApp — Audit, Idempotency, Outbox/Inbox & Reliable Event Processing Design

**Project:** Cafe Billing + Customer Growth Platform  
**Checkpoint:** F0.1.7  
**Document ID:** F017-AUDIT-IDEMPOTENCY-RELIABLE-EVENTS  
**Status:** OWNER DECISIONS APPROVED — CONSOLIDATED DESIGN AUDIT PASSED — FORMAL CLOSURE APPROVAL PENDING — IMPLEMENTATION NOT AUTHORIZED  
**Version:** 0.2  
**Design branch:** design/f0-1-7-audit-idempotency-event-processing  
**Target stack context:** Django + Django REST Framework, Neon PostgreSQL; provider-neutral workers and integration adapters  
**Design scope:** Durable audit history, command idempotency, transactional outbox, inbound webhook inbox, event contracts, asynchronous delivery, retries, dead-letter/replay, retention and operational controls.

---

## 1. Purpose

F0.1.7 defines the shared reliability and evidence foundation required by all business domains. It converts the high-level principles already approved in F0.1.2 and the semantic requirements referenced by F0.1.4–F0.1.6 into one coherent implementation-ready design.

The foundation must ensure that:

1. A committed domain mutation cannot silently lose a required event or audit record.
2. Retried client commands do not repeat the protected logical operation.
3. Duplicate provider callbacks and inbound events do not repeat domain effects.
4. External network calls never occur inside the database transaction that commits a domain mutation.
5. Asynchronous delivery survives process crashes, worker restarts, transient outages and uncertain provider outcomes.
6. Audit evidence remains append-oriented, tenant-scoped, minimized and independently governed from transient delivery state.
7. Event consumers can safely process at-least-once deliveries.
8. Operators can diagnose, reconcile and replay failed work without unsafe direct database edits or cross-tenant disclosure.

**Core reliability principle:** PostgreSQL transactions provide atomic persistence of domain state and required local records. External systems are outside that transaction boundary. The platform therefore uses durable intent, at-least-once delivery, idempotent consumers and reconciliation—not a false promise of universal exactly-once execution.

## 2. Binding inputs and inherited decisions

This design is subordinate to the following approved baselines:

| Input | Binding contract for F0.1.7 |
|---|---|
| Blueprint v1.0 | Offline-first; transaction integrity; tenant isolation; idempotency; auditability; provider isolation; privacy-by-design; exportability |
| Market Truth v1.0 | Cafe transaction data is the source of customer signals; reliable retention workflows must not compromise billing correctness |
| F0.1.1 | Business is tenant root; server-derived tenant context; tenant-owned data isolation; RLS is defense in depth |
| F0.1.2 | Neon PostgreSQL; one shared database/schema; UUIDs; UTC timestamps; short transactions; transactional outbox/inbox; scoped idempotency; append-oriented audit |
| F0.1.3 | Global User; Business/Membership/Outlet identity; same-Business relationships; lifecycle invariants; no blanket cascade deletion; immutable identity |
| F0.1.4 | Security event semantics; authoritative session and account lifecycle; immediate revocation; secret redaction; event envelope expectations; legal retention periods remain unselected |
| F0.1.5 | Authorization event semantics; tenant/Outlet-aware audit access; policy-change events; fail-closed authorization; stale positive cache cannot authorize |
| F0.1.6 | Invitation/membership/ownership events; atomic mutation + outbox; delivery independent of invitation state; idempotent retry; no token/OTP/session secret in events |

No inherited decision is silently changed by this document. If a conflict is found, it must be recorded as a cross-document finding and resolved by explicit owner approval.

## 3. Scope

### 3.1 In scope

- Audit event semantics, logical schema, immutability and access boundaries.
- Domain event envelope, event type catalogue governance and schema evolution.
- Transactional outbox and delivery fan-out/attempt state.
- Inbound webhook inbox, authenticity verification boundary and duplicate detection.
- Command/API idempotency records, payload fingerprints and replay semantics.
- Consumer idempotency and event processing state.
- Worker claiming, leases, concurrency, retry, backoff and poison-message handling.
- Per-aggregate ordering and causal/correlation metadata.
- Dead-letter inspection, controlled replay, reconciliation and operational runbooks.
- Tenant mapping, privacy, secret redaction, retention classes and legal holds.
- Metrics, logs, traces, alerting, backup/restore and recovery requirements.
- Cross-module integration contracts and proposed regression scenarios.

### 3.2 Explicitly out of scope

- Domain-specific business rules for orders, bills, tax, payments, refunds, inventory, customer identity, consent, campaigns or WhatsApp content.
- The exact API route/middleware/cookie/header/CSRF/CORS conventions owned by F0.2.
- Payment-provider settlement, ledger and refund state machine owned by F0.7.
- WhatsApp provider selection, templates and business delivery policy owned by F0.11.
- Offline device authentication and local queue implementation owned by the offline/POS checkpoint.
- Platform support identity, impersonation and break-glass authorization workflow owned by F0.1.8.
- Legal determination of numeric retention periods, statutory basis, erasure exceptions and jurisdiction-specific obligations.
- Production credentials, infrastructure provisioning, queue broker selection, provider account setup and deployment.
- SQL/DDL, Django models, migrations, services, APIs, workers, executable tests or operational configuration.

### 3.3 Design-only boundary

This document specifies logical entities, relationships, states, invariants, contracts and proposed acceptance scenarios. It does not authorize executable implementation, schema creation, test execution, provider calls, deployment, merge or branch promotion.

## 4. Architecture overview

### 4.1 Logical architecture

    Client/API command
          |
          v
    Authentication + tenant/permission validation
          |
          v
    Domain application transaction
       |          |             |
       |          |             +--> Idempotency result
       |          +----------------> Append-only audit event (when required)
       +---------------------------> Domain state mutation
       +---------------------------> Outbox event + delivery intent
          |
          v
       COMMIT
          |
          v
    Outbox dispatcher / worker
          |
          +--> Internal event consumer
          +--> Email / WhatsApp / external provider adapter
          +--> Cache/policy invalidation consumer
          +--> Future reporting/integration consumers
          |
          v
    Delivery attempts + consumer inbox/dedup state
          |
          v
    Reconciliation / metrics / alerts / controlled replay

    External provider webhook
          |
          v
    Signature/authenticity verification
          |
          v
    Provider-account-to-Business mapping
          |
          v
    Inbox receipt + deduplication
          |
          v
    Async inbox processor
          |
          v
    Domain transaction + audit/outbox + processed state

### 4.2 Separate but coordinated record families

The design deliberately separates six coordinated record families. The delivery family contains two distinct logical records (OutboxDelivery and DeliveryAttempt), so the model defines seven logical record types:

1. **AuditEvent:** durable evidence of a security, financial, consent, administrative or other governed action. Append-oriented and retained under an approved policy.
2. **OutboxEvent:** immutable event intent committed with a domain transaction for reliable downstream processing.
3. **OutboxDelivery / DeliveryAttempt:** mutable operational state for delivery to a specific destination or consumer.
4. **InboxEvent:** receipt and processing state for an external event, including verification and deduplication.
5. **IdempotencyRecord:** request-level protection against repeated client commands, distinct from event deduplication.
6. **ConsumerReceipt:** durable per-consumer deduplication and processing evidence, distinct from delivery-attempt state.

One domain transaction may create an AuditEvent, OutboxEvent and completed IdempotencyRecord atomically. They must not be collapsed into one mutable table because their access, retention, lifecycle and operational purposes differ.

## 5. Core invariants

1. Required domain state, required audit evidence, required outbox event and idempotency completion are committed atomically in one database transaction.
2. If a required record cannot be persisted, the transaction rolls back. Critical/security/financial/consent operations must never succeed without their required durable evidence.
3. No provider/network call occurs while the domain transaction or a row lock is open.
4. Outbox delivery is at-least-once. A consumer must be idempotent.
5. Exactly-once external side effects are not guaranteed. Unknown provider outcomes require reconciliation, not blind resend.
6. An event ID is stable across all delivery attempts and retries.
7. A retry does not create a new logical event or new business operation.
8. Inbox deduplication is scoped to the verified provider account/source and provider event identity.
9. Client-supplied tenant identifiers, provider payload tenant claims and event metadata never establish authorization by themselves.
10. Every tenant-owned operational record is Business-scoped and every cross-record relationship is same-Business validated.
11. Audit history is append-oriented; ordinary application roles cannot update or delete committed audit facts.
12. Delivery state changes never rewrite the immutable event envelope or historical audit event.
13. Replays are explicitly authorized, reasoned, scoped and audited.
14. Retention and legal holds are enforced consistently across primary records, archives, backups and derived copies.
15. Logs, metrics and traces must not become a shadow database of secrets or unnecessary personal data.

## 6. Logical data model

The following are logical entities, not approved physical table names or DDL.

### 6.1 AuditEvent

Purpose: immutable evidence of a governed action or security-relevant outcome.

Core attributes:

- UUID event identity.
- Optional Business ID; NULL only for explicitly global/platform events.
- Optional Outlet ID, subject to same-Business validation.
- Actor type and opaque actor reference (User, membership, system service, provider or approved platform actor).
- Action/event code and catalogue version.
- Target/resource type and opaque resource reference.
- Outcome (success, denied, rejected, failed, requested, approved or other controlled outcome).
- Controlled reason code; free-text reason only where necessary and explicitly bounded.
- Occurred-at UTC timestamp generated by trusted server/database path.
- Request ID, correlation ID and causation ID where available.
- Source channel and initiating service.
- Policy/permission version where relevant.
- Allowlisted before/after metadata or minimal change summary where justified.
- Data classification and retention class.
- Optional legal-hold reference and integrity/archive reference.

Rules:

- No raw passwords, OTPs, session/refresh credentials, invitation tokens, token digests, API keys, provider secrets, full payment credentials or unrestricted request bodies.
- Avoid full customer messages, full email addresses, phone numbers and document contents unless a documented legal/operational requirement is approved.
- Store stable opaque references where possible; do not duplicate mutable domain objects into the audit record.
- Before/after data must use an explicit field allowlist and redaction policy.
- Audit rows are append-only. Corrections are represented by a subsequent corrective event, never by rewriting the original fact.
- Audit readers are subject to F0.1.5 permissions, Business and Outlet scope, purpose limitation and F0.1.8 platform-support controls.
- Audit access itself is audited.

### 6.2 OutboxEvent

Purpose: immutable event intent committed with the source domain transaction.

Core attributes:

- UUID event ID.
- Event type and schema version.
- Occurred-at UTC timestamp.
- Optional Business ID and Outlet ID.
- Aggregate type, aggregate ID and aggregate sequence/version where ordering is required.
- Actor type/reference and subject type/reference.
- Correlation ID, causation ID and request ID.
- Source module/service.
- Event classification and retention class.
- Minimal event payload or references to authoritative domain records.
- Payload schema/content hash for integrity and diagnostics.
- Creation transaction reference where available.

Rules:

- Event identity and envelope are immutable after commit.
- No raw credentials, bearer tokens, OTPs, secrets or unrestricted request bodies.
- Prefer opaque IDs and changed-field summaries over copying entire domain records.
- A consumer must re-authorize any subsequent domain read; possession of an event is not tenant authorization.
- Event payloads are versioned and validated against a registered event contract.

### 6.3 OutboxDelivery

Purpose: operational delivery state for one event and one destination/consumer.

Core attributes:

- UUID delivery identity.
- Outbox event ID.
- Destination/consumer key and contract version.
- State and attempt count.
- Next-attempt timestamp.
- Lease owner, lease expiry and fencing/version token.
- Last attempt time and last controlled error classification.
- Provider receipt/reference where applicable.
- Delivered/processed timestamp.
- Dead-letter timestamp and reason code.
- Created/updated UTC timestamps.

A single event may have multiple deliveries. Delivery state must not be stored by mutating the immutable OutboxEvent.

### 6.4 DeliveryAttempt

Purpose: append-oriented record of each attempt, including uncertain outcomes.

Core attributes:

- UUID attempt ID and OutboxDelivery ID.
- Attempt number and start/end timestamps.
- Worker identity/version.
- Attempt outcome: accepted, confirmed, transient failure, permanent failure, timeout/unknown, or cancelled.
- Sanitized provider response code and internal error category.
- Provider request/receipt reference when safe.
- Duration and retry decision.
- No secrets or full provider credentials.

Attempt history is append-only or otherwise protected against destructive alteration. A later attempt does not erase earlier uncertainty.

### 6.5 InboxEvent

Purpose: durable receipt of an external event before domain processing.

Core attributes:

- UUID internal inbox ID.
- Provider/source identity and verified provider-account reference.
- Provider event ID or stable source deduplication key.
- Optional Business ID resolved from trusted server-side provider-account mapping.
- Received-at UTC timestamp.
- Signature/authenticity verification outcome and verification profile/version.
- Payload hash and minimal normalized payload.
- Encrypted/minimized raw payload reference only where a specific provider contract requires it.
- Processing state, attempt count, next-attempt time and lease metadata.
- Processed-at timestamp, result reference and controlled failure/dead-letter reason.
- Correlation/causation references where available.

Unique identity must be based on verified provider/source scope plus provider event ID. A provider's claimed Business ID is never trusted as the mapping authority.

### 6.6 IdempotencyRecord

Purpose: protect one logical command from duplicate submission.

Core attributes:

- UUID record ID.
- Scope dimensions: tenant/global scope, authenticated actor/client/device/provider principal, operation code/version and key digest.
- Request payload fingerprint and fingerprint algorithm/version.
- State: IN_PROGRESS, COMPLETED, FAILED_RETRYABLE or terminal rejection as explicitly defined by operation policy.
- Owner/lease/version metadata for in-progress recovery.
- First-seen and completion timestamps.
- Result reference and safe replay response snapshot/reference.
- Expiry/retention class and legal-hold reference where applicable.

The raw idempotency key is not an authorization credential. Prefer storing a keyed digest rather than the raw client key. A request fingerprint must be canonicalized deterministically and exclude volatile transport fields that do not alter logical intent.

### 6.7 ConsumerReceipt

Purpose: deduplicate event handling by a named consumer.

Core attributes:

- Consumer identity/version.
- Event ID.
- Processing state and timestamps.
- Result/reference to the committed consumer effect.
- Controlled failure classification and retry metadata.

Unique constraint concept: one effective receipt per consumer identity/version and event ID. Consumer version changes must have an explicit replay/migration policy; a new consumer version must not accidentally reapply old side effects.

## 7. Relationships and tenancy

- AuditEvent, OutboxEvent, OutboxDelivery, DeliveryAttempt, InboxEvent, IdempotencyRecord and ConsumerReceipt are operational records; each must be classified as Business-owned, global/system-owned or provider-owned.
- A tenant-owned record carries non-null Business ID except explicitly documented global/system exceptions.
- Same-Business composite relationships apply wherever both parent and child are tenant-owned.
- Global events must explicitly declare their global classification and must not be used to bypass tenant-scoped audit access.
- Provider account mapping is a trusted server-side relationship to Business/Outlet, not a value taken from the webhook body.
- A provider callback with an unknown, inactive or ambiguous account mapping is quarantined/rejected without disclosing tenant existence.
- Business closure does not cascade-delete audit, financial, consent or integration evidence.
- Membership/actor references may become inactive or unavailable over time; preserve immutable actor identity references and a minimal historical display snapshot only where necessary and approved.
- System actors must be explicit service identities, not fake human User records.
- Platform support events remain separate from tenant membership and require F0.1.8 authorization and audit.

## 8. Event envelope and event catalogue

### 8.1 Required envelope fields

Every durable domain/security event uses a common envelope containing:

| Field | Requirement |
|---|---|
| event_id | Globally unique stable UUID |
| event_type | Registered namespaced event code |
| schema_version | Positive version for the event payload contract |
| occurred_at | Trusted UTC instant when the source fact occurred |
| recorded_at | Trusted UTC instant when the durable event was committed |
| business_id | Required for tenant-owned events; absent only for approved global events |
| outlet_id | Optional, same-Business where present |
| aggregate_type / aggregate_id | Source aggregate identity when applicable |
| aggregate_version / sequence | Monotonic per-aggregate ordering marker where required |
| actor_type / actor_id | Opaque actor identity or explicit system/provider actor |
| subject_type / subject_id | Opaque affected subject/resource |
| correlation_id | End-to-end workflow/request correlation |
| causation_id | Event/command that directly caused this event, where known |
| request_id | Inbound request reference where available |
| source | Module/service/channel identifier |
| outcome / reason_code | Controlled values where meaningful |
| classification | Security/privacy classification |
| payload | Minimal versioned event-specific data |

Correlation, causation and request IDs are diagnostic lineage, not authentication or authorization tokens.

### 8.2 Event naming and ownership

- Use stable namespaced lower-case event codes, such as membership.role_changed or invitation.accepted.
- The domain module owns the meaning and emission conditions of its events.
- F0.1.7 owns common envelope, storage, validation, delivery, consumer deduplication and operational semantics.
- Event type names are never silently repurposed.
- Retired event names remain reserved and cannot be reused for a different meaning.
- Event catalogue changes require a reviewed contract version and compatibility assessment.
- Events are facts that have already happened; commands/requests must not be represented as completed facts.

### 8.3 Minimum inherited event catalogue

| Event family | Minimum semantic events | Source owner |
|---|---|---|
| Authentication/account | account lifecycle transition; credential/security change; session family revoked; security hold applied/released; verified identifier changed; security notification requested | F0.1.4 |
| Authorization | authorization denied/selected allowed; role/permission catalogue changed; membership role/scope changed; protected action requested/approved/denied; policy version changed | F0.1.5 |
| Invitation | invitation created/delivery requested/provider accepted/delivery failed/resent/cancelled/expired/declined/accepted | F0.1.6 |
| Membership | membership activated/suspended/reactivated/revoked/self-left; role changed; Outlet scope changed | F0.1.6 |
| Ownership | transfer requested/accepted/completed/cancelled/expired | F0.1.6 |
| Provider/integration | inbound event received/verified/rejected/processed; outbound delivery accepted/failed/unknown; provider account configuration changed | Owning integration module |
| Financial | bill/order/payment/refund/void/adjustment facts | F0.5–F0.7 |
| Customer/consent | customer identity/merge; consent granted/revoked; privacy export/deletion request and completion | F0.8 |
| Offline sync | sync batch received/accepted/rejected/reconciled; conflict detected/resolved | Offline/POS checkpoint |

This is a minimum cross-module catalogue, not authorization to implement every future domain event in F0.1.7. Domain checkpoints must finalize their own payload semantics and event triggers.

## 9. Audit event policy

### 9.1 Mandatory audit classes

Audit evidence is mandatory for at least:

- Authentication/security state and credential/identifier changes.
- Session revocation and security hold changes.
- Membership, role, permission and Outlet access changes.
- Invitation and ownership-transfer lifecycle changes.
- Platform support access and privileged actions.
- Financial posting, void, refund, settlement and adjustment actions.
- Consent grant, change, withdrawal and enforcement override attempts.
- Customer merge, sensitive profile access/change and privacy export/deletion.
- Provider-account, webhook secret/configuration and integration security changes.
- Data export, retention disposition, legal hold and erasure actions.
- Audit access, controlled replay, dead-letter resolution and operator intervention.

Routine high-volume low-risk reads need not create an individual audit row by default. F0.1.5 authorization telemetry may use sampled/aggregated operational signals for ordinary actions, while security-relevant denials and privilege escalation attempts remain auditable.

### 9.2 Audit outcomes

The audit contract must distinguish:

- requested/attempted;
- authorized/approved;
- committed/completed;
- denied/rejected;
- failed/rolled back;
- externally accepted;
- externally confirmed;
- unknown outcome requiring reconciliation.

An attempted operation must not be recorded as a successful domain mutation. A provider accepting a request is not the same as the recipient receiving or reading it. A committed mutation's mandatory audit fact is atomic with that mutation. A denied or pre-mutation attempt may be recorded independently because no domain mutation is being committed. If a transaction rolls back, any separately persisted failure/rollback evidence must be written only after rollback in a separate controlled audit transaction and must explicitly identify the operation as failed/rolled back; it must never imply that the domain effect committed. If that separate evidence is mandatory for the operation class and cannot be persisted, apply the relevant fail-closed policy.

### 9.3 Atomicity and fail-closed policy

For an operation designated audit-required:

1. Validate actor, tenant, permission, current domain state and step-up evidence.
2. In one short transaction, perform the domain mutation, insert the immutable audit event, insert required outbox event/delivery intents and finalize the idempotency outcome.
3. Commit all required records together.
4. If any required insert or invariant fails, roll back the domain mutation.
5. Do not call a provider before commit.

A durable audit/outbox outage must not permit an unrecorded critical/security/financial/consent mutation. Non-critical telemetry may be degraded only where its policy explicitly permits it; this exception must never be generalized to mandatory audit.

### 9.4 Append-only protection

- Application runtime roles must not have ordinary UPDATE/DELETE/TRUNCATE authority over committed audit facts.
- Corrections are new linked events with reason, actor and correlation.
- Administrative retention deletion is a separate controlled workflow with approvals, evidence and legal basis.
- Audit reads are tenant/Outlet/purpose scoped.
- Audit event payloads must not grant an audit reader access to the referenced domain record.
- Tamper-evidence/archive controls must be designed so that privileged operational access cannot silently rewrite historical evidence. The MVP logical control is append-only DB permissions plus independently protected backups/archives; stronger cryptographic chaining or external WORM storage requires a measured threat/compliance decision before implementation.

## 10. Command idempotency

### 10.1 Purpose and separation

Command idempotency protects a client/API command from duplicate submission. It is distinct from:
- event ID uniqueness;
- webhook inbox deduplication;
- consumer receipts;
- provider-side idempotency keys;
- domain uniqueness constraints.

All applicable layers may be required for one workflow.

### 10.2 Scope

The logical uniqueness scope is:

- Business ID or explicit global scope;
- authenticated actor/client/device/provider principal;
- stable operation code and operation contract version;
- keyed digest of the supplied idempotency key.

The exact scope may be narrower or broader only where the operation owner documents why. A key from one Business, actor, device or operation must not collide with another logical scope.

### 10.3 Payload fingerprint

- Canonicalize the semantic request body using a versioned deterministic algorithm.
- Include all fields that change the intended business effect.
- Exclude volatile transport headers, request IDs and irrelevant serialization differences.
- Normalize only according to the domain contract; do not silently normalize values that change meaning.
- Same scoped key + same fingerprint returns the original safe logical result.
- Same scoped key + different fingerprint returns a deterministic conflict and creates a security/operational signal where appropriate.
- Never reveal the original result to a different actor/tenant merely because a key is guessed or reused.

### 10.4 State and concurrency

Proposed states:

    IN_PROGRESS → COMPLETED
    IN_PROGRESS → FAILED_RETRYABLE
    IN_PROGRESS → TERMINAL_REJECTED

Two execution profiles remove ambiguity about when IN_PROGRESS is durable:

**Synchronous command profile**
- Claim/insert the idempotency key, validate the fingerprint, perform the domain effect and mark COMPLETED inside the same database transaction.
- IN_PROGRESS is an uncommitted transaction-local state; it is not exposed as a durable long-running record.
- Concurrent duplicates are serialized by the unique scope/key constraint and transaction behavior. After the first transaction commits, the duplicate reads and returns the completed result; if it rolls back, the duplicate may safely become the executor.
- A timeout after commit recovers the committed result; it never repeats the mutation.

**Asynchronous accepted-command profile**
- In one transaction, create the IN_PROGRESS record and durable command/outbox intent; the API returns an accepted/pending reference, not a claim that the domain effect is complete.
- A worker claims the command using a lease and fencing/version token. The domain effect, required audit/outbox records, result reference and transition to COMPLETED commit atomically.
- An expired lease is recoverable only after authoritative state reconciliation; a stale worker cannot commit after losing its fencing token.
- FAILED_RETRYABLE is used only when the operation contract permits another attempt without repeating a committed effect. TERMINAL_REJECTED is reserved for deterministic final rejection.

- Same scoped key + same fingerprint always resolves to one logical command/result.
- Same scoped key + different fingerprint returns a deterministic conflict.
- Terminal rejection behavior is operation-specific: deterministic authorization/validation failures may be replayed; transient infrastructure failures remain retryable.
- Store only the minimum safe response snapshot or a protected result reference. Do not retain unnecessary PII or secrets in replay data.

### 10.5 Retention and key reuse

- Idempotency retention must cover the maximum supported client retry/offline replay window and the operation's duplicate-risk window.
- Financial, offline sync and provider callback operations may require different retention classes; F0.7 and the offline/POS checkpoint must define their domain-specific minimums.
- Expiry must not permit an old key to recreate a duplicate high-impact operation. Use tombstones or domain-level uniqueness where required.
- Numeric periods remain subject to legal/compliance and domain-owner approval; F0.1.7 does not invent statutory retention periods.

## 11. Transactional outbox and delivery

### 11.1 Write path

For a synchronous domain command that emits an event:

1. Validate request and authoritative state.
2. Acquire required locks and revalidate after locks.
3. Claim/validate the scoped idempotency key inside the transaction.
4. Apply domain mutation.
5. Insert required AuditEvent.
6. Insert immutable OutboxEvent and one or more OutboxDelivery intents.
7. Mark IdempotencyRecord COMPLETED with the safe result reference.
8. Commit.
9. Dispatcher claims eligible deliveries and performs network/consumer work outside the domain transaction.
10. Persist each attempt and delivery outcome in a separate short transaction.

For an asynchronous accepted command, commit the IN_PROGRESS idempotency record and durable command/outbox intent together; the worker later commits the domain effect, required audit/outbox records and COMPLETED result atomically.

If the transaction rolls back, no domain effect or required event is visible for delivery. If the dispatcher crashes after the provider accepts but before local acknowledgement is committed, the outcome is uncertain and the same stable event is retried/reconciled according to the destination contract.

### 11.2 Delivery semantics

- MVP guarantee: at-least-once dispatch attempts for durable outbox deliveries.
- No claim of exactly-once external side effects.
- Stable event ID and destination idempotency reference are reused across retries.
- Consumers must maintain durable deduplication/receipt state.
- Provider-specific idempotency is used only when the provider contract supports it; absence of provider idempotency requires reconciliation and duplicate-tolerant business semantics.
- A provider timeout is UNKNOWN, not automatically FAILED.
- A provider acceptance receipt is not proof of final customer delivery or read status.

### 11.3 Delivery states

Proposed delivery states:

    PENDING → CLAIMED → DELIVERED
                  |       |
                  |       +--> terminal success for this destination contract
                  +--> RETRY_WAIT
                  +--> DEAD_LETTERED
                  +--> UNKNOWN_OUTCOME
                  +--> CANCELLED (only under explicit event/destination policy)

- CLAIMED is protected by a time-bounded lease and fencing/version token.
- A worker that loses its lease cannot overwrite a newer worker's result.
- UNKNOWN_OUTCOME must trigger provider lookup/reconciliation where supported before a potentially duplicative retry.
- DEAD_LETTERED means automatic processing stopped and operator/domain-owner review is required; it does not mean the event is deleted or forgotten.
- CANCELLED is permitted only when the business meaning allows cancellation and the destination has not already irreversibly accepted the effect.

### 11.4 Worker claiming and concurrency

- Workers claim bounded batches using a database-safe concurrent claiming strategy.
- Lease duration must exceed normal processing time but remain bounded; long operations renew leases safely.
- Fencing/version checks prevent stale workers from committing outcomes after lease loss.
- Network calls occur outside DB locks and transactions.
- Database transactions for claim, attempt creation and result update are short.
- Worker concurrency and batch size are bounded to protect the Neon connection pool and avoid noisy-neighbor impact.
- A tenant cannot monopolize the queue; fair scheduling or per-tenant quotas are required.
- Ordering is not global. Where required, order is preserved per aggregate using a sequence/partition key and one effective in-flight delivery per ordered stream.

### 11.5 Retry policy

- Classify failures as transient, permanent, throttled, configuration/authentication, unknown outcome or invalid event.
- Transient errors use bounded exponential backoff with jitter.
- Honor provider Retry-After guidance where safe and within policy.
- Permanent schema/contract/authentication errors are not retried indefinitely; they are dead-lettered and alerted.
- Retry profiles are destination/event-class specific; no single retry count is silently applied to every event.
- Maximum attempts, maximum event age, backoff ceiling and escalation thresholds are explicit configurable policy values approved before production.
- Retry never mutates the event payload or changes its event ID.
- A replay after correction is separately recorded and audited; it is not a hidden reset of history.

## 12. Inbound inbox and webhook processing

### 12.1 Receive and verify

1. Receive the provider callback over the approved transport boundary.
2. Enforce request size, content type, rate and timestamp/replay controls.
3. Verify signature/authenticity using the provider's documented canonical request rules and active secret/key version.
4. Resolve provider account through a trusted server-side mapping.
5. Resolve Business/Outlet from that mapping; ignore untrusted tenant claims in the payload.
6. Derive stable provider event identity and payload hash.
7. Insert InboxEvent under a unique provider/source/account/event identity.
8. Return the provider-required acknowledgement only after durable receipt is committed, according to the provider contract.
9. Process asynchronously and idempotently.

Invalid signatures, unknown accounts and malformed events must not create a trusted tenant event. Security telemetry may record a minimized rejection record without copying secrets or untrusted PII.

### 12.2 Inbox states

Proposed states:

    RECEIVED → VERIFIED → PROCESSING → PROCESSED
                  |            |
                  |            +--> RETRY_WAIT → PROCESSING
                  |            +--> DEAD_LETTERED
                  +--> REJECTED

- Duplicate provider event identity returns a safe acknowledgement and does not repeat the domain effect.
- Same provider event ID with a different payload hash is a security/integrity anomaly; quarantine and alert rather than overwrite the first receipt.
- A retryable processing failure preserves the original inbox identity and payload hash.
- A permanent schema/semantic failure is dead-lettered with a controlled reason code.
- A provider callback that cannot be mapped to a Business remains quarantined/rejected; no guessed tenant assignment is allowed.
- Raw webhook bodies are retained only when required for signature dispute/reconciliation and only encrypted, access-restricted and time-bounded under an approved retention class. Prefer normalized minimal fields plus payload hash.

### 12.3 Webhook authenticity and key rotation

- Provider-specific verification contracts are owned by the relevant integration checkpoint.
- Signature verification must be performed before trusted event processing.
- Timestamp/replay-window enforcement follows the provider's documented signing scheme.
- Secret rotation supports an overlap window with explicit active/previous key identifiers; secrets are held in a secret manager/configuration boundary, never in ordinary event payloads.
- Key rotation and provider-account mapping changes are audited.
- An invalid or unverifiable callback fails closed; do not bypass verification during provider outage.

## 13. Consumer processing and event ordering

### 13.1 Consumer transaction

A consumer should:

1. Claim the delivery/receipt.
2. Validate event schema and supported version.
3. Verify tenant and event ownership context.
4. Check ConsumerReceipt for prior successful processing.
5. Execute the consumer's local domain effect and create its own required audit/outbox records in one transaction.
6. Mark the receipt processed in that same transaction.
7. Commit.
8. Perform any subsequent external effect through its own outbox.

If the consumer effect and receipt cannot be committed atomically, the consumer must define an equivalent durable deduplication mechanism before release.

### 13.2 Ordering

- Do not promise total ordering across all events.
- Events requiring order carry aggregate identity and monotonic aggregate sequence/version assigned atomically with the source mutation.
- A consumer that requires ordered events must detect gaps and defer later events until the missing sequence is reconciled or explicitly resolved.
- Events without ordering requirements may process concurrently.
- Out-of-order provider callbacks are handled by provider/domain state transition rules, not by assuming arrival order equals occurrence order.
- Domain checkpoints define which aggregates require strict ordering and which permit eventual convergence.

### 13.3 Schema compatibility

- Additive optional fields may be backward compatible only when consumers tolerate unknown fields.
- Removing/renaming fields, changing meaning, changing requiredness or altering enum semantics is a breaking contract change.
- Breaking changes require a new schema version and a documented consumer migration/dual-read or dual-publish plan.
- Consumers must reject unsupported schema contract versions safely and dead-letter with an actionable reason.
- Event catalogue entries and schemas are version controlled and reviewed; historical events remain interpretable.

## 14. Dead-letter, replay and reconciliation

### 14.1 Dead-letter policy

Dead-lettering is a controlled operational state, not deletion.

Each dead-letter record must preserve:
- original event/inbox identity;
- destination/consumer and contract version;
- attempt history and sanitized failure classification;
- first/last failure timestamps;
- tenant scope;
- operator-visible remediation category;
- replay eligibility and required owner/domain approval.

### 14.2 Replay controls

- Replay requires a permissioned operator action and a reason.
- Replay must be Business-scoped and destination/event-type scoped.
- High-impact financial, consent, security and ownership events require domain-owner approval or an explicitly approved runbook.
- Replay uses the original immutable event ID for the same logical event and records a separate replay attempt/audit event.
- If the intended effect has already happened, reconciliation marks it as already applied; it must not repeat the effect.
- Payload correction is not an in-place mutation. A corrected business fact requires a new versioned/corrective event linked to the original.
- No bulk replay across tenants without explicit bounded scope, dry-run preview, approval and rate limits.
- Manual database edits are not an ordinary replay or repair mechanism.

### 14.3 Reconciliation

Scheduled and operator-triggered reconciliation must detect:

- Outbox events with no delivery intent where one is required.
- PENDING/CLAIMED deliveries older than policy thresholds.
- Expired leases and stale workers.
- UNKNOWN_OUTCOME deliveries requiring provider lookup.
- Dead-letter backlog and age.
- Inbox receipts stuck in RECEIVED/VERIFIED/PROCESSING.
- Duplicate provider IDs with conflicting payload hashes.
- Aggregate sequence gaps for ordered consumers.
- Domain state that committed without its required audit/outbox record (should be structurally prevented; reconciliation is defense in depth).
- Provider-side accepted/sent/delivered states that differ from local records.
- Idempotency records stuck IN_PROGRESS beyond lease/operation policy.
- Event counts and destination outcomes that do not reconcile.

Reconciliation must be idempotent, rate-limited, tenant-aware and audited.

## 15. Security and authorization

- Tenant context is derived from authenticated identity and active membership; event fields do not grant tenant access.
- Background workers use explicit service identities and least-privilege capabilities.
- Worker/service identity is not a tenant role and cannot bypass domain authorization.
- Every tenant-scoped event read, replay, inspect or export validates Business and Outlet access.
- Audit read access uses exact F0.1.5 permission and purpose rules.
- Platform support access follows F0.1.8 only; no implicit superuser or tenant bypass.
- Runtime DB role cannot rewrite audit history or perform schema migrations.
- RLS remains defense in depth and does not replace application/service authorization.
- Provider callbacks require authenticity verification and trusted account mapping.
- Event IDs, correlation IDs, idempotency keys and opaque resource IDs are not secrets or authorization credentials.
- Rate limits apply to public endpoints, webhook receipts, replay, export and operational inspection.
- High-cardinality tenant/user/object identifiers must not be used as metric labels.
- Error messages to untrusted clients remain generic and do not expose tenant existence, provider mapping, secrets or internal failure detail.

## 16. Privacy, redaction and data classification

### 16.1 Data minimization

- Event payloads contain only data required by the consumer contract.
- Prefer opaque identifiers and controlled reason codes over duplicated personal/business data.
- Avoid full message body, recipient email/phone, full customer profile, invoice line detail or payment credentials unless the domain contract proves it is required.
- Never include passwords, OTPs, session credentials, invitation tokens/digests, API keys, provider secrets or payment authentication data.
- Logs/traces must redact request bodies and authorization headers by default.
- Provider responses are normalized into safe codes; raw response retention requires a documented exception.

### 16.2 Classification

Every audit/event/inbox payload is assigned a classification, at minimum:
- PUBLIC;
- INTERNAL;
- CONFIDENTIAL;
- RESTRICTED_SECURITY.

Classification controls access, encryption, export, logging, retention and replay visibility. Exact classification mapping for each domain event is finalized by the owning domain checkpoint.

### 16.3 Erasure and legal hold

- Retention periods and legal basis are not invented by engineering design.
- Legal/compliance owner must approve retention class durations, statutory exceptions, deletion basis and backup expiry.
- Legal hold suspends eligible purge/anonymization for the explicitly scoped records and is itself audited.
- Expiry of a record does not automatically imply deletion if another legal/financial/security obligation requires preservation.
- Erasure must minimize or pseudonymize personal references where legally permitted without corrupting financial or tenant attribution history.
- Primary DB, archives, replicas, backups, exports and provider copies must be included in the retention/deletion inventory.
- Audit evidence of an erasure action should remain minimized and must not recreate the erased personal data.

## 17. Retention and lifecycle policy

Define policy classes rather than hard-coding unapproved numeric durations:

| Record class | Lifecycle requirement | Duration owner |
|---|---|---|
| Critical/security audit | Append-oriented; restricted access; legal hold support; controlled archive/purge | Legal/compliance + security owner |
| Financial audit | Preserve evidence linked to financial record and statutory retention | Finance/compliance + F0.7 |
| Consent/privacy audit | Preserve consent proof and withdrawal evidence under applicable law | Privacy/legal + F0.8 |
| Routine operational event | Retain only as long as operational diagnosis/replay requires | Platform owner |
| Outbox delivery attempts | Retain through reconciliation and incident window; archive/compact under policy | Platform operations |
| Inbox webhook receipt | Retain normalized identity/hash and minimum evidence needed for dispute/deduplication | Integration owner + legal |
| Idempotency record | Cover client retry/offline replay and duplicate-risk window; tombstone if key expiry could permit duplicate effect | Domain owner |
| Dead-letter/replay history | Preserve until resolved plus approved incident/audit retention | Platform operations + domain owner |
| Raw provider payload | Avoid by default; if required, encrypted, tightly scoped and shortest approved duration | Integration owner + legal |

No exact retention period is owner-approved by this draft.

## 18. Observability and operations

### 18.1 Metrics

Minimum metrics:

- outbox pending count and oldest pending age;
- delivery attempts/success/failure/unknown/dead-letter counts by destination and event class;
- retry rate, backoff age and lease expiry rate;
- inbox receipt/verification/rejection/duplicate/processing counts;
- idempotency replay/conflict/in-progress-stale counts;
- consumer processing latency and failure rate;
- ordered-stream gap count and age;
- audit-required transaction failure count;
- reconciliation mismatch count;
- per-tenant queue fairness/quota signals.

Do not put raw Business IDs, User IDs, customer identifiers, provider secrets or event payload values in metric labels.

### 18.2 Logs and traces

- Structured logs use event ID, delivery ID, inbox ID, correlation ID and controlled error code.
- Sensitive values are redacted before log emission.
- Trace context propagates across request, transaction, worker and provider callback where supported.
- Correlation IDs are not accepted as trusted identity.
- Log access is restricted and itself governed.

### 18.3 Alerts

Alert on:
- mandatory audit/outbox insert failures;
- sustained outbox age/backlog or delivery failure spikes;
- provider authentication/configuration failure;
- webhook signature failures above baseline;
- conflicting duplicate provider event identities;
- dead-letter growth or oldest dead-letter age;
- expired leases and stale IN_PROGRESS idempotency records;
- ordered event gaps;
- cross-tenant mapping anomalies;
- reconciliation mismatch;
- retention/legal-hold job failures.

Thresholds must be calibrated during authorized production readiness; do not invent pilot SLAs in this design.

### 18.4 Operator controls

- Inspect event/delivery/inbox/idempotency records by opaque identifier and permitted tenant scope.
- Show sanitized payload preview, classification, state history, attempts and correlation lineage.
- Support retry/replay only through audited workflows.
- Require dry-run preview and bounded scope for bulk actions.
- Separate routine retry from privileged replay.
- Do not expose raw payload or secret material to ordinary support staff.
- No direct manual DB update as the standard recovery mechanism.

## 19. Availability, backup and recovery

- Audit, outbox, inbox and idempotency records are part of the authoritative database recovery set.
- Backup/restore must preserve relationships, unique constraints, immutable event identities and delivery state.
- After restore, external providers may have progressed beyond restored local state; run reconciliation before resuming potentially duplicative outbound effects.
- A restored worker must not assume a previously CLAIMED lease is still valid; leases expire/revalidate and fencing tokens prevent stale completion.
- Provider credentials/key versions required to verify historical callbacks must be governed by a secure rotation/retention policy.
- Disaster recovery must define how to pause dispatch, restore DB, reconcile provider state, re-enable workers and audit the recovery action.
- Numeric RPO/RTO and service availability targets are platform operations decisions and remain open.

## 20. Cross-module integration contracts

| Checkpoint | F0.1.7 contract |
|---|---|
| F0.1.1 | Tenant root and server-derived tenant context; Business-scoped operational records; no RLS bypass |
| F0.1.2 | Neon/shared DB/UUID/UTC/short transaction; transactional outbox/inbox/idempotency; append-oriented audit |
| F0.1.3 | Core identity/tenant references; same-Business integrity; immutable lifecycle identities; no blanket cascade |
| F0.1.4 | Durable security event and critical notification pipeline; session/account events; secret redaction; retention dependency |
| F0.1.5 | Durable authorization event catalogue; audit read permission/scope; policy-change and cache invalidation delivery |
| F0.1.6 | Invitation/membership/ownership event delivery; delivery state separate from invitation lifecycle; idempotent retries |
| F0.1.8 | Platform support actor, privileged inspection/replay, purpose/time bounds and separate audit |
| F0.2 | Shared API request IDs, error envelope, transport/security middleware, rate-limit conventions and service integration |
| F0.3 | Business/Outlet setup and configuration changes emit owned events where required |
| F0.5–F0.7 | Tax, order, bill, payment, void/refund and financial audit/idempotency contracts |
| F0.8 | Customer identity, consent, privacy export/erasure and customer event contracts |
| F0.9 | Inventory movements/adjustments and stock event contracts |
| F0.10 | Offline client IDs, sync retries, causal ordering, conflict and reconciliation contracts |
| F0.11 | WhatsApp/provider accounts, inbound webhooks, outbound message delivery, callback mapping and provider idempotency |
| F0.12–F0.14 | Intelligence, campaign, attribution and reporting consumers; versioned events and replay-safe projections |
| F0.15 | External POS/import/export and partner webhook contracts |
| F0.16 | Security review, observability, backup/restore, incident drills and performance validation |

Each domain checkpoint owns its business event semantics and operation-specific idempotency policy. F0.1.7 owns shared reliability primitives and common guarantees.

## 21. Failure-mode catalogue

| Failure | Required disposition |
|---|---|
| Domain DB transaction rolls back | No domain mutation, audit event, outbox event or completed idempotency result becomes visible |
| Audit insert fails for mandatory audit operation | Roll back the domain mutation; fail closed |
| Outbox insert fails for required event | Roll back the domain mutation; do not commit an eventless state |
| Worker crashes before provider call | Lease expires; delivery is safely reclaimed |
| Provider accepts but worker crashes before recording result | Mark/recover as unknown; query provider or retry with same stable identity where safe |
| Provider times out with no idempotency support | Reconcile before resend; duplicate side effect remains a known external risk |
| Consumer crashes before local transaction commits | Receipt/effect roll back together; retry |
| Consumer commits effect and receipt | Duplicate delivery observes receipt and does not repeat effect |
| Duplicate webhook, same provider ID/hash | Acknowledge safely; do not repeat domain processing |
| Duplicate webhook, same provider ID/different hash | Quarantine, alert and preserve first receipt |
| Invalid webhook signature | Reject; do not map to trusted tenant or process |
| Unknown provider account | Quarantine/reject without guessed tenant assignment |
| Unsupported event schema | Reject/dead-letter with controlled reason; do not silently reinterpret |
| Worker lease expires while old worker still running | Fencing prevents stale worker from overwriting current outcome |
| Out-of-order aggregate event | Detect sequence gap; defer or reconcile per consumer contract |
| Permanent provider auth/configuration failure | Stop blind retries; dead-letter and alert owner |
| Transient provider outage | Bounded retry with jitter and destination-specific policy |
| Idempotency key reused with changed payload | Deterministic conflict; no second business effect |
| Stale IN_PROGRESS idempotency record | Lease/fencing recovery plus operation-specific commit-state reconciliation |
| Legal hold blocks purge | Preserve held records; audit hold and attempted disposition |
| Database restored to earlier point | Pause risky dispatch; reconcile provider state before resuming |

## 22. Consolidated owner decision register — approved and locked

**Owner disposition (2026-12-20): F17-D01–F17-D30 are all APPROVED without amendment.** The recommended defaults in the register are binding F0.1.7 design decisions. The alternative/trade-off column is retained as design rationale only; it is not an open decision.

| ID | Decision area | Approved and locked decision | Alternative / trade-off (non-binding rationale) |
|---|---|---|---|
| F17-D01 | Separate record families | Separate AuditEvent, OutboxEvent, OutboxDelivery/Attempt, InboxEvent, IdempotencyRecord and ConsumerReceipt | One unified event table is simpler initially but mixes immutable evidence with mutable operations |
| F17-D02 | Audit write semantics | Append-only audit facts; correction by a new linked event | Mutable audit rows are easier to maintain but weaken evidence |
| F17-D03 | Mandatory audit atomicity | Required audit + domain mutation commit in one transaction; fail closed if required audit cannot persist | Best-effort asynchronous audit risks unrecorded critical changes |
| F17-D04 | Outbox atomicity | Domain mutation + required outbox event/delivery intent in same DB transaction | Post-commit publish risks lost events |
| F17-D05 | Delivery guarantee | At-least-once delivery with durable consumer idempotency | Exactly-once claim is not realistic across external systems |
| F17-D06 | Event identity | Stable UUID event ID, unchanged across retries and replay of the same logical event | New event ID per attempt breaks deduplication |
| F17-D07 | Envelope | Common versioned envelope with tenant, actor, subject, aggregate, correlation, causation and classification fields | Per-module envelopes reduce commonality and complicate tooling |
| F17-D08 | Event payload | Minimal opaque references and allowlisted data; consumers fetch authoritative details through authorized domain services | Full snapshots simplify consumers but increase privacy, staleness and leakage risk |
| F17-D09 | Event versioning | Explicit schema version; breaking semantic change requires new version and migration plan | In-place schema changes risk incompatible consumers |
| F17-D10 | Outbox delivery model | Immutable event plus separate per-destination delivery/attempt state | One status on the event cannot represent multiple consumers safely |
| F17-D11 | Inbox dedupe identity | Unique verified provider/source/account + provider event ID; hash mismatch quarantined | Provider event ID alone may collide across accounts |
| F17-D12 | Webhook tenant mapping | Server-side provider-account mapping after signature verification; ignore payload tenant claims | Trusting payload Business ID creates cross-tenant risk |
| F17-D13 | Command idempotency scope | Business/global scope + actor/client/device/provider principal + operation + key digest | Broader global key scope can cause collisions or result disclosure |
| F17-D14 | Idempotency fingerprint | Versioned canonical semantic payload fingerprint; same key/different payload conflicts | Key-only dedupe may return an unrelated result |
| F17-D15 | Idempotency state | IN_PROGRESS, COMPLETED, FAILED_RETRYABLE and explicit terminal rejection with lease/fencing recovery | Simple boolean cannot safely recover crashes/timeouts |
| F17-D16 | Key storage | Store keyed digest of client idempotency key; never treat it as an auth secret | Raw key storage increases exposure |
| F17-D17 | Retry policy | Bounded exponential backoff with jitter; destination/event-class profiles; honor safe Retry-After | One global fixed retry schedule ignores provider differences |
| F17-D18 | Dead-letter meaning | Stop automatic retry but preserve immutable event and full sanitized attempt lineage; controlled replay only | Delete/drop after max attempts risks silent loss |
| F17-D19 | Delivery ordering | No global ordering; enforce monotonic order only per aggregate/consumer where required | Global FIFO harms throughput and is unnecessary |
| F17-D20 | Consumer atomicity | Consumer effect + ConsumerReceipt + required local audit/outbox commit atomically | Mark-before-effect risks lost work; mark-after-effect risks duplicate effect |
| F17-D21 | Unknown provider outcome | Reconcile/provider lookup before potentially duplicative resend; retain UNKNOWN_OUTCOME state | Blind retry may duplicate an irreversible external action |
| F17-D22 | Replay authorization | Permissioned, reasoned, tenant-scoped replay; high-impact event classes require domain-owner approval | General operator replay is faster but creates privilege and financial risk |
| F17-D23 | Audit access | Exact F0.1.5 permission, Business/Outlet scope, purpose limitation; audit access itself logged | Broad admin access risks exposing cross-tenant data |
| F17-D24 | Retention policy | Define configurable retention classes and legal holds; do not set numeric periods until legal/compliance approval | Fixed engineering-chosen durations may violate legal duties |
| F17-D25 | Payload privacy | No secrets; minimize PII; restricted raw webhook body only by documented provider/legal need | Store complete raw payloads for convenience increases breach impact |
| F17-D26 | Operational recovery | Reconciliation first; replay through audited workflow; no routine manual DB edits | Direct DB repair is fast but bypasses invariants and evidence |
| F17-D27 | Queue fairness | Bounded worker concurrency, per-tenant fairness/quotas and connection-pool protection | Unbounded global workers risk noisy-neighbor and DB exhaustion |
| F17-D28 | Tamper evidence | Append-only DB permissions plus protected backup/archive baseline; stronger WORM/cryptographic chain only after threat/compliance assessment | Full cryptographic chaining adds operational complexity |
| F17-D29 | Audit outcome vocabulary | Distinguish attempted, committed, denied, failed, provider-accepted, confirmed and unknown | One generic success/failure flag misrepresents external outcomes |
| F17-D30 | Consumer version identity | Receipt keyed by consumer identity/version + event ID; version migration/replay explicit | Reusing receipt identity across incompatible versions can suppress required processing |

## 23. Proposed regression and acceptance catalogue

The following are design scenarios only. They have not been implemented or executed.

### Atomicity and audit

- F17-T001: domain mutation and mandatory audit event commit together.
- F17-T002: audit insert failure rolls back critical domain mutation.
- F17-T003: required outbox insert failure rolls back source mutation.
- F17-T004: failed transaction exposes no event to a worker.
- F17-T005: committed audit event cannot be ordinarily updated/deleted by runtime role.
- F17-T006: corrective audit fact appends a new linked event.
- F17-T007: audit access is Business/Outlet scoped and itself audited.
- F17-T008: audit outcome differentiates attempted, denied, committed and failed operations.

### Command idempotency

- F17-T009: same scoped key + same payload returns original safe result.
- F17-T010: same key + different payload returns conflict.
- F17-T011: same key in another Business does not collide or disclose prior result.
- F17-T012: same key from another actor/client scope follows approved isolation.
- F17-T013: concurrent duplicate requests produce one logical business effect.
- F17-T014: crash before commit permits safe retry.
- F17-T015: timeout after commit recovers original result without repeating mutation.
- F17-T016: stale IN_PROGRESS recovery uses lease/fencing and authoritative state reconciliation.
- F17-T017: expired key cannot recreate a duplicate high-impact financial operation.
- F17-T018: replay response does not expose secrets or unrelated tenant data.
- F17-T075: synchronous command idempotency claim, domain effect and COMPLETED result are atomic; rollback leaves no durable completed effect.
- F17-T076: asynchronous command commits IN_PROGRESS with durable command intent and later completes effect/result atomically.
- F17-T077: concurrent duplicate synchronous requests serialize; only one logical effect occurs and the other receives the original result.

### Outbox and delivery

- F17-T019: event ID remains stable across retry attempts.
- F17-T020: provider call occurs only after source transaction commit.
- F17-T021: worker crash before send is reclaimed after lease expiry.
- F17-T022: provider accepts then worker crashes; outcome becomes unknown and reconciliation runs.
- F17-T023: stale worker cannot overwrite a newer worker's result after lease expiry.
- F17-T024: transient failures use bounded backoff and jitter.
- F17-T025: permanent contract/authentication failure dead-letters and alerts.
- F17-T026: delivery retry does not mutate event payload or create a new logical event.
- F17-T027: per-tenant fairness prevents one tenant monopolizing delivery capacity.
- F17-T028: one event can have multiple independent destination delivery states.

### Inbox and webhook

- F17-T029: invalid signature is rejected before trusted tenant processing.
- F17-T030: valid signature plus unknown provider account is quarantined/rejected.
- F17-T031: provider payload Business ID cannot override server-side mapping.
- F17-T032: duplicate provider event ID + same payload hash does not repeat effect.
- F17-T033: duplicate provider event ID + different hash is quarantined and alerted.
- F17-T034: provider callback replay outside allowed timestamp window is rejected.
- F17-T035: webhook acknowledgement follows durable receipt according to provider contract.
- F17-T036: raw payload is encrypted/restricted or not retained according to approved policy.
- F17-T037: inbox retry preserves original receipt identity and payload hash.

### Consumers, ordering and versioning

- F17-T038: consumer effect and receipt commit atomically.
- F17-T039: duplicate event delivery observes receipt and does not repeat effect.
- F17-T040: consumer crash before commit safely retries.
- F17-T041: ordered aggregate sequence gap is detected and deferred/reconciled.
- F17-T042: unrelated aggregates process concurrently.
- F17-T043: unsupported event schema version fails safely.
- F17-T044: breaking event change requires a new version and migration plan.
- F17-T045: unknown optional additive fields do not break compatible consumers.
- F17-T046: consumer version migration does not silently reapply old side effects.

### Dead-letter, replay and reconciliation

- F17-T047: dead-letter preserves event identity and sanitized attempt history.
- F17-T048: unauthorized replay is denied.
- F17-T049: replay requires reason and tenant/destination scope.
- F17-T050: high-impact replay requires domain-owner approval where policy requires it.
- F17-T051: replay of already-applied effect reconciles without duplication.
- F17-T052: bulk replay requires dry-run, bounded scope and rate controls.
- F17-T053: corrected payload is a new linked event, not an in-place rewrite.
- F17-T054: reconciliation detects stale delivery, inbox, lease and idempotency states.
- F17-T055: reconciliation is itself idempotent and audited.

### Tenant isolation, privacy and security

- F17-T056: cross-Business event/delivery/inbox lookup is denied without existence disclosure.
- F17-T057: event tenant fields cannot authorize a worker or consumer.
- F17-T058: provider account mapping is same-Business and server-authoritative.
- F17-T059: secrets and credentials are absent from audit/events/logs/traces.
- F17-T060: payload minimization and classification are enforced by event contract.
- F17-T061: audit reader cannot infer access to a protected domain object from audit access alone.
- F17-T062: platform support inspection/replay requires F0.1.8 purpose/time-bound authorization.
- F17-T063: legal hold prevents eligible purge and is audited.
- F17-T064: erasure/anonymization preserves required financial/tenant evidence and does not recreate erased PII.
- F17-T065: runtime role cannot mutate audit history or perform schema changes.

### Availability and recovery

- F17-T066: Neon/database outage fails closed for mandatory audit/outbox mutations.
- F17-T067: worker restart safely recovers expired leases.
- F17-T068: restored database triggers provider reconciliation before risky dispatch resumes.
- F17-T069: provider key rotation supports controlled overlap and audits configuration changes.
- F17-T070: queue backlog/oldest age/dead-letter metrics and alerts are emitted without high-cardinality PII labels.
- F17-T071: database pool limits are respected under worker concurrency.
- F17-T072: backup/restore preserves event IDs, uniqueness, receipts and audit immutability.
- F17-T073: retention/archive failure alerts and does not silently purge held records.
- F17-T074: operator intervention and replay create their own audit evidence.

## 24. Open dependencies and implementation-time verification

These are not permission to implement now:

- F0.2 must finalize common request/correlation ID propagation, error envelope, API middleware, rate limits and service boundaries.
- F0.7 must set financial command idempotency horizons, provider-side idempotency and unknown payment outcome reconciliation.
- F0.8 must set customer/consent event payload minimization, privacy export and erasure semantics.
- F0.10 must set offline device/client idempotency, causal ordering and sync replay horizons.
- F0.11 must set provider-specific webhook signature, account mapping, event identity, retry and delivery receipt contracts.
- F0.15 must define external partner webhook and import deduplication contracts.
- F0.1.8 must define platform support identity, privileged audit inspection and replay approvals.
- Legal/compliance must approve retention durations, legal basis, erasure exceptions and backup/archive expiry.
- Platform operations must define RPO/RTO, provider service targets, queue thresholds, worker concurrency and incident runbooks.
- Production validation must benchmark Neon transaction/worker behavior and connection pool pressure.
- Security review must validate signing-key rotation, archive protection and webhook abuse controls.

## 25. Consolidated design audit checklist

Before F0.1.7 can be submitted for formal closure, verify:

1. All F17-D01–D30 have explicit owner dispositions.
2. Audit evidence is distinct from event delivery state and has append-only protection.
3. Mandatory audit/outbox atomicity and fail-closed behavior are unambiguous.
4. Command idempotency, inbox dedupe, event identity and consumer receipts are distinct and non-conflicting.
5. Tenant mapping and same-Business integrity are explicit for every record family.
6. Event envelope, naming, versioning and compatibility rules are complete.
7. Outbox/inbox state machines and delivery attempts are deterministic.
8. Worker lease/fencing, concurrency and per-aggregate ordering are covered.
9. Unknown provider outcomes are reconciled rather than blindly retried.
10. Dead-letter and replay cannot bypass domain authorization or repeat financial/security effects.
11. Privacy classification, redaction, retention classes and legal holds are explicit.
12. Cross-module event ownership and dependencies align with F0.1.1–F0.1.6 and future modules.
13. Observability, reconciliation, backup/restore and operator workflows are covered.
14. Every proposed scenario maps to a rule, invariant or failure mode.
15. No implementation authorization is implied.
16. A fresh post-remediation consolidated audit has no open Critical/High findings; lower findings are resolved or explicitly owner-accepted.
17. The final GitHub document is fetched after write and verified before closure is requested.


## 25.1 Consolidated audit results — 2026-12-20

**Result: PASS — 0 open Critical, High, Medium or Low design findings.**

The post-approval audit reviewed the complete design structure, logical record inventory, transaction boundaries, event and idempotency state semantics, tenant ownership, security/privacy controls, failure handling, regression catalogue, implementation boundary and inherited cross-module contracts.

### Closed design findings and remediations

| Finding | Severity | Finding and remediation | Status |
|---|---|---|---|
| F17-A01 | Medium | The architecture overview said “five concepts” while the approved D01 inventory contains six coordinated record families. Corrected the count and explicitly described the six families. | CLOSED |
| F17-A02 | Medium | ConsumerReceipt was defined as a logical entity but omitted from the tenancy/record-family inventory. Added it to the complete operational record inventory and retained its distinct consumer/version + event identity. | CLOSED |
| F17-A03 | Medium | Audit outcome vocabulary included failed/rolled-back outcomes without explaining how evidence survives rollback when the mutation's transaction is atomic. Added a separate post-rollback audit-evidence rule for failed/denied attempts, explicitly distinguished from committed mutation evidence. | CLOSED |
| F17-A04 | Low | Idempotency terminal state was described inconsistently as “terminal rejection” and TERMINAL_REJECTED. Standardized the state name as TERMINAL_REJECTED. | CLOSED |
| F17-A05 | Low | Schema compatibility text referred to “major” versions although the envelope defines a positive schema_version without a major/minor scheme. Standardized the rule to supported schema contract versions. | CLOSED |
| F17-A06 | Medium | Owner decision register and document status still described all decisions as pending after owner approval. Updated the register, status, version and next action to reflect approved/locked decisions and pending formal closure only. | CLOSED |
| F17-A07 | Low | Current status listed only T001–T074 despite the three additional synchronous/asynchronous idempotency scenarios. Corrected the catalogue count to T001–T077. | CLOSED |

### Cross-module consistency review

The following inherited boundaries remain consistent; F0.1.7 does not supersede or silently amend them:

- **F0.1.1–F0.1.2:** Business remains the tenant root; tenant context is server-derived; PostgreSQL remains the authoritative shared store; UUID/UTC/short-transaction principles remain; RLS remains defense in depth; outbox/inbox/idempotency and append-oriented audit remain the shared reliability direction.
- **F0.1.3:** Global User, Business/Membership/Outlet identity, same-Business relationships, immutable identity references, controlled lifecycle transitions and no blanket cascade deletion remain intact. ConsumerReceipt and all other tenant-owned operational records follow Business ownership and same-Business integrity rules.
- **F0.1.4:** Authentication/account security event semantics, authoritative session/account lifecycle, secret redaction, immediate revocation expectations and unresolved legal retention periods remain intact. F0.1.7 owns durable storage/dispatch mechanics, not authentication policy.
- **F0.1.5:** Audit access remains subject to exact permissions, Business/Outlet scope, purpose limitation and fail-closed authorization. Replay/inspection does not create a new authorization bypass.
- **F0.1.6:** Invitation, membership and ownership events remain owned by their domain lifecycle; invitation state remains separate from delivery-attempt state; tokens/OTP/session secrets remain excluded; ownership and last-Owner invariants are unchanged.
- **F0.1.8:** Privileged platform-support identity, exceptional inspection and replay authorization remain deferred to F0.1.8; F0.1.7 grants no implicit platform-wide tenant bypass.
- **F0.2 and future domain checkpoints:** Common transport, provider-specific webhook rules, financial/offline idempotency horizons, consent/erasure semantics and domain event payloads remain owned by their respective checkpoints. F0.1.7 defines shared primitives and guarantees only.

### Audit scope limitation

This is a **design/documentation audit**, not an implementation audit. The 77 F17 regression scenarios remain proposed and unexecuted. No CI run, runtime security test, database constraint test, provider test, load test, backup/restore drill or production validation is claimed.

## 25.2 Approved decision disposition

All 30 entries F17-D01–D30 in §22 are approved without amendment and locked as the F0.1.7 design baseline on 2026-12-20. This approval authorizes the design decisions only. It does not authorize code, schema, migrations, services, APIs, workers, infrastructure, tests, deployment, merge or branch promotion.

## 26. Current status and implementation gate

**F0.1.7 status:** F17-D01–D30 owner decisions APPROVED and LOCKED on 2026-12-20. Consolidated design audit and cross-module consistency review PASSED. Formal closure approval is pending.

**Regression scenarios:** F17-T001–F17-T077 are documented design scenarios only. They have NOT been implemented or executed. No CI/test pass is claimed.

**Audit status:** Final consolidated design audit PASSED after documented design remediations; zero open Critical/High/Medium/Low design findings. Cross-module consistency reviewed against F0.1.1–F0.1.6 and the documented future-module ownership boundaries. No implementation or executable test audit is claimed.

**Implementation authorization:** NOT AUTHORIZED. No Django models, SQL/DDL, migrations, APIs, services, middleware, workers, queue infrastructure, provider setup, test execution, database changes, deployment, merge or branch promotion is authorized.

**Next action:** Owner reviews the audited F0.1.7 document and grants or withholds formal module closure. Master Index remains unchanged until formal closure is approved.
