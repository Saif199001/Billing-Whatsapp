# F0.1.6 — Invitation, Membership Lifecycle & Ownership Transfer Design

**Project:** Billing WhatsApp — Cafe Billing + Customer Growth Platform  
**Checkpoint:** F0.1.6  
**Status:** OWNER DECISIONS APPROVED — CONSOLIDATED AUDIT PASSED — FORMAL CLOSURE APPROVAL PENDING — IMPLEMENTATION NOT AUTHORIZED  
**Version:** 0.3 (owner-approved design; audit passed)  
**Design branch:** `design/f0-1-6-invitation-membership-lifecycle`  
**Depends on:** F0.1.1 Multi-Tenant Security; F0.1.2 Database Architecture; F0.1.3 Core Database Schema; F0.1.4 Authentication & Account Lifecycle; F0.1.5 RBAC & Authorization  
**Target stack context:** Django + Django REST Framework, Neon PostgreSQL; provider-neutral email delivery  
**Document purpose:** Complete implementation-ready design for the F0.1.6 domain. Owner approved the default proposals F16-D01–D20 on 2026-12-20; consolidated audit and consistency remediations are recorded below.

> This is design-only. It does not authorize application code, Django models, SQL/DDL, migrations, database changes, APIs/services implementation, email-provider setup, UI, test execution, deployment, merge or branch promotion. Scenarios in this document are proposed design tests, not executed tests.

---

## 1. Purpose

Define the complete lifecycle for inviting a person into a Business, accepting or declining an invitation, creating or reusing a BusinessMembership, managing membership activation/suspension/revocation, and transferring Business ownership safely.

The design must preserve the global User identity model, tenant isolation, five-role RBAC policy, Outlet access semantics, last-active-Owner invariant, immutable membership identity, action-bound step-up and audit requirements already approved in F0.1.1–F0.1.5.

## 2. Scope

### 2.1 Included
1. Invitation creation, eligibility, delivery, resend, expiry, cancellation, acceptance and decline.
2. Invitation token generation, storage, verification, replay prevention and enumeration resistance.
3. Invitation recipient identity binding and existing/new User handling.
4. Duplicate invitations and membership uniqueness/race handling.
5. Role preassignment, role validation and Outlet access selection.
6. Membership activation, suspension, reactivation and revocation.
7. Membership actor authority, self-service boundaries and tenant context.
8. Business ownership transfer and continuity of the Owner invariant.
9. Transaction boundaries, concurrency, idempotency and failure recovery.
10. API contracts, event catalogue, notification semantics and audit requirements.
11. Security, privacy, abuse prevention, observability and operational controls.
12. Consolidated regression scenarios and cross-module contracts.

### 2.2 Explicitly excluded / deferred
- Password, signup, login, OTP, session and recovery implementation: F0.1.4.
- Permission catalogue and five-role permission matrix: F0.1.5.
- Durable audit/outbox/inbox/idempotency infrastructure and retention implementation: F0.1.7. This document defines required event semantics only.
- Platform support/admin access and exceptional support recovery: F0.1.8.
- Shared API transport, cookies, CSRF/CORS, common error envelope and API conventions: F0.2.
- Business creation, outlet creation and operational settings: F0.3.
- Custom roles, user-defined permission mappings, cross-business membership transfer and bulk enterprise provisioning.
- SMS, WhatsApp, voice, social login, public invitation links, anonymous acceptance and third-party identity federation.
- Implementation, deployment, provider selection or credentials.

## 3. Binding inherited decisions

The following are constraints, not new proposals:

### 3.1 Identity and tenant model
- User is global and has no `business_id`; one User may hold memberships in multiple Businesses.
- Business is the tenant root; Outlet is subordinate.
- BusinessMembership is unique per `(business_id, user_id)`; rejoin/reactivation reuses that same row.
- `BusinessMembership.business_id` and `user_id` are immutable after insertion.
- Membership must be usable only when User, Business and Membership are active and all other lifecycle/security gates pass.
- Client-supplied Business/Outlet IDs are selectors, never proof of authorization.
- Tenant-owned references must remain same-Business; no cross-tenant references.
- Historical business and financial records are preserved; no blanket cascade deletion.

### 3.2 Membership and role model
- Membership statuses: `invited`, `active`, `suspended`, `revoked`.
- `role_id` may be NULL for an invited membership; an active membership must have an active, valid role.
- Exactly one effective role per membership.
- Only centrally managed roles: Owner, Admin, Manager, Cashier, Viewer.
- No custom tenant roles or tenant-managed role-permission mappings.
- Outlet scope is `ALL_OUTLETS` or `SELECTED_OUTLETS`; SELECTED with zero grants means zero Outlet access.
- Every active Business must retain at least one active qualifying Owner.
- Owner role cannot be removed/deactivated in a way that violates the Owner invariant.
- Admin may invite/update/suspend/revoke eligible non-Owner memberships and assign only Admin/Manager/Cashier/Viewer. Admin cannot assign Owner, modify Owner membership or elevate self.
- Ownership transfer and protected role/scope changes are Owner-controlled and require fresh action-bound email OTP step-up.
- Authorization fails closed when current membership, catalogue or dependency state cannot be validated.

### 3.3 Authentication and assurance
- MVP authentication is verified email + password, with risk-based email OTP; no phone/SMS/WhatsApp login or OAuth.
- A recipient must prove control of the exact invitation email address before acceptance.
- An invitation token is not an authentication session and does not bypass login, account lifecycle, membership or RBAC.
- Sensitive actions use recent, single-use, user/session/action-bound step-up proof. A proof for another user, session, purpose, target or changed request version is invalid.
- Critical security notifications are asynchronous and must not contain secrets.
- F0.1.7 owns durable audit/outbox implementation.

## 4. Domain concepts and logical components

### 4.1 Logical components
- **Invitation coordinator:** creates and governs invitation lifecycle.
- **Invitation token authority:** generates, digests, validates, consumes and revokes invitation secrets.
- **Recipient identity resolver:** matches canonical invitation email to a global User without disclosing account existence.
- **Membership lifecycle coordinator:** performs allowed membership transitions and associated role/scope changes.
- **Ownership transfer coordinator:** performs protected ownership handover atomically.
- **Authorization policy boundary:** delegates actor permission checks to F0.1.5; never duplicates or weakens the matrix.
- **Notification adapter:** provider-neutral email delivery through the F0.1.7 outbox contract.
- **Audit/event publisher:** emits semantic events to the F0.1.7 durable pipeline.

These are logical responsibilities, not a mandate for one Django app per component.

### 4.2 Conceptual relationships

```text
Global User
   | 1
   | N
BusinessMembership N ---- 1 Business
   |                         |
   |                         | 1
   |                         | N
   |                       Outlet
   |
   +---- Role (global catalogue)
   |
   +---- OutletAccess grants (when SELECTED_OUTLETS)

Business
   |
   | 1
   | N
BusinessInvitation
   |
   +---- inviter membership (same Business)
   +---- optional accepted membership (same Business)
   +---- invitation token digest / lifecycle metadata
```

An invitation is a separate lifecycle record. It is not itself a BusinessMembership and does not grant access. Acceptance resolves to the one existing or newly created BusinessMembership allowed by CORE-03.

## 5. Invitation record — proposed logical schema

**Proposed logical entity:** `BusinessInvitation` (candidate table name; final naming is an implementation concern).

| Field | Type / shape | Required | Contract |
|---|---|---:|---|
| id | UUID | Yes | Server-generated invitation identity |
| business_id | UUID FK | Yes | Tenant root; immutable |
| recipient_email | canonical email | Yes | Exact normalized recipient identity; immutable for this invitation |
| recipient_display_email | optional text | No | Presentation-only value; never identity authority |
| role_id | UUID FK | No | Optional preassigned centrally managed role |
| outlet_access_mode | enum | Yes | ALL_OUTLETS or SELECTED_OUTLETS |
| invited_by_membership_id | UUID FK | Yes | Same-Business actor; immutable |
| status | enum | Yes | Lifecycle state below |
| token_digest | keyed digest | Conditional | Only active token digest; never raw token |
| token_key_version | version | Conditional | Digest-key rotation support |
| expires_at | UTC instant | Conditional | Server-generated absolute expiry |
| sent_at | UTC instant | No | Successful delivery acceptance timestamp, not proof of inbox delivery |
| accepted_at | UTC instant | No | Acceptance completion timestamp |
| declined_at | UTC instant | No | Decline timestamp |
| cancelled_at | UTC instant | No | Cancellation timestamp |
| expired_at | UTC instant | No | Expiry transition timestamp |
| revoked_at | UTC instant | No | Security/admin revocation timestamp |
| accepted_membership_id | UUID FK | No | Same-Business membership created/reused on acceptance |
| target_membership_id | UUID FK | No | Same-Business existing membership, when recipient already has an eligible global User |
| request_idempotency_key | scoped reference | No | Link to F0.1.7 idempotency record, not a secret |
| version | integer | Yes | Optimistic concurrency/version guard |
| created_at / updated_at | UTC instants | Yes | Server/DB generated |

### 5.1 Data integrity
- Invitation `business_id` is immutable.
- `invited_by_membership_id` must reference a membership in the same Business.
- `target_membership_id` and `accepted_membership_id`, when set, must reference memberships in the same Business and the exact recipient User; composite same-Business constraints are required.
- Role must reference an active centrally managed role at creation and acceptance; role is revalidated at acceptance.
- Recipient email is canonicalized using F0.1.3/F0.1.4 rules and is immutable for a given invitation. Changing recipient requires cancelling/replacing the invitation, not editing its identity.
- Token digest is never returned in API responses or logs. Raw token is only available to the delivery boundary at creation/resend and is never persisted.
- Invitation lifecycle history is append-only through F0.1.7 events; current-state fields are not a substitute for event history.
- Invitation rows are retained according to a future legally approved retention policy; do not hard-delete as ordinary cancellation/expiry behavior.

### 5.2 Invitation-to-membership creation rule (F16-D03 reconciliation)
- At invitation creation, the service may resolve an existing global User internally by canonical email, but the API must not disclose whether that User exists.
- If a User already exists and has the exact recipient email verified, create or reuse that BusinessMembership in `invited` state immediately and set `target_membership_id`. A preassigned role may be stored on the invited membership; a NULL role is permitted only while invited.
- If no global User exists, or the matching account has not yet verified that email, do not create a placeholder User or violate the global User FK. Keep `target_membership_id` NULL. After the recipient completes F0.1.4 signup/verification and authenticates, create the BusinessMembership and activate it atomically during acceptance.
- If a matching membership is already `invited`, reuse it. If it is `revoked`, reference and preserve it as revoked until valid acceptance reactivates it. If it is `suspended`, reject invitation acceptance and do not bypass the suspension. If it is `active`, reject duplicate membership invitation.
- This conditional behavior preserves approved F16-D03 while respecting F0.1.3's global User and membership FK integrity and F16-D04's new-user signup-before-acceptance rule.

### 5.3 Invitation Outlet scope relation
A separate logical child relation (candidate name `BusinessInvitationOutlet`) is required for `SELECTED_OUTLETS` invitations. It stores `(business_id, invitation_id, outlet_id, created_at)` with same-Business composite references to both invitation and Outlet, uniqueness on `(invitation_id, outlet_id)`, immutable Business identity, and no cross-tenant grants. For `ALL_OUTLETS`, no child rows are needed. For `SELECTED_OUTLETS`, zero rows means zero access. These rows are an invitation snapshot only; acceptance revalidates Outlet status and creates the effective `OutletAccess` grants atomically. Changing scope follows F16-D20 cancel-and-recreate.

### 5.4 Ownership transfer request — proposed logical schema
Candidate entity: `BusinessOwnershipTransfer`. Fields: UUID `id`; immutable `business_id`; `initiator_membership_id`; `target_membership_id`; state (`PENDING`, `COMPLETED`, `CANCELLED`, `EXPIRED`, `REJECTED`); initiator step-up assurance reference; target step-up assurance reference; expected initiator and target membership versions; `expires_at`; `accepted_at`; `completed_at`; `cancelled_at`; `version`; UTC timestamps; and correlation/idempotency references owned by F0.1.7. Initiator and target must be different memberships in the same Business. No raw OTP/step-up proof is persisted; only a reference to F0.1.4 assurance evidence. Target membership and Business are immutable. Completion is terminal and atomic with role changes.

### 5.5 Token policy (F16-D05 approved)
- Generate at least 32 bytes of cryptographically secure random entropy; encode using URL-safe base64 without ambiguous transformation.
- Persist only a keyed HMAC digest with key version; compare in constant time.
- Bind token to invitation ID, Business, exact recipient email, purpose and expiry through server-side record lookup and validation.
- Token is single-use and invitation-purpose-only; it cannot authenticate a User or authorize other APIs.
- Resend rotates token and invalidates the prior token atomically.
- Cancel, expire, decline, accept or security revoke invalidates token.
- Token must not appear in analytics, logs, audit payloads, exception messages or referrer leakage. Acceptance page should avoid third-party resources and use restrictive referrer policy.
- Digest key rotation must support controlled overlap for active invitations or force safe token rotation; exact key management belongs to platform security configuration.

## 6. Invitation lifecycle and state machine

### 6.1 Invitation lifecycle states (F16-D16 approved)
Invitation lifecycle and delivery attempts are separate state dimensions. Invitation `status` is one of `OPEN`, `ACCEPTED`, `DECLINED`, `CANCELLED`, `EXPIRED`, or `REVOKED`. `OPEN` remains the invitation state regardless of email delivery success/failure. Only the five terminal states may end an open invitation; no transition out of a terminal state is allowed.

Delivery attempt state is owned by F0.1.7's outbox/delivery attempt contract and may be `QUEUED`, `PROVIDER_ACCEPTED`, `FAILED`, `RETRYING`, or `DEAD_LETTERED`. A failed delivery does not close or invalidate the invitation. Retry uses the same current token unless the inviter explicitly requests resend; explicit resend rotates token and invalidates the old token while the invitation remains `OPEN`. `sent_at` records latest provider acceptance, not recipient receipt.

### 6.2 Invitation lifecycle transitions

| From | To | Trigger / condition |
|---|---|---|
| OPEN | ACCEPTED | Valid recipient proof; all acceptance checks pass |
| OPEN | DECLINED | Authenticated exact recipient with valid token declines |
| OPEN | CANCELLED | Authorized inviter/Owner/Admin cancels |
| OPEN | EXPIRED | Authoritative time reaches `expires_at` |
| OPEN | REVOKED | Security or administrative invalidation |

Delivery attempt transitions do not change invitation lifecycle status. No transition out of ACCEPTED, DECLINED, CANCELLED, EXPIRED or REVOKED.

When an invitation reaches DECLINED, CANCELLED, EXPIRED or REVOKED, any linked BusinessMembership still in `invited` state is transitioned to `revoked` in the same transaction; it retains identity/history and is reusable only through a fresh invitation. An existing `revoked` membership remains revoked. An accepted invitation leaves the linked membership `active`.

### 6.3 Expiry semantics
- Approved default lifetime: 7 calendar days from server-side creation (F16-D01).
- Expiry is absolute and does not extend on resend (F16-D06).
- A resend does not create a new lifetime unless the owner explicitly selects a new invitation (which cancels the old and creates a new record).
- Acceptance checks `now < expires_at` using authoritative server/database time; delayed background expiry processing cannot make an expired invitation acceptable.
- Expiry worker is cleanup/state convergence only; authorization is enforced synchronously at acceptance.
- Exact default lifetime is a consolidated owner decision.

## 7. Invitation creation and eligibility

### 7.1 Actor eligibility
- Actor must be authenticated, have an active User, active Business, active BusinessMembership and satisfy F0.1.5 permission and Outlet/Business scope.
- Owner may invite supported non-Owner roles. No invitation endpoint may create or preassign an Owner membership; Admin also cannot invite or assign Owner. Owner promotion is limited to the dedicated ownership-transfer workflow for an existing active same-Business member (F16-D18). Admin may invite only Admin/Manager/Cashier/Viewer.
- Manager/Cashier/Viewer invitation authority is determined strictly by F0.1.5 permission mapping; no implicit authority is inferred from UI visibility.
- Inviter must have an eligible Business context; client-provided inviter ID is ignored.
- Suspended/revoked membership, suspended/closed Business, inactive User, security hold or stale/unavailable authorization state blocks invitation creation.

### 7.2 Recipient eligibility
- Recipient email must be syntactically valid and canonicalized.
- Do not reveal whether recipient email already belongs to a User.
- A recipient who already has an active membership in the Business cannot receive another effective membership invitation.
- A recipient with invited membership / existing active invitation must be handled by dedupe policy, not create unlimited active invitations.
- A revoked membership may be re-invited only under the reactivation policy and must reuse the same BusinessMembership row.
- A suspended membership is not silently converted into a fresh invitation; use explicit authorized reactivation or resolve suspension first.
- A recipient with an account in another Business may join this Business through a separate membership after authenticating as that exact global User.
- A new recipient may complete signup/verification through F0.1.4 before acceptance; invitation token alone must not create an authenticated account session.

### 7.3 Duplicate and replacement policy
- Enforce at most one OPEN invitation for the same Business and canonical recipient email at a time (F16-D02); terminal historical invitations do not block a new invitation.
- Repeated create request with same idempotency key returns the original logical result.
- Any change to recipient, role or Outlet scope requires cancelling the existing invitation and creating a new invitation (F16-D19/D20). No in-place edit or silent privilege change is permitted; the new invitation receives a new token and new seven-day expiry.
- Concurrent create attempts are serialized/uniqueness-enforced; one invitation wins. Losing request receives a stable generic conflict/reuse response.
- Invitation for a recipient whose membership is already active is rejected with a generic “not eligible” response; internal reason is audited.
- For revoked membership, one fresh invitation may reference the existing membership; the row remains revoked until exact-recipient acceptance reactivates it atomically after Owner/Admin authorization and full role/scope revalidation (F16-D09).

## 8. Acceptance and decline workflows

### 8.1 Acceptance preconditions
All conditions must pass atomically:
1. Invitation exists and is in an accept-capable state.
2. Token digest matches, is current, unused and not expired.
3. Authenticated User has verified email equal to the exact canonical recipient email.
4. User account is active and not blocked by AccountLifecycle/SecurityHold.
5. Business remains active.
6. Inviter/invitation is still valid under policy; invitation has not been cancelled/revoked.
7. Role remains active and assignable under F0.1.5.
8. Outlet scope and all selected grants reference active Outlets in the same Business.
9. Existing membership state is eligible under the defined membership transition policy.
10. Business retains the required qualifying Owner invariant after the resulting state.
11. No conflicting invitation/membership transition won a concurrent race.

### 8.2 Acceptance flow
1. Recipient opens invitation link; client submits token to a minimal invitation inspection endpoint. Inspection reveals only safe invitation metadata and generic validity.
2. Recipient authenticates or completes F0.1.4 signup/email verification. No token-only account creation or login.
3. Authenticated recipient submits acceptance.
4. Server resolves recipient User from authenticated principal; it does not accept a client User ID.
5. Server canonicalizes verified email and compares exact invitation recipient email.
6. Server opens a short transaction, locks Business, Invitation and relevant Membership rows in a consistent lock order.
7. Revalidates invitation state, token, expiry, Business/User state, role, outlet grants and membership transition.
8. If `target_membership_id` references an invited membership, reuse it; if it references a revoked membership, reactivate that same row only after all acceptance checks; if it is NULL because no verified User existed at invite creation, create the membership for the authenticated recipient within this transaction. Never move an existing membership across Business/User identity.
9. Assigns the approved preassigned role and Outlet scope atomically with activation. If an invited membership has NULL role, acceptance is denied until an authorized inviter cancels/recreates the invitation with a valid role; an active membership must always have one valid role.
10. Creates/updates OutletAccess grants in same transaction; SELECTED with zero grants yields zero Outlet access.
11. Marks invitation ACCEPTED, records accepted membership and consumes token in the same transaction.
12. Emits membership/invitation audit and domain events via transactional outbox contract.
13. After commit, queues appropriate notifications; delivery failure does not roll back membership acceptance.

Any failed validation rolls back all membership, role, scope and invitation changes. The token remains usable only if failure is transient and the invitation remains valid; security or policy failures may revoke it according to explicit policy.

### 8.3 Decline
- Decline requires authenticated recipient with verified email matching invitation recipient, plus valid current token.
- Decline is single-use and terminal; it does not create or mutate a membership.
- Decline emits an event and optionally notifies inviter without exposing unnecessary recipient data.
- A decline does not block a future fresh invitation unless an explicit abuse/suppression policy is approved.

### 8.4 Invitation inspection
- Public pre-auth inspection is deliberately minimal: generic invitation validity, Business display name only if safe, inviter display name only if approved, role label and expiry may be withheld until recipient authentication.
- No recipient email, membership status, Business member list, internal IDs, role privilege details or account-existence signal is exposed.
- Rate-limit token inspection and avoid token leakage in logs/referrers.

## 9. Membership lifecycle

### 9.1 States and allowed transitions

| Current | Next | Actor / condition |
|---|---|---|
| invited | active | Valid recipient acceptance or separately approved Owner/Admin activation flow |
| invited | revoked | Authorized Owner/Admin; or terminal expiry/withdrawal policy |
| active | suspended | Owner/Admin under F0.1.5; Owner membership protected |
| suspended | active | Authorized Owner/Admin after eligibility checks; role and Outlet scope revalidated |
| active | revoked | Owner/Admin for eligible non-Owner; Owner only through ownership transfer or another invariant-preserving path |
| suspended | revoked | Owner/Admin for eligible non-Owner |
| revoked | active | Recommended: only through fresh invitation acceptance or explicit Owner/Admin reactivation workflow; reuse same row |
| revoked | invited | Not a direct state transition; issue a new invitation linked to existing membership |

Invalid transitions fail closed. No normal transition hard-deletes membership or rewrites immutable `business_id`/`user_id`.

### 9.2 Role assignment and changes
- Active membership always has exactly one active role.
- Invited membership may have NULL role or a valid preassigned role; acceptance must validate the current role.
- Admin can assign only Admin/Manager/Cashier/Viewer and cannot modify Owner membership or elevate self.
- Only Owner may assign/promote Owner or conduct ownership transfer, subject to D04/D09 and last-owner invariant.
- Role changes are protected actions requiring fresh action-bound email OTP step-up as specified by F0.1.5.
- Role assignment, membership state, outlet scope and authorization cache/version invalidation must commit atomically.
- Role catalogue outage/inconsistency or unknown/inactive role denies activation/change.

### 9.3 Suspension
- Suspension blocks all Business operations immediately on the next authorized request, regardless of cached role/session claims.
- Existing sessions may remain authenticated globally but cannot use suspended membership context. No need to revoke every global session unless account-level security policy independently requires it.
- Suspension preserves role, membership identity, history and Outlet grants; authorization denies while suspended.
- Reactivation requires authorized actor, active User/Business, active role, valid Outlet scope and current Owner invariant.
- Repeated suspend/resume requests must be idempotent or return a deterministic current-state conflict; timestamps follow F0.1.3 A09.

### 9.4 Revocation
- Revocation permanently disables that membership until a separately authorized reactivation/re-invitation path.
- Revocation preserves role and historical grants; access is denied immediately.
- Revoking an Owner is prohibited unless the same atomic operation transfers ownership and preserves at least one active Owner.
- Revocation must invalidate/supersede membership-scoped authorization decisions and caches.
- Membership record remains for historical attribution and same-business rejoin semantics.

### 9.5 Self-service leave
- Proposed policy: a non-Owner may leave a Business through a self-service revoke/leave operation, with confirmation and audit.
- Owner cannot leave if doing so would violate the last-active-Owner invariant; ownership transfer must occur first.
- A self-leave request is not an admin suspension and must have a distinct actor/reason event.
- Owner decision required on self-service leave availability and any cooling-off period.

## 10. Outlet access scope

- Invitation can preassign `ALL_OUTLETS` or `SELECTED_OUTLETS`.
- For SELECTED_OUTLETS, each selected Outlet must belong to the same Business and be active at invitation creation and acceptance.
- SELECTED_OUTLETS with an empty selection means zero Outlet access; never reinterpret it as ALL_OUTLETS.
- For ALL_OUTLETS, no individual grant rows are needed as effective grants; clear or revoke obsolete explicit grants atomically according to F0.1.3.
- Outlet scope change is an F0.1.5 protected action and requires fresh action-bound step-up.
- Deactivated/closed Outlet grants cannot authorize operations; closure invalidates effective grants per F0.1.3.
- Invitation scope is a proposed starting assignment, not a perpetual grant: revalidate on acceptance and again on every authorized operation.
- No cross-Business Outlet grant is permitted.

## 11. Ownership transfer

### 11.1 Purpose and invariant
Ownership transfer is a dedicated protected workflow, not an ordinary role update. It must preserve at least one active qualifying Owner at every committed state and must never leave the Business without an Owner.

### 11.2 Proposed eligibility
- Initiator must be an active Owner of the target Business with current authorization and fresh action-bound email OTP step-up.
- Target must be a different, active User with an active BusinessMembership in the same Business.
- Target membership must not be suspended/revoked and must be eligible to become Owner.
- Business must be active; no unresolved lifecycle/security hold may block transfer.
- Target acceptance is mandatory; the target must authenticate as the exact target User and complete fresh action-bound step-up before completion (F16-D13/D15).
- The target cannot be a pending invitation or an account whose verified email does not meet F0.1.4 eligibility.
- A transfer request binds Business, current Owner, target User/membership, expected membership version and expiry.

### 11.3 Proposed two-phase workflow
1. Current Owner starts transfer request and selects an eligible existing active member.
2. Server validates authority and current state, requires action-bound step-up, and creates a pending transfer request with a short expiry.
3. Target is notified through outbox; no ownership change occurs yet.
4. Target authenticates, verifies identity and accepts the exact transfer request; target may also be required to complete fresh step-up.
5. Completion transaction locks Business, initiator membership, target membership and transfer request in deterministic order.
6. Revalidates initiator still active Owner, target still active eligible membership, Business active, request unexpired/unconsumed, versions unchanged, and no policy hold.
7. Atomically assigns Owner role to target and demotes the initiating Owner to Admin (proposed default) while preserving all other eligible Owners or requiring a single-owner policy decision.
8. Records completion, consumes request and emits audit/outbox events in same transaction.
9. Notifies both parties after commit.
10. If any validation fails, no role changes occur and the request remains pending only when retry is safe; otherwise it is cancelled/expired.

### 11.4 Transfer safety
- No partial state: target promotion and current Owner demotion occur in one transaction.
- Lock Business first to serialize competing owner transfers and last-owner-sensitive changes.
- Use optimistic request/membership versions as additional stale-state protection.
- Prevent self-transfer and target=initiator.
- A pending transfer does not grant target Owner privileges.
- Repeated completion requests return the same terminal result without duplicate events.
- If initiator loses Owner status, is suspended, revoked, deactivated or fails step-up before completion, transfer cannot complete.
- If target is suspended/revoked/deactivated, transfer cannot complete.
- Business suspension/closure blocks transfer.
- Emergency recovery for sole Owner loss is not an ordinary transfer; it belongs to separately approved F0.1.8 support workflow and must fail closed until that workflow exists.

### 11.5 Single vs multiple Owner policy
F0.1.3 requires at least one active Owner, not exactly one. The proposed default is to allow multiple Owners. The transfer workflow should demote only the initiating Owner to Admin and preserve any other active Owners. If the product intends exactly one Owner, that is a change to the existing invariant and requires explicit architecture review. Owner decision required: confirm multiple-Owner support.

## 12. API contract proposal

Exact paths and transport details must align with F0.2. The following are logical versioned API operations, not implementation authorization.

| Operation | Actor | Request (logical) | Success result |
|---|---|---|---|
| Create invitation | Authorized Owner/Admin per matrix | recipient_email, role_code?, outlet_access_mode, outlet_ids?, idempotency key | invitation_id, status, expires_at |
| List invitations | Authorized membership with exact permission | status/filter/cursor | scoped invitation summaries |
| Get invitation detail | Authorized inviter/Owner/Admin | invitation_id | safe scoped detail |
| Resend invitation | Authorized actor | invitation_id, expected_version | new delivery queued, old token invalidated |
| Cancel invitation | Authorized Owner/Admin | invitation_id, expected_version, reason | terminal status |
| Inspect invitation | Unauthenticated or authenticated recipient | opaque token | minimal validity/metadata |
| Accept invitation | Authenticated exact recipient | token, expected_version | membership summary and selected Business context |
| Decline invitation | Authenticated exact recipient | token, expected_version | terminal declined status |
| Suspend membership | Owner/Admin per matrix | membership_id, expected_version, reason | updated membership state |
| Reactivate membership | Owner/Admin per matrix | membership_id, expected_version | active membership |
| Revoke membership | Owner/Admin per matrix | membership_id, expected_version, reason | revoked membership |
| Leave Business | Active non-Owner member | expected_version, confirmation | revoked membership |
| Start ownership transfer | Active Owner | target_membership_id, expected_version | pending transfer request |
| Accept ownership transfer | Target member | transfer_id, expected_version, step-up proof | accepted/completed result |
| Cancel ownership transfer | Initiating Owner / authorized policy | transfer_id, expected_version | cancelled status |

### 12.1 API rules
- No endpoint accepts authoritative `business_id`, `user_id`, `invited_by_membership_id`, actor role or actor identity as trusted input.
- Business context is resolved from authenticated principal and explicit selected Business selector, then membership and authorization are revalidated server-side.
- Recipient User is derived from authenticated session, never client-supplied.
- Responses must not disclose whether a recipient email belongs to an existing account.
- Use stable error codes without exposing cross-tenant record existence.
- Use cursor pagination and bounded filters for invitation/member lists.
- All mutations require request idempotency where retry can duplicate side effects and expected-version checks where stale state matters.
- Step-up proof must be action-, user-, session-, target- and request-version-bound, single-use and short-lived.
- API path naming, HTTP status conventions, envelope and CSRF/CORS details are owned by F0.2.

## 13. Authorization matrix and action boundaries

This table supplements, and never overrides, F0.1.5. Exact permission codes must be selected from the approved catalogue; no new permission code is silently invented here.

| Action | Owner | Admin | Manager/Cashier/Viewer |
|---|---|---|---|
| Invite Admin/Manager/Cashier/Viewer | Allowed | Allowed | Only if explicit F0.1.5 permission mapping grants it; otherwise deny |
| Invite/promote Owner | Owner-only protected workflow | Deny | Deny |
| View invitations | Exact permission + tenant scope | Exact permission + tenant scope | Exact permission only |
| Resend/cancel eligible non-Owner invite | Allowed | Allowed | Deny unless explicit permission |
| Change role of non-Owner | Allowed | Allowed within non-Owner target-role set | Deny unless explicit permission; no elevation |
| Suspend/revoke non-Owner | Allowed | Allowed | Deny unless explicit permission |
| Modify Owner membership | Owner-controlled transfer only | Deny | Deny |
| Transfer ownership | Owner-only + step-up | Deny | Deny |
| Change Outlet scope | Owner/Admin according to F0.1.5 + step-up | Owner/Admin according to F0.1.5 + step-up | Deny unless explicitly mapped |
| Self-leave (non-Owner) | N/A | N/A | Proposed allowed with confirmation; owner decision pending |
| Global role/permission catalogue mutation | Deny | Deny | Deny |

No broad “manage all members” permission may bypass Owner-specific restrictions, target-role restrictions, same-Business checks or last-Owner invariant.

## 14. Concurrency, transaction and idempotency design

### 14.1 Locking and ordering
- Business row is the serialization root for Owner invariant, Business lifecycle and ownership transfer operations.
- Recommended lock order: Business → Invitation/TransferRequest → BusinessMembership rows ordered by stable UUID → OutletAccess rows ordered by stable UUID.
- Every workflow touching Owner invariant follows the same lock order to reduce deadlocks.
- Re-read and validate all authoritative state after locks are acquired.
- Keep transactions short; never call email provider/network services while holding database locks.
- Unique constraints and database checks are final race-safe authorities; application pre-checks are usability aids only.

### 14.2 Atomic operations
- Invitation acceptance: membership create/reuse + role + outlet scope + invitation acceptance/token consumption + outbox event in one transaction.
- Role/scope change: authorization validation + membership version transition + grants + outbox event atomically.
- Suspension/revocation: status/timestamps + access invalidation version + audit/outbox event atomically.
- Ownership transfer: target promotion + initiator demotion + transfer terminal state + event record atomically.
- No external email send inside the transaction; outbox dispatch occurs after commit.

### 14.3 Idempotency
- F0.1.7 owns durable idempotency storage and replay semantics.
- Invitation creation, resend, acceptance, decline, cancellation, membership transition and ownership transfer completion must be safe under duplicate/retried requests.
- Idempotency scope includes tenant, authenticated actor, operation and key; request payload fingerprint prevents key reuse with a different payload.
- Same key + same payload returns original logical outcome; same key + different payload returns deterministic conflict.
- Token consumption and terminal transition must be single-use under concurrent requests.
- A duplicate successful acceptance returns the already completed result only to the authenticated matching recipient; it does not create another membership or event.
- Provider delivery retries use stable outbox event identity and do not mint new tokens unless an explicit resend action rotates it.

## 15. Events, audit and notifications

F0.1.7 owns durable schema and mechanics. F0.1.6 requires the following semantic events at minimum:

- invitation.created
- invitation.delivery_requested
- invitation.delivery_accepted_by_provider
- invitation.delivery_failed
- invitation.resent
- invitation.cancelled
- invitation.expired
- invitation.declined
- invitation.accepted
- membership.activated
- membership.suspended
- membership.reactivated
- membership.revoked
- membership.self_left
- membership.role_changed
- membership.outlet_scope_changed
- ownership_transfer.requested
- ownership_transfer.accepted
- ownership_transfer.completed
- ownership_transfer.cancelled
- ownership_transfer.expired
- invitation.acceptance_rejected (security-relevant, rate-limited to avoid audit flooding)

Each event envelope must carry event ID, event type/version, occurred_at UTC, Business ID where applicable, actor type/ID, subject type/ID, correlation/request ID, causation ID, outcome and minimal reason code. Never include raw invitation token, token digest, OTP, session credential, password, provider secret or unnecessary recipient PII.

### 15.1 Notifications
- Invitation email includes recipient-specific opaque link, Business display name, inviter display name where appropriate, assigned role label and expiry.
- Do not reveal member list, financial data or internal permissions.
- Resend informs recipient that prior link is invalid.
- Cancellation/expiry/decline notifications are policy-controlled and avoid unnecessary disclosure.
- Membership suspension/revocation and role/scope changes trigger security notifications according to product notification policy.
- Ownership transfer request and completion notify initiator and target.
- Provider failure never rolls back committed membership or transfer state; retry/dead-letter behavior is F0.1.7.
- Delivery receipts must not be interpreted as proof that recipient read or controls the mailbox.

## 16. Security, privacy and abuse controls

1. Opaque high-entropy token, keyed digest only, single-use and short-lived.
2. Exact verified-email binding to authenticated recipient.
3. No token-based login, no anonymous acceptance and no account enumeration.
4. Rate limits by source, Business, actor, recipient digest and operation; avoid permanent unauthenticated account lockout.
5. Per-Business invitation quotas and burst controls; thresholds are deployment-tuned and owner-approved.
6. Generic public errors for unknown, expired, cancelled, wrong-recipient and consumed tokens where disclosure could help attackers.
7. Strict tenant scoping on every invitation/member lookup and mutation.
8. Prevent IDOR: opaque IDs do not replace authorization checks.
9. No raw token, OTP, credentials or secrets in logs, analytics, traces or events.
10. Protect invitation link from referrer leakage and third-party scripts.
11. Require action-bound step-up for protected role/scope/ownership operations.
12. Enforce last-active-Owner invariant in service transaction and defensive DB enforcement contract inherited from F0.1.3.
13. Reject stale authorization caches and fail closed on catalogue/identity/Business state uncertainty.
14. Avoid unnecessary storage of IP/device metadata; use coarse security telemetry with approved retention.
15. Email delivery must use authenticated, encrypted provider integration configured outside application source; provider selection is not made here.
16. Support staff cannot bypass tenant authorization; exceptional access belongs to F0.1.8.

## 17. Failure and recovery behavior

| Failure | Required behavior |
|---|---|
| Email provider unavailable | Keep invitation pending/retryable via outbox; do not expose raw token in logs |
| Provider accepts then callback lost | Delivery may be retried safely with same event; duplicate email may occur but same current token remains valid |
| Token expired | Reject acceptance; mark/resolve EXPIRED; require fresh invitation |
| Token already consumed | Return generic terminal result; never repeat membership mutation |
| Wrong authenticated email | Reject without consuming valid token; rate-limit and audit safely |
| Business suspended/closed | Deny acceptance and membership changes; invitation policy may cancel/expire |
| User inactive/security hold | Deny acceptance; preserve invitation only if safe and unexpired |
| Role inactive/unavailable | Deny acceptance/change; do not activate with stale role |
| Selected Outlet invalid/closed | Reject entire acceptance or require inviter to issue corrected invitation; never silently broaden scope |
| Concurrent acceptance | One transaction wins; second returns already-completed safe result or conflict |
| Concurrent last-Owner change | Business lock + revalidation; reject any state leaving zero active Owners |
| Database deadlock/transient error | Roll back and retry boundedly with same idempotency key |
| Outbox failure | Domain transaction remains committed; durable outbox retry/dead-letter owned by F0.1.7 |
| Ownership target becomes ineligible | Transfer cannot complete; no partial role mutation |
| Initiator loses Owner status | Transfer cannot complete |
| Step-up expired/replayed/wrong target | Deny protected operation; require new proof |
| Invitation digest key unavailable | Fail closed; do not accept token |
| Audit pipeline unavailable | Transactional outbox must preserve event atomically; if unavailable, critical mutation fails closed per F0.1.7 contract |

## 18. Observability and operational controls

- Metrics: invitation create/accept/decline/expire/cancel rates; delivery success/failure; resend rate; token inspection/invalid attempts; acceptance latency; membership transitions; ownership transfer outcomes; authorization denials; concurrency conflicts.
- Alert on abnormal invitation bursts, repeated invalid-token patterns, provider failure spikes, ownership transfer anomalies, last-Owner invariant violations and unexpected cross-tenant denials.
- Never place recipient email or token in metric labels.
- Logs use opaque IDs and reason codes with restricted access; redact secrets and minimize PII.
- Dashboards distinguish provider-accepted delivery from actual acceptance.
- Reconciliation checks detect invitations stuck in pending delivery, expired-but-not-transitioned records and inconsistent membership/transfer states.
- Operational replay must be idempotent and audited; manual database edits are not an ordinary recovery path.

## 19. Retention and privacy

- Invitation records and membership history must be retained only under the project-wide approved retention/legal policy; F0.1.7 defines mechanics and legal review sets durations.
- Expiry/cancellation does not mean immediate deletion.
- Recipient email is personal data; minimize duplicate copies and restrict access.
- Token digests are security-sensitive even though not bearer tokens; restrict access and rotate digest keys under controlled process.
- Audit events must avoid raw invitation tokens and unnecessary recipient email.
- Erasure/account closure must preserve required Business membership/financial attribution under F0.1.4/F0.1.7 legal and retention decisions; no automatic cascade from User closure.
- Export/deletion requests must not disclose other tenant members' data.

## 20. Cross-module contracts and dependencies

| Dependency | F0.1.6 requirement | Owning checkpoint |
|---|---|---|
| Global User + verified email | Exact recipient identity binding | F0.1.3 / F0.1.4 |
| Business + Membership + Outlet schema | Unique membership, immutable tenant/user identity, lifecycle timestamps, grants | F0.1.3 |
| Five-role permission matrix | Actor and target-role eligibility | F0.1.5 |
| Action-bound step-up | Role/scope/ownership protected actions | F0.1.4 / F0.1.5 |
| Audit/outbox/inbox/idempotency | Durable event, notification, retry and replay | F0.1.7 |
| Platform support access | Exceptional sole-owner recovery | F0.1.8 |
| API transport/security | Shared envelope, CSRF/CORS, errors, versioning | F0.2 |
| Business/Outlet setup | Business active state and Outlet validity | F0.3 |
| Legal retention/privacy | Invitation and membership data retention | F0.1.7 / compliance review |

Any conflict must be raised as an explicit cross-document finding; F0.1.6 cannot silently alter inherited decisions.

## 21. Consolidated Owner Decision Register

<badge color="success">F16-D01–D20 approved and locked · 2026-12-20</badge>

The Owner approved every default proposal in this register without amendment on 2026-12-20. The clarifications recorded in the audit remediation below reconcile internal and inherited-contract consistency; they do not change the approved product intent. The implementation gate remains closed.

| ID | Decision requested | Proposed default | Alternatives / implications |
|---|---|---|---|
| F16-D01 | Invitation expiry | 7 days absolute from creation; resend does not extend | 24/48 hours or 14/30 days; longer exposure window |
| F16-D02 | Active duplicate invitation policy | At most one OPEN invitation per Business + canonical recipient email; resend the existing invitation | Allow parallel role/scope invitations; increases ambiguity |
| F16-D03 | Invited membership creation timing | Create/reuse invited BusinessMembership at invitation creation, with nullable role allowed; invitation acceptance activates it | Create membership only on acceptance; simplifies cleanup but requires separate pending relation |
| F16-D04 | Recipient account requirement | Recipient must authenticate and prove exact verified email; new user completes F0.1.4 signup/verification before acceptance | Pre-create unverified account; greater enumeration and lifecycle complexity |
| F16-D05 | Token policy | 32-byte random opaque token, keyed digest only, single-use; resend rotates and invalidates old token | JWT/signed self-contained token; weaker revocation simplicity |
| F16-D06 | Resend semantics | Same invitation ID, rotate token, preserve original absolute expiry | Reset expiry; increases stale invitation exposure |
| F16-D07 | Role preassignment | Owner may preassign any non-Owner approved role; Admin only Admin/Manager/Cashier/Viewer; role revalidated at acceptance | Recipient chooses role (not recommended; privilege escalation risk) |
| F16-D08 | Outlet scope at invitation | Allow explicit ALL_OUTLETS or SELECTED_OUTLETS; selected-empty means zero access | Assign scope after acceptance; temporary no-access state |
| F16-D09 | Revoked membership rejoin | Fresh invitation; reuse same BusinessMembership row and reactivate on acceptance | Separate reactivation endpoint only; less consistent invite workflow |
| F16-D10 | Suspended membership | No invitation-based bypass; authorized explicit reactivation after checks | Allow invitation to trigger reactivation; risk bypassing suspension rationale |
| F16-D11 | Self-service leave | Allow non-Owner member to leave; Owner must transfer first | Admin/Owner-only removal; less user autonomy |
| F16-D12 | Owner cardinality | Multiple active Owners permitted; invariant remains at least one | Exactly one Owner; changes F0.1.3 invariant and resilience |
| F16-D13 | Ownership transfer target | Existing active member only; target acceptance mandatory | Allow external email invite as part of transfer; more complex staged workflow |
| F16-D14 | Ownership transfer result | Promote target to Owner and demote initiating Owner to Admin atomically; preserve other Owners | Keep initiating Owner as Owner; transfer becomes additional Owner assignment |
| F16-D15 | Target step-up | Require target's fresh step-up at acceptance in addition to initiator step-up | Initiator-only step-up; weaker target confirmation |
| F16-D16 | Invitation delivery failure | Keep invitation retryable until absolute expiry; delivery state separate from invitation lifecycle where possible | Mark invitation terminal failed; requires new invite |
| F16-D17 | Invitation decline | Authenticated exact recipient + valid token; terminal decline | Allow unauthenticated token decline; weaker identity assurance |
| F16-D18 | Owner invitation | No Owner invitation or preassignment; Owner promotion only through transfer to an existing active same-Business member; Admin cannot assign Owner | Permit Owner invite to a new Owner; creates concurrent owner onboarding complexity |
| F16-D19 | Invitation recipient change | Immutable recipient; cancel and create a new invitation | Edit recipient in place; complicates token and audit history |
| F16-D20 | Pending invitation role/scope edits | Cancel and recreate for any recipient, role or Outlet scope change; no in-place update or silent privilege change | Allow direct edit without recipient notice; not recommended |

## 22. Regression scenario catalogue

F16-T001–T091 are proposed design scenarios only; they have not been implemented or executed. They are the module's regression acceptance catalogue.

### Invitation authorization and isolation
- F16-T001: unauthenticated actor cannot create an invitation.
- F16-T002: inactive User cannot invite.
- F16-T003: suspended/revoked membership cannot invite.
- F16-T004: suspended/closed Business blocks invitation creation.
- F16-T005: actor without exact invite permission is denied.
- F16-T006: Admin cannot assign Owner.
- F16-T007: Manager/Cashier/Viewer cannot gain invite authority from UI-only visibility.
- F16-T008: cross-Business invitation ID lookup does not disclose record existence.
- F16-T009: client-supplied inviter/User/Business identity is ignored or rejected.
- F16-T010: inactive or unknown role cannot be assigned.

### Token and recipient security
- F16-T011: token has required cryptographic entropy and is never persisted raw.
- F16-T012: wrong recipient email cannot accept.
- F16-T013: unverified email cannot accept.
- F16-T014: phone-only verified identity cannot accept an email invitation without verified matching email.
- F16-T015: expired token is rejected even if expiry worker has not run.
- F16-T016: cancelled/revoked/declined/accepted token is rejected.
- F16-T017: resend invalidates prior token.
- F16-T018: token cannot be used as a login/session credential.
- F16-T019: token digest key unavailable causes fail-closed behavior.
- F16-T020: token does not leak through logs, events, errors or referrer headers.

### Duplicate, membership and acceptance lifecycle
- F16-T021: duplicate active invitation follows approved dedupe policy.
- F16-T022: concurrent invite creation produces one effective active invitation.
- F16-T023: existing active membership cannot be duplicated.
- F16-T024: acceptance creates one membership only.
- F16-T025: repeated acceptance is idempotent for the same authenticated recipient.
- F16-T026: invited membership with NULL role cannot become active without valid role.
- F16-T027: acceptance reuses existing invited membership.
- F16-T028: revoked membership rejoin reuses the same row.
- F16-T029: suspended membership cannot be reactivated by invitation acceptance.
- F16-T030: acceptance fails atomically if Business becomes suspended/closed.
- F16-T031: acceptance fails atomically if User becomes inactive or held.
- F16-T032: acceptance fails if role is inactive at commit.
- F16-T033: selected Outlet from another Business is rejected.
- F16-T034: selected inactive/closed Outlet is rejected.
- F16-T035: SELECTED_OUTLETS with zero grants yields zero access.
- F16-T036: acceptance never broadens selected scope to ALL_OUTLETS.
- F16-T037: acceptance races with cancellation; only one terminal outcome commits.
- F16-T038: acceptance races with another acceptance; exactly one membership activation commits.

### Membership lifecycle
- F16-T039: invited → active sets first activation timestamps atomically.
- F16-T040: active → suspended sets suspended_at and preserves joined_at.
- F16-T041: suspended → active clears suspended_at and updates last_activated_at.
- F16-T042: active → revoked preserves identity and history.
- F16-T043: revoked → active follows approved reactivation path and reuses row.
- F16-T044: invalid lifecycle transition is denied.
- F16-T045: membership business_id mutation is rejected.
- F16-T046: membership user_id mutation is rejected.
- F16-T047: membership suspension immediately denies tenant operations despite stale session/cache.
- F16-T048: role and scope changes invalidate/supersede stale authorization decisions.
- F16-T049: Admin cannot modify Owner membership.
- F16-T050: Admin cannot elevate self.
- F16-T051: role change requires fresh action-bound step-up.
- F16-T052: membership transition and audit/outbox event are atomic.

### Owner invariant and ownership transfer
- F16-T053: last active Owner cannot be suspended.
- F16-T054: last active Owner cannot be revoked.
- F16-T055: ownership transfer preserves at least one active Owner at commit.
- F16-T056: non-Owner cannot start transfer.
- F16-T057: Admin cannot start or complete transfer.
- F16-T058: initiator step-up is required and action-bound.
- F16-T059: target step-up is required if approved.
- F16-T060: target must be active same-Business member.
- F16-T061: target cannot accept as a different User/email.
- F16-T062: target suspension/revocation before completion blocks transfer.
- F16-T063: initiator loss of Owner status blocks completion.
- F16-T064: Business suspension/closure blocks transfer.
- F16-T065: transfer target promotion and initiator demotion are atomic.
- F16-T066: duplicate completion does not repeat role mutation/events.
- F16-T067: concurrent transfer requests serialize and stale request is rejected.
- F16-T068: transfer request expiry is enforced by authoritative time.
- F16-T069: self-transfer is rejected.
- F16-T070: no support-staff implicit bypass for sole-owner recovery.

### Reliability, privacy and operations
- F16-T071: provider outage leaves invitation retryable without rolling back committed invitation.
- F16-T072: provider callback loss does not mint a new token.
- F16-T073: outbox retry is idempotent.
- F16-T074: idempotency key reused with different payload is rejected.
- F16-T075: transaction deadlock retry preserves same logical operation.
- F16-T076: no network call occurs while database locks are held.
- F16-T077: event payload excludes token, OTP, password and session secrets.
- F16-T078: recipient enumeration is prevented across create/inspect/accept errors.
- F16-T079: rate limiting protects invitation and token endpoints.
- F16-T080: metrics/logs do not expose recipient PII or token.
- F16-T081: invitation expiry and cancellation preserve historical audit.
- F16-T082: legal retention/erasure does not cascade-delete tenant financial history.
- F16-T083: cross-tenant same-ID references are rejected.
- F16-T084: database unavailability fails closed for protected mutation.
- F16-T085: event persistence failure follows F0.1.7 atomic outbox contract.
- F16-T086: invitation recipient change requires cancel/new record.
- F16-T087: pending role/scope change cannot silently grant privileges.
- F16-T088: all state transitions enforce optimistic version and stale-request rejection.
- F16-T089: Owner cardinality behavior matches approved policy.
- F16-T090: role catalogue/cache invalidation occurs after committed role/scope change.

- F16-T091: declining, cancelling, expiring or security-revoking an invitation atomically revokes any linked membership still in `invited` state; later re-invitation reuses the same membership row.

## 23. Open dependencies and explicit implementation verification items

The design can be closed only after owner decisions and cross-document consistency are resolved. The following remain implementation-time verification items and must not be mistaken for permission to implement now:
- PostgreSQL locking/constraint/trigger compatibility with Neon and the selected Django transaction patterns.
- Exact email provider and deliverability configuration.
- Digest-key storage, rotation and secret-management mechanism.
- Argon2id deployment parameters from F0.1.4 benchmark.
- F0.1.7 durable outbox/inbox/idempotency schema and operational retry policy.
- F0.2 API transport, CSRF/CORS and standard error envelope.
- Compliance-approved retention and erasure periods.
- Production rate limits, quota thresholds and alert thresholds.

## 24. Consolidated design audit checklist

The following checklist is used for the post-approval consolidated design audit:
1. All F16-D01–D20 have explicit owner dispositions.
2. Invitation lifecycle states and transitions are internally consistent.
3. Token lifecycle is single-use, purpose-bound, revocable and recipient-bound.
4. Acceptance is atomic with membership, role, Outlet scope and event creation.
5. No duplicate membership can violate CORE-03.
6. All F0.1.3 lifecycle timestamp, immutability and Owner invariants remain intact.
7. All F0.1.5 role/permission, Admin target-role, protected action and step-up rules remain intact.
8. Account/User/Business/SecurityHold gates align with F0.1.4.
9. F0.1.7 and F0.1.8 dependencies are explicit and fail closed.
10. API contracts do not conflict with F0.2.
11. Concurrency, idempotency, retries and partial-failure behavior are covered.
12. Security/privacy/retention/observability are covered.
13. Every proposed scenario is traceable to a rule or failure mode.
14. No implementation authorization is implied.
15. Fresh consolidated audit has no open Critical/High findings; lower findings are resolved or explicitly owner-accepted.
16. GitHub document is fetched after write and verified before closure submission.

## 25. Current status and implementation gate

**F0.1.6 status:** Owner approved F16-D01–D20 on 2026-12-20. Consolidated cross-module audit remediation is recorded in §26; final audit disposition is recorded in §27. Formal checkpoint closure remains pending.

**Regression scenarios:** F16-T001–F16-T091 are proposed design scenarios only. They have NOT been implemented or executed. No CI/test pass is claimed.

**Implementation authorization:** NOT AUTHORIZED. No Django models, SQL/DDL, migrations, APIs, services, middleware, UI, email provider setup, test execution, deployment, merge or branch promotion is authorized.

**Next action:** Complete and verify the final consolidated audit, then request one formal F0.1.6 closure approval.


## 26. Post-approval consolidated audit and remediation record

**Owner approval:** F16-D01–D20 approved without amendment on 2026-12-20.  
**Audit scope:** Full F0.1.6 design; approved F0.1.3 core schema contracts; approved F0.1.4 authentication/account lifecycle and step-up assurance; approved F0.1.5 RBAC/authorization matrix; F0.1.1 tenant isolation and F0.1.2 database architecture; F0.1.7/F0.1.8/F0.2 deferred ownership boundaries.  
**Audit method:** Cross-document design consistency, state-machine review, relationship/integrity review, authorization review, threat/failure analysis and regression traceability. No executable tests or implementation were run.

### 26.1 Findings and remediation

| Finding | Severity | Finding | Remediation |
|---|---|---|---|
| F16-A01 | High | F16-D03 could conflict with F16-D04 and global User FK where recipient has no account yet. | Create/reuse invited membership at invite creation only when an existing global User has exact verified recipient email; otherwise keep target_membership_id NULL and create/activate membership after F0.1.4 signup/verification at acceptance. No placeholder User or FK bypass. |
| F16-A02 | High | Selected Outlet scope was accepted by API contract but no invitation-to-Outlet relation was defined. | Added BusinessInvitationOutlet with same-Business composite integrity, unique invitation/outlet pair and SELECTED-empty = zero access. Acceptance revalidates and creates OutletAccess atomically. |
| F16-A03 | High | Delivery failure was modeled as an invitation lifecycle state despite F16-D16 requiring retry independent of invitation expiry. | Split invitation lifecycle from delivery attempt lifecycle. Invitation remains OPEN during provider failures; F0.1.7 owns attempt/retry states. |
| F16-A04 | High | Owner invitation language could imply an invitation-based path to create a new Owner, conflicting with F16-D18 and existing-member-only transfer. | Prohibited Owner preassignment/invitation. Owner promotion is only through transfer to an existing active same-Business member. |
| F16-A05 | Medium | F16-D20 contained alternatives and did not select one deterministic update rule. | Locked cancel-and-recreate for recipient, role or Outlet scope changes; immutable identity, new token and new expiry. |
| F16-A06 | Medium | Ownership transfer workflow referenced a request but omitted its logical data contract. | Added BusinessOwnershipTransfer logical entity, immutable Business/initiator/target identities, version guards, expiry, step-up evidence references and terminal state. |
| F16-A07 | Medium | Acceptance language could imply membership creation only at acceptance, contradicting F16-D03 for recipients with existing verified Users. | Acceptance reuses invitation-linked invited/revoked membership; creates membership at acceptance only for recipients without an existing verified User at invitation creation. |
| F16-A08 | Medium | Invitation state labels mixed provider delivery outcome with invitation lifecycle and had an unresolved Owner decision. | Replaced with OPEN + terminal invitation states; delivery attempts are a separate F0.1.7 concern. |
| F16-A09 | Medium | F16-D07's “any approved role” could include Owner despite F16-D18. | Clarified invitation preassignment is restricted to non-Owner roles; Owner promotion only via ownership transfer. |
| F16-A10 | Medium | An invitation-created `invited` membership could remain orphaned after decline, cancellation, expiry or security revocation. | Added an atomic terminal-invitation rule: linked invited membership becomes revoked, preserving identity/history; a later fresh invitation reuses the same row under F16-D09. |

### 26.2 Cross-module consistency outcomes

- F0.1.3 CORE-03 is preserved: one BusinessMembership per (business_id, user_id); no duplicate membership rows and rejoin reuses the row.
- F0.1.3 invited-membership nullable role rule is preserved; active membership always requires one valid role.
- F0.1.3 immutable BusinessMembership business_id/user_id and same-Business Outlet/actor references are preserved.
- F0.1.3 last-active-Owner invariant is preserved; all Owner-affecting operations serialize on the Business row and revalidate after locks.
- F0.1.3 OutletAccess ALL_OUTLETS/SELECTED_OUTLETS semantics are preserved, including SELECTED with zero grants = zero access.
- F0.1.4 verified-email recipient binding, AccountLifecycle/SecurityHold gates, email-only step-up and single-use action/session/purpose binding are preserved.
- F0.1.5 Owner/Admin target-role restrictions, Owner-only transfer, protected role/scope step-up and fail-closed authorization are preserved.
- F0.1.7 remains owner of durable outbox, inbox, idempotency, event storage and delivery retry mechanics; F0.1.6 specifies semantic requirements only.
- F0.1.8 remains owner of exceptional platform support and sole-Owner recovery; no hidden support bypass is introduced.
- F0.2 remains owner of common API transport, cookie/header, CSRF/CORS and error envelope.
- Tenant isolation: every invitation, invitation Outlet scope, transfer request and membership reference is Business-scoped and same-Business validated.

### 26.3 Remaining design boundaries

The following are deliberately deferred and have explicit owners; they are not unresolved F0.1.6 policy gaps:
- Durable outbox/inbox/idempotency schemas, retry/dead-letter mechanics and audit retention: F0.1.7.
- Exceptional platform support and sole-Owner recovery: F0.1.8.
- Shared API transport and CSRF/CORS: F0.2.
- Legally approved retention periods and erasure basis: compliance + F0.1.7.
- Provider selection, credentials and deliverability tuning: implementation-time platform configuration after project-wide authorization.

## 27. Final consolidated design audit

**Audit result:** PASS — 0 open Critical, High, Medium or Low findings after remediation.  
**Audit date:** 2026-12-20.  
**Audit basis:** Owner-approved F16-D01–D20, F16-A01–A10 remediation, and cross-document review against F0.1.1–F0.1.5 and named deferred contracts.

**Verified outcomes:**
1. Invitation lifecycle and delivery-attempt lifecycle are distinct and deterministic.
2. Invitation acceptance is recipient-bound, token-bound, expiry-bound, single-use and atomic.
3. Membership creation/reuse follows F16-D03 without violating global User FK or account verification.
4. Active duplicate invitation and unique membership invariants are protected against concurrency.
5. Role and Outlet scope are revalidated at acceptance; no implicit privilege expansion occurs.
6. Ownership transfer is existing-member-only, target-accepted, target-step-up-protected and atomic; at least one active Owner remains.
7. Membership suspension/revocation and reactivation preserve immutable identity and historical records.
8. Every tenant-owned reference is same-Business scoped and every protected operation fails closed.
9. Event, notification, idempotency, retry and transport dependencies are assigned to F0.1.7/F0.1.8/F0.2 without hidden implementation assumptions.
10. F16-T001–T091 are mapped to the approved rules and failure boundaries.

**Regression execution status:** F16-T001–T091 are documented design scenarios only. They have NOT been implemented or executed. No CI/test pass is claimed.

**GitHub verification:** Post-update fetch completed successfully. The final document and audit record were verified on `design/f0-1-6-invitation-membership-lifecycle`; verified blob SHA `58a10461bc32f35d58a7a307b413d133a7e4467a`.

**Implementation authorization:** NOT AUTHORIZED. Owner approval of F0.1.6 design decisions does not authorize implementation or project-wide branch promotion.

**Checkpoint closure:** Formal F0.1.6 closure remains pending a separate explicit owner approval after the updated GitHub document and audit record are verified.
