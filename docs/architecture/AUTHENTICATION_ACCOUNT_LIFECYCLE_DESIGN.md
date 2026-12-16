# F0.1.4 — Authentication & Account Lifecycle Design

**Project:** Cafe Billing + Customer Growth Platform  
**Checkpoint:** F0.1.4  
**Status:** DRAFT — INVENTORY AUDIT COMPLETE — OWNER SCOPE REVIEW REQUIRED — IMPLEMENTATION NOT AUTHORIZED  
**Version:** 0.1  
**Design branch:** `design/f0-1-4-auth-account-lifecycle`  
**Baseline commit:** `f1143fe83d585841f4871a8b467e501653b9948c`  
**Created:** 2026-12-16

---

## 1. Purpose

Define the platform-wide identity authentication and global account lifecycle for the global `accounts_user` principal established in F0.1.3.

This checkpoint must produce an owner-approved, secure and testable design for:
- account registration and initial identity verification;
- authentication identifiers and credential lifecycle;
- login, logout and authenticated session lifecycle;
- email/phone OTP challenge lifecycle and abuse controls;
- password reset and account recovery;
- verified identifier changes and account contact maintenance;
- account activation, suspension, deactivation and reactivation boundaries;
- session/device visibility and revocation;
- security events, audit requirements and operational failure behavior.

This document is currently an inventory and scope proposal. It does not silently decide authentication methods or credential policies. Each decision requiring product/security trade-offs must be proposed, reviewed and explicitly approved by the owner before the design is marked complete.

## 2. Authorization boundary

This is a design-only checkpoint. It does not authorize:
- Django authentication implementation or custom User manager/model code;
- serializers, views, APIs, services, middleware or UI;
- password hashing configuration in runtime code;
- OTP delivery/provider integration;
- session/token issuance or revocation code;
- SQL, DDL, migrations, triggers or database changes;
- production secrets, email/SMS/WhatsApp credentials or provider setup;
- RLS activation, deployment, or merging into `main`.

Tests and scenarios in this document are design requirements until actually implemented and executed in a separately authorized implementation phase.

## 3. Repository inventory audit

**Audited ref:** `design/f0-1-3-core-database-schema`  
**Audited baseline commit:** `f1143fe83d585841f4871a8b467e501653b9948c`

### 3.1 Repository findings

The recursive repository tree at the audited commit contains 13 entries:
- `README.md`;
- `backend/.env.example`;
- `backend/requirements.txt`;
- `docs/BLUEPRINT.md`;
- `docs/MARKET_TRUTH.md`;
- F0.1.1, F0.1.2 and F0.1.3 architecture documents;
- `docs/architecture/PROJECT_DESIGN_MASTER_INDEX.md`;
- root/backend/docs directory entries.

No authentication application source, credential/session/OTP model, auth API, account recovery implementation, auth test suite or auth-specific design document exists in this audited tree. The backend dependency file lists Django, Django REST Framework, psycopg and python-dotenv only. The environment example contains Django and database settings plus WhatsApp placeholders; it contains no authentication-provider credentials or auth-specific configuration. This is an inventory observation, not a recommendation to add any particular dependency or provider.

### 3.2 Existing relevant documents

| Source | Existing contract relevant to F0.1.4 |
|---|---|
| `docs/architecture/CORE_DATABASE_SCHEMA_DESIGN.md` | Global `accounts_user`; nullable email and phone; at least one verified identifier required before authenticated use; globally unique canonical email and E.164 phone; unverified values reserve identifiers; no plaintext password/OTP/recovery token/provider secrets in profile fields; User `is_active`; memberships and business access remain separate. |
| `docs/architecture/DATABASE_ARCHITECTURE_DESIGN.md` | User is global; exact authentication identifier, verification and recovery policy deferred to authentication checkpoint; membership and role are separate from global identity. |
| `docs/architecture/MULTI_TENANT_SECURITY_ISOLATION_SCALABILITY.md` | Authenticate first, resolve requested Business, validate active membership, authorize operation, create request-scoped tenant context; client-supplied Business ID is never tenant authority; token/session context cannot replace current membership validation. |
| `docs/BLUEPRINT.md` | Versioned API boundary includes `/api/v1/auth/`; authenticated APIs, role-based and object-level authorization, tenant isolation and secure secrets are required. |
| `docs/architecture/PROJECT_DESIGN_MASTER_INDEX.md` | F0.1.4 is the next proposed design checkpoint; project-wide implementation gate remains closed until all module designs are approved. |

### 3.3 Locked F0.1.3 constraints — must not be weakened

1. `accounts_user` is a global identity and has no `business_id`.
2. User fields include `display_name`, nullable `email`, nullable `phone_e164`, `is_active`, `created_at`, `updated_at`.
3. At least one of email or phone must be verified before the account is eligible for authenticated use.
4. Non-NULL email and phone are globally unique. Email is canonical trimmed/case-folded; phone is normalized E.164. Database unique indexes are the final concurrency-safe uniqueness authority.
5. Unverified identifiers also reserve their values; inactive accounts retain identifiers.
6. An identifier change must use a pending candidate and successful verification before atomically claiming the new identifier; the existing identifier remains in place if verification/conflict fails.
7. WhatsApp contact number is not automatically the same as verified login phone.
8. Passwords, OTPs, recovery tokens and provider secrets must not be stored in ordinary User profile fields.
9. Global authentication alone grants no Business access.
10. BusinessMembership, Business and User activity must be checked for tenant operations. Membership suspension/revocation must not be bypassed by stale role claims or long-lived session/token state.
11. A user may have multiple BusinessMembership rows, with distinct business-specific roles.
12. Preserve account and membership history; account deactivation must not delete memberships or business data.

Any proposal that appears to conflict with these contracts must be raised as an explicit architecture change request, not quietly folded into F0.1.4.

## 4. Proposed F0.1.4 scope

### 4.1 In scope

**A. Authentication identity policy**
- Supported login identifiers and identifier selection rules.
- Canonicalization and matching behavior.
- Verification requirement and behavior when one or both identifiers exist.
- Login identifier discovery and account-enumeration protections.

**B. Registration and initial verification**
- Signup eligibility and required profile fields.
- Initial credential establishment.
- Email and/or phone verification challenge.
- Pending/unverified account behavior.
- Duplicate identifier and concurrent signup behavior.
- Expired, invalid, replayed and superseded verification challenges.

**C. Credential lifecycle**
- Password creation, change and reset policy if password authentication is selected.
- Password storage/hash algorithm policy and upgrade strategy.
- Password policy, compromised-password considerations and rate limiting.
- Credential change notifications and active-session consequences.

**D. Authentication and session lifecycle**
- Login flow and authentication factor sequence.
- Session/token model and access/refresh lifetimes if token-based.
- Logout, logout-all and session revocation.
- Concurrent sessions, session inventory and device metadata.
- Session expiry, rotation, replay, theft and revocation behavior.
- Business switching and context isolation.

**E. OTP/challenge lifecycle**
- Purpose-specific challenge types (verification, login step-up, recovery, identifier change).
- Delivery channel eligibility and fallback.
- Challenge generation, entropy, storage, expiry, attempt count, resend cooldown and invalidation.
- Replay prevention, brute-force resistance, abuse throttling and delivery failure behavior.
- Challenge binding to user, purpose, destination and initiating flow.

**F. Account lifecycle**
- Meaning of `User.is_active` and who may change it.
- Account suspension/deactivation/reactivation and resulting login/session behavior.
- User-initiated closure/deletion request boundary versus legal/retention obligations.
- Lost-access, compromised-account and recovery flows.
- Identifier changes and contact verification.
- Account state consistency with BusinessMembership and last-active-Owner invariants.

**G. Security, audit and operations**
- Authentication/security event catalogue.
- Actor, timestamp, request/correlation, IP/device and outcome metadata requirements, with data minimization.
- Secret handling and rotation boundaries.
- Rate limits, lockout/risk controls, anti-enumeration and abuse response.
- Monitoring, alerts, recovery, provider outage and support procedures.

### 4.2 Out of scope / owned by other checkpoints

- BusinessMembership invitation, acceptance token, expiry and invitation delivery workflow: F0.1.6 (proposed).
- Detailed role-to-permission mapping and action-level RBAC: F0.1.5 (proposed).
- Business/Outlet authorization matrix and domain object permissions: F0.1.5 and domain checkpoints.
- Detailed audit event storage schema, transactional outbox/inbox and idempotency infrastructure: F0.1.7 (proposed); F0.1.4 must specify required auth event contracts and depend on the shared design.
- Platform support/impersonation workflow: dedicated platform operations design; CORE-11 boundary remains binding.
- Registered offline POS device credential lifecycle and sync authentication: offline/device design checkpoint; F0.1.4 must define the boundary with human-user authentication.
- Customer identity, customer phone matching, customer consent and WhatsApp marketing identity: customer/consent checkpoint. A customer phone number is not a login identity by implication.
- Full API endpoint implementation, frontend screens and provider-specific integration code.

## 5. Required design outputs

F0.1.4 cannot be closed until it contains:
1. Approved authentication architecture and trust boundaries.
2. Account registration and verification state machine.
3. Login/authentication state machine, including all selected factors.
4. Credential lifecycle and password/secret storage policy where applicable.
5. OTP/challenge data contract and complete lifecycle rules.
6. Session/token architecture, rotation, expiry and revocation rules.
7. Account state machine and effects on memberships, sessions and data.
8. Identifier-change and account-recovery state machines.
9. Abuse prevention, rate limiting, enumeration and threat model.
10. Security event/audit contract and integration with F0.1.7.
11. API contract inventory for the `/api/v1/auth/` boundary, including request/response semantics and error behavior (design only).
12. Tenant-context integration contract: authentication proves global identity only; active membership and permissions are revalidated for each tenant operation.
13. Concurrency, atomicity, retry and failure-mode rules.
14. Cohesive security regression scenario matrix, including negative, abuse, replay, concurrency and cross-tenant cases.
15. Dependency and integration review, consolidated audit, remediation and explicit owner approval.

## 6. Initial architecture boundaries

These are inherited constraints, not final decisions about the authentication mechanism:

- Global User is the principal; no per-Business duplicate login accounts.
- Authentication and authorization are distinct. A valid login does not imply a BusinessMembership or permission.
- The server resolves the authenticated User; it does not accept a client-supplied user identity as proof.
- Business context is separately selected and validated against current active membership and Business state.
- Role, outlet scope and permission claims must not become stale authorization authority.
- Verification challenges, credentials, session secrets and recovery secrets must never be stored in plaintext.
- Authentication flows must be resilient to duplicate/concurrent requests and external delivery retries.
- Account recovery must not allow a weaker channel to bypass the stronger credential/verification policy.
- Authentication must not treat a WhatsApp contact destination as verified login identity without the explicit verification policy.
- No provider-specific dependency is selected by this inventory draft.

## 7. Owner decisions required — not yet approved

The following decisions need explicit proposals and owner approval. Alternatives below are prompts for analysis, not recommendations or defaults.

| ID | Decision area | Questions that design must resolve |
|---|---|---|
| AUTH-01 | Login identifiers | Email only, phone only, either verified email/phone, or another explicit combination? How is account lookup ambiguity prevented? |
| AUTH-02 | Primary authentication factor | Password-based, passkey-first, passwordless OTP, or staged/hybrid? What is the MVP baseline? |
| AUTH-03 | Signup verification | Verify email, phone, either one, or both? How does this satisfy CORE-01's at-least-one-verified rule? |
| AUTH-04 | Login step-up | Is OTP required on every login, on new/untrusted devices, based on risk, or not in MVP? Which channel(s) are permitted? |
| AUTH-05 | OTP delivery | Email, SMS, WhatsApp, or provider abstraction with selected initial channel? What are fallback and outage rules? |
| AUTH-06 | OTP security policy | Entropy/length, lifetime, attempt cap, resend cooldown, per-user/destination/IP throttles, replay and invalidation policy. |
| AUTH-07 | Password policy | Minimum length, breached-password screening, rate limiting, reset/change requirements and hash algorithm/parameters. |
| AUTH-08 | Session model | Server-side opaque sessions, JWT access/refresh, or another model? How are rotation, revocation and current-session inventory handled? |
| AUTH-09 | Session lifetime | Access/session idle and absolute lifetime, refresh lifetime, remembered-device policy and logout-all semantics. |
| AUTH-10 | Account lifecycle | Which states are needed beyond `is_active`? Who can suspend/reactivate, and what happens to active sessions and memberships? |
| AUTH-11 | Recovery | What proof is required for password/account recovery? What happens if the user loses access to all verified identifiers? |
| AUTH-12 | Identifier changes | Verification sequence, pending identifier storage, notification to old destination, race handling and session consequences. |
| AUTH-13 | MFA / passkeys / OAuth | Which, if any, are in MVP versus explicitly deferred? If OAuth is considered, how are provider identities linked to the same global User? |
| AUTH-14 | Abuse controls | Account enumeration, credential stuffing, brute force, suspicious activity, CAPTCHA/risk escalation and lockout denial-of-service trade-offs. |
| AUTH-15 | Security notifications | Which events notify the user, which channels are trusted, and how are notification failures handled? |
| AUTH-16 | Audit and retention | Which auth events are mandatory, what data is minimized, and what retention policy must be proposed with F0.1.7? |
| AUTH-17 | Device/session visibility | What device/session metadata is stored, shown to the user, and revocable? How does this relate to offline POS registered devices? |
| AUTH-18 | Account closure/deletion | Distinguish deactivate, suspend, close and legally required erasure; define effects on business ownership, memberships and financial records. |

## 8. Initial risk and threat inventory

The full threat model must assess at least:
- credential stuffing, password spraying and brute-force attempts;
- OTP guessing, replay, interception, SIM swap, email compromise and resend abuse;
- account enumeration through signup, login, reset and verification responses;
- duplicate/concurrent identifier claims and race conditions;
- session theft, refresh-token replay, fixation, leakage and incomplete logout;
- stale access after User deactivation, membership suspension/revocation or Business closure;
- recovery-channel takeover and insecure fallback;
- cross-user identifier reassignment or account-linking mistakes;
- insecure device remembrance and shared-device exposure;
- provider outage, delayed/duplicate delivery and callback forgery;
- secrets in logs, URLs, analytics, exception traces or source control;
- support/admin access bypassing normal authentication boundaries.

For each threat, final design must record assets, attacker capability, preconditions, prevention, detection, response, recovery and test coverage.

## 9. Initial acceptance criteria

F0.1.4 may be marked design-approved only when:
- every AUTH-01–AUTH-18 decision is approved or explicitly deferred with owner acceptance and a named future checkpoint;
- the selected flows satisfy all F0.1.3 global identity, uniqueness, verification and immutability rules;
- registration, verification, login, logout, recovery, identifier change and account lifecycle state machines are complete;
- session/token trust, expiry, rotation and revocation behavior is unambiguous;
- tenant membership and permission checks remain independent of global authentication;
- account and membership lifecycle invariants are consistent, including last-active-Owner protection;
- OTP and credential secret storage, expiry, replay prevention, throttling and concurrency behavior are specified;
- anti-enumeration and account-takeover protections are documented;
- auth audit event contracts and F0.1.7 dependencies are explicit;
- provider and device boundaries are explicit;
- API request/response and error contracts are documented without implementation;
- security regression scenarios cover happy paths, negative paths, abuse, replay, race conditions and revocation;
- consolidated design audit findings are resolved or explicitly owner-accepted;
- final document and master index are updated and verified in GitHub;
- explicit owner approval is recorded.

No implementation is part of these acceptance criteria.

## 10. Current status and next action

**Current status:** Inventory audit completed; scope and owner-decision register drafted. No authentication mechanism, credential policy, OTP provider, session strategy or MFA/OAuth choice has been approved in F0.1.4.

**Next action:** Review and approve/amend the proposed F0.1.4 scope and decision areas. After scope approval, prepare consolidated design recommendations for AUTH-01–AUTH-18 with trade-offs, security consequences, dependencies and a proposed regression matrix. Do not implement.

**Implementation authorization:** NOT GRANTED.
