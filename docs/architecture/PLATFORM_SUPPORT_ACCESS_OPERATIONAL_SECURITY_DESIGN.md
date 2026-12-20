# F0.1.8 — Platform Support Access, Privileged Operations & Operational Security Workflows

**Project:** Billing WhatsApp — Cafe Billing + Customer Growth Platform  
**Document ID:** F0.1.8  
**Status:** DESIGN DRAFT — OWNER DECISIONS PENDING — IMPLEMENTATION NOT AUTHORIZED  
**Version:** 0.1  
**Date:** 2026-12-20  
**Target branch:** `design/f0-1-8-platform-support-security`  
**Binding baselines:** F0.1.1–F0.1.7, Product Blueprint v1.0, Market Truth v1.0

> This document is design-only. It does not authorize application code, schema/DDL, migrations, APIs, services, UI, provider setup, executable tests, deployment, merge or branch promotion. All D01–D20 entries are proposals until explicitly approved by the owner. No privileged platform access is available merely because this document exists.

---

## 1. Purpose

Define a secure, attributable and narrowly bounded operating model for platform staff who need to support tenant businesses, investigate incidents, inspect audit/event records, perform exceptional operational actions or assist with account/ownership recovery.

The design must allow legitimate support without creating a hidden superuser path, impersonation shortcut, tenant-membership bypass or unaudited route into Business data.

### 1.1 Goals

1. Establish a platform-staff identity and authorization boundary separate from tenant User, BusinessMembership and tenant RBAC.
2. Define request, approval, grant, activation, expiry, revocation and review lifecycles for support access.
3. Define exact Business, Outlet, resource, action and data-class scope.
4. Make ordinary support read-only and minimize exposure of customer, financial, authentication and integration secrets.
5. Define controlled elevated actions, replay/inspection approvals and break-glass access.
6. Define exceptional account and sole-Owner recovery without weakening F0.1.3/F0.1.4/F0.1.5/F0.1.6 invariants.
7. Ensure every privileged attempt and data access is attributable, append-audited and correlated to a case/incident.
8. Define monitoring, revocation, abuse response, evidence handling, retention dependencies and operational runbooks.

### 1.2 Non-goals

- Replacing tenant Owner/Admin/Manager/Cashier/Viewer permissions.
- Creating a sixth tenant role or adding platform staff to BusinessMembership.
- General-purpose tenant impersonation or shared operator accounts.
- Unrestricted database, shell, cloud-console or production-secret access.
- Routine direct database edits or manual mutation of tenant records.
- Changing authentication methods, session policy or email OTP policy from F0.1.4.
- Replacing F0.1.7 audit/outbox/inbox/idempotency mechanics.
- Defining common HTTP transport, cookies, CSRF/CORS or error envelopes owned by F0.2.
- Legal conclusions or numeric audit-retention periods.

---

## 2. Repository inventory and dependency review

### 2.1 Baseline inspected

The inventory was performed against branch `design/f0-1-7-audit-idempotency-event-processing`, head commit `0033c068b583aa3d8058feec97436ec19e73e342`.

Repository root contains:
- `README.md`
- `.gitignore`
- `backend/`
- `docs/`

The backend tree currently contains only:
- `backend/.env.example`
- `backend/requirements.txt`

No platform-support application, staff identity implementation, support grant model, admin console, impersonation middleware, break-glass implementation, privileged-operation API or executable test suite was present in the inspected backend tree. This is an inventory observation, not a recommendation to create any of these before project-wide authorization.

The documentation tree contains the locked Blueprint and Market Truth, the F0.1.1–F0.1.7 foundation designs and the Project Design Master Index. No existing standalone F0.1.8 design document was found in the inspected architecture directory.

### 2.2 Binding contracts

| Source | Binding requirement for F0.1.8 |
|---|---|
| F0.1.1 | Business is tenant root; tenant context is server-derived; support access is separate from membership; no implicit bypass; support scope is explicit, time-bound, purpose-bound and audited. |
| F0.1.2 | Shared Neon PostgreSQL/shared schema; UUID identity; UTC timestamps; short transactions; runtime DB role is not a migration/admin role; RLS remains defense in depth. |
| F0.1.3 CORE-10 | Every active Business has at least one active Owner; last-Owner invariant and atomic ownership transfer remain binding. |
| F0.1.3 CORE-11 | Platform staff access is separate from tenant membership; explicit, purpose-bound, time-bounded and audited; no implicit tenant bypass. |
| F0.1.4 | Global User authentication uses authoritative opaque server-side sessions; security holds independently block access; immediate revocation after committed security/lifecycle events; email-only MVP step-up; all-channel-loss recovery requires separately approved high-assurance support recovery. |
| F0.1.5 | Tenant authorization remains exact-permission, Business/Outlet-scoped and fail-closed; protected approvals are maker-checker; support access remains outside tenant RBAC. |
| F0.1.6 | Membership and ownership transfer rules remain binding; no support bypass for sole-Owner recovery; exceptional recovery is assigned to F0.1.8. |
| F0.1.7 | Audit is append-oriented; audit access itself is audited; replay is permissioned, reasoned, tenant-scoped and may require domain-owner approval; no routine manual DB edits; support events are separate from tenant membership. |
| F0.2 | Owns shared API transport, request/correlation propagation, error envelope, cookies, CSRF/CORS and common middleware conventions. |

### 2.3 Scope ownership rule

F0.1.8 defines who may request, approve and use privileged platform access and the business/security semantics of that access. It does not implement F0.1.7 durable audit storage or F0.2 transport. Domain-owned operations remain subject to the domain's own invariants and approval contracts.

---

## 3. Security principles

1. **Separate principal:** platform staff are not tenant Users by virtue of employment/support work and never receive synthetic BusinessMembership rows.
2. **No invisible impersonation:** a support action is always executed and recorded as the actual platform staff principal, with a separately recorded target Business/resource context.
3. **No standing tenant access:** platform staff have no default access to tenant records. Every access requires an active, scoped grant or a valid break-glass authorization.
4. **Least privilege:** default to metadata-only/read-only; grant only the minimum resources, fields, actions and time needed.
5. **Purpose limitation:** every grant has a controlled purpose category, human-readable justification and support case/incident reference.
6. **Two-person control:** requester and approver are distinct for standard elevated grants and protected operations.
7. **Short-lived authority:** grants expire automatically and are revocable immediately; expiry is enforced on every privileged request.
8. **Tenant boundaries remain authoritative:** Business/Outlet ownership and object-level domain checks still run; a support grant is an additional gate, never a replacement for tenant scoping.
9. **Fail closed:** missing, expired, ambiguous, stale, unverifiable or unavailable authorization/audit dependencies deny access or mutation.
10. **Evidence before convenience:** no direct DB edits, raw secret disclosure or untracked manual recovery to resolve a support ticket.
11. **No privilege inheritance:** a platform role, incident role or break-glass grant does not inherit tenant Owner permissions.
12. **Separation of duties:** access administration, grant approval, sensitive data inspection and audit review are separated where practicable.

---

## 4. Platform identity and staff access model

### 4.1 PlatformStaff principal

Proposed logical principal: `PlatformStaff`, globally scoped to the SaaS platform and distinct from `accounts_user` and `BusinessMembership`.

Minimum identity attributes:
- immutable staff principal UUID;
- staff status (INVITED, ACTIVE, SUSPENDED, REVOKED);
- verified corporate identity reference;
- assigned platform role(s);
- authentication/session reference owned by the platform identity system;
- created/activated/suspended/revoked timestamps and actor references;
- required training/eligibility state where policy requires it.

A staff member's tenant customer account, if any, is not linked as an authorization shortcut. Staff must not use a tenant account to conduct support operations.

### 4.2 Proposed platform roles

These are platform-only roles and do not extend the five tenant roles.

| Platform role | Intended capability | Explicit limitation |
|---|---|---|
| SUPPORT_AGENT | Request standard, scoped support grants; inspect permitted metadata after approval; communicate with customer | Cannot approve own request, grant own access, alter tenant data or perform break-glass alone |
| SUPPORT_LEAD | Approve eligible standard support grants; supervise cases and review support activity | Cannot approve own request or grant unrestricted access |
| SECURITY_RESPONDER | Respond to security incidents; request incident-scoped investigation access | Cannot silently clear holds or alter tenant ownership |
| PLATFORM_SECURITY_ADMIN | Manage platform staff security policy, suspend staff and review privileged access | Does not receive automatic tenant-data access |
| AUDIT_REVIEWER | Read privileged-access audit evidence and conduct independent reviews | No tenant-content access solely by virtue of audit role |
| PLATFORM_BREAK_GLASS_AUTHORITY | Participate in emergency authorization and retrospective review | Not a permanent superuser; every activation is separately scoped and expires |

Role combinations must be reviewed for conflicts. A single person must not approve their own request, perform a protected action they requested, and certify its retrospective review.

### 4.3 Staff authentication and assurance

- Platform staff authentication is separate from tenant authentication sessions.
- Require individually attributable accounts; prohibit shared staff credentials.
- Require phishing-resistant MFA for privileged staff as a proposed production requirement; exact method/provider belongs to platform identity/security implementation planning after project-wide authorization.
- Require fresh reauthentication and action-bound step-up for grant approval, break-glass activation, staff-role changes, access-policy changes and high-impact operations.
- Staff session expiry, revocation, risk controls and key handling must be independently defined and validated.
- A tenant email OTP or tenant session must never be accepted as proof of platform staff identity.
- Staff suspension/revocation immediately invalidates active platform sessions and all grants attributable to that staff principal.

---

## 5. Support access request and grant lifecycle

### 5.1 Request envelope

Every standard request must identify:
- requesting PlatformStaff principal;
- target Business UUID;
- optional target Outlet UUID(s);
- case/ticket or incident reference;
- purpose category and detailed justification;
- requested resource families and field/data classifications;
- requested actions (view, export, execute approved operation);
- requested start and expiry;
- customer-consent evidence where the approved policy requires it;
- risk level and approval route;
- correlation/reference IDs.

Client-supplied Business/Outlet IDs are selectors only. The service must resolve and validate the target against authoritative records; identifiers never prove entitlement.

### 5.2 Proposed lifecycle

`DRAFT → SUBMITTED → PENDING_APPROVAL → APPROVED → ACTIVE → EXPIRED`

Alternative terminal/revocation transitions:
- SUBMITTED/PENDING_APPROVAL → REJECTED or CANCELLED
- APPROVED/ACTIVE → REVOKED
- ACTIVE → SUSPENDED_PENDING_REVIEW where a security signal requires immediate deny
- SUSPENDED_PENDING_REVIEW → REVOKED or ACTIVE only after authorized review

Approval is not activation if required customer consent, risk checks or activation conditions remain unmet. Expiry is absolute and must not be extended by activity. An extension is a new request and approval, not a silent renewal.

### 5.3 Grant constraints

A grant is bound to:
- one staff principal;
- one Business;
- zero or more explicitly listed same-Business Outlets, or a documented Business-level scope;
- one case/incident;
- a finite purpose;
- a resource/field allowlist;
- an action allowlist;
- a start time and absolute expiry;
- approver(s) and approval evidence;
- customer-consent state where required;
- a policy/version snapshot.

No wildcard “all tenants”, “all businesses”, “all customers” or unrestricted platform-wide tenant-content grant is permitted for routine support.

### 5.4 Access evaluation

Each privileged request must validate, in order:
1. platform staff principal is active and authenticated;
2. staff session is valid and has required assurance;
3. support grant exists, is approved, active and unexpired;
4. request purpose/case matches the grant;
5. target Business and Outlet match the grant;
6. requested resource, field classification and action are allowed;
7. relevant tenant/domain lifecycle and integrity gates pass;
8. no applicable security hold, legal restriction, incident freeze or revocation blocks the operation;
9. mandatory audit intent can be durably recorded as required by F0.1.7.

A failure at any step denies the operation without revealing unrelated tenant existence or data.

---

## 6. Customer consent and support visibility

### 6.1 Proposed standard

Standard support access should be customer-authorized before tenant-content inspection. The proposed default is approval by an active Business Owner through an authenticated, clearly scoped consent action. If the request concerns a Business/Owner account that cannot complete this flow, use the separately defined exceptional recovery or break-glass process; do not silently waive consent.

Customer consent must display:
- requesting support organization/team and named staff identity where feasible;
- Business and Outlet scope;
- exact support purpose;
- categories of data visible;
- permitted actions;
- expiry;
- ability to deny or revoke;
- a durable reference to the case.

Consent to support access does not grant authority to change tenant data, approve financial actions or bypass tenant RBAC.

### 6.2 Data visibility tiers

| Tier | Example | Proposed default |
|---|---|---|
| S0 — Operational metadata | Business status, application version, queue/error codes, timestamps, opaque IDs | Standard support after approved grant |
| S1 — Business configuration | Outlet settings, non-secret configuration, product setup metadata | Explicit grant; read-only |
| S2 — Customer/transaction content | Customer profile fields, bills, order details, payment status | Owner consent + explicit field/resource allowlist |
| S3 — Highly sensitive/security data | Authentication/security events, privacy exports, detailed audit records, raw webhook payloads | Security/audit purpose, elevated approval, minimized view |
| S4 — Secrets/credentials | Passwords, OTPs, session tokens, API keys, payment credentials, webhook signing secrets | Never disclose through support UI or support grant |

Sensitive fields should be masked or omitted by default. Where a support task can be completed using status, counts, hashes, redacted samples or opaque references, raw content must not be exposed.

### 6.3 Export

Bulk export is not a normal support capability. If specifically justified, require a separate export authorization, narrow filters, explicit destination/recipient, expiry, encryption, download controls, watermark/provenance, and a durable audit record. Exports containing customer or financial content require elevated approval and customer/legal basis review. No export of S4 secrets is allowed.

---

## 7. Support actions and mutation boundaries

### 7.1 Read-only by default

A standard support grant authorizes no tenant mutation. Support staff may guide the customer to perform an action themselves or create a domain-owned request for approval.

### 7.2 Controlled operational actions

Any support-originated mutation must:
- map to an explicitly enumerated action code;
- have a domain owner and written invariant contract;
- include a case/incident and reason;
- pass the normal domain validation and tenant integrity rules;
- use a separate approval where the action is high impact;
- be executed by an attributable platform actor, not a fabricated tenant actor;
- append mandatory audit evidence and outbox intent atomically where F0.1.7 requires;
- use idempotency and reconciliation for retryable/externally consequential operations;
- never bypass maker-checker, financial or consent invariants.

Prohibited through generic support access:
- editing posted bills, payments, refunds, ledger facts or financial history;
- changing a tenant's Owner role or inventing a BusinessMembership;
- changing Business/Outlet tenant ownership;
- disabling audit, authorization, RLS or security controls;
- reading or revealing passwords, OTPs, tokens, signing keys or payment credentials;
- arbitrary SQL, shell access or direct production DB writes;
- changing customer consent or opting customers in;
- deleting or rewriting audit evidence.

A future domain checkpoint may define a specific support action. F0.1.8 cannot authorize an operation whose domain contract does not yet exist.

---

## 8. Privileged audit inspection and event replay

### 8.1 Audit inspection

- Platform staff have no automatic access to all audit records.
- A grant must state the Business, case, purpose, event/time range, categories and fields to inspect.
- Tenant audit access continues to require exact F0.1.5 permissions and Business/Outlet scope for tenant actors.
- Platform inspection is a separate authorization path governed by this document and must be separately logged.
- Audit evidence is append-only; support cannot edit/delete the evidence it is reviewing.
- Audit access itself generates an audit event. Prevent recursive unbounded audit generation by recording a bounded access envelope and relevant access details, as defined by F0.1.7 mechanics.
- Audit review must not reveal unrelated tenant existence or cross-Business events.

### 8.2 Replay

Support staff may request, but do not automatically receive, event replay authority.

Replay must retain F17-D22:
- permissioned, reasoned, tenant-scoped and audited;
- high-impact event classes require domain-owner approval;
- dry-run and bounded scope for bulk replay;
- reconciliation before replay where an external effect may already have occurred;
- preserve original event identity and immutable payload;
- never replay by direct DB edit or by rewriting event facts.

The domain owner remains responsible for deciding whether a specific event class is safe to replay. A platform support grant cannot substitute for that approval.

---

## 9. Break-glass access and emergency incident handling

### 9.1 Eligible conditions

Break-glass is reserved for a genuine, time-critical security, availability, data-integrity or safety incident where the standard approval path is unavailable or would materially worsen impact. Convenience, SLA pressure, customer impatience or ordinary troubleshooting are not sufficient.

### 9.2 Proposed activation controls

- Named incident commander and unique incident reference.
- Named individual staff principal; no shared or generic emergency account.
- Explicit target Business/resource/action scope.
- Written reason, threat/impact assessment and why standard approval is unavailable.
- Strong fresh staff reauthentication and step-up.
- Independent second-person approval whenever available.
- If a second approver is genuinely unavailable, one-person emergency activation may be proposed only for a narrowly enumerated emergency action set, with mandatory immediate alerting and retrospective independent review.
- Very short absolute expiry; no automatic renewal.
- Real-time security notification to designated platform responders and, where safe and appropriate, the affected Business Owner.
- Every read/action logged with incident/correlation references.
- Automatic revocation when incident condition ends, expiry is reached, staff session is revoked or security policy requires it.
- Retrospective review by an independent reviewer within a defined SLA; failure to review triggers escalation and staff access restriction.

### 9.3 Hard boundaries

Break-glass is not a general superuser mode. It does not:
- create a tenant membership or Owner;
- permit arbitrary SQL or unrestricted production shell access;
- reveal S4 secrets;
- waive domain invariants or mandatory audit;
- permit unbounded cross-tenant searches;
- authorize financial corrections without the relevant domain approval;
- authorize silent customer-data export;
- disable logging or conceal the acting staff principal.

If mandatory audit is unavailable, privileged mutation is denied. Whether any narrowly defined read-only emergency diagnostic may proceed under degraded audit conditions is an owner decision and must be resolved explicitly; the default proposal is fail closed.

---

## 10. Exceptional account and sole-Owner recovery

### 10.1 Problem boundary

F0.1.4 requires verified-email recovery for normal account recovery and explicitly defers all-channel-loss to high-assurance support recovery. F0.1.6 prohibits an implicit support bypass for sole-Owner recovery. F0.1.3 requires every active Business to retain an active Owner. This checkpoint must provide a controlled route without making support staff tenant Owners or weakening identity proof.

### 10.2 Recovery request

A recovery case must identify:
- affected global User and Business;
- whether the issue is lost email access, suspected account takeover, staff/owner unavailability, death/incapacity or another approved category;
- current membership and Business/Owner state;
- requester identity and relationship/authority claim;
- evidence sources and independent verification results;
- security holds, closure/legal restrictions and recent security events;
- proposed outcome and any affected active members;
- two-person review and appeal/escalation route.

Public responses must not disclose whether an account or Business exists.

### 10.3 Proposed recovery outcomes

1. **Verified original Owner account recovery:** restore access to the original User only after high-assurance independent verification; no support staff access to password or OTP; issue normal account recovery and fresh session through F0.1.4.
2. **Compromised account containment:** apply an authorized SecurityHold, revoke sessions/challenges as required, preserve evidence, notify verified destinations where safe, and use the normal identity recovery process.
3. **Owner temporarily unavailable:** preserve current membership and Owner state; support cannot demote, revoke or replace the Owner. Provide customer guidance and incident tracking.
4. **Sole Owner permanently unavailable or cannot be verified:** do not improvise a new Owner. Escalate for explicit legal/compliance and owner-approved succession policy. Until an approved route exists, deny ownership mutation and preserve Business data.
5. **Existing active member succession:** any exceptional route to an existing active same-Business member must be separately approved as a narrowly scoped ownership-recovery operation, require recipient acceptance and strong independent verification, preserve the last-Owner invariant atomically, and be reconciled with F0.1.5/F0.1.6. This proposal does not authorize support staff to create a new member or bypass target acceptance.

### 10.4 Prohibited recovery shortcuts

- Knowledge questions, invoice trivia or publicly discoverable information as sole proof.
- Social engineering based only on phone calls, email forwarding or a support agent's familiarity.
- Accepting an unverified phone/WhatsApp number as identity proof.
- Changing the verified email to a requester-supplied address without the approved verification and review process.
- Releasing a SecurityHold solely because a support ticket requests it.
- Promoting a requester to Owner or creating a replacement membership through an ordinary support grant.
- Deleting or altering historical ownership/audit evidence.

### 10.5 SecurityHold authority

F0.1.4 defines the SecurityHold as an independent authoritative restriction with ACTIVE, REVIEW_REQUIRED and RELEASED states and requires F0.1.8 to define privileged actors. F0.1.8 must specify which platform role may request, impose, review and release a hold; eligible reason categories; review deadline; notification; appeal; and atomic session/challenge revocation. No staff member may both impose and independently release the same hold without a documented exception and independent review.

---

## 11. Logical record inventory (design-level only)

No SQL, Django models, migrations or physical schema are authorized here. The following are proposed logical records to be reconciled with F0.1.2/F0.1.3/F0.1.7 before any implementation.

| Logical record | Purpose | Key integrity/security properties |
|---|---|---|
| PlatformStaff | Individual platform principal | Global UUID; separate from tenant User/Membership; lifecycle and immutable identity |
| PlatformRole / PlatformPermission | Platform-only capability catalogue | Centrally controlled; versioned; fail-closed; no tenant custom mapping |
| PlatformStaffRole | Staff-to-platform-role assignment | Attributed, time-bounded where applicable, audited; conflict-of-interest checks |
| SupportCase | Support/incident business context | Unique case reference; status; owner; classification; no tenant authorization by case ID |
| SupportAccessRequest | Request for scoped support access | Staff, Business, purpose, case, requested scope, reason, expiry, status |
| SupportAccessApproval | Independent approval evidence | Approver, decision, assurance, timestamp, policy version; requester cannot approve own request |
| SupportAccessGrant | Effective authorization envelope | One staff + one Business + finite scope/actions + start/expiry + revocation |
| SupportAccessEvent | Grant lifecycle and privileged access event references | Append-oriented semantics; durable F0.1.7 audit linkage |
| BreakGlassActivation | Emergency authority envelope | Incident-bound, named actor, reason, scope, approver/exception, short expiry, review status |
| PrivilegedOperationRequest | Request for a specific sensitive mutation | Domain action code, target/version, requester, approval and idempotency reference |
| RecoveryCase | Account/Owner recovery workflow | Identity evidence references, verification steps, reviewers, outcome, appeal and hold linkage |
| SecurityHoldReview | Hold review and disposition | Hold ID, reviewer, evidence, decision, release/continue reason, audit reference |
| AccessReview | Periodic/incident review of staff and grants | Reviewer, scope, findings, revocation/remediation evidence |

Every record must be classified as global/platform-owned or Business-owned. Tenant-owned records carry non-null Business ID and same-Business relationships. Platform-global records must not become a cross-tenant data access mechanism. Immutable audit facts remain in F0.1.7's audit record family rather than being rewritten in mutable support tables.

---

## 12. Event and audit contract

F0.1.7 owns durable storage and dispatch mechanics. F0.1.8 defines required semantic event types and payload minimization.

Proposed event catalogue:
- PLATFORM_STAFF_INVITED / ACTIVATED / SUSPENDED / REVOKED
- PLATFORM_ROLE_GRANTED / CHANGED / REVOKED
- SUPPORT_ACCESS_REQUESTED / APPROVED / REJECTED / ACTIVATED / EXPIRED / REVOKED
- SUPPORT_ACCESS_DENIED
- SUPPORT_DATA_VIEWED (bounded access envelope, resource category and count; avoid copying raw content)
- SUPPORT_EXPORT_REQUESTED / APPROVED / COMPLETED / DENIED
- PRIVILEGED_OPERATION_REQUESTED / APPROVED / REJECTED / EXECUTED / FAILED
- BREAK_GLASS_REQUESTED / ACTIVATED / USED / EXPIRED / REVOKED / REVIEWED
- SECURITY_HOLD_REQUESTED / IMPOSED / REVIEWED / RELEASED
- ACCOUNT_RECOVERY_REQUESTED / VERIFIED / REJECTED / COMPLETED
- OWNER_RECOVERY_REQUESTED / APPROVED / REJECTED / COMPLETED
- PRIVILEGED_ACCESS_REVIEWED / FINDING_RAISED / REMEDIATED

Required event attributes, subject to F0.1.7 envelope:
- actual PlatformStaff actor ID and platform role snapshot;
- target Business and Outlet IDs when applicable;
- support case/incident ID;
- purpose and justification reference;
- grant/request/approval IDs;
- action/resource category and result;
- event timestamp, correlation and causation references;
- assurance/approval reference (never OTP or token value);
- data classification and bounded access metadata;
- policy version and relevant expiry/revocation outcome.

Never place passwords, OTPs, access/refresh tokens, recovery links, API keys, signing secrets, payment credentials or raw sensitive customer content in audit/event payloads. Audit access, export and operator intervention are themselves audited. Failed/denied attempts must follow F0.1.7's separate post-rollback evidence semantics.

---

## 13. API/service contract boundaries (semantic only)

F0.1.8 identifies capability groups, not final routes or transport syntax. F0.2 owns endpoint conventions, authentication middleware, CSRF/CORS, request IDs and error envelopes.

Proposed capability groups:
1. Staff identity and role administration.
2. Support case creation and assignment.
3. Support access request, approval, consent, activation, inspection and revocation.
4. Privileged operation request, approval and execution dispatch.
5. Break-glass activation, use, alerting and retrospective review.
6. SecurityHold request, review, release and notification.
7. Account recovery and exceptional Owner recovery.
8. Privileged audit inspection and access-review reporting.

All service methods must receive an authenticated platform principal from a trusted server-side context. A client-supplied staff ID, role, Business ID, approval flag or case ID is never authority. All state transitions are validated against current authoritative state and use concurrency-safe/idempotent semantics.

---

## 14. Concurrency, revocation and failure handling

- Grant activation, approval, expiry and revocation must serialize on the grant/request authority so concurrent actions cannot produce two conflicting terminal states.
- Every privileged request rechecks active grant, expiry, staff status, session status, case status and policy version; a cached positive grant cannot outlive revocation or expiry.
- Staff suspension/revocation invalidates all active grants and sessions attributable to that staff principal.
- Business closure/suspension and Outlet closure/inactivation are revalidated before every access/action; Business/Outlet scope cannot be inferred from stale grant snapshots.
- Approval is bound to the exact request version, target, scope, action, expiry and policy version. Any material change invalidates prior approval.
- Duplicate commands use F0.1.7 scoped idempotency and return the original safe result; same key/different semantic payload conflicts.
- Mandatory audit failure blocks privileged mutations and access that requires durable access evidence.
- Unknown external outcomes are reconciled before retry; no blind repeat of a privileged side effect.
- Database/provider outage, missing approval, clock uncertainty, unavailable authorization dependency or inconsistent state fails closed.
- Revocation is immediately effective after commit; caches must not restore access.
- All time comparisons use authoritative UTC instants; expiry is absolute.

---

## 15. Monitoring, alerts and operational review

Monitor at minimum:
- support requests, approval/rejection rates and access duration;
- active grants by Business, staff, purpose and data tier;
- grant expiry and revocation latency;
- denied access, scope mismatch and repeated authorization failures;
- unusual access volume, cross-Business probing and bulk reads;
- sensitive data views and export attempts;
- break-glass activation, usage and review overdue;
- staff role changes, staff suspension and session revocation;
- SecurityHold imposition/release and recovery case outcomes;
- audit/outbox delivery lag and missing evidence;
- replay attempts, dead-letter intervention and repeated unknown outcomes.

Alerts must avoid high-cardinality PII labels and never include secrets. High-severity events notify the security/on-call function and create a durable incident reference. A support case closing does not erase audit evidence or automatically extend a grant.

---

## 16. Retention, privacy and evidence

- Numeric retention periods are not selected in this design; F0.1.7 and legal/compliance review own the decision.
- Support case attachments and identity evidence must be minimized, encrypted, access-restricted and retained only under an approved legal/business purpose.
- Prefer references to authoritative evidence over duplicate copies.
- Legal hold blocks eligible purge; hold placement/release and retention disposition are audited.
- Customer data seen during support must not be copied into ticket notes unless strictly necessary and approved.
- Audit/event payloads follow F0.1.7 redaction and classification.
- Access-review records and incident evidence must preserve chain of custody and provenance appropriate to their risk.
- Staff access to case evidence is itself permissioned and audited.

---

## 17. Threat and failure analysis

| Threat/failure | Required control |
|---|---|
| Staff account compromise | Strong staff MFA, short session, risk alerts, rapid staff suspension and grant revocation |
| Insider curiosity | No standing tenant access, purpose/case binding, field allowlists, access telemetry and independent review |
| Cross-tenant identifier probing | Business-scoped lookup, no existence disclosure, grant validation on every request |
| Fake approval/client-supplied approver | Server-derived actor, action-bound step-up, independent approval and immutable approval evidence |
| Stale grant/cache after revocation | Authoritative state check; fail closed; immediate invalidation |
| Scope creep during ticket | Version-bound approval; material change requires new request |
| Break-glass misuse | Eligibility criteria, incident commander, narrow scope, expiry, alerts and retrospective review |
| Support impersonation | Actual staff actor preserved; no tenant session/token substitution |
| Sensitive data leakage | Tiered field allowlists, masking, no S4 disclosure, export restrictions |
| Unauthorized replay | Domain-owner approval, reconciliation, F0.1.7 idempotency and audit |
| Sole-Owner social engineering | Independent evidence, two-person review, no knowledge-question shortcut, no improvised Owner promotion |
| Audit subsystem unavailable | Deny privileged mutations; no unlogged workaround |
| Staff departure/role change | Immediate staff/session/grant revocation and access review |
| Malicious support attachment | Isolated evidence handling, content validation and restricted access; no executable attachment execution |
| Clock/provider outage | Authoritative time and verification; uncertain expiry/identity means deny |

---

## 18. Proposed owner decision register

All entries below are proposals only. The owner must approve, amend or reject each decision before it becomes locked. No implementation is authorized by approving these design proposals.

| ID | Decision area | Proposed default | Owner status |
|---|---|---|---|
| F18-D01 | Platform principal | Separate PlatformStaff identity; never a tenant User/Membership authorization shortcut | PENDING |
| F18-D02 | Staff role catalogue | SUPPORT_AGENT, SUPPORT_LEAD, SECURITY_RESPONDER, PLATFORM_SECURITY_ADMIN, AUDIT_REVIEWER, PLATFORM_BREAK_GLASS_AUTHORITY; no automatic tenant-data access from role | PENDING |
| F18-D03 | Staff authentication | Individually attributable staff accounts; phishing-resistant MFA required for privileged staff; tenant OTP/session not accepted | PENDING |
| F18-D04 | Standard support access | No standing access; every session requires an explicit scoped grant tied to one Business and case | PENDING |
| F18-D05 | Customer consent | Active Business Owner approval required before standard tenant-content inspection; metadata-only support may use separately approved limited policy | PENDING |
| F18-D06 | Standard approval | Requester cannot approve own request; Support Lead or authorized independent approver required | PENDING |
| F18-D07 | Default grant | Read-only; one Business; explicit Outlet/resource/field/action scope; absolute expiry; no wildcard tenant scope | PENDING |
| F18-D08 | Grant maximum lifetime | 60 minutes for standard access; extension requires a new request and approval | PENDING |
| F18-D09 | Visibility tiers | S0/S1/S2/S3/S4 classification; S4 secrets never exposed; S2/S3 require elevated purpose/consent/approval | PENDING |
| F18-D10 | Support mutations | Prohibited by default; only explicitly enumerated domain-owned actions with separate approval and normal domain invariants | PENDING |
| F18-D11 | Privileged exports | Not a standard capability; separate approval, bounded scope, recipient/destination controls and audit; no S4 export | PENDING |
| F18-D12 | Audit inspection | Separate grant, exact Business/time/resource scope, purpose and access audit; no global audit browsing | PENDING |
| F18-D13 | Replay authority | Support may request only; domain owner approval for high-impact classes; reconciliation before potentially duplicative replay | PENDING |
| F18-D14 | Break-glass eligibility | Genuine time-critical security/availability/integrity incident only; named actor, incident, scope, reason and short expiry | PENDING |
| F18-D15 | Break-glass approval | Two-person approval where available; narrowly enumerated one-person emergency exception only with immediate alert and independent retrospective review | PENDING |
| F18-D16 | Degraded audit behavior | Fail closed for privileged mutation and sensitive access if mandatory audit cannot be durably recorded | PENDING |
| F18-D17 | SecurityHold authority | Security Responder may request/impose only defined holds; release requires independent authorized review and F0.1.4 state/session rules | PENDING |
| F18-D18 | All-channel account recovery | High-assurance evidence, two-person review, no knowledge-question or unverified phone/WhatsApp fallback; recovery through F0.1.4 account/session lifecycle | PENDING |
| F18-D19 | Sole-Owner recovery | No support-created Owner or membership; exceptional transfer only to an existing active same-Business member with target acceptance and explicit approved succession safeguards; otherwise preserve state and escalate | PENDING |
| F18-D20 | Retrospective review | Every break-glass event reviewed independently within 24 hours; overdue review alerts and restricts further emergency access | PENDING |

---

## 19. Proposed regression and acceptance catalogue

These are design scenarios only. They have not been implemented or executed.

### Staff identity and role boundary
- F18-T001: PlatformStaff is distinct from tenant User and BusinessMembership.
- F18-T002: Staff role does not create tenant Owner/Admin/Manager/Cashier/Viewer permission.
- F18-T003: Inactive/suspended/revoked staff cannot authenticate or use existing grants.
- F18-T004: Tenant session/OTP cannot authenticate a platform staff action.
- F18-T005: Client-supplied staff ID or role cannot alter the authenticated actor.
- F18-T006: Conflicting staff-role assignment is denied or escalated for independent review.

### Request, approval and grant
- F18-T007: Standard access requires a case, purpose, Business, scope, actions and expiry.
- F18-T008: Requester cannot approve own request.
- F18-T009: Approval bound to another request/version/Business/scope is rejected.
- F18-T010: Grant cannot be activated before required customer consent and approval.
- F18-T011: Standard grant cannot target multiple unrelated Businesses.
- F18-T012: Wildcard/all-tenant grant is rejected.
- F18-T013: Grant expires at its absolute expiry even if actively used.
- F18-T014: Extension requires a new request and approval.
- F18-T015: Revocation immediately denies the next privileged request.
- F18-T016: Staff suspension revokes sessions and active grants.
- F18-T017: Business/Outlet status is revalidated against authoritative state.
- F18-T018: Selected Outlet grant cannot read another Outlet or Business.
- F18-T019: Missing/ambiguous grant or unavailable authorization dependency fails closed.

### Data visibility and export
- F18-T020: S0 metadata access is limited to the approved case and Business.
- F18-T021: S2 content is masked/denied without required Owner consent and scope.
- F18-T022: S3 access requires elevated purpose and independent approval.
- F18-T023: S4 secrets are never returned in support responses, logs or exports.
- F18-T024: Support cannot browse all tenant audit records without explicit scoped grant.
- F18-T025: Audit inspection itself creates auditable evidence.
- F18-T026: Bulk export is denied through a standard read-only grant.
- F18-T027: Approved export enforces filters, recipient, expiry, encryption and audit.
- F18-T028: Case notes do not receive unnecessary raw customer or credential data.

### Mutations and replay
- F18-T029: Standard support grant cannot mutate tenant data.
- F18-T030: Unenumerated support action is denied.
- F18-T031: Support mutation cannot bypass domain validation or same-Business integrity.
- F18-T032: Support cannot change Owner, create membership or change tenant ownership through generic access.
- F18-T033: Financial correction cannot be performed without domain-owned approval.
- F18-T034: Support cannot modify/delete audit history.
- F18-T035: Replay requires permission, reason, tenant scope and audit.
- F18-T036: High-impact replay without domain-owner approval is denied.
- F18-T037: Replay reconciles unknown provider outcome before repeating an external effect.
- F18-T038: Duplicate privileged command is idempotent; same key/different payload conflicts.

### Break-glass and incident response
- F18-T039: Ordinary troubleshooting/SLA pressure does not qualify for break-glass.
- F18-T040: Break-glass requires named actor, incident, reason, target and action scope.
- F18-T041: Break-glass activation requires fresh staff assurance.
- F18-T042: Second-person approval is required when available.
- F18-T043: One-person emergency exception is limited to approved actions and immediately alerts responders.
- F18-T044: Break-glass expires automatically and cannot silently renew.
- F18-T045: Incident closure or revocation removes active emergency authority.
- F18-T046: Retrospective review is independent and due within approved SLA.
- F18-T047: Overdue review triggers escalation and restriction.
- F18-T048: Break-glass cannot reveal S4 secrets or enable arbitrary DB/shell access.
- F18-T049: Mandatory audit outage blocks privileged mutation.
- F18-T050: No emergency path hides the actual PlatformStaff actor.

### SecurityHold and account recovery
- F18-T051: SecurityHold blocks account/session access according to F0.1.4.
- F18-T052: Unauthorized staff cannot impose or release a hold.
- F18-T053: Hold release requires independent authorized review and reason.
- F18-T054: Hold changes revoke/invalidate sessions/challenges as required.
- F18-T055: All-channel loss does not fall back to unverified phone/WhatsApp or knowledge questions.
- F18-T056: Recovery evidence is independently reviewed and minimally retained.
- F18-T057: Support cannot reveal whether an arbitrary email/User exists.
- F18-T058: Original Owner recovery restores only the verified original identity.
- F18-T059: Support cannot create/promote a new Owner through a generic grant.
- F18-T060: Exceptional Owner transfer requires existing active same-Business member and target acceptance.
- F18-T061: Sole-Owner recovery cannot violate the active-Business last-Owner invariant.
- F18-T062: Ambiguous or insufficient evidence denies recovery and preserves current state.
- F18-T063: Recovery outcome, notifications and appeal route are recorded.

### Reliability, audit and privacy
- F18-T064: Privileged access event and mandatory audit intent follow F0.1.7 atomicity semantics.
- F18-T065: Failed/denied attempts follow separate post-rollback audit evidence semantics.
- F18-T066: Secrets and unnecessary PII are absent from events/logs/traces.
- F18-T067: Correlation/case references do not act as authorization credentials.
- F18-T068: Concurrent approve/revoke/expire transitions yield one authoritative result.
- F18-T069: Stale cache cannot restore expired/revoked authority.
- F18-T070: Unknown external outcome is reconciled before retry.
- F18-T071: Legal hold prevents eligible purge and is audited.
- F18-T072: Platform staff departure triggers access and grant revocation.
- F18-T073: Backup/restore does not silently resurrect revoked staff grants or sessions.
- F18-T074: Monitoring detects anomalous access volume and cross-tenant probing without PII labels.
- F18-T075: Access-review finding is tracked to remediation and closure evidence.

---

## 20. Cross-module consistency and unresolved dependencies

| Dependency | F0.1.8 obligation |
|---|---|
| F0.1.1 | Preserve tenant root and no implicit support bypass. |
| F0.1.2 | Keep platform/global records distinct from Business-owned records; no privileged DB role is implied. |
| F0.1.3 | Preserve CORE-10 last active Owner, immutable membership identity and same-Business integrity. |
| F0.1.4 | Use authoritative staff-vs-tenant identity boundary; SecurityHold and session revocation semantics remain binding; define support recovery actor authority only. |
| F0.1.5 | Platform authorization remains separate from tenant RBAC; tenant domain permissions/invariants remain mandatory for tenant actors and protected domain operations. |
| F0.1.6 | Preserve invitation/ownership transfer rules; no silent support bypass; define only exceptional recovery route. |
| F0.1.7 | Use append-oriented audit, durable event/outbox mechanics, scoped idempotency, audited replay and legal-hold semantics. |
| F0.2 | Defer transport, middleware, CSRF/CORS, cookie and error envelope details. |
| F0.3+ | Each domain owns its specific supportable actions, validation, approval and compensation behavior. |
| Compliance/legal | Decide lawful basis, customer consent exceptions, evidence retention, export rules, legal hold and succession evidence. |
| Platform operations/security | Define staff identity provider, MFA, on-call rotation, incident severity, alert routing and operational SLAs after project-wide authorization. |

### Explicit unresolved owner/legal questions

1. Whether S0/S1 operational metadata may be accessed under a limited platform support policy without a separate Owner consent click, and what exact metadata is permitted.
2. Whether standard content access always requires Owner consent, or whether a narrowly defined contractual support exception exists.
3. Which staff roles may impose SecurityHold, and whether any automated detector may do so pending human review.
4. Which emergency action classes, if any, may use one-person break-glass.
5. Whether degraded audit mode permits any read-only diagnostic access; default proposal is no for sensitive access.
6. Whether an existing active Admin may receive exceptional succession authority when the sole Owner is permanently unavailable, and what independent legal/business evidence and target acceptance are required.
7. Legal basis, customer notification exceptions, evidence handling and numeric retention periods.
8. Required staff MFA assurance standard and identity-provider selection.

These questions must be resolved before final owner decision approval; unresolved legal questions must remain explicit blockers rather than engineering assumptions.

---

## 21. Consolidated design audit checklist

Before F0.1.8 is submitted for formal closure, verify:
1. Platform identity is fully separate from tenant User/Membership and no synthetic tenant role is introduced.
2. Staff roles are least-privilege, non-conflicting and cannot imply tenant-data access.
3. Standard support access is purpose-bound, case-bound, Business/Outlet-scoped, resource/field/action-limited and time-bounded.
4. Customer consent and exceptions are explicit, not inferred.
5. Requester/approver separation and action-bound approval are complete.
6. Default read-only and data classification/masking rules are unambiguous.
7. Support mutations remain domain-owned and cannot bypass tenant/business/financial/consent invariants.
8. Audit inspection and replay are separately scoped, approved and audited.
9. Break-glass eligibility, approval exception, expiry, notification and retrospective review are deterministic.
10. SecurityHold authority and lifecycle align with F0.1.4.
11. All-channel recovery and sole-Owner recovery preserve F0.1.3/F0.1.5/F0.1.6.
12. Logical records, state machines, events, concurrency, revocation and failure modes are complete.
13. F0.1.7 atomicity, idempotency, retry, replay, redaction and retention contracts are respected.
14. F0.2 transport details are deferred without leaving security semantics ambiguous.
15. All proposed scenarios map to an approved rule or invariant.
16. Cross-document consistency is checked against F0.1.1–F0.1.7 and Blueprint/Market Truth.
17. A fresh post-remediation audit has no open Critical/High findings and all lower findings are resolved or owner-accepted.
18. The final GitHub document is fetched after each write and verified before closure is requested.
19. Regression scenarios are explicitly labeled documented/not executed unless actually run after project-wide authorization.
20. No implementation authorization is implied.

---

## 22. Current status and implementation gate

**F0.1.8 status:** Design draft created after repository inventory and dependency review. F18-D01–D20 are proposed and pending owner decisions. Consolidated design audit and formal closure are pending.

**Regression scenarios:** F18-T001–T075 are proposed design scenarios only. They have NOT been implemented or executed. No CI/test pass is claimed.

**Implementation authorization:** NOT AUTHORIZED. No Django models, SQL/DDL, migrations, APIs, services, middleware, staff console, provider setup, test execution, database changes, deployment, merge or branch promotion is authorized.

**Next action:** Owner reviews F18-D01–D20 and the explicit unresolved questions. After owner dispositions, update the design document, conduct the consolidated audit/remediation and cross-module consistency review, then request formal F0.1.8 closure. Do not update the Project Design Master Index until formal closure is approved.
