# F0.1.1 — Multi-Tenant Security, Isolation & Scalability Design

**Project:** Billing WhatsApp — Cafe Billing + Customer Growth Platform  
**Document ID:** F0.1.1  
**Status:** DESIGN APPROVED — IMPLEMENTATION NOT YET AUTHORIZED  
**Version:** 1.0  
**Date:** 2026-12-14  
**Related baselines:** `docs/BLUEPRINT.md`, `docs/MARKET_TRUTH.md`  
**Target stack under consideration:** Django + Django REST Framework, Neon PostgreSQL, Cloudinary for media assets

> This document evaluates Shared Database + Shared Schema as the initial multi-tenant architecture. The project owner reviewed the document and approved the design on 2026-12-14. This approval closes the F0.1.1 design review only; it does not authorize schema implementation, production RLS enablement, or application code changes.

---

## 1. Purpose and scope

The platform will serve multiple independent cafes/businesses from one SaaS application. Each business must be able to manage its own outlets, catalog, orders, payments, customers, inventory, campaigns and reports without accessing another business's data.

This document defines:

- the Shared Database + Shared Schema model;
- tenant identity and membership boundaries;
- application-level and PostgreSQL-level isolation controls;
- security threats, failure modes and mitigations;
- offline-device and synchronization boundaries;
- Cloudinary media ownership rules;
- operational controls and test requirements;
- scaling limits and a future path to dedicated databases.

This document does **not** finalize the complete database schema, individual domain models, authentication flows, API contracts, retention periods, pricing/quotas or production infrastructure sizing. Those require their own checkpoints.

## 2. Terms and architecture choices

### 2.1 Tenant

A **tenant** is one customer business/workspace using the SaaS. In the initial product, the tenant boundary is the business, not an individual outlet. A business may own multiple outlets.

### 2.2 Shared Database + Shared Schema

- One Neon PostgreSQL database serves many businesses.
- All businesses use the same PostgreSQL schema and the same tables.
- Tenant-owned rows carry a non-null `business_id` foreign key.
- Every read/write is restricted to a business the authenticated user or registered device is authorized to access.

Illustrative rows:

| id | business_id | order_number | total |
|---|---|---|---:|
| order-1 | business-A | A-001 | 500.00 |
| order-2 | business-B | B-001 | 800.00 |
| order-3 | business-A | A-002 | 250.00 |

The shared table does not mean shared visibility. The tenant boundary is enforced through authorization, query scoping, database constraints and (if approved) PostgreSQL Row-Level Security.

### 2.3 Alternatives

| Model | Database layout | Isolation boundary | Operational trade-off |
|---|---|---|---|
| Shared database + shared schema | One DB, common tables | Tenant key + controls | Simplest initial operations; strongest need for disciplined tenant enforcement |
| Shared database + schema per tenant | One DB, separate schema per tenant | Schema boundary | More complex migrations, schema routing and connection management |
| Database per tenant | Separate DB per tenant | Database boundary | Stronger operational separation; more provisioning, backup, migration and cost overhead |

**Proposal:** Start with shared database + shared schema, provided the controls in this document are accepted and tested. Keep a future dedicated-database path possible through a tenant-to-database routing abstraction; do not build that abstraction prematurely if it complicates the MVP.

## 3. Proposed logical architecture

```text
User / POS Device
       |
       v
Authentication
       |
       v
Resolve active business membership
       |
       v
Request tenant context (server-derived)
       |
       +------------------------------+
       |                              |
       v                              v
Django authorization             PostgreSQL RLS
and tenant-scoped services       (additional DB guard)
       |                              |
       +---------------+--------------+
                       |
                       v
              Shared tenant tables
                       |
          +------------+-------------+
          |            |             |
        Orders      Customers     Catalog
          |            |             |
          +------------+-------------+
                       |
                       v
             Tenant-scoped audit/outbox
```

The active business is selected from the authenticated user's authorized memberships. A client may request a business context, but the server must verify membership and permission before accepting it. A client-supplied `business_id` is never proof of authorization.

## 4. Tenant classification of data

Every model/table must be classified before schema approval.

### 4.1 Global/platform-owned data

Examples may include:

- user login identity and authentication credentials;
- platform-wide permission definitions;
- supported currencies and system reference data;
- provider capability metadata that is not customer-specific.

These records do not automatically receive a tenant `business_id`. Access is governed by platform-level authorization.

### 4.2 Tenant-owned data

Expected tenant-owned domains include:

- business settings and outlets;
- catalog categories, products, variants and prices;
- orders, order items, bills, KOTs and discounts;
- payment records, refunds and reconciliation entries;
- customer profiles, identities and consent records;
- inventory items, stock movements and adjustments;
- WhatsApp templates/configuration references, messages and webhook events;
- segments, campaigns, audience snapshots and attribution;
- tenant audit events, devices and sync/idempotency records.

These tables should normally have `business_id NOT NULL`. Exceptions must be documented and approved rather than silently omitting the tenant key.

### 4.3 Membership and role data

A user may belong to more than one business. Membership links the global user to a tenant and carries business-specific role/status information.

Conceptual relationship:

```text
User 1 --- N BusinessMembership N --- 1 Business
Business 1 --- N Outlet
Business 1 --- N Orders / Customers / Products / ...
```

A user's role in Business A must not grant access to Business B. Role and permission evaluation is performed within the selected membership.

### 4.4 Outlet-level scope

The initial tenant boundary is the business. Where outlet-level permissions are required, records may additionally carry `outlet_id`. Outlet authorization is a second scope inside the tenant; it must never replace `business_id` as the tenant boundary.

## 5. Mandatory data-model invariants

The following are proposed schema rules for tenant-owned tables:

1. `business_id` is non-null.
2. `business_id` references the owning business.
3. Tenant-owned child rows cannot reference a parent row belonging to another business.
4. Business-scoped natural identifiers are unique within a business, not globally unless there is a documented reason.
5. Tenant-owned lookup indexes begin with `business_id` when the query pattern is tenant-scoped.
6. Soft deletion, archival and retention behavior is explicit per domain; soft deletion is not an authorization control.
7. Cross-tenant relationships are prohibited unless an explicitly designed platform-level relationship requires them.
8. Tenant identity must be immutable for financial records after creation. Moving data between businesses is a controlled migration, not an ordinary update.

### 5.1 Composite relationship protection

Application validation alone is insufficient for critical relationships. Where practical, use database constraints that include the tenant key.

For example, a parent may expose a unique key on `(business_id, id)`, and a child can reference the pair `(business_id, parent_id)`. This prevents a child row for Business A from pointing to a parent row owned by Business B.

The exact constraints and Django migration representation will be specified in the schema checkpoint. PostgreSQL support and Django ORM compatibility must be verified before approval.

### 5.2 Uniqueness

Examples of likely business-scoped uniqueness:

- outlet code within a business;
- product SKU within a business, if the product rules require uniqueness;
- bill number within a business/outlet and financial period as defined by the numbering policy;
- external POS identifier within a business and integration;
- idempotency key within its documented tenant/device/operation scope.

Do not assume a phone number is globally unique across all tenants. Customer identity and matching rules require a separate customer-schema decision.

## 6. Application-level tenant isolation

Application enforcement is mandatory even if PostgreSQL RLS is enabled.

### 6.1 Resolve tenant context

For every authenticated request:

1. Authenticate the user.
2. Determine the requested active business, if the API supports business switching.
3. Load and validate an active membership for that user and business.
4. Check the membership's role/permissions for the requested operation.
5. Create an immutable request-scoped tenant context.
6. Pass that context into domain services and repositories.
7. Reject the request if no valid tenant context exists for a tenant-owned operation.

Do not trust a request body, query parameter, URL identifier or header as the source of tenant authority without membership validation.

### 6.2 Query discipline

- Tenant-owned reads must be scoped by the resolved business.
- Writes must assign the server-resolved `business_id`; do not copy it blindly from request payloads.
- Updates/deletes must scope both the object identifier and tenant.
- Nested resources must verify that every referenced object belongs to the same tenant.
- Bulk actions, exports, search, reports and background jobs follow the same rules.
- Avoid unscoped default managers as the only control. Use explicit tenant-aware service/repository contracts and code review checks.
- Do not fetch an object globally and only later check its tenant if the query can safely be tenant-scoped from the start.

### 6.3 Business switching

A user who belongs to multiple businesses may switch active business. Switching must revalidate membership and permissions. Cached data, session state, tokens and background work must not accidentally retain the previous business context.

A business identifier in a JWT/session may identify the selected context, but it is not a permanent substitute for checking membership status and permissions. Revoked or suspended membership must stop granting access according to the token/session revocation policy.

### 6.4 Platform support access

Support/admin access is a separate privileged workflow:

- no implicit access for ordinary staff;
- least privilege and time-bounded elevation where feasible;
- reason/ticket reference for sensitive access;
- immutable audit event recording actor, target business, action and time;
- explicit controls for exports and customer personal data;
- no shared admin credentials.

The exact support role model remains a separate approval item.

## 7. PostgreSQL Row-Level Security (RLS) proposal

### 7.1 Why consider RLS?

PostgreSQL RLS can enforce row visibility and write policies at the database layer. It provides defense in depth against accidental omission of a tenant filter in an application query.

**Proposal:** Evaluate RLS for tenant-owned tables and enable it as a database-level guard after a tested Django integration design is approved.

RLS does not replace authentication, membership checks, role authorization, service-layer validation or tests.

### 7.2 Tenant context propagation

A possible pattern is to set a transaction-local PostgreSQL setting after the server has validated the business membership, then have RLS policies compare each row's `business_id` to that setting.

Illustrative SQL concept only (not approved implementation):

```sql
SELECT set_config('app.business_id', '<validated-business-uuid>', true);
```

The final `true` requests transaction-local scope. The setting must be established inside the same database transaction that performs tenant queries.

### 7.3 Transaction and connection-pooling requirements

Neon may be accessed through pooled connections. Therefore:

- establish tenant context transaction-locally, not as a persistent session setting;
- set it inside an explicit transaction before tenant queries;
- do not assume the next request receives the same physical connection;
- ensure transaction rollback/commit clears transaction-local context;
- test concurrent requests for different businesses under the actual Neon connection mode;
- verify the selected pooler mode and driver behavior before choosing transaction boundaries;
- do not allow tenant queries to run before context is established.

A missing tenant context should fail closed: tenant-owned rows should not be visible or writable.

### 7.4 Database roles and policy ownership

- The runtime application role must not be a superuser and must not have `BYPASSRLS`.
- Table ownership and RLS bypass behavior must be deliberately configured; table owners normally have special RLS behavior unless policies are forced.
- Evaluate `FORCE ROW LEVEL SECURITY` where appropriate.
- Use a separate migration/administrative role for schema changes, with tightly controlled credentials.
- Do not run ordinary application requests using the migration owner role.
- Define explicit SELECT/INSERT/UPDATE/DELETE policies and test each operation.

### 7.5 Important RLS limitation

A custom PostgreSQL setting such as `app.business_id` is a context carrier, not a cryptographic identity. If an attacker gains arbitrary SQL execution under the application role, they may be able to manipulate custom settings. RLS is therefore strong protection against accidental query omissions, but it is not a complete defense against SQL injection or a fully compromised application role.

Parameterized queries, ORM safety, input validation, least-privilege roles, secret protection, dependency patching and security testing remain essential.

### 7.6 RLS rollout gate

Do not enable RLS in production until all of the following are proven:

- tenant context is always set for tenant operations;
- no-context access fails closed;
- cross-tenant SELECT and mutation attempts are denied;
- background workers and webhooks set the correct context;
- migrations and maintenance tasks use controlled roles;
- pooled connection reuse cannot leak context;
- tests cover all CRUD operations and concurrency;
- backup/restore and operational tooling remain usable.

If these conditions cannot be safely met in the first release, application isolation remains mandatory and the RLS decision must be explicitly deferred—not silently assumed.

## 8. Security threat model and mitigations

| Threat / failure | Example impact | Required mitigation |
|---|---|---|
| IDOR / guessed identifiers | Cafe A requests Cafe B's order by ID | Tenant-scoped object lookup; membership and object authorization; cross-tenant tests |
| Missing tenant filter | List API exposes all customers | Tenant-aware service contracts; RLS where approved; query tests and review |
| Forged business ID | User changes payload/header to another business | Resolve context from authenticated membership; reject unauthorized selection |
| Cross-tenant foreign key | A's order item references B's product | Composite tenant-aware constraints; service validation |
| Bulk/export leak | Report or CSV includes multiple tenants | Tenant scope in aggregation/export jobs; row-count and isolation tests |
| Cache-key collision | A receives B's cached dashboard | Include tenant and authorization scope in cache keys; safe invalidation |
| Background-task context loss | Celery job runs without tenant boundary | Persist tenant reference in job payload; revalidate tenant; establish DB context |
| Webhook tenant confusion | Provider callback mapped to wrong business | Verify signature; map provider account/opaque reference to tenant server-side; idempotent processing |
| Offline device spoofing | Device submits data under another business | Registered device bound to tenant; device credentials; server-side validation; replay/idempotency controls |
| RLS context leakage | Pooled connection retains old tenant | Transaction-local context; explicit atomic boundary; pooler concurrency tests |
| Privileged support misuse | Staff accesses customer data without reason | Least privilege, elevation, audit, restricted export |
| SQL injection | Attacker reads or changes tenant data | Parameterized ORM/raw SQL, input handling, least privilege; RLS is defense in depth, not a cure |
| Media URL/object guessing | Tenant sees another tenant's private asset | Server-authorized asset lookup; signed access for private assets; opaque IDs; no secrets in URLs |
| Secrets exposure | Database/Cloudinary credentials leaked | Environment/secret manager; rotation; no secrets in Git/logs; least-privilege credentials |

## 9. Offline POS and sync isolation

Offline-first operation is a locked product requirement. Offline clients must not become trusted authorities for tenant ownership.

Proposed rules:

1. Device registration is associated with one business and, where needed, one outlet.
2. Device credentials are scoped and revocable.
3. A sync payload's `business_id` is checked against the registered device and authenticated principal; it is not trusted by itself.
4. Client-generated transaction IDs and idempotency keys are unique within a documented business/device/operation scope.
5. Server-side idempotency records are tenant-scoped.
6. Every referenced product, customer, tax configuration and outlet is validated against the same business.
7. Conflicts are explicit; never silently reassign a transaction to another tenant.
8. Revoked devices cannot continue syncing merely because they have old local data; recovery/reconciliation is an explicit workflow.
9. Offline data stored on the device needs its own local security, access-control and retention design.

The detailed sync protocol, event ordering, conflict policy and device key lifecycle belong in the Offline-First Architecture and schema checkpoints.

## 10. Cloudinary media isolation

Cloudinary stores media files; PostgreSQL stores ownership and metadata.

Proposed metadata includes:

- `business_id`;
- optional `outlet_id`;
- Cloudinary public ID;
- resource type and format;
- dimensions/size where useful;
- media purpose (for example, product image or business logo);
- uploader and timestamps;
- deletion/archive state.

Rules:

- A Cloudinary folder or naming convention is organizational, **not** an authorization boundary.
- Upload authorization must be performed by the backend against the active business.
- Signed upload parameters must be generated server-side; API secrets must never reach the browser or POS client.
- On retrieval, the backend must verify media ownership before returning a private asset URL or access token.
- Public product/branding images may use a deliberately public delivery policy; private customer or operational documents require a separate private-access policy.
- Do not store sensitive personal documents in publicly accessible image paths.
- Deletion from PostgreSQL and Cloudinary must be coordinated and auditable; failed deletion needs retry/reconciliation.
- Never accept an arbitrary Cloudinary public ID from a client as proof that the asset belongs to that tenant.

The exact public/private media classification is pending a dedicated media and privacy policy.

## 11. Audit, privacy and data lifecycle

Tenant-sensitive events should record, as appropriate:

- actor/user or device;
- business and optional outlet;
- action and affected resource;
- timestamp;
- request/correlation ID;
- outcome and reason;
- source channel (web, POS, API, webhook, background job);
- privileged support context, if applicable.

Avoid logging passwords, access tokens, full payment credentials, secrets or unnecessary customer personal data.

Customer consent, opt-out, export, correction and deletion workflows must be designed in the relevant customer/privacy checkpoints. A business-scoped row filter alone does not satisfy privacy obligations.

Financial records may require retention or immutable audit treatment. The retention/deletion policy must distinguish financial records, customer profile data, messaging records, logs and media; exact legal requirements require separate compliance validation.

## 12. Performance and scaling design

### 12.1 Initial stage

Shared schema is expected to be operationally efficient for the initial product because all tenants use one migration path and one connection/configuration model.

Initial engineering controls:

- indexes aligned with tenant-scoped query patterns, commonly beginning with `business_id`;
- pagination for list APIs;
- bounded report date ranges;
- query-count and slow-query monitoring;
- connection pooling configured for Django and Neon;
- statement/transaction timeouts where appropriate;
- background processing for slow exports, reports and provider calls;
- per-tenant rate and usage limits;
- backup and restore procedures tested before production.

### 12.2 Noisy-neighbor risk

A single large tenant may consume disproportionate CPU, storage, connections or background-worker capacity.

Mitigations to evaluate:

- per-tenant request and job quotas;
- bounded campaign batch sizes;
- rate limits on expensive endpoints;
- asynchronous reporting and exports;
- workload queues and concurrency limits;
- tenant-level usage metrics;
- alerts for unusually large queries or storage growth.

Do not impose arbitrary quotas until product pricing and usage assumptions are validated.

### 12.3 Indexing and table growth

- Use tenant-aware composite indexes based on measured query patterns.
- Avoid adding indexes to every column without workload evidence.
- Evaluate time-based partitioning only when large append-heavy tables (for example, audit, message or event history) justify it.
- Partitioning is not a tenant-isolation mechanism.
- Ensure partition keys and uniqueness requirements are compatible with PostgreSQL constraints.
- Archive or retain data according to an approved lifecycle policy.

### 12.4 Read scaling

Read replicas may be evaluated when reporting workloads affect transactional latency. Replica lag must be considered: a just-created bill or payment may not immediately appear in a replica-backed report. Financial write confirmation and idempotency checks must use the authoritative write path.

### 12.5 Dedicated database migration path

If a tenant becomes large, regulated, contractually isolated or operationally noisy, a future option is to move that tenant to a dedicated database.

Prepare for this possibility by:

- keeping tenant ownership explicit in the schema;
- avoiding cross-tenant foreign keys and joins;
- keeping tenant data export/import boundaries documented;
- avoiding application code that assumes every tenant shares one physical database;
- considering a tenant-to-database routing registry only when the business case justifies it.

Possible migration sequence (future design, not implementation commitment):

1. Select tenant and freeze or control writes for the migration window.
2. Export tenant-owned data in dependency order.
3. Import into the target database while preserving IDs and relationships.
4. Reconcile row counts, financial totals, references and checksums.
5. Validate tenant users, devices, webhooks, media references and scheduled jobs.
6. Switch tenant routing atomically.
7. Monitor errors and reconcile delayed events.
8. Retain a controlled rollback window, then securely retire old tenant rows according to policy.

The exact zero-downtime strategy requires separate design; do not promise zero downtime before testing the migration mechanism.

## 13. Operational and disaster-recovery requirements

Before production:

- automated database backups and documented retention;
- restore drills, not merely backup-success alerts;
- migration review and rollback strategy;
- separate runtime and migration credentials;
- secret rotation procedure;
- database connection, saturation and error monitoring;
- audit-log protection;
- incident response steps for suspected cross-tenant exposure;
- tenant export and account offboarding procedures.

A suspected tenant data leak must trigger containment, evidence preservation, impact assessment and the applicable customer/regulatory notification process.

## 14. Required test matrix

The following tests are release blockers for tenant isolation.

| ID | Scenario | Expected result |
|---|---|---|
| TEN-001 | User A lists orders | Only Business A orders returned |
| TEN-002 | User A requests Business B order ID | Not found/denied; no data disclosure |
| TEN-003 | User A creates order with forged Business B ID | Rejected or server assigns authorized Business A only |
| TEN-004 | A's order item references B's product | Database/service rejects it |
| TEN-005 | User lacks active membership | Tenant operation denied |
| TEN-006 | Membership revoked during session | Access denied according to revocation policy |
| TEN-007 | User switches between authorized businesses | Context changes only after membership validation |
| TEN-008 | Bulk update/delete with foreign IDs | No cross-tenant mutation |
| TEN-009 | Reports, search and exports | Results remain tenant-scoped |
| TEN-010 | Cache entries for A and B | No cross-tenant cache reuse |
| TEN-011 | Background job missing/forged tenant context | Job fails closed |
| TEN-012 | Webhook maps to another tenant's provider account | Rejected/quarantined; no cross-tenant mutation |
| TEN-013 | Device A syncs a Business B transaction | Rejected |
| TEN-014 | Duplicate sync request | Idempotent; no duplicate financial record |
| TEN-015 | RLS query without tenant context | No tenant rows visible/writable |
| TEN-016 | RLS CRUD with Business A context | A rows only |
| TEN-017 | RLS CRUD with Business B context | B rows only |
| TEN-018 | Concurrent pooled requests for A and B | No context leakage |
| TEN-019 | Runtime DB role attempts RLS bypass | Permission denied |
| TEN-020 | Cloudinary asset ID from another tenant | Backend denies unauthorized access |
| TEN-021 | Privileged support access | Explicit permission and audit event required |
| TEN-022 | Tenant export | Only requested tenant's approved data included |
| TEN-023 | Tenant migration rehearsal | Counts, relationships and financial totals reconcile |
| TEN-024 | Large tenant workload | Quotas/monitoring protect shared service within defined limits |

Tests must run against PostgreSQL, not rely only on SQLite behavior. RLS and constraint tests must use a role configuration representative of the runtime application role.

## 15. Decisions proposed for approval

| Decision | Proposal | Status |
|---|---|---|
| Initial tenancy model | Shared Database + Shared Schema | Pending |
| Tenant boundary | Business/workspace; outlets are child scope | Pending |
| Tenant key | UUID `business_id` on tenant-owned records | Pending |
| Membership | Global user linked to business through membership | Pending |
| Application isolation | Server-derived context + tenant-scoped services/queries | Required proposal |
| Database isolation | Evaluate PostgreSQL RLS as defense in depth | Pending |
| RLS context | Transaction-local context inside explicit transaction | Pending technical validation |
| Runtime DB role | Non-superuser, no `BYPASSRLS`, separate migration role | Required proposal |
| Cross-tenant relations | Prohibited unless explicitly designed | Required proposal |
| Media | Cloudinary files; PostgreSQL ownership metadata | Pending |
| Offline devices | Registered and tenant-bound; server validates sync | Required proposal |
| Future scale-out | Dedicated DB per selected tenant remains a future option | Pending |

## 16. Open questions for later checkpoints

These are intentionally not decided here:

1. Should business ownership be represented by a separate `Business` model, or should the product use a broader `Workspace` abstraction?
2. Can a user belong to multiple businesses, and which roles are needed for MVP?
3. Will outlet-level permissions be required in the first pilot?
4. Which tenant-owned tables need RLS in the first release?
5. Which Neon connection mode will be used, and what transaction/pooling behavior must be supported?
6. Which media classes are public, private or sensitive?
7. What are the retention, export and deletion requirements for each data category?
8. What tenant usage thresholds should trigger capacity review or dedicated infrastructure?

These questions must be resolved in the relevant architecture/schema checkpoints rather than guessed during coding.

## 17. Acceptance criteria for this design document

This checkpoint can be marked **DESIGN APPROVED** only when the project owner explicitly approves:

- the proposed tenancy model and tenant boundary;
- tenant-owned versus global data classification principles;
- application-level isolation requirements;
- the RLS decision and its limitations/operational requirements;
- offline-device tenant binding;
- Cloudinary ownership/access rules;
- the threat mitigations and mandatory test matrix;
- the future scaling and dedicated-database migration direction;
- all remaining open questions or their explicit deferral.

Approval of this document does not approve individual database schemas, API implementation, production RLS enablement or code changes. Those remain separate checkpoints.

---

## 18. References

- `docs/BLUEPRINT.md` — offline-first, multi-tenancy, transaction integrity, privacy and audit principles.
- `docs/MARKET_TRUTH.md` — data portability, tenant isolation and privacy-by-design principles.
- PostgreSQL Row Security Policies: https://www.postgresql.org/docs/current/ddl-rowsecurity.html
- Django database transactions: https://docs.djangoproject.com/en/5.2/topics/db/transactions/
- Neon connection pooling: https://neon.com/docs/connect/connection-pooling

**F0.1.1 design review: APPROVED by project owner on 2026-12-14.**  
**Implementation authorization: NOT GRANTED by this approval.**
