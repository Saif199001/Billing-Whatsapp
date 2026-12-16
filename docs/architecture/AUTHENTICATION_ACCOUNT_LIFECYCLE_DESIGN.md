# F0.1.4 — Authentication & Account Lifecycle Design

**Project:** Cafe Billing + Customer Growth Platform  
**Checkpoint:** F0.1.4  
**Status:** APPROVED / CLOSED — OWNER CLOSURE APPROVAL RECEIVED 2026-12-16 — IMPLEMENTATION NOT AUTHORIZED  
**Version:** 0.4  
**Design branch:** `design/f0-1-4-auth-account-lifecycle`  
**Baseline commit:** `f1143fe83d585841f4871a8b467e501653b9948c`  
**Scope approval:** Owner approved proposed scope and AUTH-01–AUTH-18 decision areas on 2026-12-16.  
**Decision approval:** Owner approved the consolidated remediation direction on 2026-12-16: Email-first MVP; password limits 12–128 Unicode code points and 512 UTF-8 bytes maximum; recommended closure/retention lifecycle. On 2026-12-16, the owner also approved all seven remaining design recommendations: AUTH-08, AUTH-09, AUTH-10, AUTH-13, AUTH-15, AUTH-16 and AUTH-17, without amendment. These approvals authorize design decisions only, not final checkpoint closure or implementation.  
**Last updated:** 2026-12-16

---

## 1. Purpose and design boundary

Define a secure, provider-independent authentication and global account lifecycle for the global `accounts_user` principal established in F0.1.3.

This design covers registration, identifier verification, primary credentials, login and step-up, challenge/OTP lifecycle, sessions, logout/revocation, recovery, identifier changes, account states, abuse controls, security notifications, device/session visibility, API contracts and integration boundaries.

### 1.1 Authorization boundary

This is a design-only checkpoint. It does not authorize:
- Django authentication implementation, custom User manager/model code or application code;
- serializers, views, APIs, services, middleware, frontend or POS UI;
- password hashing configuration in runtime code;
- OTP delivery/provider integration, provider account setup or credentials;
- session/token issuance or revocation code;
- SQL, DDL, migrations, triggers, indexes or database changes;
- production secrets, deployment, RLS activation, merge or branch promotion.

All tables and fields below are logical design contracts, not approved DDL or migration instructions. All test cases are proposed scenarios, not executed tests. Implementation remains prohibited until the separate project-wide implementation authorization gate is satisfied.

### 1.2 Decision notation

- **Recommendation:** proposed default for owner review; not yet locked.
- **Inherited constraint:** already approved in F0.1.1–F0.1.3 and cannot be weakened here.
- **Deferred:** intentionally assigned to another design checkpoint or later product phase.
- **Owner decision required:** a decision explicitly requested from the owner before a checkpoint can close; all F0.1.4 decision items have now been resolved and approved.

---

## 2. Repository and baseline audit

The repository inventory was audited at baseline commit `f1143fe83d585841f4871a8b467e501653b9948c`. The audited tree contained the README, backend environment/dependency files, Blueprint, Market Truth and foundation architecture documents. It contained no authentication application source, credential/session/OTP model, auth API implementation, recovery implementation or auth-specific test suite. The backend dependency list contained Django, Django REST Framework, psycopg and python-dotenv only. The environment example contained no authentication-provider credentials.

This is a historical inventory observation, not a prescription to add a dependency or provider. The design remains technology-independent where practical and assumes the existing Django/DRF/PostgreSQL platform baseline only as a future implementation context.

Relevant source contracts:
- F0.1.1: global identity; authenticate first; resolve Business; validate active membership; authorize; establish request-scoped tenant context. Client-supplied Business ID is not authority.
- F0.1.2: Neon PostgreSQL, shared application schema, UUID identifiers, UTC timestamptz persistence, explicit business timezone, short transactions and secret separation.
- F0.1.3: global User, identifier uniqueness/verification, immutable identity rules, membership/Owner invariants and account deactivation preservation.
- Blueprint: versioned `/api/v1/auth/` API boundary, offline-first POS, provider isolation, transaction integrity and auditability.

---

## 3. Inherited F0.1.3 constraints — immutable in this checkpoint

1. `accounts_user` is a global identity; it has no `business_id`.
2. Core User profile fields are `display_name`, nullable `email`, nullable `phone_e164`, `is_active`, `created_at`, `updated_at`.
3. At least one of email or phone must be verified to satisfy the F0.1.3 core identity invariant. F0.1.4 MVP login eligibility is narrower: a verified email is mandatory; a verified phone alone does not enable MVP login.
4. Non-NULL email and phone are globally unique. Email canonicalization is trimmed/case-folded; phone is normalized E.164. Database unique indexes remain the final concurrency-safe uniqueness authority.
5. Unverified identifiers reserve their values; inactive accounts retain identifiers.
6. Identifier change uses a separate pending candidate; verification precedes atomic claim. The existing identifier remains in place on conflict/failure.
7. WhatsApp contact is not automatically a verified login phone.
8. Passwords, OTPs, recovery tokens and provider secrets do not belong in ordinary User profile fields.
9. Global authentication alone grants no Business access.
10. Current User, Business and BusinessMembership activity must be checked for tenant operations. Stale token role claims cannot bypass membership suspension/revocation.
11. A User may hold multiple BusinessMembership rows and different roles per Business.
12. Account deactivation does not delete memberships or business data.
13. F0.1.3 last-active-Owner, membership, outlet-access and immutable identity constraints remain binding.
14. CORE-11 platform support access remains separate, purpose-bound, time-bounded and audited; no implicit support bypass is introduced.

Any contradiction requires a formal architecture change request and owner approval; it must not be silently introduced in F0.1.4.

---

## 4. Recommended architecture

### 4.1 Trust boundaries

The proposed flow is:

```
Unauthenticated client
   |
   | registration / login / recovery / challenge
   v
Authentication API boundary
   |
   +--> Global User identity lookup
   +--> Credential verification
   +--> Purpose-bound challenge service
   +--> Session lifecycle service
   +--> Security event contract
   |
   v
Authenticated global User principal
   |
   | separately select Business context
   v
Membership + Business + Outlet validation
   |
   v
RBAC / object authorization (F0.1.5)
   |
   v
Tenant-scoped domain operation
```

Authentication establishes *who the caller is*. It does not establish which Business or Outlet they may access, nor what actions they may perform.

### 4.2 Proposed components (logical boundaries, not app/module mandates)

- **Identity registry:** resolves the global User and canonical identifiers.
- **Credential authority:** verifies password credentials and credential status.
- **Challenge authority:** creates, delivers through an adapter, verifies and consumes purpose-bound challenges.
- **Session authority:** creates, rotates, lists and revokes sessions.
- **Account lifecycle coordinator:** applies account-state transitions and their session/membership effects.
- **Security event publisher:** emits the event contract later persisted through F0.1.7.
- **Delivery adapter:** provider-neutral logical boundary; email delivery is the only enabled authentication channel in MVP. SMS/other channels are future extensions and are not active fallbacks.

No provider, package or new dependency is selected by this design candidate.

### 4.3 Owner-approved MVP authentication posture

**Approved decision (2026-12-16):** verified email is the only MVP login identifier; password is required for every routine login; email OTP is required for signup verification, first/untrusted-device or elevated-risk login, password recovery, verified-email change and explicitly classified sensitive actions. Email OTP is risk-based and is not an unconditional second factor on every routine trusted-device login. Phone remains optional unverified contact data and is not a login, recovery or step-up channel. OAuth, passkeys, TOTP, SMS, WhatsApp OTP, backup codes and passwordless login are excluded from MVP.

Rationale:
- Password authentication avoids making every routine login dependent on email delivery.
- Email OTP supplies a purpose-bound proof for registration, recovery, new/untrusted devices, elevated-risk events and sensitive account actions.
- The risk-based policy must remain explicit and testable; a remembered-device marker is only a revocable convenience/risk signal, never identity proof.
- Email delivery failure never permits fallback to phone, SMS or WhatsApp and never bypasses required verification.

---

## 5. AUTH-01–AUTH-18 consolidated decision record

| ID | Approved MVP decision | Alternatives / trade-off | Owner status |
|---|---|---|---|
| AUTH-01 Login identifiers | Verified email only in MVP; exactly one email submitted per login. Phone is not a login identifier in MVP. | SMS/phone login is deferred until end-to-end channel design is approved. | Owner-approved |
| AUTH-02 Primary factor | Password is the primary factor for every routine login. | Passwordless and passkey-first are deferred. | Owner-approved |
| AUTH-03 Signup verification | Verified email is mandatory for MVP signup/login eligibility; phone remains optional. | Preserves nullable core User fields; phone-only login is deferred. | Owner-approved |
| AUTH-04 Login step-up | Email OTP on first/untrusted device, elevated-risk login and defined sensitive actions; no OTP on routine trusted-device login absent risk trigger. | Every-login OTP is not selected for MVP. | Owner-approved |
| AUTH-05 OTP delivery | Email only in MVP through provider-neutral delivery boundary; SMS is future design; WhatsApp excluded. | No silent fallback to an unverified or unsupported channel. | Owner-approved |
| AUTH-06 OTP policy | 8-digit cryptographically random code; 5-minute validity; 5 verification attempts; 60-second resend cooldown; one active challenge per User + purpose + destination; keyed digest, single-use and purpose-bound. | Rolling send/verify quotas remain versioned controls; pre-production tuning is required. | Owner-approved design direction |
| AUTH-07 Password policy | 12–128 Unicode code points; maximum UTF-8 encoded size 512 bytes; no silent trim/normalization/truncation; Argon2id. | Password limits owner-approved; hashing parameters benchmarked before deployment. | Owner-approved |
| AUTH-08 Session model | Opaque random bearer credentials backed by server-side session records; store only token digests; short-lived access credential plus rotating refresh credential. | JWT reduces lookup dependency but complicates immediate revocation and stale authorization. | Owner-approved — 2026-12-16 |
| AUTH-09 Session lifetime | Access 15 minutes; refresh idle 7 days and absolute 30 days; rotate on use; revoke family on replay; logout current and logout-all supported. | Longer refresh reduces re-login but increases stolen-token exposure. | Owner-approved — 2026-12-16 |
| AUTH-10 Account lifecycle | User core `is_active` remains authoritative enabled/disabled gate; separate AccountLifecycle and SecurityHold records carry lifecycle/restriction state; no duplicate competing active flag. | Requires transactionally maintained lifecycle invariants. | Owner-approved — 2026-12-16 |
| AUTH-11 Recovery | Verified-email challenge + password reset; no phone/SMS/WhatsApp fallback in MVP; all-channel loss requires separately approved high-assurance support recovery. | No knowledge-question or informal operator bypass. | Owner-approved |
| AUTH-12 Identifier changes | Email change only in MVP: pending candidate, verify new email, notify old email, atomically claim, preserve old email on failure, revoke sessions/device markers. Phone remains optional unverified contact data; phone verification/change-auth flow deferred. | Immediate replacement risks lockout and identifier hijack. | Owner-approved design direction |
| AUTH-13 MFA/passkeys/OAuth | MVP: password + risk-based email OTP; no OAuth, passkeys or TOTP in initial scope. Design extension points only. | OAuth adds account-linking and provider outage risks; passkeys require recovery support. | Owner-approved — 2026-12-16 |
| AUTH-14 Abuse controls | Layered action-specific throttling, generic public responses, progressive delays and no permanent account lockout from unauthenticated attempts. | Exact deployment thresholds require threat/traffic validation before production. | Remediation design documented |
| AUTH-15 Security notifications | Mandatory security email to the current verified email for defined critical events; old and new verified emails notified after successful email change; asynchronous delivery; never include secrets. | Provider failure does not reverse committed security state. | Owner-approved — 2026-12-16 |
| AUTH-16 Audit/retention | F0.1.4 defines event semantics, minimum envelope and append-oriented catalogue; F0.1.7 owns durable audit/outbox implementation; numeric retention periods require legal/compliance approval. | Avoids duplicate infrastructure and invented legal retention durations. | Owner-approved — 2026-12-16 |
| AUTH-17 Device/session visibility | User-owned session/device inventory, remote revocation, coarse metadata and approximate location only when reliable; no invasive fingerprinting. | Improves user control while minimizing privacy footprint. | Owner-approved — 2026-12-16 |
| AUTH-18 Closure/deletion | Separate deactivation, closure request, closure and legally permitted erasure/pseudonymization; preserve memberships and business/financial history; last-active-Owner protections apply. | No routine hard delete or blanket cascade. | Owner-approved |

All seven remaining decision areas AUTH-08/09/10/13/15/16/17 were explicitly approved by the owner without amendment on 2026-12-16. The statuses in this table record that approval; implementation remains prohibited by the project-wide gate.

---

## 6. Identity and registration contract

### 6.1 Identifier normalization

- Email: trim surrounding whitespace; canonical comparison uses case-folded form consistent with F0.1.3. Preserve a display form separately if required by product.
- Phone: parse and normalize to E.164 before lookup or claim. Do not infer country code from arbitrary ambiguous input; registration UI/API must collect or establish country context explicitly.
- Reject malformed identifiers before challenge creation.
- Never use display name, Business name, WhatsApp contact or client-provided User ID as authentication proof.
- MVP login accepts exactly one email field; phone is not accepted as a login identifier. Reject requests that submit both email and phone or attempt phone-only login.

### 6.2 Signup flow

Recommended sequence:
1. Client submits display name, email and password; phone may be supplied only as optional contact data.
2. Server canonicalizes email and validates the owner-approved password policy.
3. Server checks identifier availability without disclosing another account's existence.
4. Server creates a pending identity/account record and a purpose-bound verification challenge in one controlled transaction boundary.
5. Challenge delivery is queued through the provider-neutral delivery boundary; response does not reveal provider secrets.
6. User submits the challenge.
7. Server verifies expiry, purpose, exact email destination, attempt budget and single-use status; atomically consumes challenge and marks the email verified.
8. Account becomes eligible for MVP login only when the email is verified, User.is_active is true, and no lifecycle/security restriction blocks authentication. The inherited F0.1.3 at-least-one-verified rule remains the core identity baseline.
9. User receives a generic success response and a security notification where appropriate.

Duplicate signup and race handling:
- Unique database constraints are final authority.
- Concurrent claims may produce one winner only.
- Losing request receives a generic response; never overwrite or merge accounts automatically.
- A retry must not create multiple active challenges or multiple User identities for the same canonical identifier.
- Unverified identifiers continue to reserve their values per F0.1.3. Expired verification does not silently release the identifier. Any release policy requires a separate owner-approved lifecycle rule.

### 6.3 Pending registration state

The design must distinguish:
- identity/account record exists;
- identifier is verified;
- account is active and login-eligible.

The User core schema remains the F0.1.3 contract. Verification and pending registration metadata belong in a separate logical verification record, not new ad hoc User profile secrets.

A pending/unverified account cannot obtain a normal authenticated session or access Business resources. A narrowly scoped verification challenge is not an authenticated application session.

### 6.4 Enumeration resistance

Signup, login, resend and recovery responses must not reveal whether an email/phone is registered, active, pending, suspended or associated with a Business. Public response wording and broadly comparable processing behavior should be consistent. Internal audit events may record the actual outcome under restricted access.

---

## 7. Password and credential lifecycle

### 7.1 Password policy recommendation

- Minimum 12 Unicode code points; support passphrases and spaces.
- Maximum 128 Unicode code points and maximum 512 UTF-8 encoded bytes.
- Reject malformed Unicode and oversized request bodies before hashing.
- Do not impose arbitrary upper/lowercase/digit/symbol composition rules.
- Block known-compromised/common passwords using a privacy-preserving screening method where operationally available.
- Do not silently trim, normalize, case-convert or truncate passwords. Count Unicode code points consistently and encode validated input as UTF-8 bytes for Argon2id.
- Password change requires current password or a recent step-up challenge.
- Password reset uses a single-use, short-lived recovery challenge and does not reveal account existence.
- Passwords are never logged, emailed, returned in API responses or stored reversibly.

### 7.2 Hashing

**Recommendation:** Argon2id for new password hashes, with memory/time/parallelism parameters benchmarked on the actual deployment class and reviewed periodically. Use a vetted maintained implementation; do not design a custom password hashing function. Store algorithm/version/parameters with the encoded hash so parameters can be upgraded after successful authentication.

If runtime constraints prevent Argon2id, any alternative requires explicit security review and owner approval. Hashing parameters are deployment configuration, not hard-coded assumptions in this design.

### 7.3 Credential events

Password creation, change, reset, failed verification and suspected compromise produce security events. Raw passwords, hashes, reset secrets and OTPs must never appear in event payloads or logs.

After password reset/change:
- revoke all other active sessions; current session behavior must be explicit (recommended: revoke all and require fresh login);
- invalidate outstanding password-reset challenges;
- notify verified destinations;
- do not modify BusinessMembership or Business ownership automatically.

---

## 8. OTP and challenge lifecycle

### 8.1 Purpose taxonomy

Every challenge is bound to exactly one purpose:
- `SIGNUP_VERIFY_EMAIL`
- `LOGIN_STEP_UP`
- `PASSWORD_RESET`
- `IDENTIFIER_CHANGE_NEW_DESTINATION`
- `SENSITIVE_ACTION_REAUTH` (only where another module explicitly requires it)

A challenge for one purpose cannot satisfy another purpose. A challenge is bound to a User where known, destination, flow/session context where relevant, creation time, expiry and attempt budget.

### 8.2 Proposed security parameters

| Parameter | Proposed value |
|---|---:|
| Code | 8 decimal digits, generated by a cryptographically secure random generator |
| Validity | 5 minutes |
| Verification attempts | 5 maximum per challenge |
| Resend cooldown | 60 seconds |
| Active challenge | At most one current challenge per User + purpose + destination |
| Resend policy | Supersede prior challenge; old code immediately invalid |
| Single use | Atomic consume on successful verification |
| Storage | Keyed HMAC/digest with server-held secret; never plaintext |
| Transport | TLS only; code excluded from URL/query string and logs |

Limits must also apply across rolling windows by account, destination, IP/network signal and provider route. Proposed starting caps for deployment tuning: no more than 5 challenge sends per destination per 15 minutes and 10 per 24 hours; no more than 10 verification failures per account per 15 minutes before progressive delay/risk escalation. These are proposed values, not operationally validated limits.

### 8.3 Challenge state machine

```
CREATED → DISPATCH_PENDING → SENT
   |              |            |
   |              |            +→ VERIFIED (terminal)
   |              +→ DELIVERY_FAILED
   +→ EXPIRED

SENT → SUPERSEDED (resend/new flow)
SENT → LOCKED (attempt budget exhausted)
SENT → EXPIRED
```

- Delivery failure does not mark the destination verified.
- Provider delivery acknowledgement is not proof of user possession.
- Verification must check the challenge record and atomically mark it consumed.
- Replayed, expired, superseded, locked or wrong-purpose codes fail.
- Repeated requests must not extend expiry indefinitely.
- Provider callbacks must be authenticated and correlated; callbacks cannot directly verify a user without user-submitted proof.

### 8.4 Delivery outage

- Do not weaken verification or step-up because a provider is unavailable.
- Return a generic retryable response without exposing provider internals.
- Apply bounded retries through the future delivery/outbox design; avoid duplicate sends.
- MVP has no alternate authentication challenge channel. Do not fall back to phone, SMS or WhatsApp when email delivery fails.
- Recovery when all verified channels are inaccessible follows AUTH-11, not an improvised support bypass.

---

## 9. Login and step-up state machine

### 9.1 Routine login

1. Accept exactly one canonical email plus password; reject phone-only or ambiguous dual-identifier login requests.
2. Resolve global User without revealing existence.
3. Verify password using the stored hash parameters.
4. Confirm the exact submitted email is individually verified, User.is_active is true, and lifecycle/security restrictions permit authentication.
5. Evaluate risk and device trust signals.
6. If no step-up required, create a session and return credentials.
7. If step-up required, create a short-lived, purpose-bound challenge; do not issue a full application session until completed.
8. On successful step-up, create the session and emit login/session events.

### 9.2 Step-up triggers (recommended)

Require email OTP step-up for:
- first login from a newly observed device/browser profile;
- suspicious login pattern or elevated risk signal;
- password reset completion when the flow requires a new proof;
- sensitive credential/identifier changes;
- explicit security policy requiring recent authentication.

Do not treat a remembered device as proof by itself. Remembered-device state is a convenience/risk signal only, revocable and time-bounded.

### 9.3 Login states

```
ANONYMOUS
   |
   v
PRIMARY_CREDENTIAL_CHECK
   | failure → generic failure + throttling
   | success
   v
ACCOUNT_ELIGIBILITY_CHECK
   | inactive/unverified → generic denial
   | eligible
   v
RISK_EVALUATION
   | step-up required → CHALLENGE_PENDING
   | no step-up
   v
SESSION_ISSUED
   |
   +→ REFRESHED / REVOKED / EXPIRED
```

No Business ID or role supplied by the client is accepted as part of the authentication proof. Business selection occurs after authentication through a separately authorized flow.

---

## 10. Session architecture and lifecycle

### 10.1 Recommended model

Use opaque, cryptographically random bearer credentials with server-side session state. The client receives a short-lived access credential and a separate rotating refresh credential. Persist only keyed digests/hashes of credentials; raw secrets are returned once and never stored or logged.

A session record is logically associated with:
- session ID;
- global User ID;
- access-token digest and expiry;
- refresh-token digest/family and expiry;
- created, last-used, idle-expiry and absolute-expiry timestamps;
- coarse device/client label and user-agent summary;
- limited IP metadata or privacy-preserving representation;
- revocation timestamp/reason;
- authentication method and step-up timestamp;
- risk/remembered-device metadata where justified.

Exact schema, indexes and retention are deferred to implementation and F0.1.7 review.

### 10.2 Proposed lifetimes

- Access credential: 15 minutes.
- Refresh idle expiry: 7 days.
- Refresh absolute expiry: 30 days.
- Refresh rotation: every successful refresh.
- Refresh replay: revoke the entire token family and require fresh authentication.
- Idle expiry: extend only on valid authenticated activity according to policy; absolute expiry never extends.
- Device remembrance: separate revocable marker, proposed maximum 30 days, not an authorization credential.

These are initial recommendations and must be load/security tested before production configuration.

### 10.3 Revocation and authorization freshness

- Logout revokes the current session.
- Logout-all revokes every active session for the User.
- Password reset/change, identifier change, account suspension/deactivation and suspected compromise revoke sessions according to the event matrix below.
- User `is_active` is checked on authenticated requests.
- Session validity does not grant Business access.
- Every tenant operation validates current BusinessMembership, Business and relevant Outlet status and applies F0.1.5 permissions. Do not trust role/outlet claims embedded in a token.
- Session cache, if later introduced, must have bounded staleness and reliable invalidation. It cannot weaken immediate security revocation requirements.
- Session credentials are never accepted as proof of an offline POS device identity. Offline device credentials are a separate checkpoint.

### 10.4 Business switching

A User may belong to multiple Businesses. The authenticated session remains global. Each Business-scoped request must carry a selected Business context, which the server validates against current active membership and Business status. Outlet context is separately validated. Switching Business must not mint or mutate a User identity or silently inherit the previous Business's permissions.

---

## 11. Account lifecycle and security holds

### 11.1 Recommended lifecycle semantics

| State/condition | Meaning | Login behavior | Tenant behavior |
|---|---|---|---|
| Pending verification | User record exists but no verified identifier yet | No normal session | No access |
| Active | User `is_active=true`, verified email present, and no lifecycle/security restriction | Eligible for email + password authentication, subject to risk-based step-up | Still requires active membership/Business/Outlet and permission |
| Suspended/deactivated | User `is_active=false` | Denied; sessions revoked | Denied for all tenant operations |
| Security hold | Separate authoritative restriction; not a competing User active flag | Denied; no login/session issuance until authorized release | No tenant access until cleared |

The User core `is_active` field remains the authoritative account enabled/disabled gate. Do not add an independent account status field that can contradict it without an explicit F0.1.3 change request.

Lifecycle record invariants: ACTIVE requires User.is_active=true; DEACTIVATED, CLOSURE_REQUESTED, CLOSED, ERASURE_PENDING and ERASURE_COMPLETED require User.is_active=false. A security hold is independent and may coexist with any lifecycle state, but blocks authentication until released.

Allowed lifecycle transitions: ACTIVE → DEACTIVATED or CLOSURE_REQUESTED; DEACTIVATED → ACTIVE or CLOSURE_REQUESTED; CLOSURE_REQUESTED → DEACTIVATED (request withdrawn before closure, through controlled reactivation checks) or CLOSED; CLOSED → ERASURE_PENDING → ERASURE_COMPLETED. CLOSED and ERASURE_COMPLETED are not self-reactivatable. CLOSURE_REQUESTED immediately disables login, sets User.is_active=false, revokes sessions and invalidates challenges. Cancellation is allowed only before CLOSED and is processed as a guarded reactivation.

No transition may violate the F0.1.3 last-active-Owner invariant. Any ownership transfer must complete first.

### 11.2 Who may change state

- User may request self-deactivation/closure through authenticated, recently reauthenticated flow and email OTP where required; lifecycle transitions follow Section 27.
- Platform security/operator action requires the separately designed platform support/admin workflow, purpose-bound and audited.
- Business Owner/Admin cannot deactivate a global User account merely because their membership in one Business should end; they use membership lifecycle controls in F0.1.6.
- Membership suspension/revocation is not global account suspension.
- Reactivation requires an authorized, audited process and may require fresh credential verification.

### 11.3 Effects

On User deactivation/suspension:
- deny new sessions;
- revoke all active sessions and outstanding authentication challenges;
- preserve User, membership, Business and financial history;
- preserve the F0.1.3 last-active-Owner invariant; do not permit a transition that leaves an active Business without an active Owner;
- record actor, reason category, timestamp and correlation in security/audit event contract.

---

## 12. Password recovery and lost-access handling

### 12.1 Standard password reset

1. User submits one email address.
2. API returns the same generic response whether or not the account exists.
3. If eligible, server creates a purpose-bound reset challenge only for that exact already verified email destination.
4. User proves possession of the verified destination.
5. Server permits password replacement only after valid single-use challenge and any required risk checks.
6. Reset challenge is atomically consumed; outstanding reset challenges are invalidated.
7. All active sessions and refresh-token families are revoked.
8. User is notified through verified destinations.

No reset link/token may contain a raw User ID or long-lived reusable secret. If a link-based flow is selected in implementation, use a high-entropy single-use secret, hash at rest, strict expiry, HTTPS, no third-party referrers, and no secret logging.

### 12.2 Loss of all verified identifiers

MVP must not offer a weak fallback based on display name, Business name, date of birth, invoice details, publicly available data or knowledge questions.

Recommended disposition:
- User is directed to a controlled manual recovery process.
- Manual recovery workflow and privileged support identity proof are deferred to F0.1.8.
- Until that workflow is approved and available, no support agent may bypass verification or directly change credentials/identifiers.
- Emergency access policy must be documented before production launch; it cannot be improvised.

### 12.3 Suspected compromise

Provide a controlled session-revocation/recovery path. Revoke sessions, invalidate challenges, require credential reset and notify verified channels. Preserve evidence with minimal sensitive metadata and escalate to the platform security workflow.

---

## 13. Verified identifier change

### 13.1 Change sequence

1. Authenticated User requests an email change and completes recent password reauthentication.
2. Candidate email is canonicalized and checked for global availability.
3. Candidate email is stored separately as pending; the existing verified email remains unchanged and usable.
4. An email OTP is sent only to the candidate email.
5. On valid proof, the system atomically claims the candidate under global uniqueness constraints and updates the User's verified email.
6. Notify the old verified email and new email.
7. Revoke all active sessions and remembered-device markers; the User must log in again with the new email.
8. Expired/failed/conflicting candidate is discarded; old email remains unchanged.

Phone is optional contact data only in MVP. A phone value may be stored as unverified contact data subject to E.164 normalization and global uniqueness, but F0.1.4 does not provide phone-verification challenges, SMS delivery or phone-based authentication. A phone contact update never replaces or weakens the verified-email login requirement.

### 13.2 Edge cases

- Candidate email already belongs to another User: fail without account merge or disclosure.
- Two Users claim the same candidate email concurrently: database uniqueness authority chooses one; loser retains old verified email.
- User loses access to the old email while a change is pending: candidate proof alone does not bypass risk policy; use the separately approved recovery process.
- A User must retain a verified email to remain MVP login-eligible; removing the only verified email is prohibited until a replacement email is verified and atomically claimed.
- Phone contact updates do not verify phone ownership and cannot be used for login/recovery/step-up in MVP.
- Email/phone reassignment is never automatic on account closure or inactivity; identifier release requires an explicit retention/release policy and owner approval.

---

## 14. Session/device inventory and notifications

### 14.1 User-visible session inventory

Expose active/recent sessions with:
- coarse client/device label;
- created and last-used timestamps;
- approximate location derived from IP only if justified and clearly labeled as approximate;
- current-session marker;
- revocation action.

Do not store or expose invasive browser fingerprinting by default. User-agent and IP metadata are security signals, not reliable identity proof.

### 14.2 Notifications

Recommended notification events:
- new login or new device;
- suspicious login/blocked attempt where useful;
- password created/changed/reset;
- identifier change requested/completed;
- session revoked or logout-all;
- account suspended/reactivated/closed;
- repeated recovery or challenge abuse where safe to notify.

Notifications must not include passwords, OTPs, refresh/access tokens, recovery secrets or unnecessary sensitive metadata. Delivery failure must not reverse a completed security action. F0.1.7 defines reliable event delivery and retry; provider templates/channels are separately designed.

---

## 15. AUTH API contract inventory (design only)

All routes are versioned under `/api/v1/auth/`. Exact HTTP methods and path naming are proposed; final route naming can be normalized during API-wide conventions in F0.2 without changing semantics.

| Proposed endpoint | Authentication | Purpose / contract |
|---|---|---|
| `POST /register` | Public | Create pending identity and start verification; generic response |
| `POST /verify` | Challenge-bound | Verify signup challenge; single-use |
| `POST /resend-verification` | Public / flow-bound | Resend under strict cooldown and generic response |
| `POST /login` | Public | Verify one identifier + password; either issue session or return step-up-required flow |
| `POST /login/step-up` | Challenge-bound | Complete required OTP step-up and issue session |
| `POST /refresh` | Refresh credential | Rotate refresh credential and issue new access credential |
| `POST /logout` | Authenticated | Revoke current session |
| `POST /logout-all` | Authenticated + recent auth | Revoke all sessions |
| `GET /sessions` | Authenticated | List current User's sessions only |
| `DELETE /sessions/{session_id}` | Authenticated + ownership check | Revoke one session |
| `POST /password/forgot` | Public | Start generic recovery response |
| `POST /password/reset` | Recovery challenge-bound | Set new password; revoke sessions |
| `POST /password/change` | Authenticated + recent auth | Change password; revoke other/all sessions |
| `POST /identifiers/change` | Authenticated + recent password reauthentication | Start pending email change only |
| `POST /identifiers/verify-change` | Email challenge-bound | Verify candidate email and atomically claim |
| Phone contact update | Separate profile contract in F0.2 | Optional unverified contact-data update only; no phone verification or authentication effect in F0.1.4 MVP |
| `GET /me` | Authenticated | Return minimal global profile and verification state; no Business role authority |
| `POST /account/deactivate` | Authenticated + recent auth + email OTP | Request controlled self-deactivation |
| `POST /account/reactivation-request` | Public / controlled | Begin controlled reactivation; generic response |
| `POST /account/closure-request` | Authenticated + recent auth + email OTP | Request closure; immediately disable login and revoke sessions; closure completion follows ownership/legal/retention checks |
| `POST /account/closure-request/cancel` | Authenticated recovery/reactivation flow + email proof | Withdraw closure request before CLOSED; guarded reactivation only |
| `GET /account/lifecycle` | Authenticated or controlled flow reference | Return caller-safe lifecycle state; never expose internal hold/investigation details |

### 15.1 Common request/response rules

- JSON over HTTPS only.
- Strict input validation, payload size limits and content-type checks.
- Never accept `user_id`, `business_id`, role or outlet permissions as proof of identity.
- Never return password hash, challenge digest, raw OTP, session digest, refresh token family internals or provider secrets.
- Session credentials are returned only on successful login/refresh and never echoed.
- Use stable machine-readable error codes and generic public descriptions.
- Include a request/correlation ID in responses for support without disclosing internal account state.
- Apply rate limits before expensive credential operations.
- No secret in URL, query string, analytics or logs.
- CSRF protection is required if browser cookies are used; bearer-token clients still require TLS, secure storage and origin/CORS controls. The exact cookie-vs-header transport must be resolved in F0.2 client/API conventions before implementation.

### 15.2 Proposed error taxonomy

| Code | Meaning | Public behavior |
|---|---|---|
| `AUTH_INVALID_CREDENTIALS` | Identifier/password mismatch or unavailable account | Generic unauthorized |
| `AUTH_VERIFICATION_REQUIRED` | Signup verification incomplete | Generic next-step response where safe |
| `AUTH_STEP_UP_REQUIRED` | Additional challenge required | Return short-lived flow reference, not session |
| `AUTH_CHALLENGE_INVALID` | Invalid/expired/replayed/wrong-purpose challenge | Generic challenge failure |
| `AUTH_RATE_LIMITED` | Request throttled | Retry guidance without account disclosure |
| `AUTH_SESSION_EXPIRED` | Access/session expired | Re-authenticate/refresh as permitted |
| `AUTH_SESSION_REVOKED` | Session revoked | Re-authenticate |
| `AUTH_ACCOUNT_UNAVAILABLE` | User inactive/security hold | Generic unauthorized |
| `AUTH_IDENTIFIER_UNAVAILABLE` | Candidate identifier cannot be claimed | Generic conflict response |
| `AUTH_RECOVERY_UNAVAILABLE` | No permitted recovery route | Generic support/recovery guidance |
| `AUTH_VALIDATION_ERROR` | Malformed request | Field-level validation without identity disclosure |

HTTP status mapping and exact response envelopes are subject to F0.2 API-wide contract design. The semantic distinctions above must remain stable.

---

## 16. Logical data contracts (not schema/DDL)

The following logical records are recommended. Physical schema, columns, indexes, retention, foreign keys and migration order are not authorized here.

| Logical record | Purpose | Key invariants |
|---|---|---|
| User (F0.1.3) | Global identity/profile | No tenant ID; global canonical identifier uniqueness; F0.1.3 requires at least one verified identifier; F0.1.4 MVP login additionally requires verified email |
| AccountLifecycle | Account lifecycle state and transition history | User-bound; no competing enabled boolean; transitions must remain consistent with User.is_active; closure/erasure guarded by Owner and retention invariants |
| SecurityHold | Independent authentication restriction | User-bound; authorized actor/reason/review/release history; active hold blocks login/session and tenant access; no auto-release on expiry |
| IdentifierReservation | Optional retention-safe identifier reservation after approved erasure | Canonical identifier protected against reuse where policy requires; no automatic release; physical design and legal basis require separate review |
| Credential | Password credential material | One current credential per User in MVP; encoded Argon2id hash only; no plaintext; credential version/change timestamps |
| IdentifierVerification | Verification state for identifiers | MVP email verification is required for login; phone verification challenge lifecycle is deferred; cannot bypass global unique claim |
| PendingIdentifierChange | Candidate identifier transition | Separate candidate; one controlled pending change per identifier type/User; atomic claim; old value preserved |
| AuthChallenge | OTP/reset/step-up challenge | Purpose/destination/User/flow bound; digest only; expiry/attempt count/state; single-use |
| AuthSession | Server-side session and token family | User-bound; hashed secrets; expiry/rotation/revocation; no Business authorization authority |
| SecurityDevice | Optional remembered-device signal | User-bound, revocable, expiry; never a factor by itself |
| SecurityEvent (contract; storage F0.1.7) | Auth/account security event | Structured, append-oriented, minimized metadata; correlation and actor/subject |
| DeliveryAttempt (shared provider/outbox design) | Challenge notification delivery | Provider-independent outcome; no secret or OTP persisted in event/log |

### 16.1 Relationship and ownership

- All authentication records are global User-owned records, not Business-owned tenant data.
- User ID references the F0.1.3 global User.
- No Business ID is required to authenticate.
- Business context is added only after authentication and validated through current membership.
- Session and challenge records cannot carry authoritative role/Outlet permission claims.
- Security events may reference Business only when a genuine Business-scoped security event occurs; such reference does not grant tenant access.

---

## 17. Security event contract and F0.1.7 dependency

F0.1.4 defines required event semantics; F0.1.7 defines shared event storage, outbox, idempotency and retention mechanics.

### 17.1 Required event catalogue

- `auth.registration.started`
- `auth.identifier.verified`
- `auth.login.succeeded`
- `auth.login.failed`
- `auth.step_up.required`
- `auth.step_up.succeeded`
- `auth.challenge.created`
- `auth.challenge.delivery_failed`
- `auth.challenge.failed`
- `auth.challenge.consumed`
- `auth.password.created`
- `auth.password.changed`
- `auth.password.reset`
- `auth.identifier.change_requested`
- `auth.identifier.changed`
- `auth.session.created`
- `auth.session.refreshed`
- `auth.session.revoked`
- `auth.session.replay_detected`
- `auth.logout_all`
- `account.deactivated`
- `account.reactivated`
- `account.security_hold`
- `account.security_hold_cleared`

### 17.2 Minimum event envelope

- event ID and event type;
- occurred-at UTC timestamp;
- actor User ID when authenticated;
- subject User ID;
- outcome and reason category;
- request/correlation ID;
- session ID reference where applicable (never raw token);
- coarse client/device reference;
- minimized IP/network metadata where justified;
- source channel (web/POS/API/support) without trusting client-supplied identity;
- schema/version marker.

Do not include password, OTP, token, recovery secret, full credential hash, provider API secret or unnecessary PII. F0.1.7 must define tamper-resistance, retention, access controls and transactional delivery guarantees.

---

## 18. Threat model and mitigations

| Threat | Required controls | Detection / response |
|---|---|---|
| Credential stuffing/password spray | Per-account/IP/network throttling, breached-password blocklist, Argon2id, generic errors | Failed-login event patterns; progressive delay/risk escalation |
| OTP brute force | 8-digit random code, attempt cap, keyed digest, short expiry, multi-dimensional throttles | Challenge failure thresholds; invalidate challenge |
| OTP replay | Atomic single-use consume; purpose/destination binding; supersede on resend | Replay event; reject without state change |
| Account enumeration | Generic responses and comparable processing paths for signup/login/recovery/resend | Monitor anomalous probing without exposing account state |
| Email compromise | Step-up, notifications, session inventory, recovery protections | Alert on new device/identifier/password changes |
| SIM swap | Do not use WhatsApp/SMS as default login/recovery factor in MVP | Escalate high-risk phone changes; future risk signals |
| Session theft | Opaque random tokens, hash at rest, TLS, short access TTL, refresh rotation, replay detection | Revoke token family and notify |
| Incomplete logout | Server-side revocation and User/session status checks | Test revocation across clients and caches |
| Stale membership/role | Revalidate membership, Business and Outlet; F0.1.5 permissions per request | Deny immediately after state change |
| Identifier race/reassignment | Pending candidate + DB uniqueness final authority + atomic claim | Conflict event; no automatic merge |
| Provider outage/duplicate delivery | Provider abstraction, bounded retries, idempotent delivery contract | Delivery failure event; no weaker verification |
| Forged provider callback | Authenticated callback/signature verification where provider supports it; correlate known delivery | Reject and audit invalid callback |
| Log/analytics leakage | Redaction rules, secret-free event contracts, restricted access | Secret scanning and log review |
| Support bypass | CORE-11 boundary; no direct support credential reset in this checkpoint | F0.1.8 privileged workflow and audit |
| Account deactivation bypass | User active check and session revocation | Regression after every state transition |

### 18.1 Risk acceptance

No Critical or High risk may remain silently open at design closure. Medium/Low residual risks require documented owner acceptance or a named mitigation checkpoint. Provider-specific risks cannot be closed until the actual provider and deployment design are reviewed.

---

## 19. Concurrency, idempotency and failure rules

1. Global identifier uniqueness is enforced by the F0.1.3 database constraints, not by pre-checks alone.
2. Signup, identifier claim, verification consume and session refresh must use atomic state transitions.
3. Concurrent OTP verification requests can consume a challenge only once.
4. Concurrent refresh requests must not both successfully rotate the same refresh token; one wins, the other is rejected and replay policy is applied.
5. Duplicate registration/resend/reset requests must be bounded and idempotent within a flow reference; they must not create unbounded active challenges.
6. Provider delivery retries use a stable delivery/idempotency reference defined by F0.1.7.
7. External delivery is not performed while holding a long database transaction. Persist intent/outbox state, commit, then dispatch.
8. Provider success does not equal challenge verification.
9. Failure to send notification must not roll back password reset, identifier claim or session revocation; delivery is retried/monitored separately.
10. If session state cannot be checked safely, fail closed for protected operations; do not accept expired or unverifiable credentials.
11. A database uniqueness conflict is a normal expected concurrency outcome and must not disclose the competing account.
12. All time comparisons use UTC timestamps; business timezone does not affect credential expiry.

---

## 20. Privacy, retention and operational controls

- Collect only security metadata needed to prevent abuse, investigate incidents and support user-visible session management.
- Avoid full device fingerprinting and indefinite IP retention.
- Separate authentication security logs from general application logs.
- Redact authorization headers, cookies, passwords, OTPs, reset links and provider credentials at every logging boundary.
- Restrict access to security events and session metadata.
- Define retention, legal hold, export and erasure behavior with F0.1.7 and privacy/compliance review.
- Secret rotation must be supported for HMAC challenge digests and other server-held keys; key versioning is required so rotation does not invalidate all live records unexpectedly.
- Backups must protect credential/session/challenge records and be included in recovery plans; restore procedures must consider revoking sessions created after the backup point.
- Monitor authentication success/failure rates, delivery latency/failures, throttling, refresh replay, session revocation and account-state changes without exposing secrets.
- Production alerts and thresholds are deployment deliverables; values must be calibrated with real traffic and provider capacity.

---

## 21. Cross-module integration contracts

### F0.1.1 — Tenant isolation
Authentication resolves global User only. Each Business request validates active Business, active membership, outlet scope and tenant-owned resource relationship. No client Business ID, JWT claim or remembered device replaces authorization. Session context must be request-scoped and cleared between requests/connections.

### F0.1.2 — Database architecture
Use shared PostgreSQL schema and UUID identity baseline. Persist timestamps in UTC. Keep transactions short; do not hold transactions during external provider calls. Challenge/session records are not stored in ordinary User fields.

### F0.1.3 — Core schema
Preserve global User, canonical email/E.164 uniqueness, identifier immutability/change flow, at-least-one-verified rule, User activity and last-active-Owner invariants. Any extra core User field or altered invariant requires a formal change request.

### F0.1.5 — RBAC and authorization
F0.1.4 proves global identity. F0.1.5 decides permissions. A session must not freeze role/permission claims as authority. Permission checks use current membership and role catalogue; role changes take effect according to F0.1.5 freshness contract.

### F0.1.6 — Invitation and membership lifecycle
Invitations are not signup verification and do not create an independent global identity. An invited email/phone must be matched to a verified global User under F0.1.6 policy. Membership suspension/revocation is separate from global account deactivation. Last active Owner rules remain binding.

### F0.1.7 — Audit/idempotency/outbox
F0.1.4 supplies event catalogue and minimum envelope. F0.1.7 supplies durable event persistence, outbox/inbox, idempotency and retention. Authentication state changes that require notification must publish reliable event intent.

### F0.1.8 — Platform support/admin
No support impersonation or direct identity override is authorized. Manual lost-access recovery, privileged support identity proof, break-glass access, approval and audit workflow must be designed there before production support operations.

### F0.2 — Core/API foundation
F0.2 resolves API envelopes, HTTP status conventions, cookie vs Authorization header transport, CORS/CSRF, request IDs, exception handling, health/readiness and shared configuration. It must not weaken F0.1.4 authentication semantics.

### Offline POS/device
Human User authentication and registered POS device authentication are distinct. Device keys, offline credentials, local unlock, revocation propagation and offline session expiry belong to the offline/device checkpoint. A human refresh token must not become a long-lived device credential.

### Customer/WhatsApp identity
Customer phone, WhatsApp recipient, consent and customer profile are separate from staff/business User login identity. Marketing opt-in is not authentication consent; a WhatsApp destination is not verified login identity by implication.

---

## 22. Proposed security regression matrix

These are design scenarios only. They have not been implemented or executed.

| IDs | Area | Required scenario coverage |
|---|---|---|
| AUTH-T001–T010 | Identifier normalization | Email trim/case-fold, phone E.164, malformed input, ambiguous dual identifier, duplicate canonical identifier, NULL handling, inactive identifier reservation |
| AUTH-T011–T020 | Registration | Valid signup, pending state, verified eligibility, duplicate signup, concurrent signup, delivery failure, resend supersession, expired verification, replay, unverified login denial |
| AUTH-T021–T035 | Password | Correct/incorrect password, long passphrase, boundary length, compromised password, hash upgrade, password change, reset, secret redaction, no plaintext persistence |
| AUTH-T036–T050 | OTP/challenge | Random generation contract, digest-at-rest, expiry, wrong purpose, wrong destination, attempt exhaustion, resend cooldown, superseded code, single-use atomic consume, concurrent verify, throttle dimensions |
| AUTH-T051–T065 | Login/step-up | Verified-email login, phone-login rejection, ambiguous identifier rejection, wrong credentials, inactive User, unverified email, new/untrusted device step-up, trusted-device signal, risk trigger, wrong OTP, provider outage, no session before step-up, generic enumeration response |
| AUTH-T066–T080 | Session | Issue, access expiry, refresh, rotation, concurrent refresh, replay family revocation, logout, logout-all, per-session revoke, expired refresh, stolen token response, digest-only storage, session list isolation, absolute expiry, idle expiry |
| AUTH-T081–T095 | Recovery | Generic forgot response, valid reset, invalid/expired/replayed reset, concurrent reset, reset invalidates sessions, notification failure, no verified destination, lost-all-access refusal, no knowledge-question bypass, reset rate limits |
| AUTH-T096–T110 | Identifier change | Candidate pending, new destination verification, old identifier preserved, conflict, concurrent claim, expiry, replay, notification old/new, retain at least one verified identifier, session revocation, no automatic account merge |
| AUTH-T111–T125 | Account lifecycle | Deactivation blocks login, revokes sessions, invalidates challenges, reactivation audit, security hold, membership remains, business data remains, membership suspension does not deactivate global User, last active Owner cannot be removed by account transition |
| AUTH-T126–T140 | Tenant boundary | Valid global login without membership gets no Business access; inactive Business denied; suspended membership denied; revoked membership denied; wrong Business denied; Outlet scope enforced; stale role claim ignored; cross-tenant cache/context isolation |
| AUTH-T141–T150 | Abuse/privacy | Enumeration, credential stuffing throttle, OTP spray, resend flood, IP/account combined limits, generic errors, secrets absent from logs, event minimization, support bypass denied, provider callback forgery |
| AUTH-T151–T160 | Reliability/integration | Delivery retries, duplicate callbacks, outbox failure/retry, event correlation, key rotation, database unavailable fail-closed, notification failure after successful security mutation, backup restore session policy, clock/UTC expiry boundaries, request correlation |

### 22.1 Required test assertions

- Assert both positive and negative behavior.
- Assert database state after failed and concurrent operations, not only HTTP response.
- Assert no raw OTP/password/session/recovery secret in database fields, logs, events or error responses.
- Assert one-time operations remain one-time under concurrency.
- Assert revocation is effective across all application instances and any future cache.
- Assert tenant access is denied even when a valid global session exists but membership/Business/Outlet conditions fail.
- Assert account lifecycle never violates F0.1.3 last-active-Owner invariant.
- Do not label this matrix “green” until a separately authorized implementation phase runs it and records evidence.

---

## 23. Open design dependencies and explicit deferrals

| Dependency | Required resolution | Owner |
|---|---|---|
| AUTH decision approval | Approve/amend AUTH-01–AUTH-18 recommendations | Product owner |
| F0.1.5 RBAC | Current membership/role/permission freshness and action authorization | F0.1.5 |
| F0.1.6 membership | Invitation-to-global-identity binding and membership lifecycle | F0.1.6 |
| F0.1.7 events | Durable security event, outbox, idempotency and retention | F0.1.7 |
| F0.1.8 support | Lost-all-identifiers recovery, support verification and break-glass controls | F0.1.8 |
| F0.2 API foundation | Cookie/header transport, CSRF/CORS, error envelope, shared request conventions | F0.2 |
| Offline POS | Device authentication, offline user unlock and revocation propagation | Offline/device checkpoint |
| Provider selection | Email provider, SMS future option, service levels, callbacks, costs and data location | Provider/integration design |
| Compliance review | Security-event and identifier retention/erasure obligations | Privacy/legal review |

No dependency is considered resolved merely because a later checkpoint is listed. Cross-module contract conflicts must be revisited before F0.1.4 closure.

---

## 24. Acceptance criteria for F0.1.4 closure

F0.1.4 may be marked **Approved / Closed** only when:
1. AUTH-01–AUTH-18 recommendations are explicitly approved, amended or deferred by the owner.
2. All inherited F0.1.1–F0.1.3 constraints are preserved.
3. Registration, verification, login, step-up, logout, session, recovery, identifier-change and account lifecycle flows are complete.
4. OTP generation/storage/expiry/attempt/replay/resend/delivery failure policies are unambiguous.
5. Password policy and password-hash upgrade strategy are specified.
6. Session issuance, storage, rotation, expiry, replay detection, revocation and tenant authorization freshness are unambiguous.
7. User deactivation and last-active-Owner invariants are consistent.
8. Identifier uniqueness, pending change and concurrent claim behavior are complete.
9. Threat model, anti-enumeration and abuse controls are complete.
10. API semantics, error taxonomy and F0.2 dependencies are documented.
11. Security event contracts and F0.1.7 dependencies are explicit.
12. Invitation, RBAC, support, offline-device and customer/WhatsApp boundaries are explicit.
13. Security regression matrix is reviewed; it is not misrepresented as executed.
14. Consolidated audit findings are remediated or explicitly owner-accepted.
15. Document and Master Index are fetched after update and verified.
16. Owner explicitly approves the final consolidated design.

---

## 25. Current status and exact next action

**Final status:** F0.1.4 Authentication & Account Lifecycle Design is **APPROVED / CLOSED**. All AUTH-01–AUTH-18 decision areas have owner-approved dispositions; the seven remaining decisions AUTH-08/09/10/13/15/16/17 were approved without amendment on 2026-12-16. The fresh consolidated audit in §27.25 passed with zero open findings. The owner explicitly approved formal closure on 2026-12-16.

**Closure boundary:** This is design-checkpoint closure only. It does not authorize implementation, test execution, provider setup, database changes, merge or branch promotion. AUTH-T001–T160 and AUTH-R01–R60 remain proposed regression scenarios, not executed tests.

**Next design checkpoint:** F0.1.5 — RBAC and Authorization Matrix may begin as design work under the project-wide design-first workflow. F0.1.4 remains a binding authentication contract for dependent checkpoints.

**Implementation authorization:** NOT GRANTED. No code, SQL, DDL, migration, database change, provider setup, API implementation, UI, test execution, deployment, merge or branch promotion is authorized.



---

## 26. Consolidated design audit — 2026-12-16

**Audit result:** **NOT PASSED — REMEDIATION REQUIRED**  
**Audit scope:** F0.1.4 v0.2 against F0.1.1, F0.1.2, F0.1.3, Blueprint v1.0, Market Truth v1.0, and the F0.1.4 scope/AUTH-01–AUTH-18 register.  
**Reviewed F0.1.4 blob:** `f5fb3ce16b153b7f2fe96bebf197b12a29a2454f`  
**Finding summary:** 0 Critical, 4 High, 7 Medium, 1 Low.  
**Execution status:** Documentation audit only. No application tests, code, SQL, migrations, provider calls or database changes were run or made.

### 26.1 Audit method

The review checked:
1. consistency with the immutable F0.1.3 User, identifier, membership and last-active-Owner decisions;
2. authentication proof versus identifier verification and account eligibility;
3. OTP purpose, delivery, recovery and step-up channel reachability;
4. password, session, refresh, revocation and device trust semantics;
5. account suspension, security hold, reactivation and closure lifecycle;
6. abuse controls, concurrency, event/audit and provider failure behavior;
7. tenant authorization freshness and F0.1.1/F0.1.2 trust boundaries;
8. completeness and traceability of the AUTH-T001–T160 proposed regression matrix.

### 26.2 Findings register

#### F14-A01 — HIGH — Login does not explicitly verify the submitted identifier

**Evidence:** AUTH-01 allows login with either email or phone. The login flow's eligibility check only requires that at least one identifier on the User is verified. It does not explicitly require the exact identifier submitted in that login request to be verified.

**Risk:** A User with one verified identifier and a second unverified identifier could potentially authenticate using the unverified identifier if it is accepted by identity lookup. This weakens the inherited CORE-01 rule's intended verification boundary.

**Required remediation:** For every login attempt, require the submitted canonical email/phone to be both owned by that User and individually verified. A different verified identifier on the same User must not authorize login using an unverified candidate. Apply the same exact-destination rule to recovery and any destination-based step-up. Add negative and concurrent regression scenarios.

**Closure evidence:** Explicit invariant in AUTH-01/login flow/API contract, plus regression cases for verified-email + unverified-phone and verified-phone + unverified-email.

#### F14-A02 — HIGH — Login identifier policy conflicts with OTP/recovery channel availability

**Evidence:** AUTH-01 permits verified email or verified phone login; AUTH-03 says email is preferred while phone verification may be enabled; AUTH-05 makes email the initial delivery channel and SMS a future adapter; AUTH-04 step-up and AUTH-11 recovery are email-challenge based.

**Risk:** A phone-only User can be eligible under CORE-01 and AUTH-01 but may have no supported route for mandatory step-up or password recovery. The document does not define whether phone-only signup/login is actually supported in MVP or what happens when a User has no verified email.

**Required remediation:** Choose one coherent MVP policy:
- either require verified email for MVP login/recovery/step-up and explicitly limit phone-only accounts from login until an SMS verification/delivery adapter is approved; or
- support phone as a login identifier in MVP and define SMS challenge delivery, verification, step-up, recovery, throttling, provider outage and fallback end-to-end.

The chosen policy must preserve F0.1.3's nullable email/phone core schema and the at-least-one-verified invariant; do not silently make both core fields mandatory.

**Closure evidence:** One unambiguous identifier/channel matrix across signup, login, step-up, reset, identifier change and outage handling, with positive/negative regression cases.

#### F14-A03 — HIGH — Account closure/deletion and identifier retention are not fully designed

**Evidence:** AUTH-18 distinguishes deactivation from closure/erasure and says business/financial records must be preserved, while the document defers retention/legal rules and states identifier release requires a separate owner-approved policy. No complete closure state machine or disposition matrix exists for User profile, credentials, identifiers, sessions, challenges, security events and memberships.

**Risk:** A closure request may be impossible to complete consistently, may retain personal data beyond its justified purpose, or may release a globally unique identifier while historical records and audit obligations still depend on identity continuity. It may also conflict with the F0.1.3 rule that inactive accounts retain identifiers.

**Required remediation:** Define distinct operations and state transitions for self-deactivation, account closure request, approved closure, legal/retention hold and erasure/pseudonymization where legally permissible. Specify which data is retained, erased, anonymized or access-restricted; how global identifiers remain reserved or are released; what happens to credentials/sessions/challenges; how BusinessMembership and last-active-Owner invariants are protected; and which decisions require F0.1.8/privacy/legal policy. Do not implement a hard-delete path in F0.1.4.

**Closure evidence:** Lifecycle/state table and per-data-category disposition matrix, with explicit unresolved legal policy items assigned to an owner/checkpoint.

#### F14-A04 — HIGH — Security-hold lifecycle is underspecified

**Evidence:** AUTH-10/Section 11 introduces a separate security hold but does not define its logical authority/record, who may impose or clear it, permitted reasons, duration/review, appeal/recovery path, concurrency with User `is_active`, or precise session/challenge effects.

**Risk:** A security hold can become an undocumented second account-status authority, create permanent accidental lockout, or be bypassed by another authentication route.

**Required remediation:** Define a single authoritative hold record/contract separate from User `is_active`, allowed state transitions, authorized actors (with F0.1.8 dependency for privileged operators), reason taxonomy, start/end/review timestamps, automatic expiry policy if any, session/challenge invalidation, notification and appeal/recovery behavior. Define fail-closed behavior without introducing a competing User active flag.

**Closure evidence:** State machine, actor matrix, effects matrix and regression coverage for hold creation, repeated hold, clearance, expiry, reactivation and concurrent login/session refresh.

#### F14-A05 — MEDIUM — Reactivation endpoint and authorization flow are incomplete

**Evidence:** `POST /account/reactivation-request` is listed as public/controlled, but the actual proof-of-control, eligibility checks, response behavior, security-hold distinction, reviewer/actor and resulting User `is_active` transition are not specified.

**Risk:** An inactive account may be reactivated by an insufficiently verified request, or legitimate users may be permanently locked out because the only recovery route is undefined.

**Required remediation:** Specify self-reactivation versus operator-approved reactivation, exact verified-channel proof, recent-authentication requirements where applicable, abuse limits, notification, audit actor and last-active-Owner checks. Ensure public responses do not enumerate accounts. Align with F0.1.8 when manual support is required.

**Closure evidence:** Complete reactivation flow and negative cases for unverified destination, suspended/held account, revoked session and last-owner invariant.

#### F14-A06 — MEDIUM — Password input encoding and resource bounds are incomplete

**Evidence:** The password policy specifies minimum 12 characters and maximum at least 128 characters, but does not define Unicode character-count semantics, UTF-8 byte cap, normalization behavior beyond no trimming, or a hard request-processing bound before expensive hashing.

**Risk:** Different clients may count passwords differently; unusually large inputs may cause resource exhaustion or inconsistent acceptance.

**Required remediation:** Define Unicode handling (no silent normalization), character-count rule, maximum accepted character and UTF-8 byte lengths, request-body bound, safe handling of invalid Unicode, and consistent hashing input encoding. Keep the limit compatible with passphrases and avoid silent truncation.

**Closure evidence:** Boundary test cases for ASCII, multibyte Unicode, combining characters, maximum bytes, over-limit payload and no-truncation behavior.

#### F14-A07 — MEDIUM — Abuse-control policy lacks coverage and enforceable thresholds for key flows

**Evidence:** OTP send/verify has proposed thresholds, but login password failures, forgot-password requests, identifier-change requests, session refresh, reactivation and repeated session/device revocation do not have an explicit control matrix or initial threshold/tuning ownership.

**Risk:** Attackers may shift from OTP endpoints to password/recovery/session endpoints; inconsistent throttling can enable credential stuffing, enumeration or notification flooding.

**Required remediation:** Add a per-operation abuse-control matrix identifying dimensions (account, destination, IP/network, device/risk), window, action (delay, challenge, temporary throttle), reset behavior, monitoring and user-facing retry semantics. Values may be marked deployment-tuned, but each operation must have a defined control and safe default. Do not permanently lock accounts solely from unauthenticated attempts.

**Closure evidence:** Coverage for every public/high-risk endpoint and regression cases for distributed attempts, shared IPs and recovery flooding.

#### F14-A08 — MEDIUM — Step-up freshness and sensitive-action requirements are ambiguous

**Evidence:** The document refers to “recent re-authentication”, “recent step-up” and `SENSITIVE_ACTION_REAUTH`, but does not define the freshness window, which events satisfy it, or which sensitive actions require password re-entry versus OTP.

**Risk:** Different endpoints may interpret “recent” inconsistently, allowing stale authentication for sensitive changes or creating unnecessary challenge loops.

**Required remediation:** Define a central authentication-assurance context: factor/method, authenticated-at time, step-up time, purpose, session and expiry. Specify initial freshness windows and action-to-assurance mapping for password change, identifier change, logout-all, deactivation, session revocation and other security-sensitive actions. Keep future RBAC/business approvals separate.

**Closure evidence:** Action matrix and tests for just-inside/just-outside freshness boundary, wrong-purpose proof and replay.

#### F14-A09 — MEDIUM — New-device detection and remembered-device trust are not operationally testable

**Evidence:** AUTH-04 requires step-up for new/untrusted devices; AUTH-17 says coarse device labels and no identity-grade fingerprinting. The document does not define what constitutes a device/browser instance, how a remembered marker is created, bound, rotated, expired or revoked, or what happens when browser storage is cleared.

**Risk:** Step-up may be inconsistently triggered or a weak/stolen remembered marker may suppress a required challenge.

**Required remediation:** Define the device marker as a revocable convenience signal only, its creation after successful step-up, cryptographic binding/storage protection, expiry, rotation, revocation, loss/clear behavior and fail-safe default. Specify that missing/invalid marker means untrusted and triggers step-up where policy requires. Do not use fingerprinting as identity proof.

**Closure evidence:** New browser, cleared storage, copied marker, revoked marker, expired marker and shared-device regression cases.

#### F14-A10 — MEDIUM — Session revocation and tenant-membership freshness need a measurable guarantee

**Evidence:** The document requires User activity checks and current BusinessMembership/Business/Outlet checks, and says caches must have bounded staleness, but does not define the maximum stale interval or whether security-sensitive revocations bypass cache.

**Risk:** A revoked session or membership may continue to authorize requests through stale caches or token claims, contradicting F0.1.1/F0.1.3 freshness expectations.

**Required remediation:** Define authoritative checks for User/session and membership/Business/Outlet state; specify that revocation, suspension and deactivation are immediately effective for security-sensitive operations, with no stale token claim fallback. If caching is used, define a strict maximum staleness and invalidation/fail-closed behavior; identify which actions always hit authoritative state. Do not weaken the F0.1.1 tenant boundary.

**Closure evidence:** Explicit freshness contract and multi-instance/cache regression scenarios for logout-all, User deactivation, membership suspension/revocation and Business/Outlet closure.

#### F14-A11 — MEDIUM — Identifier-change and verification edge cases need a complete invariant

**Evidence:** The pending-candidate/atomic-claim flow is described, but the document does not fully state the invariant when a User changes/removes one of multiple identifiers, changes identifier type, or has only one verified identifier and a new destination is pending.

**Risk:** An account could become login-ineligible unexpectedly, or a change could accidentally treat an unverified old/new destination as proof.

**Required remediation:** State that a User must retain at least one individually verified login identifier at every completed state transition. A pending candidate is never login/recovery proof. Define whether removal is allowed, cross-type replacement rules, reauthentication to initiate/complete, old-destination notification and session revocation. If removing the only verified identifier is not supported in MVP, explicitly prohibit it.

**Closure evidence:** Transition table and regression cases for email-only, phone-only, both verified, pending replacement, conflict, concurrent claim and attempted removal of last verified identifier.

#### F14-A12 — LOW — Regression matrix does not trace every newly identified invariant to a named case

**Evidence:** AUTH-T001–T160 gives broad coverage but does not explicitly name cases for exact submitted-identifier verification, phone-only recovery/step-up, security-hold lifecycle, reactivation authorization, closure data disposition, Unicode byte limits, device-marker theft/revocation or authentication-assurance freshness.

**Risk:** Future implementation teams may interpret broad scenario labels differently and omit the critical edge cases identified by the audit.

**Required remediation:** Add explicit test IDs and expected assertions for every remediated High/Medium finding; maintain a finding-to-test traceability matrix.

**Closure evidence:** Every High/Medium finding maps to one or more uniquely named regression cases with positive and negative assertions.

### 26.3 Cross-module consistency results

**Passed at design level:**
- Global User remains tenant-independent; no `business_id` is added.
- F0.1.3 CORE-01 nullable email/phone and at-least-one-verified baseline is preserved as an inherited rule.
- Global uniqueness and unverified identifier reservation remain intact.
- No password/OTP/recovery/provider secret is placed in User profile fields.
- Global authentication is explicitly separated from Business/Outlet authorization.
- Current membership/Business/Outlet checks and stale role-claim rejection are retained.
- Membership lifecycle, invitation, RBAC, platform support and offline-device credentials are separated into their designated future design boundaries.
- UTC timestamp, shared PostgreSQL and short-transaction principles are not contradicted.
- Implementation authorization gate remains closed.

**Not passed / requires remediation:** the 12 findings in Section 26.2. No contradiction with the approved F0.1.3 schema was found that requires changing its locked core fields; the identified gaps can be addressed in F0.1.4's authentication policy and logical contracts, subject to owner approval where product trade-offs change.

### 26.4 Historical audit disposition (pre-remediation snapshot)

The following counts describe the original consolidated audit before the owner-approved remediation recorded in Section 27. They are retained as historical evidence and are not the current audit result:
- Critical: 0
- High: 4
- Medium: 7
- Low: 1
- **Historical outcome:** Audit not passed; remediation was required.

The owner subsequently approved the consolidated design-remediation direction. Current remediation documentation and the required next audit are recorded in Section 27 and the Project Design Master Index. No implementation, SQL, DDL, migrations, APIs, provider configuration, UI or deployment is authorized.
---

## 27. Owner-approved consolidated remediation contract — F14-A01–F14-A12

**Approval record:** On 2026-12-16, the owner approved: Email-first authentication MVP; password limits of 12–128 Unicode code points and 512 UTF-8 bytes maximum; and the recommended distinct account closure/retention lifecycle. No additional amendments were supplied.

**Approval boundary:** This authorizes design remediation only. It is not final F0.1.4 closure approval, implementation authorization, provider setup, schema/DDL approval or project-wide implementation authorization.

**Authority rule:** This section is the authoritative F0.1.4 resolution for all twelve audit findings. If any earlier draft section conflicts with this section, this section prevails and the earlier wording is superseded. The fresh consolidated audit must identify and correct any contradictory operative wording in the earlier sections before final closure.

### 27.1 F14-A01 — exact submitted identifier verification (HIGH)

MVP login accepts exactly one email and a password. The server canonicalizes the submitted email using F0.1.3 rules and resolves the global User by that exact canonical value. Login requires that this exact email is claimed by the User, individually verified, and not pending replacement; the User must be active, not under an active security hold or closure restriction, and the password must verify. Any required risk-based email OTP step-up must complete before a full application session is issued.

A different verified identifier on the same User never authorizes login using an unverified submitted identifier. Phone is not accepted as a login identifier in MVP. Pending identifiers never count as authentication or recovery proof. Recovery and destination-based step-up must target the exact verified email. Wrong-purpose, wrong-destination, expired, consumed or replayed challenges are rejected. Public responses remain generic and do not disclose account existence or verification state.

**Acceptance assertions:** verified email + correct password can proceed; unverified submitted email is rejected even if another identifier is verified; phone login is rejected; pending email cannot authenticate; wrong-purpose/destination challenge is rejected.

### 27.2 F14-A02 — login, OTP and recovery channel consistency (HIGH)

MVP is email-only for authentication and account recovery:
- Signup requires email verification.
- Login uses verified email + password.
- Email OTP is used for signup verification, first/untrusted-device or elevated-risk step-up, password recovery, and email-change verification.
- Phone is optional unverified contact data in the F0.1.4 MVP. No phone-verification challenge is provided, and phone cannot be used for login, recovery or step-up. A future phone-verification channel requires a separate approved design.
- SMS, voice and WhatsApp OTP are excluded from MVP authentication.

A User with only a verified phone and no verified email remains consistent with the F0.1.3 core invariant that at least one identifier is verified, but is not eligible for F0.1.4 MVP login. The User must add and verify an email before using MVP authentication. This does not make the core email field non-nullable and does not alter F0.1.3 schema.

No fallback to phone, SMS or WhatsApp is permitted when email delivery is unavailable. Provider outage produces a safe retryable failure; it never bypasses verification. SMS requires a separately approved end-to-end design covering verification, login, recovery, step-up, takeover risk, abuse, delivery failure, support recovery and regression coverage.

**Acceptance assertions:** phone-only verified User cannot login/recover through phone; verified-email User can complete email flows; email provider outage never bypasses OTP; WhatsApp contact is never treated as login proof.

### 27.3 F14-A03 — account closure, erasure and identifier retention (HIGH)

The lifecycle is represented by an authoritative account-lifecycle record/contract associated with the global User. It must not introduce a second independently mutable account-enabled boolean. F0.1.3 User.is_active remains the authoritative enabled/disabled gate.

Distinct lifecycle states:
- ACTIVE: account enabled, subject to verified-email MVP eligibility and security restrictions.
- DEACTIVATED: authorized temporary deactivation; User.is_active=false.
- CLOSURE_REQUESTED: closure request recorded; ownership, legal, retention and security checks pending.
- CLOSED: closure workflow completed; authentication disabled and retained records protected.
- ERASURE_PENDING: approved erasure/pseudonymization work pending legal/retention and backup handling.
- ERASURE_COMPLETED: approved data disposition completed except records retained under documented legal/financial/security basis.

Security hold is an independent restriction, not an account-lifecycle state.

Transition rules:
1. Self-deactivation requires authenticated session, recent reauthentication and email OTP step-up.
2. Closure request requires recent reauthentication and an auditable acknowledgement.
3. Closure cannot complete while the User is the last active Owner of any active Business. Ownership must first be transferred under F0.1.3/F0.1.6.
4. Closure does not delete memberships, Businesses, Outlets, bills, payments, audit events or financial history.
5. Closure completion disables authentication, revokes sessions, invalidates challenges and pending identifier changes, and records the disposition decision.
6. Erasure is a separate legally reviewed process. F0.1.4 does not invent statutory retention periods; legal/compliance review must supply applicable schedules before production.
7. Where erasure is permitted, personal data is deleted or pseudonymized according to an approved data-category matrix. Financial, tax, transaction, audit and ownership records are preserved where legally/operationally required, with identity references minimized or pseudonymized where lawful.
8. Backups follow documented expiry and deletion propagation; erasure is not represented as immediate physical removal from immutable backups unless supported.
9. Email/phone identifiers are not automatically released on deactivation or closure. Release requires documented retention basis, uniqueness-safe process, anti-reassignment analysis and explicit policy approval. Until then identifiers remain reserved.
10. No hard-delete endpoint or blanket cascade-delete behavior is part of MVP.

| Data category | Deactivation/closure | Erasure handling |
|---|---|---|
| Credentials | Disable authentication | Delete credential material when approved |
| Sessions/challenges | Revoke/invalidate immediately | Remove under security retention |
| Pending identifier changes | Cancel/invalidate | Remove under retention |
| Email/phone identifiers | Retain/reserve; no automatic release | Release only under approved legal/security policy |
| Membership/ownership history | Preserve; access blocked by account state | Preserve or pseudonymize only where lawful |
| Business/Outlet records | Preserve | No cascade deletion; domain-specific retention |
| Bills/payments/tax records | Preserve | Retain as required; minimize identity data where lawful |
| Security/audit events | Preserve with restricted access | Retain to approved schedule; minimize/pseudonymize where permitted |
| Profile data | Disable except approved closure handling | Delete/pseudonymize under approved basis |
| Backups | Normal backup lifecycle | Documented expiry/deletion propagation |

**Acceptance assertions:** last active Owner cannot complete a transition that violates ownership invariant; closure preserves financial history; identifiers are not automatically released; sessions/challenges are invalidated; erasure cannot bypass legal hold/retention.

### 27.4 F14-A04 — security-hold lifecycle (HIGH)

Security hold is a separate authoritative restriction record/contract, independent from User.is_active and account-lifecycle state. It is not a competing enabled flag.

Minimum logical attributes: hold ID, User reference, status (ACTIVE, REVIEW_REQUIRED, RELEASED), reason category/severity, initiating actor/system, created/effective timestamps, review_due_at and optional expiry/review target, release actor/time/reason, and linked security-event/correlation reference.

Rules:
1. Only an authorized platform security workflow may impose or release a hold. Detailed actor roles/operator workflow belong to F0.1.8.
2. Hold activation is atomic with denial of new authentication, revocation of active sessions and invalidation of outstanding challenges.
3. Hold does not delete or rewrite User, membership, Business, Outlet or financial records.
4. A review deadline or nominal expiry never auto-releases a hold. It remains effective until an authorized release commits.
5. Release requires recorded decision, reason, actor, timestamp and required identity/credential checks.
6. Public responses remain generic; notifications do not expose investigation details.
7. Appeal/recovery requests route through controlled support; support cannot bypass hold by directly changing identifiers or passwords.
8. Every transition emits an auditable security event; unauthorized attempts are denied and recorded.

**Acceptance assertions:** active hold blocks login/session creation and tenant operations; hold invalidates sessions/challenges; elapsed review time does not auto-release; unauthorized release is denied; release does not reactivate a deactivated/closed account.

### 27.5 F14-A05 — reactivation contract (MEDIUM)

Self-reactivation is permitted only for a temporarily deactivated account that is not closed, not under an active security hold, and not subject to legal/closure restriction.

Flow: public request returns generic acknowledgement; User proves control of existing verified email using purpose-bound single-use challenge; User completes password reauthentication or controlled password reset; system checks lifecycle state, hold, closure/legal restrictions, identifier status and last-active-Owner invariant; authorized transition sets User.is_active=true and lifecycle state ACTIVE atomically; old sessions are not restored; new session follows normal login/step-up; audit event and email notification are emitted.

Closed accounts are not self-reactivatable. Operator reactivation belongs to F0.1.8 and cannot bypass hold or ownership invariants. Public responses do not disclose reactivation eligibility.

### 27.6 F14-A06 — password Unicode and resource bounds (MEDIUM)

Owner-approved limits:
- Minimum 12 Unicode code points.
- Maximum 128 Unicode code points.
- Maximum UTF-8 encoded size 512 bytes.
- Spaces and passphrases allowed.
- No silent trimming, case conversion, Unicode normalization or truncation.
- Reject malformed Unicode and invalid surrogate sequences.
- Enforce bounded request size before expensive hashing; proposed maximum JSON request body for authentication endpoints is 16 KiB, with password UTF-8 payload independently capped at 512 bytes.
- Apply the same validation/encoding contract at registration, login input handling, password change and reset.
- Encode validated password as UTF-8 bytes for the vetted Argon2id implementation.
- Never log or return raw passwords or encoded password hashes.

A 128-code-point password whose UTF-8 representation exceeds 512 bytes is rejected. Request-body size has an independent bound to prevent resource exhaustion.

### 27.7 F14-A07 — abuse-control matrix (MEDIUM)

Controls are action-specific and applied before expensive credential operations. Exact thresholds are versioned policy configuration and must be tuned from threat/traffic evidence before launch. Permanent account lockout is prohibited solely due to unauthenticated attempts.

| Flow | Required dimensions | Required behavior |
|---|---|---|
| Login | Canonical account key, IP/network, device/risk signal | Progressive delay/throttle; generic failure |
| Password failures | Account key + network | Progressive delay; detect distributed patterns |
| Signup/OTP send | Destination, account/flow, IP/network | Resend cooldown; rolling quotas |
| OTP verify | Challenge, destination/account, IP/network | Maximum five attempts per challenge; exhaust/expire challenge |
| Forgot password | Account/destination, IP/network | Generic response; verified email only |
| Identifier change | User/session, candidate destination, IP/network | Recent reauthentication; candidate quotas |
| Refresh | Session/token family, User, network/risk | Rotation; replay detection; family revocation |
| Reactivation | Account/destination, IP/network | Generic response; verified-email proof |
| Session revocation | User/session, network/risk | Ownership checks; recent assurance for bulk action |

Shared rules: generic enumeration-resistant responses; cross-instance consistent rate-limit authority; fail closed for OTP, recovery, step-up and credential changes if abuse-control authority is unavailable; bounded/idempotent delivery retries; monitoring for credential stuffing, destination spraying, OTP bombing, refresh replay and recovery abuse. Temporary throttles are bounded and recoverable. They cannot permanently disable an account without a separately authorized security-hold decision.

### 27.8 F14-A08 — assurance context and freshness (MEDIUM)

A server-authoritative assurance context is bound to User and session and records authentication method/time, step-up method/time, purpose, expiry and correlation/event reference.

- Recent reauthentication window for sensitive account actions: 10 minutes.
- Email OTP validity: 5 minutes.
- Step-up proof is single-use, session-bound and purpose-bound.
- A proof for one purpose cannot authorize another.
- A proof cannot be replayed across sessions or Users.

| Action | Required assurance |
|---|---|
| Routine authenticated reads | Valid active session |
| Password change | Current-password reauthentication + email OTP |
| Password reset | Verified-email recovery challenge; revoke all sessions |
| Email change | Recent password reauthentication + OTP to candidate email; notify old email |
| Phone contact update | Optional unverified contact-data update under the F0.2 profile contract; no phone verification or authentication effect in F0.1.4 MVP |
| Logout current session | Valid session |
| Logout all sessions | Recent password reauthentication |
| Revoke another session | Recent password reauthentication |
| Self-deactivation | Recent password reauthentication + email OTP |
| Reactivation | Verified-email challenge + password proof; normal new login |
| Closure request | Recent password reauthentication + email OTP |
| Security-hold release | Authorized platform security workflow; user step-up alone is insufficient |

Missing, expired, wrong-purpose or cross-session assurance denies the action.

### 27.9 F14-A09 — remembered-device trust (MEDIUM)

A remembered-device marker is a random opaque revocable convenience/risk signal, never an authentication factor, session credential or identity proof.

- Issue only after password authentication and any required email OTP step-up.
- Bind to global User and device-marker record; persist only protected digest/verifier.
- Maximum lifetime 30 days unless shorter risk policy applies.
- Rotate on successful use; reject superseded marker reuse.
- Revoke on user request, password reset/change, suspected compromise, deactivation, security hold or closure.
- Missing, malformed, expired, replayed or unverifiable marker means untrusted device and required email OTP step-up.
- Device loss/browser-data clearing requires normal reauthentication.
- Use coarse device label/user-agent summary only; invasive fingerprinting is not required or identity proof.
- Marker theft alone never bypasses password or risk-triggered OTP.

### 27.10 F14-A10 — session revocation and tenant-membership freshness (MEDIUM)

Server-side session state is authoritative. After a revocation transaction commits, the affected session is unusable on the next authorization decision; stale access-token claims cannot restore it.

- Every authenticated request checks session validity and User.is_active.
- Every tenant mutation and security-sensitive tenant operation checks current BusinessMembership, Business and relevant Outlet status and F0.1.5 permission using authoritative state.
- Active security hold and account-lifecycle restrictions are checked before session issuance and for sensitive operations.
- Membership suspension/revocation and Business/Outlet suspension/closure apply to the next relevant authorization decision after their authoritative transaction commits.
- No stale role, outlet-access or membership claim in a token may authorize a request.
- Non-sensitive read caches, if used, have maximum 30-second staleness and reliable cross-instance invalidation.
- Sensitive operations and tenant mutations bypass stale authorization caches or use authoritative/versioned checks with fail-closed behavior. Cache invalidation failure denies the affected sensitive operation.
- Session revocation, User deactivation, security hold and logout-all are immediately effective after commit.
- F0.1.1 tenant isolation and RLS defense-in-depth remain unchanged.

### 27.11 F14-A11 — identifier-change invariants (MEDIUM)

MVP login identifier is verified email. Phone is optional and is not a login/recovery channel.

1. Pending email candidate is never login/recovery proof.
2. Existing verified email remains active until candidate verification and atomic claim succeed.
3. Candidate must pass global uniqueness; concurrent claims have one winner.
4. Conflict/failure leaves existing email unchanged and verified.
5. Removing the only verified email is prohibited. A replacement email must be verified before old email removal/replacement.
6. Phone may be added/changed/removed as optional contact data; it remains unverified in the F0.1.4 MVP and has no login, recovery or step-up effect. Any future phone-verification flow requires a separate approved design.
7. Email-to-phone replacement as sole login identifier is prohibited.
8. Initiation requires recent password reauthentication; completion requires purpose-bound OTP to candidate email.
9. Notify old verified email and new email where delivery is available.
10. Successful email change revokes all sessions and remembered-device markers; next login uses new verified email.
11. Pending changes expire under documented policy and may be cancelled; expiry never changes current verified identifier.
12. Identifiers are not automatically released on deactivation/closure.

### 27.12 F14-A12 — regression traceability (LOW)

Existing AUTH-T001–T160 scenarios remain proposed design scenarios. The following named remediation cases are added as explicit acceptance coverage; they are not executed tests.

| Test ID | Finding | Scenario | Expected assertion |
|---|---|---|---|
| AUTH-R01 | A01 | Verified email + correct password | Exact verified email required; step-up where triggered |
| AUTH-R02 | A01 | Unverified submitted email while another identifier is verified | Denied; another identifier does not authorize it |
| AUTH-R03 | A01/A02 | Phone-only verified account attempts login/recovery | Denied; verified email required |
| AUTH-R04 | A02 | Email provider outage during required OTP | Retryable failure; no fallback/bypass |
| AUTH-R05 | A03 | Closure with active sessions/challenges | Sessions revoked; challenges invalidated |
| AUTH-R06 | A03 | Last active Owner requests closure/deactivation | Blocked until ownership invariant satisfied |
| AUTH-R07 | A03 | Closure/erasure with financial history | Required business, bill, payment and audit history preserved |
| AUTH-R08 | A03 | Identifier release after closure | No automatic release |
| AUTH-R09 | A04 | Active hold blocks login and invalidates sessions | No session or tenant access |
| AUTH-R10 | A04 | Hold review deadline passes | Hold remains until authorized release |
| AUTH-R11 | A04 | Unauthorized actor attempts release | Denied and recorded |
| AUTH-R12 | A05 | Valid self-reactivation | Email proof, password proof and lifecycle guards required |
| AUTH-R13 | A05 | Reactivation of closed/held account | Self-reactivation denied |
| AUTH-R14 | A06 | 12/128 code-point boundaries | Boundary values accepted when byte cap satisfied |
| AUTH-R15 | A06 | Over 128 code points or 512 UTF-8 bytes | Rejected before hashing; no truncation |
| AUTH-R16 | A06 | Unicode/malformed surrogate/normalization variants | Consistent UTF-8/code-point rules; no silent normalization |
| AUTH-R17 | A07 | Login/OTP/recovery destination spraying | Layered throttles activate without permanent unauthenticated lockout |
| AUTH-R18 | A07 | Abuse-control authority unavailable | Sensitive authentication/recovery fails closed |
| AUTH-R19 | A08 | Expired or wrong-purpose step-up | Sensitive action denied |
| AUTH-R20 | A08 | Step-up replayed in another session | Rejected; single-use/session-bound |
| AUTH-R21 | A09 | Remembered-device marker stolen/replayed | Marker alone cannot authenticate; replay rejected |
| AUTH-R22 | A09 | Marker missing/expired/revoked | Device untrusted; required email OTP step-up |
| AUTH-R23 | A10 | Logout-all/revocation after commit | Revoked session rejected at next authorization |
| AUTH-R24 | A10 | Membership/Business/Outlet suspension with stale token | Tenant mutation denied using current state |
| AUTH-R25 | A10 | Authorization cache invalidation failure | Sensitive operation fails closed |
| AUTH-R26 | A11 | Email change while candidate pending | Old verified email remains login identifier |
| AUTH-R27 | A11 | Candidate conflict/concurrent claim | One winner; loser retains old verified email |
| AUTH-R28 | A11 | Attempt to remove last verified email | Rejected; MVP login eligibility preserved |
| AUTH-R29 | A11 | Successful email change | Sessions/device markers revoked; new email used next login |
| AUTH-R30 | A12 | Finding-to-test traceability | Every A01–A12 maps to named cases and expected assertions |

### 27.13 consolidated finding disposition

| Finding | Severity | Resolution |
|---|---|---|
| F14-A01 | High | §27.1 |
| F14-A02 | High | §27.2 |
| F14-A03 | High | §27.3 |
| F14-A04 | High | §27.4 |
| F14-A05 | Medium | §27.5 |
| F14-A06 | Medium | §27.6 |
| F14-A07 | Medium | §27.7 |
| F14-A08 | Medium | §27.8 |
| F14-A09 | Medium | §27.9 |
| F14-A10 | Medium | §27.10 |
| F14-A11 | Medium | §27.11 |
| F14-A12 | Low | §27.12 |

All twelve findings now have documented resolutions under the owner's approved design direction. This is remediation documentation, not proof that the findings passed audit. A fresh consolidated audit of the entire updated document and inherited F0.1.1–F0.1.3 contracts is mandatory before final closure.

### 27.14 deferred items and implementation-readiness gates

Deferred:
- SMS/voice/WhatsApp authentication and phone-only login.
- OAuth, passkeys and TOTP.
- Manual high-assurance lost-identifiers recovery and platform operator hold/reactivation workflow (F0.1.8).
- Shared audit persistence, outbox/inbox, idempotency and retention mechanics (F0.1.7).
- API-wide envelopes, cookie/header transport, CSRF/CORS and common errors (F0.2).
- Applicable legal retention periods, erasure basis and backup deletion schedule: legal/compliance decision required before production.
- Exact deployment rate-limit thresholds and Argon2id resource parameters: threat/traffic and hardware validation required before production.

Until a deferred capability is designed and authorized, it remains unavailable; no insecure fallback is permitted.

**Implementation-readiness checklist:** identifier rules, lifecycle transitions, API semantics, session/assurance rules, abuse controls, concurrency/failure behavior, audit/notification events, retention boundaries, cross-module contracts and named regression assertions are specified above. Implementation remains prohibited by the project-wide gate. No test execution is claimed.


### 27.15 historical owner decision register — superseded 2026-12-16

This section preserves the pre-approval decision snapshot for audit history. Its earlier “owner approval pending” statuses were superseded when the owner approved all seven remaining recommendations without amendment on 2026-12-16. The authoritative current decision status is recorded in §5 and §27.24.

| Decision | Current disposition | Approval date |
|---|---|---|
| AUTH-08 Session model | Opaque random server-side sessions, keyed credential digests, purpose separation and atomic refresh rotation/replay handling approved | 2026-12-16 |
| AUTH-09 Session lifetime | 15-minute access; 7-day refresh idle; 30-day absolute lifetime; rotation and revocation matrix approved | 2026-12-16 |
| AUTH-10 Account lifecycle | User.is_active authority plus separate AccountLifecycle and SecurityHold records approved | 2026-12-16 |
| AUTH-13 MFA/passkeys/OAuth | Email/password plus risk-based email OTP MVP; OAuth, passkeys, TOTP and other channels deferred | 2026-12-16 |
| AUTH-15 Security notifications | Mandatory critical security email notifications and asynchronous delivery contract approved | 2026-12-16 |
| AUTH-16 Audit and retention | Event envelope/catalogue and append-oriented semantics approved; F0.1.7 owns durable mechanics; numeric retention requires legal/compliance approval | 2026-12-16 |
| AUTH-17 Device/session visibility | User-owned session inventory, remote revocation, coarse metadata and no invasive fingerprinting approved | 2026-12-16 |

The seven approvals authorize design policy and contracts only. They do not close F0.1.4 and do not authorize implementation.


### 27.16 AUTH-08 — session credential and server-side session contract (OWNER-APPROVED — 2026-12-16)

**Owner-approved decision:** Use opaque, cryptographically random bearer credentials backed by authoritative server-side session records. Do not use self-contained JWTs as the session authority in the MVP.

**Rationale and trade-off:** Server-side opaque sessions make logout, logout-all, account holds, password resets, refresh replay response and immediate revocation enforceable without waiting for token expiry. They require a database/cache lookup on authenticated requests and careful availability/scaling design. A self-contained JWT is cheaper to validate but creates a revocation/freshness problem and duplicates tenant authorization claims. The project has already selected authoritative membership and session freshness, so opaque sessions are the more coherent MVP choice.

**Credential contract**
- Generate at least 256 bits of cryptographically secure randomness independently for each access and refresh secret. Encode using URL-safe base64 without padding; never derive one secret from another.
- Use an unguessable public session identifier distinct from either secret. A session identifier is a lookup handle, not a credential.
- Persist a keyed HMAC-SHA-256 digest of each secret using a dedicated, versioned server-side pepper/key. Do not store raw access or refresh secrets. Do not reuse OTP-digest keys or expose keys to the database.
- Compare digests in constant time. Key version is stored with the digest; rotation supports overlapping verification keys and controlled re-issue. Compromise of the HMAC key triggers revocation/rotation of affected sessions.
- Access and refresh credentials are distinct, purpose-bound and accepted only at their designated endpoints. A refresh credential cannot call application APIs; an access credential cannot refresh.
- Access credential is short-lived and is checked against its session's active state, expiry, User activity, lifecycle and security hold. It does not itself carry authoritative Business roles, Outlet grants or permissions.
- Session creation occurs only after password verification, exact verified-email eligibility, account-state checks and any required step-up. No usable session or refresh credential is issued while a required step-up is pending.
- One successful primary authentication creates one session family. Explicit user-initiated additional-device login creates a separate session; sessions are not silently shared across devices.

**Refresh rotation and replay**
1. Client submits the current refresh secret to the refresh endpoint.
2. Server validates digest, session/family state, purpose, idle and absolute expiry, User activity, lifecycle/security hold and required assurance.
3. In one short database transaction, consume the current refresh token version, create the next random refresh secret/digest, update last-refresh/idle-expiry and record rotation lineage.
4. Return the new access and refresh credentials once. The old refresh credential becomes invalid after commit.
5. Concurrent refresh attempts are serialized by a row lock or compare-and-swap version. Only one can succeed; a stale/replayed token is not allowed to create a second successor.
6. Confirmed reuse of a consumed refresh token revokes the entire affected session family and requires fresh password authentication. Record a high-severity security event and notify the verified email.
7. The client must serialize refresh operations and must not run parallel refresh calls for one session. A lost refresh response may require reauthentication; no indefinite grace period or silent reuse is allowed in the MVP.

**Failure behavior**
- If the database/session authority is unavailable, authentication and refresh fail closed; never accept an unverified cached credential.
- If the response is lost after the rotation transaction commits, the old refresh credential remains consumed. The user may need to sign in again. The client must not retry the old token indefinitely.
- A failed/rolled-back rotation leaves the previous refresh credential valid and creates no partial successor.
- Credential values, cookies, Authorization headers, refresh request bodies and reset links are redacted from logs, traces, error reports and analytics.

**Logical session record minimum**
session_id, user_id, credential family/version, access_digest/key_version/access_expires_at, refresh_digest/key_version/refresh_expires_at, created_at, last_authenticated_at, last_seen_at, refresh_last_used_at, idle_expires_at, absolute_expires_at, revoked_at, revocation_reason, authentication_method, assurance_level, step_up_at, device_marker_id (nullable), coarse_client_metadata, last_ip_metadata (privacy-minimized), and optimistic concurrency/version field.

**Transport boundary**
- The authentication contract must not prescribe raw secrets in query strings, URLs or browser localStorage.
- Browser transport must use Secure, HttpOnly, appropriately SameSite cookies with CSRF protection where cookie authentication is selected. Native clients must use OS-protected credential storage. Exact cookie/header, CORS, CSRF and per-client transport profile is an F0.2 API-foundation dependency and must be approved before endpoint implementation.
- Transport ambiguity is a release blocker, not permission to store bearer secrets in insecure client storage.

**Proposed API semantics**
- POST /auth/login creates a session only after full authentication/required step-up.
- POST /auth/refresh rotates the refresh credential atomically.
- POST /auth/logout revokes the current session; repeated logout is idempotent.
- POST /auth/logout-all revokes all User sessions; repeated calls are idempotent.
- GET /auth/sessions lists caller-owned session metadata only.
- DELETE /auth/sessions/{session_id} revokes a caller-owned session; cross-user IDs return a generic not-found/denied response.
- POST /auth/sessions/{session_id}/step-up begins or completes the separate assurance challenge according to the challenge API contract.
- No endpoint accepts a caller-supplied user_id to choose whose sessions are created, listed or revoked.

### 27.17 AUTH-09 — session lifetime, refresh and revocation policy (OWNER-APPROVED — 2026-12-16)

**Owner-approved MVP defaults**
| Control | Approved value | Semantics |
|---|---:|---|
| Access credential lifetime | 15 minutes | Fixed expiry from issuance; never extended in place |
| Refresh idle lifetime | 7 days | Refreshed only by a successful rotation |
| Refresh absolute lifetime | 30 days | Fixed from initial session creation; never extended by rotation |
| Refresh rotation | Every successful refresh | One-time use; successor committed atomically |
| Remembered-device marker | Maximum 30 days | Separate revocable risk signal; not a session or authentication factor |
| Authorization cache for non-sensitive reads | Maximum 30 seconds | Existing F14-A10 contract; sensitive operations bypass stale cache |

**Clock and expiry rules**
- Persist all timestamps as UTC timestamptz and compare against authoritative server/database time, not client clock.
- Expiry is exclusive: credential is invalid at or after expires_at.
- Refresh idle expiry is min(last successful refresh + 7 days, absolute expiry).
- Successful refresh does not extend absolute expiry.
- A normal access-authenticated request does not extend refresh idle expiry; only a successful refresh does. This prevents background polling from keeping sessions alive indefinitely.
- Expired sessions are invalid even if a cleanup job has not physically removed or archived the row. Cleanup is storage maintenance only, never an authorization mechanism.
- Device marker expiry is independent. A valid marker may suppress a new-device challenge only when all other risk rules allow; it never extends a session.

**Revocation matrix**
| Event | Required action |
|---|---|
| User logout | Revoke current session and its refresh family |
| User logout-all | Revoke all active sessions and remembered-device markers |
| Password reset or password change | Revoke all sessions and remembered-device markers; require fresh login |
| Successful verified-email change | Revoke all sessions and remembered-device markers |
| User deactivation, closure request or closure | Revoke all sessions, invalidate outstanding challenges and markers |
| Security hold or suspected account compromise | Revoke all sessions and markers; invalidate outstanding auth/recovery challenges |
| Confirmed refresh-token replay | Revoke the affected session family; risk policy may escalate to logout-all |
| Administrative/global key compromise | Revoke sessions affected by the compromised key/version; require fresh authentication |
| Business membership or Outlet access change | Does not revoke global User session by default; current tenant authorization must take effect on the next relevant request under F0.1.1/F14-A10 |

Revocation is effective immediately after the authoritative transaction commits. The next authorization decision must reject the revoked session. A cache or replica that cannot meet this guarantee must not be used as the authority for sensitive operations.

**Owner-approved trade-off:** Shorter lifetimes reduce exposure but increase sign-in friction and provider/database traffic. The approved 15-minute / 7-day idle / 30-day absolute profile balances ordinary POS/business use with bounded credential exposure. Production validation is required; validation cannot silently change the approved policy.

### 27.18 AUTH-10 — authoritative account lifecycle and security-hold contract (OWNER-APPROVED — 2026-12-16)

**Owner-approved authority model**
- F0.1.3 User.is_active remains the sole core enabled/disabled boolean. No second boolean such as is_suspended, is_closed or is_blocked may compete with it.
- A User-bound AccountLifecycle record carries lifecycle state and transition history; its state must be transactionally consistent with User.is_active.
- A separate User-bound SecurityHold record carries investigation/recovery restrictions. A hold is an additional deny condition, not a substitute User status and not an alternate way to activate/deactivate the account.
- Effective authentication eligibility is the conjunction: User.is_active=true, lifecycle state ACTIVE, verified email present, no active security hold, valid credentials and all required step-up completed.
- Effective tenant access additionally requires current Business, BusinessMembership, Outlet and permission checks. A globally active User or valid session never overrides tenant state.

**State model and invariants**
| Lifecycle state | User.is_active | Login/session issuance | Self-reactivation |
|---|---:|---|---|
| PENDING_VERIFICATION | false | Denied | Verification flow only |
| ACTIVE | true | Eligible subject to authentication and risk policy | Not applicable |
| DEACTIVATED | false | Denied; all sessions revoked | Guarded process may be available |
| CLOSURE_REQUESTED | false | Denied immediately; sessions/challenges revoked | Request may be withdrawn only before CLOSED, through guarded recovery |
| CLOSED | false | Denied | Not permitted |
| ERASURE_PENDING | false | Denied | Not permitted |
| ERASURE_COMPLETED | false | Denied | Not permitted |

A SecurityHold may coexist with any lifecycle state. An active hold blocks login, refresh and sensitive tenant access regardless of lifecycle state. A hold is not automatically cleared by a timer, successful password entry, account reactivation or closure request.

**Transition contract**
- PENDING_VERIFICATION → ACTIVE only after verified email and required registration checks.
- ACTIVE → DEACTIVATED through authenticated self-service with recent password reauthentication and email OTP; a controlled authorized platform workflow may also deactivate.
- ACTIVE or DEACTIVATED → CLOSURE_REQUESTED only through authenticated/recovery-proven request and ownership/retention prechecks. CLOSURE_REQUESTED disables login and revokes sessions immediately.
- DEACTIVATED → ACTIVE only through the defined reactivation proof and checks.
- CLOSURE_REQUESTED → DEACTIVATED only when the request is withdrawn before CLOSED and guarded reactivation succeeds.
- CLOSURE_REQUESTED → CLOSED only after ownership, legal/retention, outstanding financial/operational and audit checks pass.
- CLOSED → ERASURE_PENDING → ERASURE_COMPLETED only through a separately authorized retention/erasure workflow. No automatic hard-delete or cascade.
- CLOSED and ERASURE_COMPLETED are terminal for self-service. Any exceptional correction requires separately approved platform/legal workflow, not a public reactivation endpoint.
- Every transition records previous/new state, actor, authority, reason code, timestamp, correlation ID and relevant evidence reference; no secret or unnecessary personal data is copied into the event.
- Last-active-Owner invariant from F0.1.3 is checked in the same transaction before any transition that could remove or disable an Owner. Ownership transfer must complete first.

**SecurityHold contract**
- Logical attributes: hold_id, user_id, state (ACTIVE/RELEASED), reason_code, scope, opened_at, opened_by_actor_type/id, review_due_at, released_at, released_by_actor_type/id, release_reason_code, evidence_reference, correlation_id and audit linkage.
- Actor types and authorization are controlled by F0.1.8 platform-support design. Tenant Owner/Admin cannot silently clear a platform security hold.
- Reason codes are controlled and non-free-text by default; sensitive investigation notes/evidence are held in a restricted system, not ordinary account profile fields.
- A review deadline creates an overdue review alert; it never auto-releases the hold.
- Opening a hold revokes sessions, remembered-device markers and active auth/recovery challenges. Release is explicit, authorized, audited and followed by fresh authentication; no session is automatically restored.
- Hold creation/release must be atomic with effective auth-state checks. If hold authority cannot be read, login/refresh/sensitive access fails closed.

**Closure and erasure boundary**
- Closure preserves business, billing, payment, tax, audit and membership history according to approved retention rules. User account closure does not delete a Business or transfer ownership automatically.
- Erasure/pseudonymization is a separate approved workflow after legal/contractual retention assessment; no blanket cascade and no automatic identifier release.
- Legal hold blocks destructive erasure steps until released by authorized authority.
- Retention periods and legal bases are not invented in F0.1.4; they remain a documented legal/compliance gate and F0.1.7 retention implementation dependency.

### 27.19 AUTH-13 — MFA, passkeys and OAuth scope (OWNER-APPROVED — 2026-12-16)

**MVP inclusion**
- Password + verified email is the primary login flow.
- Email OTP is used for new/untrusted device, elevated-risk login and explicitly classified sensitive actions; it is not an unconditional second factor on every routine trusted-device login.
- Email OTP is also used for signup verification, password recovery and verified-email change as specified elsewhere in this design.
- No social OAuth, passkey/WebAuthn, TOTP authenticator app, SMS OTP, WhatsApp OTP, backup codes or passwordless login is exposed in the MVP.
- No unreviewed OAuth callback, provider credential, account-linking or identity-merging endpoint may be added as an implementation convenience.

**Future extension boundary**
- Passkeys/WebAuthn may be evaluated as phishing-resistant authentication in a later checkpoint, including credential registration/removal, attestation policy, lost-device recovery and fallback.
- TOTP or another independent factor requires seed protection, enrollment confirmation, recovery codes, replay prevention, clock drift policy, factor removal and recovery design before approval.
- OAuth requires provider allowlisting, state and PKCE, exact redirect URI allowlisting, nonce where applicable, verified provider identity mapping, account-linking proof, unlinking/recovery and provider outage handling. OAuth identity must never bypass mandatory verified-email account rules without an explicit owner-approved policy.
- Adding a factor does not change F0.1.3 global identifier uniqueness or create tenant authorization.
- Any future factor/channel is a new design change with its own threat model, API contracts, recovery, abuse limits, audit events and regression cases. It is not enabled merely because an extension interface exists.

**Approved trade-off:** Deferring OAuth/passkeys/TOTP reduces MVP implementation and recovery complexity, but offers fewer login choices and no independent authenticator-app factor. Email-first remains the explicit MVP boundary.

### 27.20 AUTH-15 — security notification contract (OWNER-APPROVED — 2026-12-16)

**Channel and destination**
- Email is the only authentication/security-notification channel in MVP, sent only to the User's current verified email.
- For verified-email change, send a security notice to both the old verified email and the newly verified email after successful atomic claim. A pending candidate must not become the notification destination for unrelated account events.
- SMS and WhatsApp security notifications are not enabled in MVP.
- Notification delivery is asynchronous through the F0.1.7 outbox/event contract. Security state transitions never wait for email provider availability and are never rolled back because delivery failed.

**Event catalogue**
| Event | Recipient/timing | Required content |
|---|---|---|
| Successful login on new/untrusted device | Current verified email, after session creation | Login alert, approximate time and coarse client label; safe account-security guidance |
| High-risk login blocked | Current verified email where safe and not attacker-controlled | Generic blocked-attempt alert; no internal risk signals |
| Password reset/change completed | Current verified email, after commit | Confirmation and recovery guidance |
| Verified-email change completed | Old and new verified email, after commit | Change confirmation; if unexpected, direct user to controlled recovery |
| Logout-all or remote session revocation | Current verified email, after commit | Security action confirmation |
| Account deactivation/closure request/state change | Current verified email, subject to safe delivery and lifecycle rules | State/action confirmation and allowed next step |
| Security hold opened/released | Current verified email only when disclosure is safe and policy permits | Generic restriction/release notice; never reveal investigation details |
| Repeated recovery/challenge abuse | Current verified email only where it does not aid an attacker | Generic security alert and safe guidance |

**Message safety**
- Never include password, OTP, access/refresh credential, recovery token, full reset URL, secret, internal reason/evidence, complete IP address, full device fingerprint or tenant data.
- Do not reveal whether an arbitrary submitted email belongs to an account in public API responses or outbound messages.
- Email templates must not contain a clickable action that performs a sensitive state transition without fresh authentication and purpose-bound proof.
- Include event time, action summary, coarse device/location only when privacy-approved, and a route to the authenticated security/session page.
- Notification preferences cannot disable mandatory critical security notices in MVP. Preference management and legally required communication controls are a separate reviewed design.
- Provider failure, bounce or delay is recorded and retried by F0.1.7 delivery policy; it does not reverse the security event. Repeated permanent failure creates an operational alert without exposing secrets.

### 27.21 AUTH-16 — security event, audit and retention contract (OWNER-APPROVED — 2026-12-16)

**Event design boundary**
- F0.1.4 defines event semantics and minimum fields. F0.1.7 defines durable audit storage, outbox/inbox, idempotency, delivery retries and transactional persistence. F0.1.4 must not invent a second competing audit/outbox implementation.
- Security-relevant state changes must commit with an audit/outbox event in the same database transaction where the underlying state is changed. External email/provider calls occur after commit.
- Security events are append-oriented. Corrections are represented by a compensating/correction event; historical event rows are not silently edited or deleted through application APIs.
- Audit access is restricted and separately monitored. Tenant users cannot read platform-wide security events; platform access follows F0.1.8 purpose-bound authorization.

**Minimum event envelope**
event_id, event_type, schema_version, occurred_at_utc, actor_type, actor_id (nullable for anonymous), subject_user_id (nullable), session_id (nullable), credential_family_id (nullable), outcome (SUCCESS/DENIED/FAILED/CHALLENGE_REQUIRED), reason_code (controlled), source_channel, correlation_id, request_id, coarse client metadata, privacy-minimized network metadata, and evidence/reference identifiers where needed. Field-level optionality and exact persistence model are finalized in F0.1.7.

**Required event catalogue**
- Signup started, email challenge issued/verified/expired/failed.
- Login succeeded/failed, step-up required/succeeded/failed, suspicious login blocked.
- Password set/changed/reset requested/reset completed.
- Refresh succeeded/failed/replay detected; session created/revoked/expired; logout/logout-all.
- Remembered-device marker issued/rotated/revoked/replay detected.
- Email change requested/verified/completed/expired/conflicted.
- Reactivation requested/approved/denied/completed; deactivation; closure requested/cancelled/completed; erasure state transitions.
- Security hold opened/review overdue/released.
- Notification queued/delivered/failed/permanently failed, without message secrets.
- Rate limit/throttle triggered and abuse-control dependency unavailable.
- Authentication policy/configuration or signing/HMAC key version changed, without recording secret key material.

**Never record**
Passwords, password hashes in event payloads, OTP values/digests, raw access/refresh credentials, reset/recovery tokens, cookie values, Authorization headers, secret keys, full request bodies, or unnecessary sensitive profile data. Hashes/digests used for credential verification are not copied into audit events.

**Retention and privacy**
- Retention is purpose-based and separated for security events, operational logs, session metadata, notification delivery metadata and legal-hold evidence.
- Do not set a numeric retention period in this checkpoint without legal/compliance approval. The owner-approved retention schedule must identify purpose, data category, retention trigger, duration, deletion/pseudonymization method, legal-hold behavior, backup expiry and access authority.
- IP/network metadata is minimized and time-bounded; do not retain full IP or detailed user-agent indefinitely by default.
- Security events needed to preserve financial/business history are not automatically erased with a User profile; pseudonymization and identifier reservation require approved legal basis and F0.1.3/F0.1.7 reconciliation.
- Backup deletion is not represented as immediate merely because a primary record was erased. Backup lifecycle and restore-time suppression/revocation rules must be specified before production.
- Access/export/erasure requests involving audit records are handled through the approved retention/legal workflow, not direct User deletion.

### 27.22 AUTH-17 — user-visible session and device management (OWNER-APPROVED — 2026-12-16)

**Session inventory**
- Authenticated User may list only their own active and recently revoked sessions. Query parameters cannot select another User.
- Each entry exposes session identifier, current-session flag, created time, last activity time, expiry, coarse client/device label, authentication/step-up time and approximate location only if approved.
- Never expose raw credentials, credential digests, refresh-family internals, risk scores, security-hold notes, internal IP intelligence or another User's sessions.
- Current session is clearly identified. User can revoke any other session and use logout-all to revoke all sessions including the current one.
- Revocation is immediate after commit and idempotent. A revoked session cannot be reactivated; a new login creates a new session.
- Session inventory pagination is bounded; default ordering is most recently active first. Recently revoked entries may be retained for a limited, approved display window; exact retention follows AUTH-16.

**Device metadata and trust**
- Device marker is a random opaque revocable convenience/risk signal as already specified in §27.9; it is not an authentication factor, session credential or identity proof.
- Store coarse user-agent family/platform and a user-editable label if needed. Do not use canvas/audio/font fingerprinting, persistent cross-site identifiers or invasive fingerprinting.
- IP-derived location must be explicitly labelled approximate and omitted if confidence is low. Raw IP access is restricted to security operations and subject to AUTH-16 retention.
- A remembered device never bypasses password authentication. It may suppress only the new-device OTP branch when marker is valid and no elevated-risk trigger exists. Sensitive-action step-up remains required regardless of remembered status.
- Password reset/change, email change, logout-all, security hold, deactivation, closure and suspected compromise revoke device markers.

**Proposed API/UI contract**
- GET /auth/sessions returns the caller's bounded session inventory.
- DELETE /auth/sessions/{session_id} revokes one caller-owned session.
- POST /auth/logout-all revokes all sessions and device markers.
- GET /auth/devices returns caller-owned remembered-device metadata only; raw marker is never returned.
- DELETE /auth/devices/{device_id} revokes one marker.
- Cross-user, nonexistent and already-revoked IDs use safe, non-enumerating response semantics.
- Session and device lists are security settings, not tenant-scoped resources. Business switching does not change ownership of a global User session.

**Trade-off:** A visible inventory and remote revocation improve account control and incident response, but expose limited metadata and require reliable session-state reads. Coarse metadata, strict ownership checks and short display retention minimize privacy cost.

### 27.23 remaining-design regression scenarios (PROPOSED; NOT EXECUTED)

The following scenarios extend AUTH-R01–R30. They are design acceptance cases, not evidence of implemented or passing tests.

| Test ID | Decision area | Scenario | Expected assertion |
|---|---|---|---|
| AUTH-R31 | AUTH-08 | Access secret presented to refresh endpoint | Rejected by credential-purpose separation |
| AUTH-R32 | AUTH-08 | Refresh secret presented to application API | Rejected; no application access |
| AUTH-R33 | AUTH-08 | Raw credential appears in logs/traces/errors | Redaction test detects no secret leakage |
| AUTH-R34 | AUTH-08 | Two concurrent refresh requests use same token | Exactly one rotation succeeds; no forked successor |
| AUTH-R35 | AUTH-08 | Consumed refresh token replayed | Session family revoked; security event emitted |
| AUTH-R36 | AUTH-08 | Database unavailable during refresh | Fail closed; no cached acceptance |
| AUTH-R37 | AUTH-08 | Refresh transaction rolls back | Prior token remains valid; no partial successor |
| AUTH-R38 | AUTH-09 | Access credential at exact expiry boundary | Rejected at expires_at |
| AUTH-R39 | AUTH-09 | Refresh at idle-expiry boundary | Rejected at/after idle expiry |
| AUTH-R40 | AUTH-09 | Refresh repeatedly before absolute expiry | Absolute expiry never extends |
| AUTH-R41 | AUTH-09 | Password reset with multiple active sessions | All sessions and device markers revoked |
| AUTH-R42 | AUTH-09 | Revocation cache/replica is stale | Sensitive operation rejects stale session |
| AUTH-R43 | AUTH-10 | Lifecycle state and User.is_active disagree | Transaction rejected or auth fails closed; invariant violation alerted |
| AUTH-R44 | AUTH-10 | Security hold coexists with ACTIVE lifecycle | Login/refresh denied while hold active |
| AUTH-R45 | AUTH-10 | Hold review deadline passes | Hold remains active; overdue review event/alert emitted |
| AUTH-R46 | AUTH-10 | Closure requested by last active Owner | Request blocked until ownership invariant is satisfied |
| AUTH-R47 | AUTH-10 | Closed User attempts self-reactivation | Denied; controlled exceptional workflow only |
| AUTH-R48 | AUTH-13 | OAuth/passkey/TOTP endpoint attempted in MVP | No such authentication path is enabled |
| AUTH-R49 | AUTH-13 | Future OAuth identity uses unverified email | Cannot bypass verified-email account eligibility |
| AUTH-R50 | AUTH-15 | Email notification provider unavailable after password reset | Password reset remains committed; delivery retry/event recorded |
| AUTH-R51 | AUTH-15 | Notification template rendering | No OTP, token, password, reset secret or internal risk details |
| AUTH-R52 | AUTH-15 | Email change completes | Old and new verified destinations notified after commit |
| AUTH-R53 | AUTH-16 | Authentication state mutation commits | Required audit/outbox event commits atomically |
| AUTH-R54 | AUTH-16 | Audit event correction requested | Append compensating event; original event remains immutable |
| AUTH-R55 | AUTH-16 | User erasure request with legal hold | Destructive erasure blocked; hold and decision audited |
| AUTH-R56 | AUTH-16 | Backup restored after session revocation | Restore process cannot reactivate revoked credentials |
| AUTH-R57 | AUTH-17 | User requests another User's session ID | No metadata disclosure; safe denied/not-found response |
| AUTH-R58 | AUTH-17 | User revokes current/other session | Correct session(s) revoked immediately and idempotently |
| AUTH-R59 | AUTH-17 | User revokes one remembered device | Marker rejected on next use; other sessions unaffected unless policy escalates |
| AUTH-R60 | AUTH-17 | Low-confidence IP geolocation | Approximate location omitted rather than guessed |

### 27.24 consolidated remaining-design decision register

| Decision | Recommended owner decision | Reason / trade-off | Status |
|---|---|---|---|
| AUTH-08 | Approve opaque random access/refresh credentials with server-side authoritative sessions, keyed digests, atomic refresh rotation and family revocation on confirmed replay | Strong revocation and clear session authority; adds per-request state lookup and DB availability dependency | Owner-approved — 2026-12-16 |
| AUTH-09 | Approve 15-minute access, 7-day refresh idle, 30-day absolute lifetime; rotate on every successful refresh; immediate post-commit revocation matrix | Bounded credential exposure and predictable expiry; more frequent reauthentication and operational load | Owner-approved — 2026-12-16 |
| AUTH-10 | Approve User.is_active as sole core enabled boolean plus separate AccountLifecycle and SecurityHold records with explicit transitions and fail-closed checks | Avoids competing flags and preserves F0.1.3; requires transactionally maintained lifecycle invariants | Owner-approved — 2026-12-16 |
| AUTH-13 | Approve email/password + risk-based email OTP only for MVP; defer OAuth, passkeys, TOTP, SMS, WhatsApp and passwordless login | Keeps MVP recoverable and aligned with approved email-only channel; fewer sign-in options | Owner-approved — 2026-12-16 |
| AUTH-15 | Approve mandatory security email notifications to verified email for listed critical events; async delivery; no secrets; provider failure never reverses security action | User awareness without coupling security transaction to provider uptime | Owner-approved — 2026-12-16 |
| AUTH-16 | Approve event envelope/catalogue and append-oriented semantics in F0.1.4; F0.1.7 owns durable audit/outbox implementation; legal/compliance approves numeric retention periods | Avoids duplicate infrastructure and invented legal retention durations | Owner-approved — 2026-12-16 |
| AUTH-17 | Approve user-owned session/device inventory, remote revocation, coarse metadata, approximate location only when reliable, no invasive fingerprinting | Improves user control while minimizing privacy footprint | Owner-approved — 2026-12-16 |

**Owner decision record (2026-12-16):** The owner explicitly approved all seven recommendations AUTH-08, AUTH-09, AUTH-10, AUTH-13, AUTH-15, AUTH-16 and AUTH-17 together, without amendment. The approved values and boundaries are recorded in §§27.16–27.22. Approval is limited to design policy and contracts; it does not authorize implementation.

**F0.1.4 status after owner decision and fresh audit (2026-12-16):** The remaining design contracts in §§27.16–27.22 and all seven decisions AUTH-08/09/10/13/15/16/17 are owner-approved without amendment. The fresh consolidated audit recorded in §27.25 passed with zero open Critical, High, Medium or Low findings. The remaining gate is explicit owner approval of F0.1.4 closure. F0.1.5 must not begin before that approval.


### 27.25 fresh consolidated F0.1.4 design audit — PASSED (2026-12-16)

**Audit scope and evidence**
- Re-read the complete F0.1.4 Authentication & Account Lifecycle design, including Sections 1–27.24, AUTH-01–AUTH-18, historical findings F14-A01–A12, remediation sections, cross-module contracts and proposed regression coverage.
- Cross-checked against the owner-approved F0.1.1 Multi-Tenant Security, Isolation & Scalability design; F0.1.2 Database Architecture; F0.1.3 Core Database Schema; locked Product Blueprint v1.0; and locked Market Truth v1.0.
- Reviewed consistency of global identity, identifier verification/uniqueness, account eligibility, session and refresh authority, credential secrecy, lifecycle/security holds, last-active-Owner protection, tenant authorization freshness, audit/outbox semantics, privacy/retention boundaries, device visibility, offline-device separation and API/versioning dependencies.
- This was a documentation and architecture consistency audit. No code, SQL, migrations, provider integration or runtime test execution was performed.

**Findings identified and resolved during this audit**

| Finding | Severity | Observation | Resolution |
|---|---|---|---|
| F14-A13 | Medium | Several earlier sections and the original decision register still described AUTH-08/09/10/13/15/16/17 as pending, and §4.3 retained a superseded email-or-phone login recommendation despite the later owner approval. | Reconciled §4.3 and §5; marked §27.15 as a superseded historical snapshot; updated §§27.16–27.22 titles and decision language to owner-approved; recorded the seven decisions consistently. |
| F14-A14 | Medium | Two phone-contact assurance statements still implied phone verification in MVP, conflicting with the approved email-only authentication channel and optional unverified phone-contact policy. | Updated the assurance matrix and identifier invariants to state that phone contact remains unverified in F0.1.4 MVP and has no login, recovery or step-up effect; future phone verification requires a separate approved design. |

Both findings were corrected in the authentication design document before this audit was finalized and the corrected content was re-fetched and verified.

**Cross-document consistency result**
- F0.1.1: PASS — global identity, server-validated BusinessMembership, request-scoped tenant context, Outlet sub-scope, no client-supplied tenant authority, support-access separation and RLS defense-in-depth are preserved.
- F0.1.2: PASS — shared Neon PostgreSQL architecture, UUID identifiers, UTC timestamptz, short transactions, external side effects after commit, transactional outbox/inbox, scoped idempotency and append-oriented audit principles are preserved.
- F0.1.3: PASS — global User remains tenant-independent; nullable email/phone and at-least-one-verified core invariant are preserved; email-only MVP login is an intentionally narrower authentication eligibility rule; global uniqueness, identifier reservation, immutable identity, membership and last-active-Owner constraints are not weakened.
- Blueprint v1.0: PASS — versioned authentication API boundary, offline-first POS, provider isolation, security, auditability and privacy-by-design are respected. Human User authentication is not conflated with offline POS device credentials.
- Market Truth v1.0: PASS — customer/WhatsApp contact is not treated as staff login identity; data minimization, privacy and consent principles are preserved.

**Final audit result**

<badge color="success">PASS</badge> **0 open Critical / 0 open High / 0 open Medium / 0 open Low findings.** No change to the approved F0.1.1–F0.1.3 architecture or locked product baselines is required. All seven remaining owner decisions are recorded as approved without amendment.

**Deferred dependencies that remain intentionally outside F0.1.4**
- F0.1.5 owns RBAC permission/action mapping and authorization matrix.
- F0.1.6 owns invitation and membership lifecycle workflows.
- F0.1.7 owns durable audit/outbox/inbox/idempotency implementation and retention mechanics.
- F0.1.8 owns privileged platform-support actor/workflow authorization.
- F0.2 owns common API transport, cookie/header profile, CSRF/CORS and shared API conventions.
- Offline POS/device checkpoint owns device credentials, local unlock, offline authentication and revocation propagation.
- Legal/compliance review must set numeric retention periods, erasure basis and backup expiry. Production validation must benchmark Argon2id parameters and tune abuse-control thresholds without silently weakening approved policy.

AUTH-T001–T160 and AUTH-R01–R60 remain proposed regression scenarios only; they have not been executed. This audit pass does not constitute implementation readiness testing or project-wide implementation authorization.

**Audit disposition:** Owner formally approved F0.1.4 closure on 2026-12-16. Closure is recorded in §27.26. F0.1.5 may proceed as design-only work; the project-wide implementation gate remains closed.


### 27.26 formal F0.1.4 checkpoint closure record — APPROVED / CLOSED (2026-12-16)

**Owner decision:** On 2026-12-16, the owner explicitly approved: “F0.1.4 — Authentication & Account Lifecycle Design ko formally CLOSE karte hai”. This is the formal closure authorization for this design checkpoint.

**Closure evidence**
- AUTH-01–AUTH-18 have explicit owner-approved dispositions, including all seven remaining decisions AUTH-08/09/10/13/15/16/17.
- Fresh consolidated audit §27.25 passed with F14-A13 and F14-A14 resolved and zero open Critical, High, Medium or Low findings.
- F0.1.1, F0.1.2, F0.1.3, Blueprint v1.0 and Market Truth v1.0 consistency checks passed.
- All design contracts, deferred dependencies and cross-module boundaries are documented.
- AUTH-T001–T160 and AUTH-R01–R60 are proposed scenarios only; none are represented as executed tests.
- Authentication document and Project Design Master Index were updated using the latest fetched blob SHAs and re-fetched for verification.

**Checkpoint disposition:** <badge color="success">APPROVED / CLOSED</badge> F0.1.4 is formally closed as a design checkpoint. Its approved contracts are binding inputs to dependent design checkpoints.

**Authorized next activity:** F0.1.5 RBAC and Authorization Matrix design preparation may begin. This is not implementation authorization.

**Project-wide implementation gate:** <badge color="warning">NOT AUTHORIZED</badge> No code, SQL/DDL, migrations, database changes, APIs, services, UI, provider setup, test execution, deployment, merge or branch promotion is authorized. A separate explicit project-wide implementation authorization remains mandatory after all project designs and cross-module contracts are complete and approved.

**Implementation remains unauthorized:** No code, SQL/DDL, migrations, API implementation, provider setup, UI, test execution, deployment, merge or branch promotion is authorized by this design preparation.
