# Billing WhatsApp — Project Design Master Index & Handover

**Project:** Cafe Billing + Customer Growth Platform  
**Document ID:** PROJECT-DESIGN-MASTER-INDEX  
**Status:** DESIGN PHASE — F0.1.7 APPROVED / CLOSED; PROJECT-WIDE IMPLEMENTATION NOT AUTHORIZED  
**Version:** 0.1  
**Last updated:** 2026-12-20  
**Strategy baselines:** `docs/BLUEPRINT.md`, `docs/MARKET_TRUTH.md`

---

## 1. Purpose and mandatory project rule

This document is the single handover index for design progress, approved decisions, dependencies, open design work and the exact next action. Update it whenever a module is audited, approved, closed or its next action changes.

**LOCKED OWNER WORKFLOW:** Complete the design of the entire project before starting implementation.

For every module, complete:
1. Scope, goals, non-goals and domain boundaries.
2. Entities, ownership, relationships and lifecycle/state machines.
3. Business rules, invariants, calculations and edge cases.
4. Tenant isolation, authentication, authorization and privacy requirements.
5. API/event/provider contracts and integration dependencies.
6. Concurrency, idempotency, retries, failure/recovery and offline behavior where relevant.
7. Data retention, auditability, observability and operational requirements.
8. Consolidated design audit, remediation, documentation and explicit owner approval.

**No implementation before project-wide design completion.** Django models, SQL/DDL, migrations, database changes, RLS activation, APIs, services, UI, integrations, production deployment and branch merge are not authorized by a design approval. After every module and cross-module integration contract is designed, audited, documented and owner-approved, obtain a separate explicit owner authorization before implementation.

Design scenarios/test plans are not test execution. Never report tests green unless they were actually run and results verified.

## 2. Current project baselines

| Document | Status | Location |
|---|---|---|
| Market Truth v1.0 | Locked | [docs/MARKET_TRUTH.md](../MARKET_TRUTH.md) |
| Product Blueprint v1.0 | Locked | [docs/BLUEPRINT.md](../BLUEPRINT.md) |
| F0.1.1 Multi-Tenant Security, Isolation & Scalability | Design approved | [MULTI_TENANT_SECURITY_ISOLATION_SCALABILITY.md](./MULTI_TENANT_SECURITY_ISOLATION_SCALABILITY.md) |
| F0.1.2 Database Architecture | Design approved | [DATABASE_ARCHITECTURE_DESIGN.md](./DATABASE_ARCHITECTURE_DESIGN.md) |
| F0.1.3 Core Database Schema | **Design closed with owner approval** | [CORE_DATABASE_SCHEMA_DESIGN.md](./CORE_DATABASE_SCHEMA_DESIGN.md) |

### F0.1.3 closure record

- Owner closure approval received: **2026-12-16**.
- Final consolidated closure audit: passed with correction; zero open Critical/High design findings.
- Final Low documentation traceability issue was corrected and verified.
- Regression scenarios 1–196 are documented design cases; they have **not** been represented as executed tests.
- Closure commit: `374e8cea6a2bfde7770387dd10ec49c9e3046afd`.
- Document blob SHA: `fc7d2216542b25d8ed76a11c2718a2b10ee7c8ca`.
- Design branch: `design/f0-1-3-core-database-schema`.
- Implementation authorization: **NOT GRANTED**.

## 3. Status definitions

- **Not Started:** No substantive design document/work completed.
- **Inventory Pending:** Existing baseline/repository docs must be reviewed to define scope and avoid duplication.
- **In Progress:** Design work is actively being prepared.
- **Audit Pending:** Draft exists and requires consolidated audit.
- **Remediation Pending:** Audit findings need resolution and documentation.
- **Owner Approval Pending:** Audit passed; explicit owner decision required.
- **Approved / Closed:** Owner approved the complete design checkpoint; implementation still prohibited by the project-wide gate.
- **Deferred:** Explicitly excluded from the current module and assigned to a named later design checkpoint.

## 4. Design checkpoint register

The table is a working inventory derived from the locked Blueprint, Market Truth and completed foundation designs. **The sequence and checkpoint IDs below are provisional until the complete module/dependency audit and owner review are done.** Do not interpret a row as implementation authorization.

| Proposed checkpoint | Module / design scope | Current status | Dependency / notes |
|---|---|---|---|
| F0.1.1 | Multi-tenant security, isolation and scalability | **Approved / Closed** | Foundation baseline |
| F0.1.2 | Database architecture | **Approved / Closed** | F0.1.1 |
| F0.1.3 | Core identity, Business, Membership, Outlet, Role/Permission catalogue and OutletAccess schema | **Approved / Closed** | F0.1.1 + F0.1.2; 196 design scenarios documented |
| F0.1.4 | [Authentication & Account Lifecycle](./AUTHENTICATION_ACCOUNT_LIFECYCLE_DESIGN.md) | **APPROVED / CLOSED — owner approval received 2026-12-16** | Owner formally approved F0.1.4 closure on 2026-12-16. AUTH-01–AUTH-18 have owner-approved dispositions; AUTH-08/09/10/13/15/16/17 were approved without amendment. Fresh consolidated audit §27.25 passed with F14-A13/F14-A14 resolved and zero open Critical/High/Medium/Low findings. Formal closure record is §27.26. AUTH-T001–T160 and AUTH-R01–R60 remain proposed scenarios, not executed tests. Authentication document commit `${au.result.commit_sha}`, blob `${au.result.content_sha}`; post-update fetch verified. F0.1.4 is design-closed; implementation not authorized. |
| F0.1.5 | [RBAC & Authorization Matrix](./RBAC_AUTHORIZATION_MATRIX_DESIGN.md) | **APPROVED / CLOSED — owner approval received 2026-12-20** | RBAC-D01–D10 approved and locked; consolidated audit §21.1 passed with zero open Critical/High/Medium/Low findings; RBAC-T001–T088 are documented proposed scenarios, not executed tests. Closure commit `0ffeaf6bdd70a2342806b01c90373010bc0c68e1`; document blob `1722d8205e741c2581e30252b426e8c126005dd1`; branch `design/f0-1-5-rbac-authorization`. Implementation not authorized. |
| F0.1.6 | [Invitation, Membership Lifecycle & Ownership Transfer](./INVITATION_MEMBERSHIP_LIFECYCLE_DESIGN.md) | **APPROVED / CLOSED — owner approval received 2026-12-20** | F16-D01–D20 approved and locked; consolidated audit §27 PASS with zero open Critical/High/Medium/Low findings; 10 audit remediations completed; F16-T001–T091 are documented proposed scenarios, not executed tests. Final document commit `f9bc004754c40ff7f6f6c59c0f2b4842bcfbc9f6`; verified blob `79865ad939cb30fdaf743c4bce36f90507cf9e97`; branch `design/f0-1-6-invitation-membership-lifecycle`. Implementation not authorized. |
| F0.1.7 | [Audit, Idempotency, Outbox/Inbox & Reliable Event Processing](./AUDIT_IDEMPOTENCY_OUTBOX_INBOX_RELIABLE_EVENT_PROCESSING_DESIGN.md) | **APPROVED / CLOSED — owner approval received 2026-12-20** | F17-D01–D30 approved and locked without amendment; consolidated design audit §25.1 PASS with zero open Critical/High/Medium/Low findings; F17-A01–A07 remediations closed; F17-T001–T077 documented design scenarios only, NOT executed. Final document commit `9e97411a987ae1640ef7136aececc379e2aed20a`; verified blob `32e19807cdad8a7d8310cf6f3fc7cac2f62e9061`; branch `design/f0-1-7-audit-idempotency-event-processing`. Formal owner closure approved 2026-12-20. Implementation not authorized. |
| F0.1.8 | Platform support/admin access and operational security workflows | **Inventory Pending** | CORE-11 boundary approved; operational schema/workflow deferred |
| F0.2 | Core application foundation and shared platform contracts: configuration, health/readiness, IDs/time, errors, logging, API conventions | **Inventory Pending** | Blueprint Foundation; inspect existing repository structure before defining scope |
| F0.3 | Business/outlet setup and settings: business profile, outlet configuration, timezone/currency and operational settings | **Inventory Pending** | F0.1 foundation; avoid duplicating F0.1.3 schema |
| F0.4 | Catalog and pricing: categories, products, variants, modifiers/add-ons, availability, price history/rules | **Not Started** | Business/outlet and tax contracts |
| F0.5 | Tax/GST and bill numbering: classifications, inclusive/exclusive tax, effective dates, intra/interstate components, invoice breakdown and numbering | **Not Started** | Catalog/pricing + business location/configuration; validate current compliance before release |
| F0.6 | Orders, bills and KOT transaction engine: order types, line items, discounts, totals, status transitions, void/refund boundaries, KOT linkage | **Not Started** | Catalog + tax; payment boundary must be explicit |
| F0.7 | Payments and reconciliation: cash/UPI/card, split tenders, payment lifecycle, duplicate protection, reconciliation, refund settlement | **Not Started** | Transaction engine; idempotency/audit foundations |
| F0.8 | Customer identity, customer graph and consent: matching, profiles, deduplication/merge, transaction links, consent purposes, opt-out, retention/export | **Not Started** | Transaction events + privacy/audit foundations |
| F0.9 | Inventory: stock items, units, product mapping, movements, adjustments, low-stock rules; recipe/BOM deferred unless evidence requires | **Not Started** | Catalog and transaction events |
| F0.10 | Offline-first POS and synchronization: local transaction identity, queue, ordering, retry/backoff, conflict detection, reconciliation, sync states | **Not Started** | Transaction contracts + idempotency/outbox; hardware/client boundary |
| F0.11 | WhatsApp and engagement provider integration: provider abstraction, templates, outbound/inbound, webhooks, delivery states, consent/frequency enforcement | **Not Started** | Customer consent + reliable event processing |
| F0.12 | Customer intelligence: lifecycle, segments, return interval, overdue ratio, value metrics, explainable opportunity rules, next-best-action | **Not Started** | Customer graph + transaction history |
| F0.13 | Growth/campaigns and attribution: audience definitions/snapshots, eligibility, approvals, execution, offers/rewards references, attribution, experiments later | **Not Started** | Intelligence + WhatsApp + consent |
| F0.14 | Reporting and analytics: sales, payments, product performance, customer/retention, campaign revenue and operational KPIs | **Not Started** | Authoritative domain/event contracts |
| F0.15 | External integrations and data portability: external POS ingestion, import/export, webhooks, adapters and reconciliation | **Not Started** | Stable domain APIs/events; future external POS capability |
| F0.16 | Pilot hardening and operations: security review, backup/recovery, observability, support, printer/device validation, performance and failure drills | **Not Started** | All MVP modules and end-to-end contracts |

## 5. Cross-module contracts that must be designed

These are project-wide integration subjects, not assumptions that a module can decide in isolation:

- Global User identity, verified identifiers and authentication/session context.
- Active Business membership and active Outlet authorization context.
- Five-role permission model and object-level authorization.
- Business/Outlet lifecycle gates and same-business referential integrity.
- Tenant scoping for every business-owned record and every read/write path.
- Money representation, currency, rounding, tax calculation and financial immutability.
- Order → bill → payment → refund/void lifecycle and reconciliation.
- Transaction/customer identity linkage and consent enforcement.
- Audit event format, actor attribution, correlation IDs and retention.
- Idempotency key scope, request replay behavior and duplicate handling.
- Outbox/inbox event delivery, ordering, retry and poison-message handling.
- Offline client-generated IDs, synchronization, conflict policy and server reconciliation.
- WhatsApp provider isolation, webhook authenticity, delivery states and rate/frequency controls.
- Customer data export, deletion/retention and privacy obligations.
- Reporting definitions and source-of-truth ownership.
- External POS import mapping and attribution provenance.

No module is design-closed until its own contract and affected cross-module contracts are consistent.

## 6. Locked decisions and change control

1. `docs/BLUEPRINT.md` and `docs/MARKET_TRUTH.md` are locked strategy baselines.
2. Business is the tenant root; Outlet is subordinate; User is global.
3. Neon PostgreSQL, shared application schema, UUID IDs and tenant-aware relationships are foundation decisions.
4. RLS is defense in depth; application authorization remains mandatory.
5. Five centrally managed MVP roles: Owner, Admin, Manager, Cashier, Viewer.
6. Business and Outlet lifecycle, last-active-owner, outlet scope and grant immutability rules in F0.1.3 remain binding.
7. Offline-first billing and transaction integrity are product requirements.
8. Customer identity and consent are first-class domains.
9. WhatsApp is a provider-isolated engagement channel, not the product identity.
10. Initial customer intelligence is deterministic and explainable; no opaque AI dependency in v1.
11. Any change to approved architecture, security, tenancy, money, transaction, consent or product scope requires explicit review and owner approval before implementation.

## 7. Documentation and GitHub change-control procedure

For every document update:
1. Fetch the latest file from the intended target branch.
2. Review current content and preserve all approved decisions.
3. Change only the explicitly approved scope.
4. Update using the latest blob SHA.
5. Fetch the file again from GitHub and verify the intended change and protected content.
6. Record branch, file link, commit SHA, blob SHA, audit result and remaining open items here.

Do not claim a file was updated or verified without a successful GitHub response and post-update fetch.

## 8. Implementation authorization gate

**Current project-wide status: DESIGN PHASE — IMPLEMENTATION NOT AUTHORIZED.**

Implementation may begin only after:
- every module in the final owner-approved inventory has a complete design;
- all module dependencies and cross-module integration contracts are resolved;
- each module has passed a consolidated design audit and all Critical/High findings are closed or explicitly owner-accepted;
- each design document is verified in GitHub;
- the master index records every module as Approved / Closed or explicitly deferred by owner decision; and
- the owner gives a separate explicit project-wide implementation authorization.

Closing an individual design checkpoint does not satisfy this gate.

## 9. Exact handover / next action

**Last completed action:** F0.1.4 was formally closed with explicit owner approval on 2026-12-16. Closure evidence is recorded in AUTHENTICATION_ACCOUNT_LIFECYCLE_DESIGN.md §27.26; fresh audit §27.25 passed with zero open findings. The authentication document was updated and re-fetched successfully. AUTH-T001–T160 and AUTH-R01–R60 remain proposed scenarios, not executed tests.

**Last completed action:** F0.1.7 — Audit, Idempotency, Outbox/Inbox & Reliable Event Processing Design was formally approved and closed by the owner on 2026-12-20. F17-D01–D30 are approved and locked without amendment. Consolidated design audit §25.1 PASSED with zero open Critical, High, Medium or Low findings; F17-A01–A07 remediations are closed. F17-T001–T077 are documented design scenarios only and have not been implemented or executed. Closure evidence: `AUDIT_IDEMPOTENCY_OUTBOX_INBOX_RELIABLE_EVENT_PROCESSING_DESIGN.md` §§25–26 and the approved decision register. Final document commit `9e97411a987ae1640ef7136aececc379e2aed20a`; verified document blob SHA `32e19807cdad8a7d8310cf6f3fc7cac2f62e9061`.

**Next action:** Begin F0.1.8 — Platform Support/Admin Access & Operational Security Workflows design-only inventory and consolidated design. Use F0.1.1–F0.1.7 as binding inputs, especially CORE-11, F0.1.4 privileged security-event semantics, F0.1.5 authorization boundaries and F0.1.7 audited inspection/replay controls. Inspect existing repository documentation before drafting to avoid duplication. No implementation is authorized. The project-wide implementation gate remains closed: no code, SQL/DDL, migrations, APIs, services, UI, provider setup, test execution, deployment, merge or branch promotion.

**Current design branch:** `design/f0-1-7-audit-idempotency-event-processing`.

**Next chat should begin with F0.1.8 scope inventory and dependency review, using the approved F0.1.1–F0.1.7 documents as binding inputs.**
