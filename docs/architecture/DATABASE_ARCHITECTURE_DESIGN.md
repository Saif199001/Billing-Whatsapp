# F0.1.2 — Database Architecture Design

**Project:** Billing WhatsApp — Cafe Billing + Customer Growth Platform  
**Document ID:** F0.1.2  
**Status:** DESIGN APPROVED — IMPLEMENTATION NOT YET AUTHORIZED  
**Version:** 1.0  
**Prepared on:** 2026-12-14  
**Depends on:** F0.1.1 — Multi-Tenant Security, Isolation & Scalability Design  
**Product baselines:** `docs/BLUEPRINT.md`, `docs/MARKET_TRUTH.md`  
**Target stack:** Django + Django REST Framework, Neon PostgreSQL, Cloudinary

> The project owner reviewed and approved this database architecture design on 2026-12-14. This approval closes F0.1.2 design review only; it does not authorize Django model implementation, SQL/schema creation, migrations, production RLS activation, production database changes, or application code changes.

---

## 1. Purpose

F0.1.2 establishes the database-level architecture conventions for the Billing WhatsApp platform. It translates the approved multi-tenant security principles in F0.1.1 into a coherent database structure without prematurely finalizing every domain table and field.

The design must support:

- multiple independent cafe businesses in one shared PostgreSQL database and shared schema;
- one business operating multiple outlets;
- users belonging to one or more businesses with different roles;
- offline-first transaction capture and safe synchronization;
- financial correctness and auditable changes;
- customer identity, consent and retention workflows;
- WhatsApp/provider integration records;
- Cloudinary-backed media without storing file binaries in PostgreSQL;
- future growth without introducing unnecessary enterprise complexity in the MVP.

## 2. Scope boundaries

### Included

- PostgreSQL database/schema organization;
- global, tenant-root and tenant-owned data classification;
- conceptual relationships between User, Business, Membership and Outlet;
- primary-key and common column conventions;
- foreign-key, uniqueness and tenant-integrity rules;
- indexing conventions;
- transaction, audit and outbox principles;
- Neon connection/pooling considerations;
- RLS integration boundary inherited from F0.1.1;
- Cloudinary asset metadata relationship;
- migration and future scaling principles.

### Not finalized in this checkpoint

- complete field-by-field schema for every product domain;
- final Django app/model names and exact model code;
- authentication/session/OTP design;
- detailed POS order, bill, KOT and payment lifecycle schema;
- customer identity matching and merge rules;
- offline sync protocol and conflict resolution;
- WhatsApp message/webhook state machines;
- exact retention periods and legal/compliance rules;
- exact production sizing, Neon plan or Cloudinary plan;
- SQL migrations, RLS policies or deployment configuration.

These require dedicated domain design checkpoints.

## 3. Architecture proposal

### 3.1 One database, one application schema

**Proposal:** Use one Neon PostgreSQL database and one shared application schema for the initial product.

- All tenant data uses common tables.
- Tenant-owned rows carry a non-null `business_id`.
- The business is the tenant boundary; an outlet is a subordinate operational scope.
- PostgreSQL schema organization must not be confused with Django app organization. Django apps such as `orders`, `customers` and `catalog` can own separate model modules while their tables live in the same PostgreSQL schema.

### 3.2 PostgreSQL schema namespace

**Proposed default:** Keep application tables in PostgreSQL's default `public` schema for the initial release, unless a concrete operational or security requirement justifies a dedicated application schema before implementation.

Reasons:
- simplest Django/PostgreSQL integration;
- fewer search-path and migration complications;
- shared-schema tenancy is still enforced by row ownership and authorization, not by the PostgreSQL schema name.

Do not create a separate PostgreSQL schema for each cafe. That would be a different tenancy model and would complicate the approved shared-schema approach.

If a dedicated schema such as `app` is selected later, it must be a deliberate platform-wide choice, not one schema per tenant.

### 3.3 Logical layers

The database is logically divided into:

1. **Platform/global identity:** users and platform-wide reference records.
2. **Tenant root:** business/workspace records.
3. **Tenant membership and access:** user-to-business membership and business-specific role/status.
4. **Tenant operational scope:** outlets and devices.
5. **Tenant domain data:** catalog, orders, payments, customers, inventory, engagement, intelligence, growth and reporting data.
6. **Cross-cutting operational data:** audit events, idempotency records, outbox events, integration/webhook processing and media metadata.

This is a logical classification, not a proposal to create multiple PostgreSQL schemas.

## 4. Data ownership classification

Every future table must be assigned one ownership class before its schema is approved.

| Class | Meaning | Tenant key rule | Examples |
|---|---|---|---|
| Global/platform | Exists independently of a customer business | No `business_id` unless a specific tenant-owned extension exists | User identity, platform role definitions, global reference data |
| Tenant root | Represents the tenant itself | The root row's own primary key is the tenant identifier | Business |
| Tenant-owned | Data belongs to exactly one business | `business_id NOT NULL` | Outlet, products, orders, customers, payments |
| Tenant-linked access | Connects a global principal to a tenant | Must identify the business explicitly | BusinessMembership |
| Operational/system | Processes platform or tenant events | Tenant-scoped where the event belongs to a tenant; otherwise explicitly global | Audit events, outbox, webhook inbox, idempotency |
| External asset metadata | Describes a file stored outside PostgreSQL | `business_id NOT NULL` for tenant-owned assets | Cloudinary asset record |

A table must not omit `business_id` merely because its parent record has one. Denormalizing the tenant key onto tenant-owned child rows is intentional: it enables tenant-scoped queries, RLS policies and composite relationship constraints.

Exceptions must be documented with their ownership and authorization rationale.

## 5. Core identity and tenancy relationship

### 5.1 Conceptual entity relationship

```text
                     +------------------+
                     |       User       |
                     | global identity  |
                     +------------------+
                              |
                              | 1
                              |
                              | N
                  +-------------------------+
                  |   BusinessMembership    |
                  | business_id + user_id   |
                  | role + status           |
                  +-------------------------+
                              |
                              | N
                              |
                              | 1
                     +------------------+
                     |     Business     |
                     |   tenant root    |
                     +------------------+
                              |
                  +-----------+-----------+
                  |                       |
                  | 1                     | 1
                  |                       |
                  | N                     | N
           +--------------+        +------------------+
           |    Outlet    |        | Tenant domains   |
           | business_id |        | business_id       |
           +--------------+        +------------------+
                  |
                  | 1
                  | N
           +------------------+
           | RegisteredDevice |
           | business_id      |
           | optional outlet  |
           +------------------+
```

### 5.2 User

**Proposal:** User is a global identity, not owned by a single business.

Implications:
- one person can be invited to multiple businesses;
- authentication identity is not duplicated for every cafe;
- a user's permissions are evaluated through the active business membership;
- deleting or disabling a user identity must not be confused with deleting a business;
- business-specific display/profile preferences may be stored separately if required.

The precise authentication identifier (email, phone, username or combination), verification and recovery policy belongs to the authentication checkpoint.

### 5.3 Business

Business is the tenant root.

Conceptual responsibilities:
- tenant identity and lifecycle status;
- business display/legal identity references;
- tenant-level configuration and defaults;
- ownership of outlets and all tenant-owned domains.

The Business primary key is the tenant identifier. The Business table itself does not need a duplicate `business_id` column pointing to itself.

### 5.4 BusinessMembership

BusinessMembership connects a global User to a Business.

Proposed responsibilities:
- `user_id`;
- `business_id`;
- business-specific role or role reference;
- membership status (for example invited, active, suspended, revoked);
- invitation/activation metadata as required;
- created/updated timestamps.

**Proposed invariant:** one membership per user/business pair, enforced by a unique constraint on `(business_id, user_id)`.

A user's role in one business must not automatically carry into another business. Membership revocation/suspension must be checked by the authorization layer and must not rely solely on a long-lived token claim.

Whether a user may have multiple simultaneous role assignments in one business is left for the roles/permissions checkpoint. The MVP may begin with one effective role per membership if that is sufficient.

### 5.5 Outlet

Outlet is a child operational location of a Business.

- Every Outlet has a non-null `business_id`.
- Outlet identifiers and codes are unique within a business where applicable.
- Outlet-level authorization is an additional scope beneath the business.
- A record with an `outlet_id` must also carry or be constrained to the same `business_id`.
- A user may have access to all outlets or a subset, subject to the future permission design.

### 5.6 Registered devices

Offline POS devices must be registered and tenant-bound.

Conceptually:
- device belongs to one business;
- device may be assigned to one outlet;
- device credentials/status are revocable;
- every sync request is checked against the device's tenant and outlet scope;
- device identity is not accepted from an arbitrary client payload.

Detailed device keys, sync batches and conflict state are deferred to the offline-sync checkpoint.

## 6. Primary key and common column conventions

### 6.1 Primary keys

**Proposal:** Use UUID primary keys for application entities from the beginning.

Reasons:
- safe generation on offline clients and distributed services where appropriate;
- opaque identifiers that are harder to enumerate than sequential integers;
- easier data import/export and future tenant migration;
- consistent key type across domains.

For Django, the initial implementation can use Python's standard UUID generation (UUIDv4) with PostgreSQL's native `uuid` column type. UUIDv7 may be evaluated later if index locality becomes a measured bottleneck; do not add a custom UUIDv7 dependency without evidence and compatibility review.

UUIDs are identifiers, not authorization controls. Every object lookup still requires tenant and permission checks.

### 6.2 Standard timestamps

For timestamp fields:
- use timezone-aware values;
- store timestamps in PostgreSQL `timestamptz`;
- use UTC for persisted instants;
- convert to the business/outlet timezone for display and business-day calculations;
- distinguish an instant from a local business date.

Business timezone must be explicit configuration. Billing day boundaries, reports and tax periods must not be inferred from the server's timezone.

### 6.3 Standard audit columns

Common mutable records should generally expose:
- `created_at`;
- `updated_at`.

Where actor attribution matters, store a creator/updater reference or a dedicated audit event. Do not assume `updated_by` alone is a sufficient audit trail for financial or consent changes.

### 6.4 Monetary and quantity types

- Never use binary floating-point types for money.
- Use PostgreSQL `numeric/decimal` with precision and scale selected per domain.
- Store currency explicitly where multi-currency or currency interpretation is possible; do not assume a numeric amount alone is self-describing.
- Quantity/measurement precision must be selected per unit and domain.
- Tax, discount and rounding rules require their own financial schema and calculation contract.

### 6.5 Boolean, status and lifecycle fields

Use explicit status/lifecycle values with documented transitions for important workflows. Avoid overloading nullable booleans to represent multiple states. The allowed values and transitions belong to each domain checkpoint.

## 7. Tenant integrity: foreign keys and constraints

### 7.1 Tenant-owned rows

Every tenant-owned row should have:
- its own primary key;
- non-null `business_id`;
- a foreign key to Business;
- timestamps where applicable.

### 7.2 Tenant-aware parent-child relationships

For a tenant-owned child referencing a tenant-owned parent, the database should prevent cross-tenant links.

**Proposed pattern:**
- parent exposes a unique constraint on `(business_id, id)`;
- child stores `business_id` and `parent_id`;
- child has a composite foreign key `(business_id, parent_id)` referencing the parent's `(business_id, id)`.

Illustrative example only:

```text
OrderItem(business_id, order_id)
    -> Order(business_id, id)

OrderItem(business_id, product_id)
    -> Product(business_id, id)
```

This prevents an OrderItem belonging to Business A from referencing Business B's Order or Product even if application validation has a defect.

The exact Django ORM/migration implementation must be verified in a technical spike before this convention is declared implementation-ready. Where Django cannot express a required composite foreign key cleanly, use a reviewed database constraint/migration strategy and test it on the actual PostgreSQL version.

### 7.3 Global references

A tenant-owned record may reference a truly global reference table without a tenant key, such as a platform-defined currency or country code. Such references must be immutable or versioned where changes could alter historical meaning.

### 7.4 Uniqueness

Use tenant-scoped unique constraints for natural identifiers that are only unique within a business.

Examples:
- outlet code within a business;
- product SKU within a business, if SKU uniqueness is a product rule;
- bill/order number within the documented business/outlet/financial-period scope;
- device identifier within the appropriate registration scope;
- idempotency key within its business/device/operation scope.

Do not make phone numbers globally unique across all businesses. Customer matching and shared-person identity require a separate customer-domain decision.

### 7.5 Delete behavior

Do not use cascading deletion indiscriminately across financial, customer, consent, audit or integration history.

Each domain must explicitly choose among:
- restricted deletion;
- controlled soft deletion/archive;
- anonymization where legally and operationally appropriate;
- hard deletion for disposable/non-audit data.

Foreign-key delete behavior must be selected per relationship. Soft deletion is not an authorization mechanism and must not erase audit history.

## 8. Indexing strategy

Indexes must be derived from actual access patterns and tenant scoping, not added to every field.

### 8.1 Tenant-first indexes

For common tenant-scoped queries, use indexes beginning with `business_id`, followed by the filter/order columns used together.

Conceptual examples:
- `(business_id, created_at)`;
- `(business_id, outlet_id, created_at)`;
- `(business_id, status, created_at)`;
- `(business_id, external_reference)`.

These are patterns, not a final index list.

### 8.2 Unique indexes

Use database-enforced unique constraints for business-scoped identifiers. Application-level pre-checks alone are race-prone and are not sufficient.

### 8.3 Foreign-key indexes

Review indexes on foreign-key columns and composite relationships. PostgreSQL does not automatically create an index on every referencing foreign-key column. Indexes should support both referential operations and real query patterns.

### 8.4 High-volume tables

Orders, order items, payments, message events, webhook inbox, audit events and sync/idempotency records may grow quickly.

For these:
- define retention/archive requirements;
- use bounded pagination and date filters;
- avoid unbounded dashboard/report scans;
- measure index size and write amplification;
- consider time partitioning only after volume and query evidence justify it.

Do not partition tables in the MVP merely because they may become large in the future. Partitioning adds operational and uniqueness constraints that must be justified.

### 8.5 Index review gate

Every domain schema proposal must include:
- expected list/detail/report queries;
- tenant and outlet filters;
- sort order;
- uniqueness requirements;
- estimated write/read frequency;
- proposed indexes and the reason for each.

Use EXPLAIN/ANALYZE against representative data during performance validation.

## 9. Transaction and consistency architecture

### 9.1 Django transaction boundary

Use explicit, short database transactions for operations that must commit atomically.

Examples:
- order/bill creation with line items and financial totals;
- payment capture/recording and corresponding ledger/reconciliation state;
- stock movement and stock balance update where both are stored;
- consent status change and its audit event;
- idempotency record creation and the business operation it protects.

A transaction should not remain open while waiting for a slow external HTTP request, user interaction or file upload.

### 9.2 External side effects

Do not assume a PostgreSQL transaction can atomically commit a remote WhatsApp message, Cloudinary operation or payment-provider action.

Use a durable state transition/outbox approach:
1. commit the domain change and an outbox event in one database transaction;
2. process the event asynchronously;
3. call the provider outside the transaction;
4. persist the provider result with idempotency and retry handling;
5. reconcile uncertain outcomes rather than blindly duplicating the action.

The exact outbox and worker schema is deferred to the integration/async processing design.

### 9.3 Idempotency

Externally retried operations must have a documented idempotency scope and a database uniqueness guarantee.

Likely candidates:
- offline order sync;
- payment provider callbacks;
- WhatsApp webhook events;
- message send requests;
- import jobs.

The key scope must include the tenant and, where relevant, device/provider/operation identity. A duplicate request must return or reconcile the original result rather than create a second financial effect.

### 9.4 Financial immutability

Financial history should be corrected through explicit compensating actions (such as void/refund/adjustment records) rather than silently rewriting posted transaction facts. The detailed ledger and order lifecycle model is a separate checkpoint.

## 10. Audit, event and operational records

### 10.1 Audit events

Maintain append-oriented audit history for critical actions, including:
- business membership/role changes;
- outlet and device access changes;
- order voids/refunds and financial adjustments;
- consent grant/revocation;
- customer merge and sensitive profile changes;
- privileged support access;
- export and deletion requests;
- security-sensitive integration changes.

An audit event should capture actor, tenant (when applicable), action, target type/identifier, timestamp, reason/correlation reference and carefully minimized before/after metadata. Avoid copying secrets or unnecessary personal data into audit payloads.

### 10.2 Outbox and webhook inbox

The architecture should reserve distinct concepts for:
- **outbox:** events the platform must reliably publish/process after a committed change;
- **inbox:** externally received events that must be verified, deduplicated and processed idempotently.

Both must have explicit tenant mapping rules. A webhook's claimed tenant identifier is not trusted without server-side provider-account mapping and signature verification.

### 10.3 Observability and correlation

Use correlation/request IDs across API requests, domain transactions, background jobs and provider callbacks. These IDs support diagnosis; they must not be treated as authorization tokens.

Logs must avoid payment secrets, access tokens, full sensitive customer details and unnecessary message content.

## 11. Neon PostgreSQL connection and RLS integration

### 11.1 Connection strategy

Neon is the selected PostgreSQL provider. The exact connection endpoint and pooler mode must be chosen based on the runtime/deployment topology.

Design requirements:
- use environment-managed connection configuration;
- keep database credentials out of source control;
- use a supported PostgreSQL driver and Django configuration;
- set connection and statement timeouts deliberately;
- monitor connection count, saturation, transaction duration and query latency;
- distinguish migration/administrative connections from runtime application connections.

### 11.2 Pooling compatibility

The chosen Neon pooled/direct connection mode must be validated against Django's connection lifecycle, transaction behavior and the RLS context strategy.

For tenant-scoped database work:
- enter an explicit transaction;
- set the validated tenant context transaction-locally inside that transaction;
- perform tenant queries only after context is set;
- commit/rollback before the connection is reused;
- test concurrent requests for different tenants using the actual pooler mode.

Do not depend on session-level tenant variables or connection affinity.

### 11.3 RLS remains a separate enablement gate

F0.1.1 approved the RLS evaluation and rollout requirements, not production activation.

F0.1.2 proposes that RLS policy design be aligned with the `business_id` conventions in this document. Before activation, prove:
- runtime role cannot bypass RLS;
- table ownership/force-RLS behavior is correct;
- no-context requests fail closed;
- CRUD and background worker paths establish tenant context;
- pooled concurrent requests cannot leak context;
- migrations and support workflows use controlled roles.

### 11.4 Migration role

Use a separate, tightly controlled database role for schema migrations and maintenance. The ordinary web/runtime role must not receive unnecessary DDL privileges or table-owner privileges.

The exact Neon roles, grants and environment separation will be documented during deployment/security design.

## 12. Cloudinary media metadata architecture

### 12.1 Responsibility boundary

Cloudinary stores the image/file bytes. PostgreSQL stores the business ownership and metadata needed to authorize, locate, audit and manage the asset.

Do not store binary media in PostgreSQL for ordinary product/business images.

### 12.2 Proposed media metadata record

A future tenant-owned media record may include:
- UUID primary key;
- non-null `business_id`;
- optional `outlet_id`;
- Cloudinary public ID (or provider asset identifier);
- resource type and format;
- purpose/category (business logo, product image, etc.);
- dimensions and byte size where useful;
- uploader reference;
- created/updated/deleted state and timestamps.

Exact field names, allowed purposes and privacy classes belong to the media schema checkpoint.

### 12.3 Security and lifecycle

- Cloudinary folders and public IDs are organizational identifiers, not authorization boundaries.
- Backend validates the active business and target resource before authorizing upload or retrieval.
- Signed upload parameters are generated server-side; Cloudinary API secrets never reach browser/POS clients.
- A media record must not be attached to a resource from another business.
- Public catalog/branding images may have an intentionally public delivery policy.
- Private operational or personal documents require a separate private asset policy; do not expose them through public delivery URLs.
- Database deletion and Cloudinary deletion must be coordinated through retryable lifecycle processing so a transient provider failure does not silently orphan data.
- Asset replacement should preserve enough auditability to understand which image was used historically where that matters.

## 13. Django application boundary vs database structure

The product blueprint already identifies modular Django domains such as `accounts`, `businesses`, `catalog`, `orders`, `payments`, `customers`, `inventory`, `whatsapp`, `intelligence`, `growth`, `reports` and `integrations`.

**Architecture rule:** Django app boundaries organize code and domain ownership; they do not create tenant-specific PostgreSQL schemas.

Each domain app owns its models and migrations while sharing:
- the same database;
- the same application schema;
- the same tenant ownership conventions;
- common transaction, audit and tenant-context infrastructure.

Avoid circular model dependencies. Cross-domain writes should be coordinated through explicit domain services and transaction boundaries, not by allowing every app to mutate every other app's tables.

The exact dependency graph and model ownership map should be finalized before the corresponding implementation milestone.

## 14. Backup, export and future tenant migration

### 14.1 Backup and restore

Database backups and restore testing must cover:
- tenant data consistency;
- financial records and audit history;
- outbox/inbox processing state;
- media metadata and Cloudinary asset references;
- recovery point and recovery time objectives, once defined.

A database restore does not restore Cloudinary binaries by itself. Media recovery and reconciliation must be part of the operational plan.

### 14.2 Tenant data export

Tenant export must be scoped by the business and include the agreed related records in a consistent snapshot. Exports must not leak other tenants through shared lookup tables, joins, files or background jobs.

### 14.3 Future dedicated database option

The initial shared database architecture should not block moving a selected large or regulated tenant to a dedicated database later.

A future migration requires:
1. inventory all tenant-owned tables and indirect references;
2. freeze or capture writes using a defined migration strategy;
3. export only the selected tenant's complete data graph;
4. import and validate foreign keys, counts, financial totals, audit records and media references;
5. route the tenant to the destination database;
6. reconcile writes/events during cutover;
7. retain a tested rollback path.

Do not build a complex database-per-tenant routing layer for the MVP unless a real requirement appears. Preserve clean tenant ownership and service boundaries so the option remains feasible.

## 15. Risks and mitigations

| Risk | Consequence | Proposed control |
|---|---|---|
| Inconsistent tenant ownership | Cross-tenant data exposure | Mandatory table classification and `business_id` review |
| Cross-tenant foreign key | Data integrity and isolation failure | Composite tenant-aware constraints |
| Over-indexing | Slower writes and higher storage | Query-driven index review |
| Long-running transactions | Pool exhaustion and latency | Short atomic operations and timeouts |
| Duplicate sync/provider event | Duplicate bill/payment/message | Scoped idempotency and unique constraints |
| External side effect inside DB transaction | Locks held during network delay; uncertain outcome | Transactional outbox/inbox pattern |
| RLS context leakage | Wrong tenant visibility | Transaction-local context and pooler concurrency tests |
| Cloudinary URL treated as authorization | Private asset disclosure | Backend ownership checks and signed access |
| Premature partitioning | Operational complexity | Partition only after measured need |
| Unplanned tenant migration | Incomplete or inconsistent tenant export | Tenant data graph and migration rehearsal |

## 16. Decisions proposed for owner approval

The following decisions are proposed as the F0.1.2 baseline:

| ID | Proposed decision |
|---|---|
| DB-01 | Neon PostgreSQL remains the primary application database. |
| DB-02 | Start with one database and one shared application schema. |
| DB-03 | Use PostgreSQL `public` schema initially unless a documented platform-wide reason changes this before implementation. |
| DB-04 | Business is the tenant root; Outlet is a subordinate operational scope. |
| DB-05 | User is a global identity; BusinessMembership links User to Business and carries tenant-specific access state. |
| DB-06 | Use UUID primary keys and PostgreSQL native `uuid` columns. |
| DB-07 | Tenant-owned rows carry non-null `business_id`, except the Business root itself and explicitly approved exceptions. |
| DB-08 | Use tenant-aware composite constraints for tenant-owned parent/child relationships where supported and practical. |
| DB-09 | Use tenant-scoped unique constraints and tenant-first indexes based on query patterns. |
| DB-10 | Use timezone-aware timestamps, UTC persistence, explicit business timezone, and decimal/numeric money fields. |
| DB-11 | Use short explicit transactions for atomic domain changes; keep network side effects outside database transactions. |
| DB-12 | Adopt transactional outbox/inbox and scoped idempotency patterns for reliable external processing. |
| DB-13 | Maintain append-oriented audit events for critical/security/financial/consent actions. |
| DB-14 | Keep Cloudinary binaries outside PostgreSQL; store tenant-owned asset metadata and enforce backend authorization. |
| DB-15 | RLS remains defense in depth and requires a separate tested enablement gate; this approval does not activate it. |
| DB-16 | Do not introduce per-tenant PostgreSQL schemas, database-per-tenant routing or partitioning in the MVP without evidence. |

## 17. Open items for later checkpoints

These are intentionally not blockers for approving the high-level database architecture:

1. Authentication identity and credential schema.
2. Exact roles, permissions and outlet access model.
3. Full field-level Business and Outlet schemas.
4. Customer identity, phone normalization, deduplication and merge model.
5. Order, bill, KOT, tax and financial ledger schema.
6. Payment methods, provider references, refunds and reconciliation.
7. Offline device, sync batch, idempotency and conflict schema.
8. WhatsApp provider account, message, template and webhook schema.
9. Audit event payload and retention policy.
10. Media privacy classes and Cloudinary deletion workflow.
11. Exact Neon pooler mode, role grants and runtime configuration.
12. Backup/restore objectives and operational runbooks.

## 18. Acceptance criteria

F0.1.2 can be marked **DESIGN APPROVED** only when the project owner confirms the proposed decisions or records amendments.

The design is complete when:
- shared database/shared schema structure is unambiguous;
- global vs tenant-owned data classification is clear;
- User–Business–Membership–Outlet relationships are agreed;
- UUID and common data conventions are agreed;
- tenant-aware FK and uniqueness rules are documented;
- indexing principles are defined;
- transaction, audit, outbox and idempotency principles are understood;
- Neon pooling and RLS boundaries are explicit;
- Cloudinary metadata and authorization boundaries are clear;
- deferred domain decisions are recorded.

## 19. Change and implementation authorization

Any change to the approved tenant boundary, shared-schema approach, identity model or tenant-integrity rules must be reviewed explicitly.

The F0.1.2 approval confirms the database architecture conventions only. It will **not** authorize:
- Django model implementation;
- SQL schema creation;
- migrations;
- production RLS enablement;
- application code changes;
- production database provisioning or data changes.

Those activities require a separate implementation authorization after the relevant design checkpoints are completed.

---

## 20. Owner approval record

- **Checkpoint:** F0.1.2 — Database Architecture Design
- **Decision:** APPROVED
- **Approved by:** Project owner
- **Approval date:** 2026-12-14
- **Approved scope:** All proposed decisions DB-01 through DB-16 and the database architecture design documented in this file.
- **Implementation authorization:** NOT GRANTED
- **Next step:** Proceed to the next design checkpoint. Any implementation requires separate explicit authorization after the required design work is complete.

**F0.1.2 design review: APPROVED by project owner on 2026-12-14.**  
**Implementation authorization: NOT GRANTED by this approval.**

---

**End of F0.1.2 approved design.**
