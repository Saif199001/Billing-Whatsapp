# F0.1.3 — Core Database Schema Design

**Project:** Billing WhatsApp — Cafe Billing + Customer Growth Platform  
**Document ID:** F0.1.3  
**Status:** DESIGN APPROVED — CLOSED — IMPLEMENTATION NOT AUTHORIZED  
**Version:** 1.0 (owner-approved design)  
**Prepared on:** 2026-12-14  
**Depends on:** F0.1.1 and F0.1.2  
**Product baselines:** docs/BLUEPRINT.md, docs/MARKET_TRUTH.md  
**Target stack:** Django + Django REST Framework, Neon PostgreSQL, Cloudinary

> This is a schema design proposal for review. It does not authorize Django model code, SQL DDL, migrations, production database changes, RLS activation, API implementation, or merging design branches into main.

---

## 1. Purpose

F0.1.3 defines the foundational relational schema for global identity, businesses (tenants), business membership, outlets, and the first version of role-based access control.

It must answer:
- Which records are global and which belong to a tenant?
- How does one global user safely access one or more businesses?
- How is business ownership represented without making User tenant-owned?
- How are outlets scoped beneath a business?
- How are roles and permissions represented without privilege leakage?
- Which constraints must PostgreSQL enforce?
- What lifecycle and deletion rules protect tenant integrity?

The design supports the locked offline-first cafe platform and its initial 1–3 outlet ICP while allowing multi-outlet growth.

## 2. Scope

### Included
1. Global User identity/profile boundary.
2. Business tenant-root table.
3. BusinessMembership join table.
4. Outlet table.
5. Global permission catalogue.
6. Role definitions and role-permission mapping.
7. Membership-to-role assignment.
8. Outlet-scoped access boundary.
9. Core foreign keys, unique/check constraints, indexes and lifecycle rules.
10. Tenant isolation and authorization invariants.

### Excluded / deferred
- Passwords, sessions, email/phone verification, OTP, MFA, OAuth, recovery and credential lifecycle.
- Invitation token generation, secure token storage, delivery, acceptance API and expiry workflow.
- Detailed platform support access workflow and impersonation implementation (the CORE-11 security boundary is locked; its operational schema/workflow is deferred to the dedicated support/audit design).
- Detailed audit, outbox, idempotency and webhook schemas.
- Registered device credentials, offline sync and conflict resolution.
- Catalog, products, orders, bills, KOT, payments, refunds, inventory and tax.
- Customer identity, deduplication, consent and retention.
- WhatsApp, campaigns, Cloudinary upload workflow and media table.
- Subscription, plan, billing and usage metering.
- API contracts, UI, Django model code, SQL and migrations.

## 3. Locked constraints inherited from F0.1.1 / F0.1.2

- One Neon PostgreSQL database and one shared application schema for MVP.
- Business is tenant root; Outlet is subordinate operational scope.
- User is global and may belong to multiple businesses.
- Business-specific access is mediated by BusinessMembership.
- Tenant-owned rows carry non-null business_id, except Business root and documented global records.
- UUID primary keys and native PostgreSQL UUID columns.
- Tenant-aware relationships prevent cross-tenant references.
- Tenant-scoped uniqueness is database-enforced.
- Timezone-aware timestamps persisted as UTC instants.
- RLS is defense in depth; application authorization remains mandatory.
- Runtime DB role is non-superuser and has no BYPASSRLS.
- Client-supplied business/outlet IDs are selectors, never proof of authorization.
- No per-tenant schemas or database-per-tenant routing in MVP.
- Platform staff/support access is separate from tenant membership and must use explicit, time-bounded, purpose-bound, audited authorization; no implicit tenant bypass (CORE-11 Option A).
- This design does not authorize implementation or RLS activation.

## 4. Proposed entity map

~~~text
GLOBAL IDENTITY
    User
      | 1
      | N
BusinessMembership N ---- 1 Business (tenant root)
                               | 1
                               | N
                             Outlet

GLOBAL ACCESS CATALOGUE
Permission 1 --- N RolePermission N --- 1 Role
                                            |
                                      role_id FK
                                            |
                                  BusinessMembership

OPTIONAL OUTLET SCOPE
BusinessMembership --- OutletAccess --- Outlet
~~~ 

The map is conceptual. OutletAccess is tenant-linked and must carry business_id. BusinessMembership stores the direct role_id selected under CORE-04.

## 5. Proposed schema inventory

| Table | Ownership | Tenant key | Purpose |
|---|---|---|---|
| accounts_user | Global | None | Global principal/profile |
| tenancy_business | Tenant root | Its own id | Cafe/business workspace |
| tenancy_business_membership | Tenant-linked access | business_id | User's membership/status |
| tenancy_outlet | Tenant-owned | business_id | Operational outlet |
| access_permission | Global | None | Stable permission catalogue |
| access_role | Global in MVP | None | Centrally managed role definitions |
| access_role_permission | Global | None | Role-to-permission mapping |
| access_outlet_access | Tenant-linked access | business_id | Optional outlet scope |

Names are logical proposals, not final Django db_table commitments.

## 6. Entity specifications

### 6.1 User — global identity

**Proposed table:** accounts_user  
**Ownership:** Global/platform; no business_id.

| Field | Proposed type | Required | Purpose / rule |
|---|---|---:|---|
| id | UUID | Yes | Primary key; server-generated |
| display_name | varchar(120) | Yes | Human-readable name |
| email | varchar(254) | No* | Contact/login candidate |
| phone_e164 | varchar(20) | No* | Normalized international phone |
| is_active | boolean | Yes | Platform account availability; default true |
| created_at | timestamptz | Yes | UTC creation instant |
| updated_at | timestamptz | Yes | UTC update instant |

*Email and phone are nullable at core-schema level. Per owner decision CORE-01, at least one identifier (email or phone) must be verified before the account is eligible for authenticated use. Exact verification lifecycle and enforcement belong to the authentication design. Do not add a database check in this core schema.

Rules:
- User has no single business_id.
- One person can be a member of multiple businesses.
- Email and phone are globally unique when non-null, per owner-approved CORE-02. Persist email in a trimmed, canonical case-folded form and store phone in E.164 form. Enforce email uniqueness with a PostgreSQL unique index on `LOWER(email)` filtered to non-NULL values, and phone uniqueness with a PostgreSQL unique index on `phone_e164` filtered to non-NULL values. The canonicalization service and database indexes are complementary: normalization gives consistent stored values, while the indexes are the final race-safe uniqueness authority. Multiple users may have NULL for either optional identifier. Unverified values also reserve their identifier; deactivation does not release it. Verification status and pending identifier-change workflow remain authentication concerns.
- No plaintext passwords, OTPs, recovery tokens or provider secrets in profile fields.
- Deactivation does not delete memberships or business data.
- Business-specific preferences belong elsewhere only when justified.

**CORE-01 — OWNER DECISION: OPTION D (APPROVED).** Keep both email and phone nullable at core-schema level. At least one of the two identifiers must be verified before the account is eligible for authenticated use. Both may be present, but neither is individually mandatory. Verification lifecycle and exact enforcement are defined in the authentication checkpoint. WhatsApp contact-number policy is not implicitly the same as verified login-phone policy.

**CORE-02 — OWNER DECISION: GLOBAL UNIQUENESS (APPROVED).** Each non-null email and phone value must be globally unique across User accounts. Email is trimmed and persisted in a canonical case-folded form; PostgreSQL enforces case-insensitive uniqueness with a unique index on `LOWER(email)` where email is not NULL. Phone is normalized and stored in E.164 format; PostgreSQL enforces uniqueness with a unique index on `phone_e164` where it is not NULL. NULL remains allowed for either optional field and multiple NULL values do not conflict. Unverified identifiers also reserve their values; inactive accounts retain their identifiers. Verification is separate from uniqueness. Authentication design must define safe claim/change/verification flows; a pending identifier change must not overwrite an existing verified identifier until the new value is successfully verified. Database unique indexes are the final authority and must reject concurrent duplicate assignments.

### 6.2 Business — tenant root

**Proposed table:** tenancy_business. Its id is the tenant identifier; no redundant business_id column.

| Field | Proposed type | Required | Purpose / rule |
|---|---|---:|---|
| id | UUID | Yes | Primary key and tenant identifier |
| name | varchar(160) | Yes | Business display name |
| legal_name | varchar(200) | No | Legal name if different |
| business_code | varchar(40) | No | Optional human reference |
| status | varchar(20) | Yes | active, suspended, closed |
| default_timezone | varchar(64) | Yes | IANA timezone |
| default_currency | char(3) | Yes | ISO 4217 code; explicit default |
| created_at | timestamptz | Yes | UTC creation instant |
| updated_at | timestamptz | Yes | UTC update instant |

Rules:
- Every tenant-owned child references this Business.
- Business status is the authoritative lifecycle state: `active`, `suspended` or `closed`. Allowed transitions and their authorization/concurrency requirements are specified in A10.
- Business closure is a controlled lifecycle transition, not a cascading deletion. A closed Business blocks normal operational activity while retaining its historical and financial records. Outlet closure/inactivation likewise preserves historical references. Any exceptional permanent purge must be a separate, explicitly authorized retention/compliance workflow; it is not part of ordinary closure.
- Business lifecycle is not represented by a `deleted_at` column. Suspension and closure are explicit status values; ordinary archive/soft-delete timestamps are not part of the core Business schema.
- Business timezone and currency are mandatory, explicit defaults set at Business creation; do not silently infer or substitute them after creation. For an India-based Business, the creation flow may suggest `Asia/Kolkata` and `INR`, but these are suggestions rather than hard-coded global defaults. Outlet may optionally override timezone; Outlet-level currency override is out of MVP scope.
- business_code is optional and has no global uniqueness requirement in MVP. If a future issuing policy needs uniqueness within a defined scope, that policy must be separately reviewed; the Business UUID remains the authoritative identity.
- Subscription/entitlement restrictions are separate from lifecycle status.

### 6.3 BusinessMembership — tenant membership

**Proposed table:** tenancy_business_membership; tenant key business_id NOT NULL.

| Field | Proposed type | Required | Purpose / rule |
|---|---|---:|---|
| id | UUID | Yes | Primary key |
| business_id | UUID FK | Yes | Tenant |
| user_id | UUID FK | Yes | Global User |
| status | varchar(20) | Yes | invited, active, suspended, revoked |
| joined_at | timestamptz | No | First successful activation instant; immutable thereafter |
| last_activated_at | timestamptz | No | Most recent successful activation/reactivation instant |
| suspended_at | timestamptz | No | Start of the current suspension; NULL outside suspended status |
| invited_by_membership_id | UUID FK | No | Optional same-business actor; when non-NULL, composite FK `(business_id, invited_by_membership_id)` → BusinessMembership `(business_id, id)` |
| created_at | timestamptz | Yes | DB-generated UTC row-creation instant; immutable |
| updated_at | timestamptz | Yes | DB-managed UTC instant of the latest successful row mutation |
| revoked_at | timestamptz | No | Start of the current revoked state; NULL outside revoked status |
| role_id | UUID FK | No (nullable) | Optional before activation; when non-NULL references the global Role catalogue |
| outlet_access_mode | varchar(20) | Yes | `ALL_OUTLETS` or `SELECTED_OUTLETS`; explicit outlet-scope state, default `ALL_OUTLETS` for a newly created membership |

**FC-05 — tenant ownership immutability (OWNER APPROVED — OPTION A).** `BusinessMembership.business_id` is immutable after row insertion. No normal application, service, admin, background-job or direct database write path may update it to another Business. The database must reject any UPDATE that changes this column, including updates made through alternate write paths; service-layer validation provides an early controlled error but is not the final enforcement boundary. Other membership fields may change only under their separately defined authorization and lifecycle rules. Rejoining/reactivating a membership reuses the same row only within its original Business under CORE-03. A User joining another Business receives a separate BusinessMembership row; the existing membership is never moved. A05 composite FKs remain required for same-Business references, but they do not replace this independent immutability rule. Any future business-transfer requirement is outside this schema and requires a separately approved design; it must not be implemented as an ordinary `business_id` update or silently migrate tenant history.

**Database enforcement contract.** A database-side UPDATE guard must compare OLD and NEW `business_id` and reject a change before it can commit, regardless of whether dependent OutletAccess or inviter rows exist. Ordinary runtime privileges and application paths must not be able to disable, replace or bypass this protection. The exact PostgreSQL trigger/privilege mechanism and Neon/Django compatibility remain implementation-spike verification items; no executable DDL is selected here.

**FC-06 — global User identity immutability (OWNER APPROVED — OPTION A).** `BusinessMembership.user_id` is immutable after row insertion. No normal application, service, admin, background-job or direct database write path may reassign an existing membership to another global User. A database-side UPDATE guard compares OLD and NEW `user_id` and rejects any change, including when no dependent records exist; service validation is an early error boundary only. A User joining another Business receives a separate BusinessMembership row, while rejoining/reactivating within the same Business reuses the existing row under CORE-03. The `(business_id, user_id)` unique constraint remains unchanged. A03 enforcement must treat `user_id` as a protected membership identity field: its defensive mutation coverage must reject identity reassignment, and any separately approved exceptional operation must identify and validate every affected Business without permitting an ordinary membership move. A05 same-Business composite FKs and FC-05 `business_id` immutability remain complementary; neither substitutes for `user_id` immutability. Any future identity-transfer requirement needs a separate owner-approved design and must not rewrite membership or audit history.

**FC-06 database enforcement contract.** The database guard must reject `user_id` changes across all ordinary runtime write paths, including direct SQL. Runtime privileges must not permit disabling, replacing or bypassing the guard. The exact PostgreSQL trigger/privilege mechanism and Neon/Django compatibility remain implementation-spike verification items; no executable DDL is selected here.

**A09 lifecycle timestamp rule (OWNER APPROVED — OPTION A):** BusinessMembership stores current lifecycle timestamps separately from immutable lifecycle-event history. `created_at` is generated by the database on insertion and cannot be changed. `updated_at` is database-managed and advances on every successful row mutation. `joined_at` records the first successful activation and is never overwritten on later reactivation. `last_activated_at` records the latest successful activation/reactivation. `suspended_at` records the start of the current suspension and is NULL whenever status is not `suspended`. `revoked_at` records the start of the current revoked state and is NULL whenever status is not `revoked`. All values are timezone-aware UTC instants generated by the trusted database/server path; clients cannot supply or override them.

**Lifecycle timestamp state matrix:**
- `invited`: `joined_at`, `last_activated_at`, `suspended_at` and `revoked_at` are NULL.
- `active`: `joined_at` and `last_activated_at` are non-NULL; `suspended_at` and `revoked_at` are NULL.
- `suspended`: `joined_at` and `last_activated_at` are non-NULL; `suspended_at` is non-NULL; `revoked_at` is NULL.
- `revoked`: `revoked_at` is non-NULL; `suspended_at` is NULL. `joined_at` and `last_activated_at` are either both NULL (revoked before first activation) or both non-NULL (revoked after activation).

**Transition semantics:** first activation sets `joined_at` and `last_activated_at` together. Suspension sets `suspended_at` and preserves the activation timestamps. Reactivation from suspension clears `suspended_at`, updates `last_activated_at`, and preserves `joined_at`. Revocation sets `revoked_at`, clears `suspended_at`, and preserves any activation timestamps. Reactivation from revocation clears `revoked_at`, updates `last_activated_at`, and preserves `joined_at`; if the membership was revoked before its first activation, first activation sets both activation timestamps. Revoke/reactivate cycles reuse the same membership row under CORE-03. A status transition and all associated timestamp changes occur atomically in one transaction.

PostgreSQL row-local CHECK constraints must enforce the state matrix and timestamp ordering where expressible. The controlled lifecycle service/transaction path must enforce transition legality, timestamp generation, immutable `created_at`/`joined_at`, and automatic `updated_at`. A database-side protection is required so alternate write paths cannot forge lifecycle timestamps or leave an invalid state. Historical transitions (actor, previous status, new status, event instant and relevant reason/correlation) are append-only audit events in the separately deferred audit architecture; current-state columns are not a substitute for that history. Invitation sending, expiry and token timestamps remain outside this core schema.

**A06 lifecycle rule (OWNER APPROVED — OPTION A):** `role_id` is nullable at the database column level so an invited membership may be created without a final role. An invited membership may have `role_id = NULL` or a valid preassigned Role. An active membership must always have a non-NULL `role_id`; PostgreSQL must enforce the same-row invariant `status = 'active' => role_id IS NOT NULL` with a database constraint. Activation must validate that the selected Role is active and atomically assign `role_id` (if not already assigned) and change status to `active` in one transaction. If any validation or write fails, the transaction rolls back and the membership remains invited. Once assigned, the role is retained when a membership becomes suspended or revoked; suspension/revocation must not silently clear it. A role cannot be cleared from an active membership. Role activity is a cross-row condition and must be checked by the controlled service/transactional enforcement path, not represented as an ordinary row CHECK. This rule does not weaken the A03 active-Business qualifying-Owner invariant.

Required unique constraint: (business_id, user_id), one membership per user/business. **CORE-03 — OWNER DECISION (APPROVED):** this cardinality is locked. A user may have memberships in multiple businesses, but may have only one membership record per business. Rejoining after revocation/reactivation follows the same membership record and lifecycle; do not create duplicate rows.

**CORE-04 — OWNER DECISION: OPTION A (APPROVED).** Store one `role_id` directly on BusinessMembership. Each membership has exactly one effective role in MVP. Do not create a separate MembershipRole table for MVP. Role changes update the membership's role assignment; historical attribution belongs in the dedicated audit design, not a speculative role-assignment table.

**CORE-05 — OWNER DECISION (APPROVED).** Enforce exactly one effective role per membership in MVP. A user cannot simultaneously hold Owner + Admin (or any other combination) within the same BusinessMembership. This is consistent with the direct `role_id` field selected in CORE-04. Different memberships in different businesses may have different roles.

Rules:
1. Membership is usable only if User, Business and Membership are all active.
2. Global authentication alone grants no business access.
3. BusinessMembership is resolved server-side using authenticated user_id and requested business_id.
4. A client-supplied business_id is not proof of membership.
5. Revocation/suspension must take effect on the next authorized request, not depend on stale token role claims.
6. A user's role in one business never carries into another.
7. Invitation token lifecycle is deferred.
8. Preserve membership history; revoke rather than hard-delete.

### 6.4 Outlet — subordinate operational scope

**Proposed table:** tenancy_outlet; tenant key business_id NOT NULL.

| Field | Proposed type | Required | Purpose / rule |
|---|---|---:|---|
| id | UUID | Yes | Primary key |
| business_id | UUID FK | Yes | Tenant root |
| name | varchar(160) | Yes | Outlet display name |
| outlet_code | varchar(40) | No | Business-scoped code |
| status | varchar(20) | Yes | active, inactive, closed |
| timezone | varchar(64) | No | Optional IANA override |
| address_line_1 | varchar(200) | No | Address |
| address_line_2 | varchar(200) | No | Address |
| locality | varchar(120) | No | Locality |
| city | varchar(120) | No | City |
| state_region | varchar(120) | No | State/region |
| postal_code | varchar(20) | No | Postal code |
| country_code | char(2) | No | ISO 3166-1 alpha-2 |
| created_at | timestamptz | Yes | UTC creation instant |
| updated_at | timestamptz | Yes | UTC update instant |

Rules:
- Outlet belongs to exactly one Business and cannot be reassigned through normal update.
- Unique outlet_code is scoped to business; nullable codes may repeat only when the DB's chosen constraint semantics allow it.
- Outlet status is the authoritative lifecycle state: `active`, `inactive` or `closed`; allowed transitions and parent-Business coordination are specified in A10.
- Inactive/closed outlets remain available for historical references.
- Outlet lifecycle is not represented by a `deleted_at` column; archive/soft-delete timestamps are not part of the core Outlet schema.
- Every future tenant-owned record referencing Outlet must also carry business_id and enforce same-business relationship.
- Effective timezone is Outlet override or Business default.
- Schema supports multiple outlets from day one; MVP UX remains appropriate for 1–3 outlets.

**FC-07 — Outlet tenant ownership immutability (OWNER APPROVED — OPTION A).** `Outlet.business_id` is immutable after row insertion. No normal application, service, admin, background-job or direct database write path may move an existing Outlet to another Business. A database-side UPDATE guard compares OLD and NEW `business_id` and rejects any change even if no dependent rows currently exist; service validation is an early controlled error only. A Business that needs an equivalent Outlet must create a new Outlet under its own tenant identity; it cannot adopt or reassign the existing Outlet row. Historical references remain attached to the original Business. A05 composite foreign keys and A07 `(business_id, id)` parent uniqueness remain required but are complementary and do not replace this immutability rule. Any future Outlet transfer requirement needs a separate owner-approved design that explicitly addresses tenant-owned references and history; it must not be implemented as an ordinary `business_id` update.

**FC-07 database enforcement contract.** The database guard rejects changes to `Outlet.business_id` across all ordinary runtime write paths, including direct SQL. Runtime privileges must not permit disabling, replacing or bypassing the guard. The exact PostgreSQL trigger/privilege mechanism and Neon/Django compatibility remain implementation-spike verification items; no executable DDL is selected here.
## 7. Role and permission model

### 7.1 Permission catalogue

**Proposed table:** access_permission (global).

| Field | Type | Required | Purpose |
|---|---|---:|---|
| id | UUID | Yes | Primary key |
| code | varchar(100) | Yes | Stable machine key; globally unique |
| name | varchar(120) | Yes | Label |
| description | varchar(300) | No | Meaning/boundary |
| domain | varchar(60) | Yes | Domain grouping |
| is_active | boolean | Yes | Availability |
| created_at | timestamptz | Yes | UTC timestamp |

Illustrative codes only: business.view, business.settings.manage, members.view, members.invite, members.manage_roles, outlets.view, outlets.create, outlets.update, catalog.view, catalog.manage, orders.view, orders.create, orders.void, reports.view.

Final permission catalogue must map to actual product actions and API operations. Avoid broad admin.all permissions for ordinary users. Permission `code` is an immutable, globally unique machine identifier: do not rename or reuse a code for a different meaning. A retired permission is marked inactive through a controlled catalogue release and remains reserved; physical deletion is prohibited in ordinary operations. Permission labels/descriptions may change only through reviewed releases.

**FC-04 remediation — Permission deactivation authorization semantics (OWNER APPROVED — OPTION A).** An inactive Permission never grants effective authorization, even when an existing RolePermission mapping remains present. A permission is eligible to grant access only when the assigned Role is active, the Permission is active, the corresponding RolePermission mapping exists, and all applicable User, Business and BusinessMembership lifecycle/tenant-context requirements pass. Existing RolePermission mappings are preserved when a Permission is deactivated; deactivation does not automatically delete or rewrite mappings. If that Permission is later reactivated through a controlled catalogue release, a preserved mapping becomes eligible again only after all authorization conditions are re-evaluated and pass. Permission activation/deactivation is deployment-controlled under A08 and requires impact assessment, authorization regression coverage, and authorization-cache invalidation/versioning after successful commit. A stale, unavailable or inconsistent cache must never preserve or restore access to an inactive Permission; authorization must consult authoritative catalogue state or fail closed. This rule defines authorization behavior only and does not add a new table or change the RolePermission schema.

### 7.2 Role definitions

**Proposed table:** access_role (global, centrally managed in MVP).

| Field | Type | Required | Purpose |
|---|---|---:|---|
| id | UUID | Yes | Primary key |
| code | varchar(60) | Yes | Globally unique stable code |
| name | varchar(100) | Yes | Display name |
| description | varchar(300) | No | Role purpose |
| is_active | boolean | Yes | Availability |
| created_at | timestamptz | Yes | UTC timestamp |
| updated_at | timestamptz | Yes | UTC timestamp |

The only permitted MVP role codes are exactly: `owner`, `admin`, `manager`, `cashier` and `viewer`. No tenant-created or other custom Role rows are allowed in MVP. These are centrally managed system roles; role names/descriptions may be revised through a reviewed catalogue release, but each code is an immutable machine identifier and must never be renamed, reassigned or repurposed. The stable `owner` code remains subject to the A03 owner invariant.

The `is_system_role` field is intentionally omitted: all five MVP roles are system-managed, so a mutable boolean would be redundant and could be mistaken for an enforcement boundary. Catalogue authority is established by database privileges and the controlled release process below, not by a row flag.

**CORE-06 — OWNER DECISION: OPTION A (APPROVED).** MVP uses centrally managed system-defined roles only: Owner, Admin, Manager, Cashier and Viewer. These role definitions and their permission mappings are controlled centrally by the platform; a Business owner cannot create custom roles or modify the permissions of the predefined roles. Business-specific custom roles and arbitrary permission editing are deferred to a separately reviewed future scope. The exact permission mapping for each system role remains part of the detailed RBAC permission-matrix checkpoint.


### 7.3 RolePermission

**Proposed table:** access_role_permission.

| Field | Type | Required | Purpose |
|---|---|---:|---|
| id | UUID | Yes | Primary key |
| role_id | UUID FK | Yes | Role |
| permission_id | UUID FK | Yes | Permission |
| created_at | timestamptz | Yes | Assignment timestamp |

Unique constraint: (role_id, permission_id). The complete mapping is centrally managed, version-controlled reference data. Additions, removals or changes to any mapping are permitted only through a reviewed catalogue release with documented rationale, before/after diff, affected-role and affected-permission analysis, authorization regression coverage, and cache/version invalidation. Business Owner/Admin actions and ordinary application APIs must never mutate this global mapping.

### A08 remediation — centrally managed catalogue protection (OWNER APPROVED — OPTION A)

**Authority boundary.** The Role, Permission and RolePermission tables are global platform reference data, not tenant-managed records. Business Owner/Admin permissions govern membership role assignment within their Business; they do not confer authority to create/edit/deactivate global roles, create/edit/deactivate permissions, or alter RolePermission mappings.

**Database privilege boundary.** The normal runtime database principal receives SELECT-only privileges on `access_role`, `access_permission` and `access_role_permission`. It must not own these tables and must not have INSERT, UPDATE, DELETE, TRUNCATE, REFERENCES-granting or DDL/ownership authority over them. A separate tightly controlled migration/deployment principal owns or is explicitly authorized to write these catalogue tables. Catalogue writes occur only in reviewed, version-controlled releases; credentials for that principal are not exposed to application requests, tenant users, background jobs or ordinary admin interfaces. Runtime writes to `BusinessMembership.role_id` remain allowed subject to membership authorization and lifecycle rules: read-only catalogue privileges do not prevent a child FK assignment to an existing Role.

**Catalogue lifecycle.** MVP contains exactly the five approved Role codes listed in Section 7.2; custom Role rows are not supported. Role codes and Permission codes are immutable and never reused for a different semantic meaning. Role names/descriptions and Permission labels/descriptions may change only through controlled releases. RolePermission mapping changes are likewise release-controlled. Referenced Role/Permission rows are not physically deleted; foreign keys use restrictive/no-action deletion semantics, and deactivation is the ordinary retirement mechanism. Deactivation requires impact analysis across active memberships and role mappings, A03 owner-invariant validation, authorization regression tests, and cache/version invalidation. An Owner Role cannot be deactivated if doing so would violate A03. Retired codes remain reserved.

**Enforcement boundary.** `is_system_role` is removed from the proposed Role schema because all MVP roles are centrally managed; it is not an authorization control. Application validation, Django admin hiding, UI restrictions or a boolean flag are not substitutes for database privileges and controlled release authority. Any future custom-role capability requires a separately approved architecture change and revised privilege model.


### 7.4 Membership role storage — direct role field (approved)

Per owner-approved CORE-04 Option A, `role_id` is stored directly on BusinessMembership. This enforces one effective role per membership in MVP and avoids a separate MembershipRole join table.

Constraints and rules:
- `role_id` is a nullable FK to the global Role catalogue; NULL is permitted only while the membership is invited.
- An active membership must have a non-NULL `role_id`; PostgreSQL enforces this row-local lifecycle invariant.
- A Role must be active when assigned, when a membership is activated, and whenever authorization is evaluated. The activation service validates cross-row Role activity within the same transaction.
- Suspended and revoked memberships retain their last assigned `role_id`; clearing a role is not a valid lifecycle transition.
- Role changes require same-business authorization and a controlled service transaction.
- Assignment actor, previous role, new role and timestamp are captured by the dedicated audit design.
- A membership cannot hold multiple simultaneous roles in MVP.
- Do not create `access_membership_role` for MVP. Revisit only through a separately reviewed architecture change if multiple concurrent roles become a proven requirement.

### 7.5 OutletAccess — outlet scope

**Proposed table:** access_outlet_access. Fields: id UUID PK; business_id UUID NOT NULL; membership_id UUID NOT NULL; outlet_id UUID NOT NULL; granted_by_membership_id UUID nullable; created_at timestamptz; revoked_at timestamptz nullable.

Constraints:
- Membership, Outlet and granting actor (when present) must belong to the same Business. Enforce the exact composite foreign keys defined in Section 8; application validation alone is insufficient.
- `membership_id` and `outlet_id` are required. `granted_by_membership_id` is nullable; when non-NULL, its composite FK must resolve to a membership in the same Business. A NULL actor value is permitted and does not weaken the recipient/outlet constraints.
- Prevent duplicate active grants for (business_id, membership_id, outlet_id); preserve revoked grant history and define re-grant as a new active grant after the prior grant is revoked.
- A grant is effective only while its membership is active, its outlet is active, and the Business is active.
- `ALL_OUTLETS` membership must have no active OutletAccess grants. `SELECTED_OUTLETS` membership may have one or more active grants or zero grants; zero means no outlet access.
- Scope-mode changes and the corresponding grant creation/revocation must occur in one controlled transaction. Reject inconsistent intermediate/final states.
- Revocation preserves history.

**A11 OutletAccess lifecycle contract (OWNER APPROVED — F01–F08):** At most one active grant exists per `(business_id, membership_id, outlet_id)`; every regrant is a new row; Outlet inactivation/closure and membership suspension/revocation revoke affected grants atomically; Business suspension preserves grants but denies access, while Business closure revokes them; grant creation requires an active Business, active `SELECTED_OUTLETS` membership, active same-Business Outlet and active authorized grantor; trusted timestamps and mandatory audit events are enforced in the same transaction. These rules supplement, and do not weaken, A01/A03/A05/A07/A09/A10.

**CORE-07 — OWNER DECISION: OPTION A (APPROVED; A01 REMEDIATION).** `BusinessMembership.outlet_access_mode` is the single source of truth for outlet scope. Allowed values are `ALL_OUTLETS` and `SELECTED_OUTLETS`; new memberships default to `ALL_OUTLETS`. In `ALL_OUTLETS`, the member may access every active Outlet in the same active Business, subject to role permissions, and no active OutletAccess grant rows may exist. In `SELECTED_OUTLETS`, the member may access only explicitly granted active Outlets in the same Business; zero active grants means zero outlet access, never business-wide access. Revoking the final selected grant does not change the mode. Returning to business-wide access requires an explicit switch to `ALL_OUTLETS`. Inactive/closed outlets and suspended/revoked memberships are always denied. The mode and grant changes must be atomic, validated and audited; authorization must fail closed.

### A01 remediation — explicit outlet-scope state

The previous empty-grant inference was fail-open: revoking all selected grants could accidentally restore business-wide access. The approved correction is the explicit `BusinessMembership.outlet_access_mode` field described in Section 6.3 and the OutletAccess rules in Section 7.5. The mode, not the presence/absence of grants alone, determines whether the membership is business-wide or selected-scope.

Transition contract:
- `ALL_OUTLETS` → `SELECTED_OUTLETS`: in one transaction, set the selected mode and create the requested grants. If no grants are supplied, commit a selected scope with zero outlet access; do not retain an implicit all-outlet fallback.
- `SELECTED_OUTLETS` → `ALL_OUTLETS`: in one transaction, revoke/archive every active selected grant and set the all-outlet mode. Business-wide access is effective only after the transaction commits.
- Grant/revoke within `SELECTED_OUTLETS`: preserve the mode. Revoking the final grant leaves zero access.
- Any active grant found under `ALL_OUTLETS`, invalid mode, cross-business relationship, inactive outlet, or inconsistent state must be rejected or denied; authorization must fail closed.
- Scope changes must record actor, prior/new mode, affected grants and timestamp in the audit design, and invalidate/version cached authorization decisions.

## 8. Relationships and tenant-aware constraints

| Child | Parent | Required integrity |
|---|---|---|
| BusinessMembership | User | User exists |
| BusinessMembership | Business | Business exists |
| Outlet | Business | Business exists |
| RolePermission | Role | Role exists |
| RolePermission | Permission | Permission exists |
| BusinessMembership (`role_id`) | Role | Global Role catalogue entry exists; no same-business composite FK |
| OutletAccess (`business_id`, `membership_id`) | BusinessMembership (`business_id`, `id`) | Composite FK; recipient membership must belong to the same Business |
| OutletAccess (`business_id`, `outlet_id`) | Outlet (`business_id`, `id`) | Composite FK; Outlet must belong to the same Business |
| OutletAccess (`business_id`, `granted_by_membership_id`) | BusinessMembership (`business_id`, `id`) | Nullable composite FK; when actor is non-NULL, actor must belong to the same Business |
| BusinessMembership (`business_id`, `invited_by_membership_id`) | BusinessMembership (`business_id`, `id`) | Nullable self-referencing composite FK; when inviter is non-NULL, inviter must belong to the same Business |

**A07 parent-key requirement:** BusinessMembership and Outlet must each declare an explicit UNIQUE constraint on the exact column pair `(business_id, id)`. Their UUID primary keys on `id` alone do not satisfy a composite FK that references `(business_id, id)`. These parent unique keys are required for the A05 composite foreign keys to be creatable and enforceable.

A normal FK to a globally unique UUID does not by itself express same-tenant ownership. Proposed pattern:
- BusinessMembership exposes unique `(business_id, id)`; this supports both the optional self-referencing inviter FK and OutletAccess membership/actor FKs.
- Outlet exposes unique `(business_id, id)`; this supports the OutletAccess outlet FK.
- `BusinessMembership(business_id, invited_by_membership_id)` references `BusinessMembership(business_id, id)`; the nullable inviter ID is allowed to be NULL, but a non-NULL value must resolve within the same Business.
- These composite relationships do not make `BusinessMembership.business_id` immutable: FC-05 separately prohibits changing that tenant key after insertion and requires database-side rejection even when no dependent rows exist.
- `OutletAccess(business_id, membership_id)` references `BusinessMembership(business_id, id)`.
- `OutletAccess(business_id, outlet_id)` references `Outlet(business_id, id)`.
- `OutletAccess(business_id, granted_by_membership_id)` references `BusinessMembership(business_id, id)`; the actor ID is nullable, but a non-NULL value must resolve within the same Business.
- No MembershipRole table is created in MVP (CORE-04 Option A).
- These composite FKs enforce tenant consistency even for direct database writes; service-layer authorization must separately verify that inviter/granting actor is active and authorized. They do not by themselves establish permission to invite or grant access.

Django's exact composite-FK support must be verified in a technical spike. If the ORM cannot express a required composite FK, use a reviewed DB-level migration/constraint strategy and test on the actual PostgreSQL version. Do not silently downgrade this to application-only validation.

### A02 remediation — database-enforced global identity uniqueness

The previously approved CORE-02 uniqueness decision is implemented in this design as two explicit PostgreSQL constraints, not merely as application validation:
- Email: a unique expression index on `LOWER(email)` filtered with `WHERE email IS NOT NULL`. Email is trimmed and canonicalized before persistence. This is case-insensitive and permits multiple NULL values.
- Phone: a unique partial index on `phone_e164` filtered with `WHERE phone_e164 IS NOT NULL`. Phone is normalized to E.164 before persistence and permits multiple NULL values.

Both constraints are global across the `accounts_user` table, not tenant-scoped. Unverified identifiers reserve their values, and inactive User records retain their identifiers. The database indexes are the final concurrency-safe authority; pre-save checks are only a user-friendly early validation and cannot replace them.

Identifier-change safety belongs to the authentication design: store a pending candidate separately from the current verified value, verify the candidate, then atomically claim it by updating the User row. If another account claims it first, the database constraint rejects the update and the current identifier remains unchanged. Pending values are not part of this core User schema. No verification state, OTP, or pending-change table is added by this checkpoint.

## 9. Uniqueness, checks and lifecycle

| Entity | Constraint | Proposed scope |
|---|---|---|
| User | Email uniqueness | PostgreSQL unique index on `LOWER(email)` with `WHERE email IS NOT NULL`; canonical trimmed/case-folded storage; global across all Users |
| User | Phone uniqueness | PostgreSQL unique index on `phone_e164` with `WHERE phone_e164 IS NOT NULL`; E.164 canonical storage; global across all Users |
| Business | business_code | Optional; no global uniqueness in MVP; any future scoped uniqueness requires a separately approved issuing policy |
| BusinessMembership | (business_id, user_id) | Unique |
| BusinessMembership | (business_id, id) | Explicit UNIQUE parent key required by A05 same-Business composite FKs; in addition to the UUID primary key |
| Outlet | (business_id, id) | Explicit UNIQUE parent key required by A05 same-Business composite FK; in addition to the UUID primary key |
| Outlet | (business_id, outlet_code) | Unique when code non-null |
| Permission | code | Global unique |
| Role | code | Global unique |
| RolePermission | (role_id, permission_id) | Unique |
| BusinessMembership | role_id | Nullable FK to global Role; NULL permitted only for invited membership; active membership requires non-NULL role_id via database CHECK; suspended/revoked retain assigned role |
| BusinessMembership | outlet_access_mode | Required; allowed values `ALL_OUTLETS`, `SELECTED_OUTLETS`; default `ALL_OUTLETS` for new memberships |
| MembershipRole | N/A | Not created in MVP (CORE-04 Option A) |
| OutletAccess | active grant | Unique active membership/outlet pair; active grants prohibited in `ALL_OUTLETS` mode |
| OutletAccess | active grant uniqueness | PostgreSQL partial UNIQUE index on `(business_id, membership_id, outlet_id) WHERE revoked_at IS NULL`; revoked history rows remain allowed |

Simple checks: non-empty trimmed Business/Outlet names; allowed lifecycle status values; BusinessMembership lifecycle timestamp/status matrix from A09 (including timestamp ordering and the revoked-before-first-activation exception); active/suspended memberships require first-activation timestamps; invited memberships have no activation/suspension/revocation timestamps; suspended status requires suspended_at and all other statuses prohibit it; revoked status requires revoked_at and all other statuses prohibit it; created_at and joined_at are immutable; updated_at is DB-managed; valid stable currency/country/timezone values at service boundary; no grant to inactive outlet.

Complex cross-row lifecycle rules must be enforced by the appropriate combination of transactional domain services, database constraints/triggers and regression tests. In particular, the active-Business/active-Owner invariant is not a simple row-level CHECK: the approved A03 design uses transaction-scoped locking plus a deferred database constraint trigger to validate the final committed state.

Deletion and closure defaults (CORE-09 Option A):
- User: restrict hard deletion while memberships/audit references exist; use controlled deactivation/anonymization policy.
- Business: use controlled `closed` lifecycle status and preserve tenant, financial, customer and audit history; normal business operations are blocked after closure.
- Membership: revoke/suspend; preserve history.
- Outlet: mark `inactive` or `closed`; retain historical references and prevent new normal operations against the outlet.
- Role/Permission: globally managed catalogue data. Runtime principal is SELECT-only; writes are restricted to a separate controlled migration/deployment principal. Referenced rows are protected by restrictive/no-action FK deletion semantics; retire through reviewed deactivation, never ordinary physical deletion. Role/Permission codes are immutable and never reused; RolePermission changes require reviewed catalogue releases and authorization impact/regression checks (A08).
- OutletAccess: revoke by timestamp.
- Business and Outlet do not have a `deleted_at` field in the core schema. Their lifecycle is represented by explicit status state machines; a second nullable deletion marker could contradict those states and is removed from both proposed tables by A10.
- Archival, retention expiry and permanent purge are distinct future compliance concerns. If a later requirement needs archive metadata, it must introduce a separately named field and explicit workflow in a dedicated approved design; it must not overload `deleted_at` or silently change lifecycle status.
- Any permanent purge must be a separate, explicitly authorized retention/compliance process with dependency review; it is outside ordinary Business/Outlet closure.
**CORE-10 — OWNER DECISION: OPTION A (APPROVED).** Every active Business must always have at least one active membership assigned the active Owner role. The last active Owner cannot revoke/suspend their membership or be downgraded/reassigned to a non-Owner role. Ownership transfer must first assign the Owner role to the incoming eligible active membership, then change the previous Owner's role; the transfer is one atomic transaction so the Business is never left without an active Owner. Concurrent ownership changes must be serialized/locked or otherwise constrained so they cannot violate this invariant. Business closure is a separate controlled lifecycle path and is not treated as an ordinary owner revocation.

### A03 remediation — database-backed last-Owner invariant (OWNER APPROVED — OPTION A)

**Invariant definition.** For every Business whose status is `active`, at least one related BusinessMembership must have `status = active`, its related User must have `is_active = true`, and its related Role must have `is_active = true` with the immutable stable role code `owner`. A suspended or closed Business is outside this active-Business invariant; transition back to `active` must satisfy the invariant before commit. An invited, suspended or revoked membership, inactive User, inactive Role, or non-Owner role does not count.

**Selected enforcement pattern — hybrid database and domain-service enforcement:**
1. Every ownership-affecting domain operation runs in one database transaction and locks the affected Business row(s) before changing ownership state. When more than one Business is affected, acquire locks in ascending Business UUID order. The supported ownership-mutation transaction isolation is PostgreSQL `READ COMMITTED`; if a deployment uses a stricter isolation level, serialization failures must be surfaced and the whole transaction retried safely rather than weakening the invariant.
2. Defensive database-side `BEFORE` triggers acquire the same Business row locks for direct writes that affect the invariant. Membership mutations lock their Business; User activation/deactivation locks all affected active Businesses in deterministic UUID order; Role activation/deactivation or stable-code mutation locks all affected Businesses using that Role. Business lifecycle changes are serialized by the Business row itself. The trigger/locking design must be tested for deadlocks and lock ordering.
3. Deferrable, initially deferred PostgreSQL constraint triggers validate the final transaction state at commit for affected Business IDs. They cover Business insertion or transition to `active`; membership insertion and changes to `business_id`, `user_id`, status or role; User `is_active` changes; and Role `is_active` changes. Under FC-05 and FC-06, membership `business_id` and `user_id` changes are rejected by their respective immutability guards and are not supported operations. The A03 validation contract nevertheless identifies affected Business IDs for any separately approved exceptional path so no qualifying Owner invariant is omitted. A User or Role operation affecting multiple Businesses queues validation for every affected Business. The validator requires at least one qualifying active Owner for every affected Business that is `active` at commit.
4. The deferred check allows a transfer to pass through a temporary intermediate state inside its transaction, but never allows an ownerless active Business to commit. A newly inserted active Business and its initial active Owner membership must be created in the same transaction; committing only the Business row fails validation.
5. The stable Role code `owner` is treated as an immutable system identifier. Renaming or repurposing that code is not an ordinary role update and must be rejected while referenced; centrally managed role-catalogue protection is also reviewed under A08. Deactivating the Owner Role while it is required by any active Business fails the deferred invariant.
6. Business closure is a controlled lifecycle operation. A Business may transition to `closed` without retaining an active Owner; reopening or transitioning to `active` is rejected unless a qualifying Owner exists by commit. Suspension is likewise not treated as an ordinary Owner revocation.
7. Application services perform friendly pre-validation and return controlled errors, but PostgreSQL remains the final authority for the invariant. No API, admin path, background job or direct database write may bypass the database-side protection. Critical ownership changes are audited under the separate audit design.

**Operation contracts:**
- Last active Owner revoke, suspend, downgrade, membership reassignment or removal: reject unless another qualifying Owner is established in the same transaction. Under FC-05, changing `BusinessMembership.business_id` is prohibited rather than treated as an ordinary reassignment; any separately approved future transfer must validate both source and destination Business invariants atomically.
- Ownership transfer: lock the Business; verify the incoming membership belongs to the same Business and is active, its User is active, and the Owner Role is active; assign Owner to the incoming membership first; then downgrade/change the previous Owner; commit once. Any failure rolls back both changes.
- User deactivation: lock every affected Business in deterministic order. Reject deactivation if it would leave any active Business without another qualifying Owner; a transfer must be completed first in the same transaction where applicable.
- Owner Role deactivation or attempted stable-code change: reject while it would invalidate an active Business's qualifying Owner. Do not silently substitute another role.
- Business creation: create the Business and initial active Owner membership atomically. A partially completed workflow cannot commit an active ownerless Business.
- Business reopening: establish a qualifying active Owner before or within the same transaction that changes the Business to `active`.

**Concurrency contract:** all supported ownership mutation services acquire Business row locks before writes; database-side defensive locking applies to alternate write paths; deferred commit-time validation checks the final state. Concurrent transfers, revocations, downgrades, User deactivation and Role deactivation must serialize or fail/rollback. Lock acquisition across multiple Businesses is ordered by UUID to reduce deadlocks. Deadlock/serialization errors must roll back and be handled through bounded whole-transaction retry; never retry only the final statement.

**Design boundary:** this is a schema/enforcement design only. It does not create trigger SQL, Django services, migrations, database objects or operational retry code in F0.1.3. Exact trigger definitions, ORM integration, Neon/PostgreSQL version compatibility and isolation/deadlock behavior must be verified in the later implementation/technical-spike gate.


### A10 remediation — explicit Business/Outlet lifecycle state machines and archive semantics (OWNER APPROVED — OPTION A)

**Purpose and authority.** Business and Outlet lifecycle is represented only by their required `status` fields. Neither table contains `deleted_at`: the field is removed from both proposed schemas because suspension/inactivation/closure are explicit, distinct states, and a second nullable deletion marker could contradict those states. Ordinary lifecycle transitions never physically delete rows or cascade into tenant, financial, customer, membership, Outlet or audit history. Archival/retention metadata, if later required, needs a separately approved design and must not reuse `deleted_at`.

**Business transition matrix.**

| Current state | Requested state | Result | Conditions |
|---|---|---|---|
| active | suspended | Allowed | Authorized Business lifecycle actor; atomically block normal tenant operations |
| active | closed | Allowed | Authorized Business lifecycle actor; controlled closure and history preservation |
| suspended | active | Allowed | Authorized reopen/reactivation; qualifying active Owner must exist at commit under A03 |
| suspended | closed | Allowed | Authorized controlled closure |
| closed | active | Allowed only as controlled reopening | Explicit reopen authorization; qualifying active Owner must exist at commit under A03 |
| closed | suspended | Rejected | Closed is terminal until an explicit reopen to active |
| any state | same state | Idempotent no-op | No duplicate transition event; may return current state |

A closed Business can be reopened only through the controlled lifecycle path; it cannot be silently changed to suspended or treated as deleted. A03 remains independently authoritative: every Business that is active at commit must have a qualifying active Owner. A suspended or closed Business may lack one, but must establish one before becoming active.

**Outlet transition matrix.**

| Current state | Requested state | Result | Conditions |
|---|---|---|---|
| active | inactive | Allowed | Authorized same-Business Outlet lifecycle actor |
| active | closed | Allowed | Authorized same-Business Outlet lifecycle actor; preserve history |
| inactive | active | Allowed | Authorized reactivation while parent Business is active |
| inactive | closed | Allowed | Authorized same-Business Outlet lifecycle actor while parent Business is active |
| closed | active | Allowed only as controlled reopening | Explicit reactivation authorization while parent Business is active |
| closed | inactive | Rejected | Closed is terminal until explicitly reopened to active |
| any state | same state | Idempotent no-op | No duplicate transition event |

An Outlet cannot be created, reactivated, inactivated or closed through the ordinary tenant path while its parent Business is suspended or closed. A dedicated controlled Business reopen path may restore the parent first; it does not automatically change any Outlet status.

**Parent/child effective-operability rule.** An Outlet is operationally eligible only when its own status is `active` AND its parent Business status is `active`. Suspending or closing a Business does not rewrite child Outlet statuses; this preserves each Outlet's independently chosen state and history. While the parent is non-active, every Outlet is effectively unavailable regardless of its stored status. Reopening a Business does not auto-reactivate inactive or closed Outlets; only Outlets already in `active` state become eligible again. An Outlet that was active before Business suspension remains stored as active and becomes eligible again only after the Business is validly reopened. No bulk child-state mutation is implied.

**Authorization contract.**
- Every transition requires an authenticated actor and a server-resolved target Business/Outlet. Client-supplied status, business_id, actor identity or role is never sufficient authorization.
- Business transitions require an explicit Business lifecycle-management permission in that Business context, or an explicitly authorized platform-support/break-glass workflow. Exact role-to-permission assignment is deferred to the RBAC matrix; no role is assumed to have the permission merely by its name.
- Outlet transitions require an explicit Outlet lifecycle-management permission in the same Business and same-business Outlet verification. Exact role mapping is deferred to the RBAC matrix.
- Reopening a Business additionally requires a qualifying active Owner by commit under A03. The controlled reopen endpoint must be available only to an actor authorized for that lifecycle operation; a closed Business does not grant general operational access.
- Normal billing, order, payment, inventory and other operational mutations require both Business active and, when Outlet-scoped, Outlet active. Historical reads are separately governed by the relevant read permission and retention policy; closure does not itself erase history.

**Transaction, locking and race contract.**
- A Business transition runs in one transaction and locks the Business row before changing status. The A03 owner-invariant enforcement participates in the same transaction; the final state is checked at commit.
- An Outlet transition locks its parent Business first and then the Outlet row, in that consistent order. Multi-outlet operations lock Outlet rows in deterministic UUID order after the parent lock.
- Any operation creating a new operational record must verify Business and Outlet eligibility within its transaction, using the same parent-first locking/serialization contract or an equivalent database-enforced commit-time guard. A stale pre-transaction check or cached status is insufficient.
- A lifecycle transition and a concurrent billing/operational write must serialize or one must fail/roll back; no operational record may commit based on a Business/Outlet state that became ineligible before commit.
- After a successful transition, authorization and operational caches are invalidated or versioned. Cache failure must not preserve access; authoritative database state is checked and authorization fails closed.
- Deadlock/serialization failures roll back the complete transaction and may be retried only through bounded whole-transaction retry. Exact implementation and Neon/PostgreSQL behavior are verified at the implementation/technical-spike gate.

**Lifecycle history/audit integration.** Each successful non-no-op Business/Outlet status transition must append an immutable lifecycle event in the separate audit architecture. The event contract includes target type and UUID, business_id (including for Business events), previous status, new status, actor identity/type, trusted UTC event timestamp, reason code and optional reason text, and correlation/request identifier. Events are append-only and cannot be rewritten by ordinary tenant/runtime operations. Status change and required audit event must share a critical atomic boundary; if required audit persistence fails, the transition rolls back. Audit table/schema and retention remain deferred to the audit checkpoint; this section defines the required integration contract only.

**Design boundary.** A10 changes this proposed schema/design and test contract only. It does not create Django models, SQL, triggers, migrations, audit tables, APIs, cache code or database objects.

No blanket cascade across tenant, membership, outlet, financial or customer history.

## 10. Index strategy

The index design must support both normal query patterns and PostgreSQL foreign-key maintenance. PostgreSQL does not automatically create indexes on referencing (child) FK columns. A child-side index is therefore specified where it materially supports parent update/delete checks, joins or expected reverse lookups. Parent-side referenced keys must be primary/unique keys on the exact referenced columns.

### 10.1 FK-to-index coverage matrix

| FK relationship (child → parent) | Required parent key | Supporting child index | Coverage |
|---|---|---|---|
| BusinessMembership.user_id → User.id | User PK (id) | (user_id, status) | Covered |
| BusinessMembership.business_id → Business.id | Business PK (id) | UNIQUE (business_id, user_id) | Covered |
| Outlet.business_id → Business.id | Business PK (id) | (business_id, status, name) | Covered |
| BusinessMembership.role_id → Role.id (global FK) | Role PK (id) | (role_id) WHERE role_id IS NOT NULL | Added by A07; business_id-leading index is not sufficient for this global FK |
| BusinessMembership (business_id, invited_by_membership_id) → BusinessMembership (business_id, id) | UNIQUE (business_id, id) | (business_id, invited_by_membership_id) WHERE invited_by_membership_id IS NOT NULL | Added by A07 |
| RolePermission.role_id → Role.id | Role PK (id) | UNIQUE (role_id, permission_id) | Covered |
| RolePermission.permission_id → Permission.id | Permission PK (id) | (permission_id) | Added by A07; role_id-leading unique index is not sufficient for reverse lookup/FK maintenance |
| OutletAccess (business_id, membership_id) → BusinessMembership (business_id, id) | UNIQUE (business_id, id) | (business_id, membership_id, revoked_at) | Covered |
| OutletAccess (business_id, outlet_id) → Outlet (business_id, id) | UNIQUE (business_id, id) | (business_id, outlet_id, revoked_at) | Covered |
| OutletAccess (business_id, granted_by_membership_id) → BusinessMembership (business_id, id) | UNIQUE (business_id, id) | (business_id, granted_by_membership_id) WHERE granted_by_membership_id IS NOT NULL | Added by A07 |

The two composite parent keys above are explicit UNIQUE constraints on BusinessMembership(business_id, id) and Outlet(business_id, id). A primary key on id alone is not a substitute for either exact composite target key.

### 10.2 Complete proposed index inventory

| Table | Proposed index / constraint-backed index | Reason |
|---|---|---|
| User | PK (id) | Global identity |
| User | UNIQUE expression index on LOWER(email) WHERE email IS NOT NULL | Case-insensitive global email uniqueness; permits multiple NULL values |
| User | UNIQUE partial index on phone_e164 WHERE phone_e164 IS NOT NULL | Global E.164 phone uniqueness; permits multiple NULL values |
| Business | PK (id) | Tenant resolution |
| Business | (status, created_at) if platform listing needs it | Platform operations |
| BusinessMembership | UNIQUE (business_id, user_id) | Membership invariant and lookup |
| BusinessMembership | UNIQUE (business_id, id) | Exact composite parent key for A05 self-reference and OutletAccess FKs |
| BusinessMembership | (user_id, status) | User's business list |
| BusinessMembership | (business_id, status, created_at) | Member administration |
| BusinessMembership | (role_id) WHERE role_id IS NOT NULL | Supports global Role FK and role lookup |
| BusinessMembership | (business_id, invited_by_membership_id) WHERE invited_by_membership_id IS NOT NULL | Supports nullable same-Business inviter FK |
| Outlet | PK (id) | Outlet identity |
| Outlet | UNIQUE (business_id, id) | Exact composite parent key for A05 OutletAccess FK |
| Outlet | UNIQUE (business_id, outlet_code) WHERE outlet_code IS NOT NULL | Tenant-scoped code |
| Outlet | (business_id, status, name) | Outlet listing |
| Permission | PK (id) | Permission identity |
| Permission | UNIQUE (code) | Permission lookup |
| Role | PK (id) | Role identity |
| Role | UNIQUE (code) | Role lookup |
| RolePermission | UNIQUE (role_id, permission_id) | Role-to-permission lookup and Role FK support |
| RolePermission | (permission_id) | Permission FK support and reverse lookup |
| OutletAccess | (business_id, membership_id, revoked_at) | Effective outlet scope and recipient FK support |
| OutletAccess | (business_id, outlet_id, revoked_at) | Outlet access lookup and Outlet FK support |
| OutletAccess | (business_id, granted_by_membership_id) WHERE granted_by_membership_id IS NOT NULL | Supports nullable same-Business granting-actor FK |
| OutletAccess | UNIQUE (business_id, membership_id, outlet_id) WHERE revoked_at IS NULL | Enforces at most one active grant per membership/Outlet pair while retaining revoked historical rows |

### 10.3 Index design rules and verification

- Preserve existing useful indexes listed above; do not add duplicate indexes with equivalent leading columns and predicates.
- A composite index supports lookups by its leading columns; (business_id, role_id, status) does not replace the global (role_id) index required for BusinessMembership.role_id → Role.id.
- Nullable actor-FK indexes are partial on non-NULL values because NULL actor rows do not need child-side lookup support.
- Parent composite UNIQUE constraints are referential-integrity prerequisites for the exact A05 composite FKs; child indexes support FK maintenance and query performance but do not replace those parent keys.
- Confirm final index names, PostgreSQL predicate semantics and actual query plans during implementation using representative data and EXPLAIN (ANALYZE, BUFFERS). Do not treat this design inventory as executed DDL.
- Reassess optional indexes against measured query patterns; do not create speculative indexes on every field.

## 11. Authorization and tenant-context contract

For every business-scoped request:
1. Authenticate global User through the separately approved auth design.
2. Resolve requested Business context.
3. Verify Business lifecycle permits the operation.
4. Resolve membership using both business_id and authenticated user_id.
5. Verify membership active.
6. Resolve role/permissions from server-controlled records.
7. Verify Business status is `active` for normal operational requests. For outlet-scoped operations, verify the Outlet belongs to that Business, Outlet status is `active`, parent Business is `active`, and membership scope permits it: `ALL_OUTLETS` permits every active same-business Outlet; `SELECTED_OUTLETS` permits only an active same-business OutletAccess grant. Zero grants in `SELECTED_OUTLETS` means deny all. Reject inconsistent state and fail closed. Lifecycle-management requests use only the controlled A10 transition path and explicit lifecycle permission.
8. Execute domain queries with explicit tenant filters.
9. Apply RLS as additional defense after its separate implementation gate.
10. Record critical access/mutations under the audit design.

Never trust client-supplied business_id, role_id or permissions; never query tenant objects by UUID alone; never accept outlet_id without same-business verification; never cache authorization across tenants without tenant and membership scope in the key; never allow stale revoked access.

Platform staff access is not granted by a normal BusinessMembership and must not silently bypass tenant authorization. Any approved support access must be explicit, limited to a stated business, purpose, scope and time window, attributable to an individual staff identity, and recorded in an immutable/auditable trail. Support access must not confer or simulate Business Owner membership, and emergency access must follow a separately defined break-glass process with heightened logging and review. Exact support roles, approval workflow, data visibility, session controls and audit schema remain deferred to a dedicated platform-support/audit design.


**A11 effective-authorization rule:** For `SELECTED_OUTLETS`, a grant is effective only when the Business is active, membership is active, membership remains in `SELECTED_OUTLETS` mode, Outlet is active and belongs to the same Business, and matching OutletAccess row has `revoked_at IS NULL`. For `ALL_OUTLETS`, no active grants may exist and active same-Business Outlets are eligible subject to role permissions. Business suspension denies operational access without revoking grants; reopening may make preserved grants effective again. Business closure, Outlet inactivation/closure, and membership suspension/revocation apply A11 revocation rules. Authorization checks authoritative state and fails closed; stale cache entries cannot restore access.

## 12. RLS compatibility

- Outlet and other tenant-owned tables carry business_id.
- Membership and OutletAccess carry explicit business_id.
- Global User, Permission and Role catalogue are not treated as single-tenant rows.
- BusinessMembership is tenant-linked and scoped by business_id.
- RLS must not grant access merely because a UUID is known.
- Membership resolution and RLS context setting use a safe transaction boundary.
- Pooled connections must not leak tenant context.
- Runtime DB role cannot bypass RLS.

No RLS SQL policy is authored or activated here. Exact policies and Neon pooler tests belong to a later security implementation checkpoint.

## 13. Django implementation considerations (design only)

- Select the custom Django User model before the first auth migration; changing later is costly.
- Proposed app boundaries: accounts, tenancy, access_control.
- Use UUID PKs consistently.
- Use explicit domain services for membership activation/revocation, role assignment and outlet-scope changes.
- Django admin filtering is not a security boundary.
- Use DB constraints for uniqueness and tenant integrity.
- Treat Role, Permission and RolePermission as read-only global catalogue data at runtime. Keep catalogue tables owned/writable only by the controlled migration/deployment principal; tenant-facing APIs and admin actions must not expose catalogue DML. Runtime may assign an existing Role through BusinessMembership.role_id without write access to the referenced catalogue tables.
- Django's generic permission framework alone is insufficient; business membership and outlet scope are explicit.
- Verify composite FK, partial unique constraint and custom User manager behavior against selected Django/PostgreSQL versions.
- Model clean() and serializer validation do not replace DB constraints.

## 14. Core lifecycle flows

### Business creation and initial owner
1. Create Business in a controlled transaction.
2. Resolve/create global User through approved identity flow.
3. Create active BusinessMembership.
4. Assign approved owner role.
5. Commit ownership relationship atomically.
6. Record audit event through the audit architecture.

Business must not be left ownerless due to a partial workflow. Per CORE-10 Option A and A03, every active Business must have at least one qualifying active Owner membership: active membership, active User, and active Role with stable code `owner`. The last qualifying Owner cannot be revoked, suspended, downgraded, reassigned or made inactive while the Business remains active unless another qualifying Owner is established in the same transaction. Ownership transfer locks the Business, verifies the incoming eligible membership, assigns Owner to that membership first, then changes the previous Owner, and commits atomically. Database-side defensive locking and deferred commit-time validation protect alternate write paths and concurrent operations. User deactivation and Owner Role deactivation are also covered. Business closure is a separate controlled path; reopening requires a qualifying Owner before commit.

**Initial-owner transaction contract:** Business creation, initial active Owner membership creation and Owner role assignment are one transaction. The deferred invariant check runs at commit, so an active Business cannot be committed without its qualifying Owner. If any step or audit/outbox prerequisite fails, the transaction rolls back; audit persistence details remain in the dedicated audit design.

**Ownership-transfer transaction contract:** acquire the Business row lock before any ownership mutation; validate same-Business membership and active User/Role; assign the incoming Owner; then downgrade or otherwise change the previous Owner; run the final invariant check at commit. A failed validation, database constraint, injected exception or audit-critical failure rolls back the entire transfer.

**User/Role lifecycle contract:** deactivating a User or Owner Role must lock all affected active Businesses in ascending UUID order and preserve at least one qualifying Owner in each. If not, reject and require ownership transfer first. A Business may be closed through its separate lifecycle path; reopening it requires a qualifying Owner.

### Add member
1. Verify actor's member-management permission in same Business.
2. Resolve global User without exposing another tenant's private identity data.
3. Create one membership for target Business.
4. Assign approved role.
5. Set `outlet_access_mode` explicitly. Default new membership to `ALL_OUTLETS`; if restricting it, atomically switch to `SELECTED_OUTLETS` and create the selected grants in the same transaction. `SELECTED_OUTLETS` with zero grants deliberately means no outlet access.
6. Complete invitation only through secure invitation flow.
7. Audit actor, target, role and scope.

### Revoke member
1. Verify actor permission in same Business.
2. Enforce self/last-owner protection.
3. Revoke membership and effective grants transactionally.
4. Invalidate/version cached authorization.
5. Deny future requests after commit.
6. Preserve historical actor attribution.

### Suspend and reactivate membership (A09)
1. Verify actor permission and enforce the A03 last-Owner invariant before any status change.
2. On suspension, set status and `suspended_at` atomically; preserve `joined_at`, `last_activated_at` and assigned role.
3. On reactivation, set status active, clear the current `suspended_at` or `revoked_at`, update `last_activated_at`, and preserve `joined_at`; if never previously activated, set both activation timestamps.
4. On revocation, set `revoked_at`, clear `suspended_at`, preserve activation timestamps and role.
5. Update `updated_at` through the database-managed mechanism, invalidate/version authorization cache, and append the lifecycle event to the separate audit history in the same critical transaction boundary.
6. Reject invalid transitions or timestamp combinations; all status/timestamp changes roll back together.

### Business and Outlet lifecycle transitions (A10)
1. Resolve the Business and, for Outlet transitions, the same-Business Outlet; authenticate the actor and verify the explicit lifecycle-management permission.
2. Lock the Business row first. For an Outlet transition, lock the Outlet row after the Business row.
3. Validate the requested transition against the A10 state matrix; reject forbidden transitions and treat same-state requests as idempotent no-ops.
4. For Business activation/reopening, satisfy the A03 qualifying active-Owner invariant in the same transaction before commit.
5. For an Outlet transition, require the parent Business to be active. For normal operational writes, re-check Business and Outlet active states inside the transaction before commit.
6. Persist status and database-managed updated_at atomically; append the immutable lifecycle event with actor, old/new state, reason and trusted event timestamp in the same critical transaction boundary.
7. Commit, then invalidate/version relevant authorization and operational caches. Any audit failure, invariant violation, lock/serialization failure or injected exception rolls back the complete transition.
8. Business suspension/closure does not mutate child Outlet statuses. Reopening a Business does not auto-reactivate inactive/closed Outlets.


### OutletAccess grant, revoke and regrant (A11)

1. Resolve Business and actor from authenticated server-side context; lock Business row first.
2. Lock recipient membership then target Outlet, followed by affected OutletAccess rows in deterministic order. Validate active Business, active recipient membership, `SELECTED_OUTLETS` mode, active same-Business Outlet, active authorized grantor and absence of an active pair.
3. Create a fresh UUID row with database-generated immutable `created_at` and non-NULL `granted_by_membership_id` for normal user-initiated grants. Partial unique index is the final concurrency-safe duplicate guard.
4. Persist immutable grant-created audit event in the same transaction. Validation, uniqueness or audit failure rolls back the grant.
5. Revocation sets `revoked_at` once through a trusted DB/server path and appends immutable revocation event in the same transaction. Repeated revocation is an idempotent no-op and does not rewrite timestamp or append duplicate transition event.
6. Regrant never reactivates or edits a revoked row; it creates a new UUID/row and preserves earlier history.
7. Lifecycle-triggered revocations are part of the initiating Outlet, membership or Business transaction. Cache/version invalidation follows successful commit; authorization still fails closed against authoritative state.

### A11 lifecycle interactions

- Outlet `active → inactive` or `active → closed`: revoke every active grant for that Outlet in the same transaction as Outlet status transition. Reopening/reactivation does not restore grants; fresh grants required.
- Membership `active → suspended` or `active → revoked`: revoke every active grant for that membership in the same transaction as membership transition. Reactivation preserves the membership row under CORE-03/A09 but requires fresh grants.
- Business `active → suspended`: preserve active grant rows; Business status immediately denies operational access. `suspended → active` may make otherwise-valid preserved grants effective again.
- Business `active → closed` or `suspended → closed`: revoke all remaining active grants in the same transaction as closure. Controlled reopening does not restore revoked grants; fresh grants required.
- A03 last-qualifying-Owner guard remains authoritative: a prohibited membership transition is rejected and its proposed grant revocations roll back with it.

### Add outlet
1. Verify outlet-create permission and require an active parent Business.
2. Create Outlet with server-assigned business_id.
3. Enforce tenant-scoped outlet code.
4. Set timezone override only if needed.
5. Audit creation.

## 15. Minimum security/regression test scenarios

1. User without membership cannot access a Business by guessing UUID.
2. Membership in Business A grants no access to Business B.
3. Role in A never carries into B.
4. invited membership cannot access tenant data.
5. suspended/revoked membership denied despite stale token role claims.
6. inactive User denied.
7. suspended/closed Business denies normal operations.
8. Outlet from B cannot be attached to A's record.
9. The direct BusinessMembership.role_id cannot be used to bypass business membership authorization; role assignment must be authorized within that membership's Business.
10. OutletAccess cannot link A membership to B outlet.
11. Client cannot self-assign owner/admin by submitting role ID.
12. Member cannot grant role they are not allowed to assign.
13. Duplicate membership for same Business/User rejected under concurrency.
14. Duplicate active outlet code rejected under concurrency.
15. Revoked outlet grant no longer authorizes access.
16. Empty OutletAccess semantics are consistent across services.
17. Business closure does not cascade-delete history.
18. User deactivation does not erase membership/audit attribution.
19. Cross-tenant composite FK violation rejected by PostgreSQL.
20. Authorization cache keys cannot collide across businesses.
21. Role/permission changes invalidate or version authorization decisions.
22. Pooled connection tenant context isolated when RLS is later enabled.
23. Runtime DB role cannot bypass RLS when security gate is implemented.
24. The last active Owner cannot be revoked, suspended or downgraded while the Business remains active.
25. Ownership transfer assigns the incoming Owner before changing the previous Owner, atomically; injected failure rolls back the entire transfer.
26. Concurrent owner transfers/revocations cannot leave an active Business with zero active Owners.
27. A newly created active Business cannot commit without an active Owner membership.
28. A new membership defaults to `ALL_OUTLETS` and can access all active outlets in its Business, subject to role permissions.
29. `SELECTED_OUTLETS` grants access only to explicitly granted active same-business outlets.
30. Revoking the final active grant while in `SELECTED_OUTLETS` leaves the membership with zero outlet access; it must not restore business-wide access.
31. Switching `SELECTED_OUTLETS` to `ALL_OUTLETS` is explicit and atomically revokes/archives active selected grants; access becomes business-wide only after commit.
32. Switching `ALL_OUTLETS` to `SELECTED_OUTLETS` and creating grants is atomic; a zero-grant selected scope denies all outlets.
33. Active OutletAccess grants under `ALL_OUTLETS` are rejected; inconsistent scope state fails closed.
34. Concurrent scope changes/grant revocations cannot create an authorization state that broadens access unexpectedly.
35. Scope-mode changes invalidate or version cached authorization decisions; stale broad access cannot survive a restriction.
36. Email uniqueness is case-insensitive: two distinct Users cannot store email values that compare equal under `LOWER(email)`.
37. Phone uniqueness is global for non-NULL E.164 values, including across different Businesses.
38. Multiple Users may have NULL email and/or NULL phone without conflict.
39. Concurrent attempts to assign the same canonical email or E.164 phone result in at most one successful commit; the database unique index rejects the loser.
40. An unverified email or phone still reserves its value and cannot be assigned to another User.
41. Deactivating a User does not release its email or phone for reuse.
42. A pending email/phone change cannot overwrite an existing verified identifier before the new identifier is verified; the authentication workflow must preserve the old value on failure or expiry.
43. Application validation maps database uniqueness conflicts to a controlled response and does not expose raw database errors.
44. A03: an active Business cannot commit without at least one active membership whose User and Owner Role are also active.
45. A03: a last qualifying Owner cannot be revoked, suspended, downgraded, reassigned or deactivated unless another qualifying Owner is established in the same transaction.
46. A03: an ownership transfer validates same-Business membership and active User/Role, assigns the incoming Owner first, and commits atomically.
47. A03: an injected failure after assigning the incoming Owner or before changing the previous Owner rolls back the entire transfer.
48. A03: concurrent transfers, revocations and downgrades serialize or fail/rollback; no committed active Business becomes ownerless.
49. A03: User deactivation is rejected if it would leave any affected active Business without another qualifying Owner; multiple Business locks are acquired in ascending UUID order.
50. A03: Owner Role deactivation is rejected while it would leave an active Business without a qualifying Owner.
51. A03: changing or repurposing the stable `owner` role code cannot silently remove Owner recognition from an active Business.
52. A03: a newly created active Business and its initial qualifying Owner must commit in one transaction; a Business-only commit is rejected.
53. A03: transition from suspended/closed to active is rejected unless a qualifying Owner exists at commit; controlled closure itself remains allowed.
54. A03: direct database mutations to membership, User or Role state cannot bypass the deferred invariant validation.
55. A03: the deferred trigger validates the final transaction state, allowing a valid transfer's intermediate state but rejecting an invalid final state.
56. A03: concurrent User deactivation or Owner Role deactivation across multiple Businesses cannot violate any affected Business invariant.
57. A03: lock ordering, deadlock handling, isolation-level behavior and whole-transaction retry are verified; retrying only a failed statement is not accepted.
58. A04: `MembershipRole` is absent from the actual entity and relationship inventories; intentional explanatory references stating that it is not created in MVP may remain.
59. A04: `BusinessMembership.role_id` has one direct FK to the global Role catalogue; no same-business composite FK is required or specified for that global catalogue relationship.
60. A05: a non-NULL `BusinessMembership.invited_by_membership_id` cannot reference a membership from another Business; NULL remains valid.
61. A05: OutletAccess recipient membership, Outlet and non-NULL granting actor must each resolve through the exact same-Business composite FK; cross-Business direct database writes are rejected.
62. A05: nullable inviter/granting-actor values are accepted when NULL; when non-NULL, referential integrity is enforced by PostgreSQL, not only by service validation.
63. A05: service authorization separately verifies inviter/granting actor activity and permissions; same-Business FK validity alone does not authorize the action.
64. A06: an invited membership may be created with `role_id = NULL`; its status remains invited and it has no business access.
65. A06: PostgreSQL rejects insertion or update that would leave `status = active` with `role_id = NULL`.
66. A06: invitation acceptance/activation assigns or validates an active Role and changes membership status to active in one transaction.
67. A06: activation with a missing, invalid or inactive Role is rejected and does not grant access.
68. A06: an injected failure during role assignment/activation rolls back the transaction and leaves the membership invited.
69. A06: suspension and revocation preserve the last assigned role; an active membership cannot have its role cleared.
70. A06: direct database writes cannot bypass the active-membership/non-NULL-role constraint; A03 qualifying-Owner enforcement remains independently satisfied.

71. A07: BusinessMembership has an explicit UNIQUE (business_id, id) parent key that exactly supports the A05 composite self-reference and OutletAccess membership/actor FKs.
72. A07: Outlet has an explicit UNIQUE (business_id, id) parent key that exactly supports the A05 OutletAccess composite FK.
73. A07: BusinessMembership.role_id has a child-side index led by role_id; (business_id, role_id, status) alone is not accepted as coverage for the global Role FK.
74. A07: the nullable inviter composite FK has a supporting (business_id, invited_by_membership_id) index filtered to non-NULL inviter IDs.
75. A07: RolePermission.permission_id has a permission_id-leading supporting index; the role_id-leading unique index alone is not accepted.
76. A07: the nullable granting-actor composite FK has a supporting (business_id, granted_by_membership_id) index filtered to non-NULL actor IDs.
77. A07: existing BusinessMembership user/business, RolePermission role, and OutletAccess recipient/outlet indexes remain covered without unnecessary duplicate indexes.
78. A07: the FK-to-index matrix identifies every FK's exact parent key and child-side supporting index, distinguishing integrity prerequisites from performance support.
79. A08: the MVP Role catalogue contains exactly the five approved stable codes (owner, admin, manager, cashier, viewer); no custom Role rows can be created through runtime or tenant-facing paths.
80. A08: Role codes cannot be renamed, reassigned or repurposed; names/descriptions change only through a reviewed catalogue release.
81. A08: Business Owner/Admin and ordinary application services cannot create, update, deactivate or delete global Role rows or alter global Permission/RolePermission data.
82. A08: the runtime database principal has SELECT-only privileges on Role, Permission and RolePermission tables, is not their owner, and cannot perform DML, TRUNCATE or DDL; the separate controlled deployment principal is the only catalogue writer.
83. A08: runtime catalogue read-only privileges do not prevent an authorized membership service from assigning an existing Role through BusinessMembership.role_id.
84. A08: Permission codes cannot be renamed, repurposed or reused after retirement; deactivation is controlled and preserves the code.
85. A08: referenced Role and Permission rows cannot be physically deleted through ordinary operations; FK deletion behavior is restrictive/no-action and retirement uses controlled deactivation.
86. A08: Role, Permission and RolePermission changes are made only through reviewed, version-controlled catalogue releases with a documented change diff and rationale.
87. A08: each mapping or permission change includes affected-role/permission impact analysis, authorization regression coverage and authorization cache/version invalidation.
88. A08: Owner Role deactivation remains blocked whenever it would violate the A03 active-Business qualifying-Owner invariant.
89. A09: first successful activation sets both `joined_at` and `last_activated_at` to trusted UTC instants.
90. A09: reactivation after suspension or revocation preserves the original non-NULL `joined_at`.
91. A09: every successful reactivation updates `last_activated_at` to the latest activation instant.
92. A09: transition to suspended sets `suspended_at`, preserves activation timestamps and assigned role, and commits atomically with status.
93. A09: reactivation from suspended clears `suspended_at` and does not overwrite `joined_at`.
94. A09: transition to revoked sets `revoked_at`, clears `suspended_at`, and preserves role and any activation timestamps.
95. A09: reactivation from revoked clears `revoked_at`; previous revocation/suspension transitions remain available as immutable audit events with actor, previous/new status and event instant.
96. A09: database constraints reject every invalid status/timestamp combination; a membership revoked before first activation may have both activation timestamps NULL, while a previously activated revoked membership must retain both.
97. A09: `created_at` cannot be modified after row insertion, and `joined_at` cannot be overwritten after first activation.
98. A09: `updated_at` is database-managed and advances on every successful membership row mutation.
99. A09: lifecycle timestamps are trusted server/database-generated UTC instants; client-supplied timestamp values cannot forge or backdate lifecycle events.
100. A09: injected failures roll back status and timestamp changes together; concurrent lifecycle transitions serialize or fail safely and cannot bypass A03 owner enforcement.
101. A10: Business active→suspended and active→closed transitions require explicit lifecycle authorization, lock the Business row and preserve all historical records.
102. A10: Business suspended→active and closed→active require the controlled reopen path and a qualifying active Owner at commit under A03.
103. A10: Business suspended→closed is allowed with authorization; closed→suspended is rejected; same-state requests are idempotent and do not append duplicate transition events.
104. A10: Outlet active→inactive, active→closed, inactive→active, inactive→closed and closed→active follow the approved matrix; closed→inactive is rejected.
105. A10: Outlet reactivation/closure/inactivation is rejected while its parent Business is suspended or closed through the ordinary tenant lifecycle path.
106. A10: Business suspension/closure does not rewrite child Outlet status; every Outlet is nevertheless operationally unavailable while its parent Business is non-active.
107. A10: reopening a Business does not auto-reactivate inactive/closed Outlets; only Outlets already stored as active become eligible.
108. A10: neither Business nor Outlet has a core-schema deleted_at field; status is the single lifecycle authority and no ordinary lifecycle transition physically deletes records.
109. A10: any future archive/retention metadata requires a separately approved design and cannot overload deleted_at or conflict with status.
110. A10: lifecycle transition actor, target, Business context, previous/new status, reason and permission are verified server-side; client-supplied identifiers/status cannot authorize a transition.
111. A10: normal operational writes require Business active and, when Outlet-scoped, Outlet active in the same transaction; stale cached/pre-transaction state cannot authorize a commit.
112. A10: concurrent Business closure/suspension and operational writes serialize or fail/rollback; no operational record commits after lifecycle ineligibility wins.
113. A10: Outlet transitions lock parent Business before Outlet; multi-outlet locks use deterministic UUID order and do not introduce inconsistent lock ordering.
114. A10: concurrent Business/Outlet lifecycle transitions serialize or fail safely; injected failures roll back status and updated_at together.
115. A10: each successful non-no-op transition appends immutable audit history with previous/new status, actor, trusted timestamp, reason and correlation identifier.
116. A10: required audit persistence failure rolls back the lifecycle transition; ordinary runtime/tenant paths cannot rewrite or delete lifecycle events.
117. A10: successful lifecycle transitions invalidate/version authorization and operational caches; stale cached access fails closed.
118. A10: Business reopen checks A03 at commit and cannot create an active ownerless Business, including under concurrent membership/User/Role changes.
119. A10: historical reads remain subject to explicit read permissions and retention policy; closure does not cascade-delete financial/customer/audit history.
120. A10: Business and Outlet transition permissions are explicitly mapped in the later RBAC matrix; no permission is inferred solely from role display names.

Scenarios 22–23 are future RLS acceptance requirements, not tests claimed as executed.


### A11 remediation — OutletAccess grant lifecycle (OWNER APPROVED — F01–F08)

**A11-F01 — Active-grant uniqueness (Option B approved).** Enforce PostgreSQL partial unique index on `(business_id, membership_id, outlet_id) WHERE revoked_at IS NULL`. Database is final concurrency-safe authority. Multiple revoked historical rows are permitted; at most one active row may exist for a pair.

**A11-F02 — Regrant history (Option B approved).** A revoked OutletAccess row is never reused or reactivated. Every regrant creates a fresh UUID and new row. Prior `created_at`, `revoked_at`, original grantor and other historical facts remain unchanged. Old/new grant events are correlatable through audit history.

**A11-F03 — Outlet inactivation/closure (Option B approved).** On Outlet `active → inactive` or `active → closed`, revoke all active grants for that Outlet in the same atomic transaction as the Outlet transition. Reopening/reactivation never restores those grants; fresh grants are required.

**A11-F04 — Membership suspension/revocation (Option B approved).** On membership `active → suspended` or `active → revoked`, revoke all active grants for that membership in the same atomic transaction as membership transition. Reactivation does not restore old grants; fresh grants are required. A03 last-active-Owner invariant takes precedence; if transition is prohibited, associated grant revocations roll back.

**A11-F05 — Business suspension/closure (Option B approved).** Business `active → suspended` preserves active grants but immediately denies operational access while Business is non-active; `suspended → active` may make otherwise-valid preserved grants effective again. Business `active → closed` and `suspended → closed` revoke all remaining active grants atomically. Controlled reopening does not restore revoked grants; fresh grants are required.

**A11-F06 — Grant creation eligibility and atomicity (approved recommendation).** Within one transaction validate: Business active; recipient membership active and `SELECTED_OUTLETS`; target Outlet active and same-Business; grantor active and explicitly authorized; no active duplicate pair. Partial unique index protects concurrent requests. Grant mutation and required audit event commit atomically; validation, uniqueness or audit failure rolls back the transaction. `ALL_OUTLETS` memberships cannot receive active grants.

**A11-F07 — Timestamp and state integrity (Option B approved).** `created_at` is trusted DB-generated and immutable. `revoked_at` is set only through a trusted DB/server path and must be greater than or equal to `created_at`. A non-revoked row has `revoked_at IS NULL`; a revoked row cannot be reactivated or rewritten by ordinary operations. Repeated revocation is an idempotent no-op preserving original timestamp. Regrant is always a new row/UUID. DB constraints and controlled write-path protection prevent timestamp forgery and invalid state mutation.

**A11-F08 — Audit events and grantor policy (Option B approved).** Every grant creation and revocation appends immutable audit history containing Business ID, OutletAccess ID, recipient membership ID, Outlet ID, actor identity/type, action, trusted UTC event timestamp, reason and correlation/request ID. A normal user-initiated grant requires non-NULL `granted_by_membership_id` referencing an active, authorized same-Business membership. System-initiated revocation may have a NULL human actor only when system source and reason are recorded. Original grantor is never overwritten to represent a revoker; revocation actor is recorded in the audit event. Grant mutation and mandatory audit event share one atomic boundary; audit failure rolls back the operation. Runtime/tenant paths cannot edit/delete audit history.

**FC-08 — OutletAccess grant identity immutability (OWNER APPROVED — OPTION A).** The identity and original-grant attribution of an OutletAccess row are immutable after insertion: `id`, `business_id`, `membership_id`, `outlet_id`, `granted_by_membership_id` and `created_at` cannot be changed by ordinary operations. A database-side UPDATE guard compares OLD and NEW values and rejects any change to these fields, including direct SQL and alternate write paths. This applies even when the grant is revoked; historical grant identity and attribution are never rewritten. The only permitted lifecycle mutation is the one-time trusted transition of `revoked_at` from NULL to a database/server-generated timestamp satisfying the A11 ordering rule; repeated revocation remains an idempotent no-op. A revoked grant cannot be reactivated or repurposed. Access changes require revoking the existing grant and creating a fresh OutletAccess row with a new UUID and the appropriate Business, recipient membership, Outlet and grantor attribution. A05 composite FKs, A11 partial unique active-grant index, FC-03 scope enforcement and A11 audit-event atomicity remain complementary and unchanged.

**FC-08 database enforcement contract.** Database-side protection must reject changes to all ordinary immutable identity/attribution fields for every ordinary runtime write path, including direct SQL. The trusted revocation path may change only `revoked_at` from NULL to a valid timestamp; it must not rewrite original grantor or identity. Runtime privileges must not permit disabling, replacing or bypassing the guard. The exact PostgreSQL trigger/privilege mechanism and Neon/Django compatibility remain implementation-spike verification items; no executable DDL is selected here.

**FC-08 boundary.** This is an approved schema and transaction contract only. It does not create trigger SQL, Django code, migrations, audit tables or database objects.

**A11 lock, concurrency and cache contract.** All A11 operations lock Business first. Grant creation then locks recipient membership, target Outlet and affected OutletAccess rows in deterministic order; membership lifecycle locks Business then membership then grants; Outlet lifecycle locks Business then Outlet then grants; Business closure locks Business then grants. Multi-row locks use deterministic UUID order. Operation and lifecycle-triggered revocations commit or roll back together. Concurrent grant/revoke/lifecycle requests serialize or fail safely; bounded retry, if needed, retries the whole transaction only. Successful changes invalidate/version authorization caches, but cache is never authorization authority. Exact PostgreSQL/Neon lock behaviour, trigger/constraint strategy and Django composite/partial-index support are implementation-spike verification items.

**A11 design boundary.** These are approved schema and transaction contracts only. They do not create SQL, triggers, Django services/models, migrations, audit tables, APIs, cache code or database objects. Audit schema details remain in F0.1.7; A11 specifies required event contract and atomic integration.

### FC-03 remediation — database-enforced OutletAccess scope invariant (OWNER APPROVED — OPTION A)

**Invariant.** An active OutletAccess row (defined by `revoked_at IS NULL`) may exist only when its referenced BusinessMembership has `outlet_access_mode = SELECTED_OUTLETS`. An `ALL_OUTLETS` membership must have zero active OutletAccess rows. This is a cross-table invariant; a row-local CHECK constraint and the A05 composite foreign keys do not enforce it.

**Database enforcement contract.** PostgreSQL-side enforcement must cover every write path, not only Django services:
- A database trigger/constraint strategy validates active-grant INSERTs and relevant UPDATEs (including changes to `business_id`, `membership_id` or `revoked_at`) against the referenced membership's current scope. It rejects creation or retention of an active grant for an `ALL_OUTLETS` membership.
- A complementary membership-scope enforcement path validates changes to `outlet_access_mode`. A transition to `ALL_OUTLETS` is accepted only when all active grants for that membership are revoked in the same transaction; otherwise the transaction is rejected. The approved A01 transition remains atomic: revoke/archive active grants and set the mode together.
- Enforcement covers direct SQL and alternate application write paths under the ordinary runtime database principal. Runtime privileges must not permit disabling, replacing or bypassing the enforcement triggers/constraints; privileged maintenance remains a separately controlled deployment/operations action and must not be an ordinary tenant path.
- The exact PostgreSQL mechanism (including immediate row-level trigger checks and/or deferred constraint-trigger final-state validation) is not selected as executable DDL here. The implementation spike must choose a Neon-compatible strategy that protects both sides of the relationship and validates final transaction state without weakening A01/A11.

**Concurrency and transaction contract.** All grant creation and scope-mode transitions acquire locks in the established parent-first order: Business row first, then BusinessMembership row, followed by affected OutletAccess rows in deterministic UUID order. The grant path must lock/re-read the membership before deciding whether an active grant is allowed. The scope-transition path must use the same lock order, revoke all active grants before committing `ALL_OUTLETS`, and validate the final state. This shared serialization point prevents a concurrent grant from racing with a switch to `ALL_OUTLETS`. Any enforcement, audit or database error rolls back the complete transaction; retry, if required, retries the whole transaction only. This contract must be reconciled with A03/A11 lock ordering and verified under Neon PostgreSQL.

**Authorization and cache contract.** The database invariant is integrity protection, not a replacement for request authorization. Application authorization continues to derive access from active Business, active membership, role permissions, `outlet_access_mode`, active same-Business Outlet and (for `SELECTED_OUTLETS`) an active grant. Any inconsistent state or enforcement failure denies access. Successful committed scope/grant changes invalidate or version authorization caches; cache state is never authoritative.

**Implementation-spike gates.** Verify trigger coverage for INSERT/UPDATE on OutletAccess and scope changes on BusinessMembership; direct runtime-role writes; transaction ordering; concurrent grant-versus-mode-change attempts; deferred/final-state checks if used; trigger recursion/side effects; and rollback on injected failure. Confirm the chosen approach works on the actual Neon PostgreSQL version and is compatible with the Django data-access strategy. Do not assume a simple CHECK constraint can enforce this cross-table rule.

**FC-03 boundary.** This is an approved design contract only. It does not create trigger SQL, constraints, Django services/models, migrations or database objects.



### A11 proposed regression scenarios (tests 121–150; design-only, not executed)

121. Database rejects a second active grant for the same `(business_id, membership_id, outlet_id)`.
122. Multiple revoked historical grants for the same pair are allowed.
123. Concurrent duplicate grant requests result in at most one active grant.
124. Active grants cannot exist for a membership in `ALL_OUTLETS` mode.
125. Regrant creates a fresh UUID and new row after the previous grant is revoked.
126. Regrant never changes old row `created_at`, `revoked_at` or original grantor.
127. Multiple grant generations remain queryable and correlatable through immutable audit history.
128. A revoked row cannot be reactivated through ordinary update or direct runtime write.
129. Outlet `active → inactive` revokes all its active grants in the same transaction.
130. Outlet `active → closed` revokes all its active grants in the same transaction.
131. Outlet reactivation does not restore revoked grants; fresh grant is required.
132. Injected audit/database failure during Outlet transition/grant revocation rolls back both changes.
133. Membership `active → suspended` revokes all active grants atomically.
134. Membership `active → revoked` revokes all active grants atomically.
135. Membership reactivation does not restore prior grants; fresh grant is required.
136. A03 last-Owner protection rejects a prohibited membership transition and rolls back associated grant revocations.
137. Business `active → suspended` preserves active grants but denies access while suspended.
138. Business `suspended → active` makes preserved grants effective only if all other grant conditions remain valid.
139. Business `active → closed` revokes all remaining active grants atomically.
140. Business `suspended → closed` revokes all remaining active grants atomically; reopening does not restore them.
141. Grant creation rejects inactive or closed Business.
142. Grant creation rejects inactive, suspended or revoked recipient membership and any mode other than `SELECTED_OUTLETS`.
143. Grant creation rejects inactive/closed or cross-Business Outlet.
144. Grant creation rejects inactive, cross-Business or unauthorized grantor; normal user-initiated grants require non-NULL grantor membership.
145. Database-generated `created_at` cannot be supplied or modified by untrusted client/runtime path.
146. `revoked_at` cannot be forged/backdated and must be greater than or equal to `created_at`.
147. Repeated revocation is idempotent and preserves original `revoked_at` without duplicate transition audit events.
148. Grant mutation and immutable audit event commit atomically; audit failure rolls back grant creation/revocation.
149. System-initiated revocation records system source and reason; original grantor is not overwritten by revoking actor.
150. Combined concurrent grant creation, membership/Outlet/Business lifecycle changes and cache invalidation cannot commit duplicate grants or restore stale access; lock ordering and whole-transaction rollback/retry are verified.

151. A direct database INSERT of an active OutletAccess row for an `ALL_OUTLETS` membership is rejected by database enforcement.
152. A direct database INSERT of an eligible active grant for a `SELECTED_OUTLETS` membership succeeds only when all A05/A11 eligibility and same-Business rules pass.
153. Direct UPDATEs that change an active grant's business_id or membership_id cannot move it under an `ALL_OUTLETS` membership or bypass scope validation.
154. A direct membership scope change to `ALL_OUTLETS` while active grants remain is rejected unless those grants are revoked in the same transaction.
155. The approved `SELECTED_OUTLETS → ALL_OUTLETS` transition revokes all active grants and changes the mode atomically; injected failure rolls back both.
156. A grant creation racing with a scope transition to `ALL_OUTLETS` serializes through the shared Business-then-membership lock order and cannot leave an active grant under `ALL_OUTLETS`.
157. A scope transition racing with direct runtime-role grant insertion cannot commit an invalid final state.
158. Runtime database privileges cannot disable, replace or bypass the scope-enforcement mechanism through ordinary tenant/application paths.
159. Trigger/constraint enforcement failure, including a deferred final-state validation failure where used, rolls back the complete transaction and denies access.
160. Enforcement strategy is verified against the deployed Neon PostgreSQL version and Django data-access path; cache invalidation/versioning follows successful commit only.

161. An active Role, active Permission and existing RolePermission mapping permit the mapped permission only when all applicable User, Business and BusinessMembership authorization conditions also pass.
162. An inactive Permission denies authorization even when an existing RolePermission mapping remains present.
163. An inactive Role denies authorization even when the Permission is active and the RolePermission mapping remains present.
164. Permission deactivation preserves existing RolePermission mapping rows and does not automatically delete or rewrite them.
165. Reactivating a Permission makes a preserved mapping eligible again only after authoritative re-evaluation confirms the Role, Permission, mapping and all applicable tenant/membership conditions are valid.
166. A successful Permission deactivation invalidates or versions all affected authorization-cache entries after commit.
167. A stale or unavailable authorization cache cannot restore access to an inactive Permission; uncertain state fails closed.
168. A failed controlled Permission catalogue release or its required transaction/audit step cannot leave a partially applied Permission status change or stale authorization access.

169. A direct database UPDATE that changes an existing BusinessMembership.business_id is rejected, even when the membership has no dependent OutletAccess or inviter references.
170. An ORM, service, admin or background-job attempt to reassign an existing membership to another Business is rejected and returns a controlled error; database enforcement remains authoritative.
171. Updating unrelated membership fields while preserving business_id remains possible only under their existing authorization/lifecycle rules.
172. A User joining a second Business receives a separate BusinessMembership row; the original membership's business_id and history remain unchanged.
173. A failed reassignment attempt leaves the original membership row, status, role, outlet scope, timestamps and audit attribution unchanged.
174. Attempts to bypass the immutability guard through direct/alternate runtime database paths are rejected; ordinary runtime privileges cannot disable or replace the guard.
175. A05 same-Business inviter and OutletAccess composite FKs remain valid and do not substitute for the FC-05 business_id immutability guard.
176. Any separately approved future transfer design validates both source and destination A03 Owner invariants and preserves tenant/audit history; this scenario is a future-design gate, not authorization to implement transfer in F0.1.3.
177. A database UPDATE that changes an existing BusinessMembership `user_id` is rejected, including when no dependent rows exist.
178. Direct SQL and alternate runtime write paths cannot bypass the BusinessMembership `user_id` immutability guard.
179. A User joining a second Business receives a separate BusinessMembership row; the original membership remains attached to its original User and Business.
180. Membership reactivation/rejoining within the same Business reuses the same row and preserves its immutable `user_id` and `business_id`.
181. A03 Owner-invariant enforcement remains valid when membership identity fields are protected; an attempted `user_id` reassignment cannot alter the qualifying Owner relationship.
182. An injected failure during an attempted identity reassignment leaves the original membership identity and related state unchanged.
183. A database UPDATE that changes an existing Outlet `business_id` is rejected even when no child references currently exist.
184. Direct SQL, Django/admin and background-job write paths cannot bypass Outlet `business_id` immutability.
185. Creating a new Outlet under another Business is permitted without moving or rewriting the original Outlet.
186. A05 composite OutletAccess FKs and A07 `(business_id, id)` parent uniqueness remain valid and complementary to the FC-07 immutability guard.
187. Historical references to an Outlet remain associated with its original Business after attempted reassignment is rejected.
188. An injected failure during an attempted Outlet tenant reassignment leaves the original tenant ownership and related state unchanged.
189. A database UPDATE changing OutletAccess `id`, `business_id`, `membership_id` or `outlet_id` is rejected for an active grant.
190. A database UPDATE changing OutletAccess `granted_by_membership_id` or `created_at` is rejected for active and revoked grants.
191. Direct SQL and alternate runtime write paths cannot bypass FC-08 immutable identity/attribution enforcement.
192. A valid one-time `revoked_at` transition remains permitted through the trusted revocation path and satisfies the A11 timestamp-ordering rule.
193. Repeated revocation remains idempotent and cannot rewrite the original revocation timestamp or grant identity.
194. A revoked OutletAccess row cannot be reactivated or repurposed by changing its identity fields.
195. Regrant after revocation creates a fresh UUID and row while preserving the prior grant's identity, grantor and history.
196. Grant creation/revocation audit atomicity, A05 same-Business integrity, FC-03 scope enforcement and the A11 partial unique index remain intact under the FC-08 identity guard.

## 16. Open decisions requiring owner review

| ID | Decision | Draft recommendation |
|---|---|---|
| CORE-01 | User email/phone nullability | **OWNER APPROVED — OPTION D:** both nullable in core schema; at least one verified email or phone required for authenticated use; verification enforcement in auth design |
| CORE-02 | Email/phone uniqueness | **OWNER APPROVED — OPTION A:** PostgreSQL global unique partial/expression indexes: `LOWER(email)` WHERE non-NULL and `phone_e164` WHERE non-NULL; canonical trimmed/case-folded email; E.164 phone; multiple NULLs allowed; unverified/inactive identifiers remain reserved |
| CORE-03 | Membership cardinality | **OWNER APPROVED:** one membership row per (business_id, user_id); multiple businesses per user allowed; reactivation uses same membership record |
| CORE-04 | Role storage | **OWNER APPROVED — OPTION A:** direct role_id on BusinessMembership; exactly one effective role per membership in MVP; no MembershipRole table; history via audit design |
| CORE-05 | Effective roles | **OWNER APPROVED:** exactly one effective role per membership in MVP; no simultaneous role combinations within one business membership |
| CORE-06 | Custom roles | **OWNER APPROVED — OPTION A:** centrally managed system-defined roles only (Owner, Admin, Manager, Cashier, Viewer); business owners cannot create custom roles or modify predefined role permissions |
| CORE-07 | Outlet scope default | **OWNER APPROVED — OPTION A (A01 REMEDIATION):** explicit `outlet_access_mode`; `ALL_OUTLETS` is default and permits all active same-business outlets with no active grants; `SELECTED_OUTLETS` permits only explicitly granted active outlets, and zero grants means zero access; scope transitions are atomic and fail closed |
| CORE-08 | Business timezone/currency | **OWNER APPROVED — OPTION A:** Business timezone and currency are mandatory explicit values; India setup may suggest Asia/Kolkata and INR; Outlet may optionally override timezone; no Outlet currency override in MVP |
| CORE-09 | Deletion | **OWNER APPROVED — OPTION A:** controlled Business closure and Outlet closure/inactivation; preserve historical/financial records; no blanket cascading deletion; exceptional purge is a separate retention/compliance workflow |
| CORE-10 | Owner invariants | **OWNER APPROVED — OPTION A:** every active Business has at least one active Owner; last-owner revocation/suspension/downgrade blocked; transfer is atomic and assigns incoming Owner first |
| A03 | Option A — hybrid enforcement using transactional domain services, Business-row locking (including defensive database-side locking for direct writes), and deferrable initially deferred PostgreSQL constraint triggers validating final commit state. Covers Business creation/activation; membership role/status changes; FC-06-protected membership `user_id` identity changes (ordinary reassignment is rejected); User deactivation; and Owner Role deactivation. Uses deterministic multi-Business lock order and whole-transaction rollback/retry. | Approved by owner on 2026-12-16 |
| A04 | MembershipRole relationship inventory | **OWNER APPROVED — OPTION A:** remove stale MembershipRole relationship rows; retain one direct BusinessMembership.role_id → global Role FK without a same-business composite FK; preserve explicit documentation that MembershipRole is not created in MVP |
| A05 | Same-Business FK integrity | **OWNER APPROVED — OPTION A:** define exact composite FKs for BusinessMembership inviter and OutletAccess recipient, Outlet and granting actor; optional actor IDs remain nullable, and non-NULL values must resolve within the same Business; service authorization remains separate |
| A06 | BusinessMembership.role_id nullability | **OWNER APPROVED — OPTION A:** role_id is nullable for invited memberships; active memberships require a non-NULL role enforced by PostgreSQL; activation assigns/validates an active Role atomically; suspended/revoked memberships retain the assigned role |
| A07 | Foreign-key index completeness | **OWNER APPROVED — OPTION A:** explicitly declare UNIQUE (business_id, id) on BusinessMembership and Outlet as exact composite-FK parent keys; add the four missing child-side FK indexes for BusinessMembership.role_id, BusinessMembership.invited_by_membership_id, RolePermission.permission_id and OutletAccess.granted_by_membership_id; preserve existing useful indexes and document full FK-to-index coverage |
| A08 | Central Role/Permission catalogue protection | **OWNER APPROVED — OPTION A:** centrally managed deployment-controlled catalogue; exactly five MVP Role codes; immutable, non-reusable Role/Permission codes; remove redundant is_system_role field; runtime SELECT-only privileges on Role/Permission/RolePermission; separate controlled migration/deployment writer; restrictive deletion and reviewed deactivation; mapping changes require impact assessment, authorization regression tests and cache/version invalidation |
| A09 | BusinessMembership lifecycle timestamp consistency | **OWNER APPROVED — OPTION A:** current-state timestamps distinguish first activation, latest activation, current suspension and current revocation; joined_at is immutable; created_at is immutable; updated_at is DB-managed; status/timestamp matrix is DB-enforced where row-local; transitions are atomic; immutable event history belongs to the separate audit design |
| A10 | Business/Outlet lifecycle state machine and archive semantics | **OWNER APPROVED — OPTION A:** explicit Business and Outlet transition matrices; status is the sole core lifecycle authority; remove deleted_at from both schemas; parent Business state gates Outlet operations; no automatic Outlet status changes on Business closure/reopen; explicit authorization, transactional locking, operational-write race protection, cache invalidation and immutable audit-event contract |
| A11-F01 | Active OutletAccess grant uniqueness | **OWNER APPROVED — OPTION B:** PostgreSQL partial unique index on `(business_id, membership_id, outlet_id) WHERE revoked_at IS NULL`; revoked history remains allowed |
| A11-F02 | Regrant history | **OWNER APPROVED — OPTION B:** revoked rows are never reused/reactivated; every regrant creates a new UUID/row; historical grant facts remain immutable |
| A11-F03 | Outlet inactivation/closure | **OWNER APPROVED — OPTION B:** revoke all active grants atomically on Outlet active→inactive/closed; reactivation requires fresh grants |
| A11-F04 | Membership suspension/revocation | **OWNER APPROVED — OPTION B:** revoke all active grants atomically on membership active→suspended/revoked; reactivation requires fresh grants; A03 owner guard remains authoritative |
| A11-F05 | Business suspension/closure | **OWNER APPROVED — OPTION B:** suspension preserves grants but denies access; closure revokes active grants; reopening does not restore revoked grants |
| A11-F06 | Grant creation eligibility/atomicity | **OWNER APPROVED:** validate active Business, active selected-scope membership, active same-Business Outlet, active authorized grantor and duplicate absence in one transaction; audit and grant commit atomically |
| A11-F07 | Grant timestamp/state integrity | **OWNER APPROVED — OPTION B:** immutable DB-generated created_at; trusted revoked_at with ordering; idempotent revocation; revoked rows cannot be reactivated |
| A11-F08 | Grant audit/grantor policy | **OWNER APPROVED — OPTION B:** immutable grant/revoke audit events; normal user grants require grantor membership; system revocation records source/reason; audit failure rolls back mutation |
| FC-03 | ALL_OUTLETS active-grant enforcement | **OWNER APPROVED — OPTION A:** database-enforced cross-table invariant rejects active OutletAccess rows for ALL_OUTLETS memberships across direct/alternate write paths; complementary scope-transition enforcement, shared Business-then-membership lock order, atomic revocation, fail-closed authorization and Neon implementation-spike verification; tests 151–160 documented |
| FC-04 | Permission deactivation authorization semantics | **OWNER APPROVED — OPTION A:** inactive Permissions never grant authorization even when RolePermission mappings remain; mappings are preserved through deactivation; reactivation restores eligibility only after full authoritative re-evaluation; controlled release, cache invalidation/versioning and fail-closed behavior; tests 161–168 documented |
| FC-05 | BusinessMembership tenant reassignment boundary | **OWNER APPROVED — OPTION A:** `business_id` is immutable after insertion; database-side guard rejects changes across ordinary and alternate write paths; users joining another Business receive a separate membership row; A03 coverage identifies OLD/NEW Business IDs for any separately approved exceptional path; A05 composite FKs remain complementary; future transfer requires separate design; tests 169–176 documented |
| FC-06 | BusinessMembership User identity reassignment boundary | **OWNER APPROVED — OPTION A:** `user_id` is immutable after insertion; database-side guard rejects reassignment across ordinary/direct write paths; a User joining another Business receives a separate membership row; CORE-03 uniqueness and A03 Owner enforcement remain intact; tests 177–182 documented |
| FC-07 | Outlet tenant ownership reassignment boundary | **OWNER APPROVED — OPTION A:** `Outlet.business_id` is immutable after insertion; database-side guard rejects reassignment across ordinary/direct write paths; new Outlet creation is required under another Business; A05/A07 remain complementary; tests 183–188 documented |
| FC-08 | OutletAccess grant identity and attribution immutability | **OWNER APPROVED — OPTION A:** grant identity, tenant, recipient, Outlet, original grantor and creation timestamp are immutable; only trusted one-time `revoked_at` transition is permitted; access changes require revoke plus fresh UUID/row; A05/A11/FC-03 protections remain intact; tests 189–196 documented |
| CORE-11 | Platform staff access | **OWNER APPROVED — OPTION A:** separate explicit, time-bounded, purpose-bound and audited support access; no implicit tenant bypass or normal tenant membership grant |
| CORE-12 | Business code | **OWNER APPROVED — OPTION A:** optional human-readable reference; no global uniqueness in MVP; any future uniqueness scope requires a separately defined issuing policy |

### Role storage trade-off

**Direct role field:** simplest, fewer joins, suitable for strict one-role MVP.  
**Separate assignment table:** supports history/future multiple roles but adds joins and constraints.

Current product needs owner/admin/manager/cashier/viewer access, not proven multiple simultaneous roles. Owner approved direct role_id on BusinessMembership (Option A). Audit history is handled by the audit design, not a separate MembershipRole table.

### Owner decision log

| Decision ID | Owner decision | Status |
|---|---|---|
| F0.1.3-CLOSURE | Owner explicitly approved closing F0.1.3 as a completed design checkpoint after the final consolidated closure audit; 0 open Critical/High findings; the one Low documentation consistency issue was corrected and verified; 196 regression scenarios documented, not executed. | Approved by owner on 2026-12-16 |
| CORE-01 | Option D — email and phone both nullable at core-schema level; at least one must be verified before authenticated use. Both may be present. WhatsApp contact number is distinct from verified login phone. | Approved by owner on 2026-12-15 |
| CORE-02 | Option A — PostgreSQL global unique expression/partial index on `LOWER(email)` where non-NULL and unique partial index on `phone_e164` where non-NULL; canonical email and E.164 phone; NULL allowed; unverified/inactive identifiers remain reserved; pending changes cannot replace verified values before successful verification. | Approved by owner on 2026-12-16 |
| CORE-03 | One membership per (business_id, user_id); a user may belong to multiple businesses; reactivation reuses the existing membership row. | Approved by owner on 2026-12-15 |
| CORE-04 | Option A — store role_id directly on BusinessMembership; one effective role per membership in MVP; no separate MembershipRole table; role-change history via audit design. | Approved by owner on 2026-12-15 |
| CORE-05 | Exactly one effective role per membership in MVP; no simultaneous role combinations within the same business membership; different businesses may assign different roles. | Approved by owner on 2026-12-15 |
| CORE-06 | Option A — centrally managed system roles only (Owner, Admin, Manager, Cashier, Viewer); business owners cannot create custom roles or modify predefined role permissions; detailed permission mapping is handled in the RBAC matrix checkpoint. | Approved by owner on 2026-12-15 |
| CORE-07 | Option A — add explicit `outlet_access_mode` to BusinessMembership. `ALL_OUTLETS` is the default and requires no active grants; `SELECTED_OUTLETS` grants only listed active same-business outlets, with zero grants meaning zero access. Scope transitions and grant changes are atomic; authorization fails closed. | Approved by owner on 2026-12-16 |
| CORE-08 | Option A — Business timezone and currency are mandatory explicit values; India setup may suggest `Asia/Kolkata` and `INR`; Outlet timezone override is optional; Outlet currency override is excluded from MVP. | Approved by owner on 2026-12-15 |
| CORE-09 | Option A — controlled Business closure and Outlet closure/inactivation; preserve historical and financial records; no blanket cascading deletion; any permanent purge requires a separate explicitly authorized retention/compliance workflow. | Approved by owner on 2026-12-15 |
| CORE-10 | Option A — every active Business must retain at least one active Owner; block last-owner revocation/suspension/downgrade; ownership transfer assigns the incoming Owner first and changes the previous Owner in one atomic transaction. | Approved by owner on 2026-12-15 |
| A03 | Option A — hybrid enforcement using transactional domain services, Business-row locking (including defensive database-side locking for alternate write paths), and deferrable initially deferred PostgreSQL constraint triggers validating the final commit state. Covers Business creation/activation, membership role/status changes, User deactivation and Owner Role deactivation; uses deterministic multi-Business lock order and whole-transaction rollback/retry. | Approved by owner on 2026-12-16 |
| A04 | Option A — remove the stale MembershipRole relationship entries; represent the membership role as the direct `BusinessMembership.role_id` FK to the global Role catalogue, with no same-business composite FK; retain intentional “not created in MVP” explanatory references. | Approved by owner on 2026-12-16 |
| A05 | Option A — define exact tenant-aware composite FKs: `(business_id, invited_by_membership_id)` to BusinessMembership `(business_id, id)`; OutletAccess `(business_id, membership_id)` and `(business_id, granted_by_membership_id)` to BusinessMembership `(business_id, id)`; and OutletAccess `(business_id, outlet_id)` to Outlet `(business_id, id)`. Optional actor IDs may be NULL; non-NULL values must resolve within the same Business. Actor authorization remains a separate service check. | Approved by owner on 2026-12-16 |
| A06 | Option A — nullable `role_id` for invited memberships; database constraint prohibits active membership with NULL role; activation validates/assigns an active Role atomically; suspension/revocation preserve assigned role. | Approved by owner on 2026-12-16 |
| A07 | Option A — explicitly declare UNIQUE (business_id, id) parent keys on BusinessMembership and Outlet; add supporting child indexes for the four previously uncovered FK paths; preserve existing indexes and maintain a complete FK-to-index matrix. | Approved by owner on 2026-12-16 |
| A08 | Option A — centrally managed, deployment-controlled Role/Permission catalogue. MVP has exactly five immutable Role codes; Permission codes are immutable and never reused; remove redundant is_system_role; runtime DB principal is SELECT-only on Role, Permission and RolePermission; separate controlled deployment principal performs reviewed catalogue releases; referenced catalogue rows cannot be physically deleted; mapping changes require impact assessment, authorization regression tests and cache/version invalidation. | Approved by owner on 2026-12-16 |
| A09 | Option A — current-state BusinessMembership timestamps: immutable first-activation joined_at, latest last_activated_at, current suspended_at/revoked_at, immutable DB-generated created_at, DB-managed updated_at; explicit status/timestamp matrix; atomic trusted transitions; prior lifecycle events retained in separate immutable audit history. | Approved by owner on 2026-12-16 |
| A10 | Option A — explicit Business and Outlet lifecycle state machines; remove deleted_at from both core schemas; Business status gates Outlet operability without mutating child status; controlled reactivation; explicit lifecycle authorization, parent-first transaction locks, race-safe operational writes, cache invalidation and immutable lifecycle audit-event integration. | Approved by owner on 2026-12-16 |
| A11-F01–F08 | Options B for F01–F05, F07–F08 and approved recommendation for F06 — partial unique active-grant index; immutable new-row regrant history; atomic grant revocation on Outlet inactivation/closure and membership suspension/revocation; preserve grants on Business suspension but revoke on closure; transactionally validate grant eligibility; trusted immutable timestamps; immutable atomic grant/revoke audit events and grantor/system-actor rules. | Approved by owner on 2026-12-16 |
| FC-03 | Option A — database-enforced cross-table invariant: active OutletAccess grants are permitted only for SELECTED_OUTLETS memberships; database enforcement covers grant INSERT/UPDATE and membership scope changes across ordinary direct/alternate write paths; scope changes and grant revocations are atomic; Business-then-membership lock ordering serializes concurrent operations; fail closed; verify exact Neon PostgreSQL/Django mechanism in implementation spike; tests 151–160 documented. | Approved by owner on 2026-12-16 |
| FC-04 | Option A — inactive Permissions never grant authorization even when RolePermission mappings remain; preserve mappings through deactivation; reactivation restores eligibility only after full authoritative re-evaluation; controlled catalogue release, cache invalidation/versioning and fail-closed behavior; tests 161–168 documented. | Approved by owner on 2026-12-16 |
| FC-05 | Option A — `BusinessMembership.business_id` is immutable after insertion and database-side enforcement rejects reassignment through all ordinary/alternate write paths; a User joining another Business receives a separate membership row; A03 must account for OLD/NEW Business IDs for any separately approved exceptional path; A05 composite FKs remain complementary; future transfer requires a separate design; tests 169–176 documented. | Approved by owner on 2026-12-16 |
| FC-06 | Option A — `BusinessMembership.user_id` is immutable after insertion; database-side enforcement rejects reassignment across ordinary/direct write paths; a User joining another Business receives a separate membership row; CORE-03 uniqueness and A03 Owner enforcement remain intact; tests 177–182 documented. | Approved by owner on 2026-12-16 |
| FC-07 | Option A — `Outlet.business_id` is immutable after insertion; database-side enforcement rejects reassignment across ordinary/direct write paths; another Business must create its own Outlet; A05/A07 remain complementary; tests 183–188 documented. | Approved by owner on 2026-12-16 |
| FC-08 | Option A — OutletAccess identity/attribution fields (`id`, `business_id`, `membership_id`, `outlet_id`, `granted_by_membership_id`, `created_at`) are immutable; only trusted one-time `revoked_at` transition is allowed; regrant uses fresh UUID/row; tests 189–196 documented. | Approved by owner on 2026-12-16 |
| CORE-11 | Option A — platform staff/support access is separate from tenant membership, explicit, purpose-bound, time-bounded and audited; no implicit tenant bypass. Detailed support workflow and audit schema remain deferred to a dedicated design. | Approved by owner on 2026-12-15 |
| CORE-12 | Option A — Business Code is optional and not globally unique in MVP; UUID remains the authoritative identity; any future uniqueness scope requires a separately reviewed issuing policy. | Approved by owner on 2026-12-15 |

## 17. Suggested next design checkpoints

- F0.1.4 — Authentication, Account Lifecycle & OTP Design.
- F0.1.5 — Invitation, Membership Lifecycle & Ownership Transfer.
- F0.1.6 — Detailed RBAC Permission Matrix and Outlet Scope Authorization.
- F0.1.7 — Audit, Idempotency and Outbox Core Schema.
- Later domain design: catalog/tax, orders/bills/KOT, payments, customer graph/consent, offline sync, WhatsApp and reporting.

These are sequencing suggestions, not approved commitments.

## 18. Acceptance criteria

F0.1.3 can be design-approved only when:
- included entities and ownership classes are reviewed;
- User/Business/Membership/Outlet relationships are unambiguous;
- role storage strategy is selected;
- MVP role and outlet-scope semantics are approved;
- owner/last-owner and Business lifecycle invariants have a defined, concurrency-safe enforcement contract, including initial-owner creation, User/Role lifecycle changes, closure/reopening and commit-time validation;
- tenant-aware composite relationship requirements are accepted, including the exact A05 same-Business FK column mappings and nullable actor semantics;
- A06 role nullability is lifecycle-consistent: invited may have NULL/preassigned role, active cannot have NULL role by database constraint, activation is atomic and validates an active Role, and suspension/revocation preserve the assigned role;
- relationship inventory matches the approved direct-role storage model and contains no stale MembershipRole relationship entries;
- uniqueness and deletion rules are reviewed;
- A07 FK index completeness is resolved: exact composite parent UNIQUE keys exist for A05 targets, every FK has documented child-side index coverage where required, existing useful indexes are preserved, and no redundant index is introduced;
- A08 catalogue protection is resolved: only the five approved MVP Role codes exist; Role/Permission codes are immutable and never reused; `is_system_role` is removed as redundant; runtime catalogue privileges are SELECT-only with a separate controlled deployment writer; restrictive deletion and reviewed deactivation are specified; mapping changes require impact assessment, authorization regression tests and cache/version invalidation;
- A09 membership lifecycle timestamps are consistent with every supported status: first activation is preserved separately from latest activation; current suspension/revocation timestamps match current status; creation/join timestamps are immutable; updated_at and lifecycle timestamps are DB-managed; status/timestamp checks and atomic transition/audit integration are specified;
- A10 Business and Outlet transition matrices, parent/child operability rules, deleted_at removal, explicit lifecycle authorization, transactional locking/race protection, cache invalidation and immutable audit-event integration are specified;
- A11 OutletAccess rules are complete: partial unique active-grant index; immutable new-row regrant history; atomic revocation on Outlet inactivation/closure and membership suspension/revocation; Business suspension preserves but denies grants while closure revokes them; grant creation eligibility and transaction/lock ordering are defined; trusted timestamp/state integrity and immutable atomic grant/revoke audit events are specified; regression scenarios 121–150 are documented;
- FC-03 scope enforcement is complete at design level: database-side cross-table enforcement covers active OutletAccess grant INSERT/UPDATE and BusinessMembership scope changes across ordinary direct/alternate write paths; ALL_OUTLETS cannot retain active grants; scope transition/revocation is atomic; shared Business-then-membership lock order prevents concurrent bypass; fail-closed behavior and Neon/Django implementation-spike gates are specified; regression scenarios 151–160 are documented;
- FC-04 Permission lifecycle authorization is explicit: inactive Permissions never grant access even when RolePermission mappings remain; mappings are preserved through deactivation; reactivation requires full authoritative re-evaluation; controlled catalogue release, cache invalidation/versioning and fail-closed behavior are specified; regression scenarios 161–168 are documented;
- FC-05 tenant reassignment is closed at design level: `BusinessMembership.business_id` is immutable after insertion; a database-side guard rejects changes through normal and alternate write paths; a User joining another Business receives a separate membership row; A03 identifies both OLD/NEW Business IDs for any separately approved exceptional path; A05 composite FKs remain complementary; future transfer requires separate owner-approved design; regression scenarios 169–176 are documented;
- FC-06 membership identity is closed at design level: `BusinessMembership.user_id` is immutable after insertion; database-side enforcement rejects reassignment through normal and alternate write paths; a User joining another Business receives a separate membership row; CORE-03 uniqueness and A03 Owner enforcement remain consistent; regression scenarios 177–182 are documented;
- FC-07 Outlet tenant ownership is closed at design level: `Outlet.business_id` is immutable after insertion; database-side enforcement rejects reassignment through normal and alternate write paths; another Business must create its own Outlet; A05/A07 remain complementary; regression scenarios 183–188 are documented;
- FC-08 OutletAccess grant identity is closed at design level: identity, tenant, recipient, Outlet, original grantor and creation timestamp are immutable; only trusted one-time `revoked_at` transition is permitted; access changes require revoke plus a fresh UUID/row; A05/A11/FC-03 protections remain consistent; regression scenarios 189–196 are documented;
- CORE-01 through CORE-12 are resolved or explicitly deferred;
- final document is updated with owner approval and verified from GitHub.
- overall F0.1.3 owner closure approval is recorded; all 196 regression scenarios remain documented design cases, not executed test results.

No implementation is part of these criteria.

## 19. Change control and authorization gate

Current status: **DESIGN APPROVED — CLOSED — IMPLEMENTATION NOT AUTHORIZED**.

Review or approval closes only the F0.1.3 schema design checkpoint. It does not authorize:
- Django model/manager code;
- SQL DDL or migrations;
- database creation/modification;
- production RLS policies or activation;
- API, serializer, service or UI implementation;
- changes to approved Blueprint or Market Truth;
- merge of this branch into main.

Implementation requires separate explicit authorization after design closure. Unresolved items remain deferred rather than guessed during coding.

### F0.1.3 closure record

- **Owner closure approval:** Received on 2026-12-16.
- **Final consolidated audit:** Passed with correction; no open Critical or High design findings.
- **Low finding:** F0.1.3-AUD-01 (A03 owner-decision-log traceability) corrected and verified in the preceding audit update.
- **Regression scenarios:** 1–196 are documented design scenarios only; execution has not been claimed or performed as part of this design closure.
- **Implementation authorization:** NOT GRANTED. No Django models, SQL DDL, migrations, database changes, RLS activation, APIs, services, UI implementation, or merge into main are authorized by this closure.
- **Project-wide rule:** Implementation may begin only after all project modules and their integration contracts have completed design, audit, documentation, and owner approval, followed by a separate explicit implementation authorization.
