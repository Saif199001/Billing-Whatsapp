# F0.1.5 — RBAC & Authorization Matrix Design

**Project:** Billing WhatsApp — Cafe Billing + Customer Growth Platform  
**Checkpoint:** F0.1.5  
**Status:** DESIGN DRAFT — CONSOLIDATED AUDIT / FORMAL CLOSURE PENDING — IMPLEMENTATION NOT AUTHORIZED  
**Version:** 0.1  
**Design branch:** `design/f0-1-5-rbac-authorization`  
**Parent baseline:** `design/f0-1-4-auth-account-lifecycle`  
**Prepared on:** 2026-12-16  
**Depends on:** F0.1.1, F0.1.2, F0.1.3 and F0.1.4  
**Product baselines:** `docs/BLUEPRINT.md`, `docs/MARKET_TRUTH.md`

> This is an implementation-ready design specification candidate, not implementation authorization. It defines policy, permission identifiers, role mappings, evaluation order, denial semantics, cache constraints and acceptance scenarios. It does not authorize Django code, SQL/DDL, migrations, database changes, APIs, middleware, UI, RLS activation, provider setup, test execution, deployment, merge or branch promotion. All regression scenarios are proposed and have not been executed.

---

## 1. Purpose and outcome

F0.1.5 defines how an authenticated global User receives narrowly scoped authority to perform an action on a resource belonging to a Business and, where applicable, an Outlet.

The design must make these questions deterministic:

1. Who is the authenticated principal?
2. Which Business membership is being used?
3. Is the User, Business and membership currently eligible?
4. Which centrally managed role is assigned to that membership?
5. Does that role grant the exact action?
6. Is the target object inside the same Business and permitted Outlet scope?
7. Are additional lifecycle, ownership, financial or consent invariants satisfied?
8. If any required fact is missing, stale, inconsistent or unavailable, is the request denied?

**Authentication answers who the caller is. Authorization answers what that caller may do, to which resource, within which tenant and operational scope.**

## 2. Authority and design boundaries

### 2.1 Inherited approved constraints

The following are binding and cannot be weakened by this checkpoint:

- Business is the tenant root; Outlet is a subordinate operational scope.
- User is global and has no `business_id`.
- Every Business-specific action is mediated by the authenticated User's BusinessMembership.
- One membership per `(business_id, user_id)`; one direct `role_id` per membership.
- Exactly five centrally managed MVP roles exist: `owner`, `admin`, `manager`, `cashier`, `viewer`.
- No custom tenant roles or tenant-controlled RolePermission mappings in MVP.
- `outlet_access_mode` is either `ALL_OUTLETS` or `SELECTED_OUTLETS`; selected scope with zero active grants means zero Outlet access.
- BusinessMembership, Outlet and OutletAccess identity/scope immutability and same-Business composite relationships remain binding.
- A Business must retain at least one active Owner; last-Owner safeguards cannot be bypassed.
- Role, Permission and RolePermission are global platform reference data; runtime database principal is read-only on those catalogue tables.
- Inactive Role or Permission never grants authorization.
- Client-supplied Business/Outlet/object IDs are selectors, never proof of authority.
- RLS is defense in depth; application-level authorization is mandatory.
- Authentication uses F0.1.4's server-side authoritative session model. Stale token claims cannot grant Business access.
- Platform support access is separate, purpose-bound, time-bounded and audited under CORE-11; F0.1.8 owns its operational workflow.

### 2.2 Included

- Authorization vocabulary, policy model and evaluation sequence.
- Stable permission-code conventions and MVP permission catalogue.
- Five-role permission matrix.
- Business-wide and Outlet-scoped access rules.
- Object-level and tenant-aware authorization.
- Sensitive-action and last-Owner protection boundaries.
- Deny-by-default, failure and cache invalidation semantics.
- API/service integration contracts and authorization decision evidence.
- Threat model and proposed regression acceptance scenarios.

### 2.3 Excluded / deferred

- Authentication, passwords, OTP, session issuance and account recovery (F0.1.4).
- Invitation delivery, acceptance, expiry and membership lifecycle orchestration (F0.1.6).
- Durable audit/outbox/inbox/idempotency schema and retention mechanics (F0.1.7).
- Platform support actor, break-glass and impersonation workflows (F0.1.8).
- Shared API transport, CSRF/CORS, cookie/header profile and common API conventions (F0.2).
- Offline POS device credentials, local unlock, device authorization and revocation propagation (offline/POS checkpoint).
- Subscription entitlements, plan limits and billing gates (commercial/platform entitlement checkpoint).
- Custom roles, arbitrary per-Business permission editing, delegated custom policy and multi-role memberships.
- Concrete Django implementation, database schema alterations, SQL/DDL, migrations, runtime configuration and executable tests.

## 3. Authorization vocabulary

| Term | Meaning |
|---|---|
| Principal | Authenticated global User identified by the authoritative F0.1.4 session |
| Business context | Server-validated BusinessMembership selected for this request |
| Role | One of the five centrally managed roles assigned to the membership |
| Permission | Stable catalogue entry authorizing one named action |
| Resource | Domain object or collection on which an action is requested |
| Business scope | The tenant boundary identified by Business |
| Outlet scope | All active Outlets or explicitly granted active Outlets under the same Business |
| Object policy | Additional rule about the target record, ownership, state or relationship |
| Decision | Allow or deny, with a controlled internal reason code |
| Policy version | Version of role-permission catalogue and policy rules used for evaluation |

Permission grants are necessary but not always sufficient. A permission cannot override object state, tenant isolation, lifecycle rules, financial invariants, consent requirements or last-Owner protection.

## 4. Logical authorization model

```text
Authenticated session
       |
       v
Global User + account/security eligibility
       |
       v
Requested Business selector
       |
       v
Server resolves active BusinessMembership
       |
       +--> Business active?
       +--> Membership active?
       +--> Role exists and active?
       +--> User active and no blocking SecurityHold?
       |
       v
RolePermission + active Permission
       |
       v
Business + Outlet scope
       |
       v
Tenant-safe object lookup
       |
       v
Object/state/business-rule policy
       |
       v
ALLOW or DENY (default)
```

No client-side role, permission, outlet list, business ID, object owner field or cached UI state is an authorization authority.

## 5. Permission identifier standard

### 5.1 Format

Permission codes use lowercase dot-separated stable identifiers:

`<domain>.<resource>.<action>`

For compact domains where the resource is unambiguous, `<domain>.<action>` may be used only when the catalogue explicitly documents that convention. New codes must prefer the three-part form.

Examples:
- `business.profile.read`
- `members.role.assign`
- `outlets.access.manage`
- `orders.void`
- `payments.refund.request`

### 5.2 Catalogue rules

1. A permission code is globally unique, immutable and never reused for a different meaning.
2. Permission codes are machine contracts; display labels and descriptions may change only through reviewed catalogue releases.
3. Retired permissions are deactivated, not physically deleted; their codes remain reserved.
4. Inactive Permission or inactive Role always denies, even if a RolePermission mapping exists.
5. The runtime application database principal has SELECT-only access to Role, Permission and RolePermission reference tables.
6. Only a controlled deployment/migration authority may change global role/permission catalogues and mappings.
7. Business Owner/Admin cannot create roles, create permissions or modify global mappings.
8. Avoid wildcard permissions such as `admin.all`, `business.*` or `resource.manage_all`.
9. Every API operation and service use case must map to one or more explicit permission codes before implementation.
10. Permission removal/deactivation requires impact analysis, regression coverage and authorization-cache/policy-version invalidation.

## 6. MVP permission catalogue

The following is the approved complete initial catalogue for the product capabilities identified in Blueprint v1.0. A domain marked deferred is not granted merely because its code is reserved here; the corresponding product module must define its final object and lifecycle contracts before implementation.

### 6.1 Business and settings

| Permission code | Meaning |
|---|---|
| `business.profile.read` | Read Business profile and operational identity |
| `business.profile.update` | Update editable Business profile fields |
| `business.settings.read` | Read Business settings |
| `business.settings.update` | Update Business settings excluding protected identity/financial controls |
| `business.lifecycle.suspend` | Request/perform authorized Business suspension through controlled workflow |
| `business.lifecycle.close` | Request/perform Business closure through controlled workflow |
| `business.ownership.transfer` | Initiate/complete ownership transfer through protected workflow |

Lifecycle and ownership permissions do not bypass last-Owner rules, reauthentication/step-up requirements, legal holds or dedicated workflow approval.

### 6.2 Membership and access administration

| Permission code | Meaning |
|---|---|
| `members.read` | Read memberships in the active Business |
| `members.invite` | Create an invitation through F0.1.6 workflow |
| `members.update` | Update permitted membership profile/operational attributes |
| `members.suspend` | Suspend a membership through lifecycle workflow |
| `members.revoke` | Revoke a membership through lifecycle workflow |
| `members.role.assign` | Assign/change one of the five allowed roles |
| `members.outlet_scope.read` | Read a member's Outlet scope |
| `members.outlet_scope.manage` | Change ALL_OUTLETS/SELECTED_OUTLETS and grants atomically |
| `members.sessions.view` | View security/session information only where F0.1.4 explicitly permits the subject scope |

Membership operations are always same-Business. A membership manager cannot mutate global authentication credentials or inspect another User's private session inventory. `members.sessions.view` is intentionally not mapped to any tenant role in this design.

### 6.3 Outlets

| Permission code | Meaning |
|---|---|
| `outlets.read` | Read authorized Outlet records |
| `outlets.create` | Create an Outlet under the active Business |
| `outlets.update` | Update permitted Outlet details |
| `outlets.deactivate` | Inactivate an Outlet through lifecycle workflow |
| `outlets.close` | Close an Outlet through lifecycle workflow |

Outlet lifecycle actions must preserve historical references and coordinate OutletAccess grant revocation under F0.1.3 A10/A11.

### 6.4 Catalog and pricing

| Permission code | Meaning |
|---|---|
| `catalog.read` | Read categories, products, variants, modifiers and availability |
| `catalog.create` | Create catalog records |
| `catalog.update` | Update catalog records |
| `catalog.archive` | Archive/deactivate catalog records without deleting transaction history |
| `pricing.read` | Read prices and pricing configuration |
| `pricing.update` | Change permitted prices and pricing rules |

Tax/GST configuration is not included in this catalogue; F0.5 must define its protected permissions and maker/checker requirements before implementation.

### 6.5 Orders, bills and KOT

| Permission code | Meaning |
|---|---|
| `orders.read` | Read authorized orders/bills and permitted details |
| `orders.create` | Create orders and bills |
| `orders.update` | Update mutable order details before protected lifecycle transitions |
| `orders.discount.apply` | Apply discounts within separately defined limits |
| `orders.void.request` | Request void/cancellation |
| `orders.void.approve` | Approve void/cancellation where maker/checker policy requires |
| `kot.read` | Read kitchen tickets and status |
| `kot.update_status` | Advance KOT through permitted states |

Void approval is a distinct action. A role with `orders.void.request` does not thereby receive `orders.void.approve`.

### 6.6 Payments and refunds

| Permission code | Meaning |
|---|---|
| `payments.read` | Read payment records and permitted reconciliation details |
| `payments.record` | Record an allowed payment tender against a valid bill |
| `payments.reconcile` | Perform permitted reconciliation actions |
| `payments.refund.request` | Request a refund |
| `payments.refund.approve` | Approve a refund through protected workflow |

Refund request and approval are deliberately separate. Final payment state, settlement, idempotency and accounting rules belong to F0.7; this matrix cannot authorize an invalid financial transition.

### 6.7 Customers and consent

| Permission code | Meaning |
|---|---|
| `customers.read` | Read customer records visible to the Business |
| `customers.create` | Create a customer record |
| `customers.update` | Update permitted customer profile fields |
| `customers.merge.request` | Request a customer merge/deduplication |
| `customers.merge.approve` | Approve a customer merge where required |
| `consent.read` | Read consent/opt-out status for permitted operational purposes |
| `consent.manage` | Record/manage consent only through purpose-bound consent workflows |

A tenant role cannot manufacture customer consent, reverse an opt-out without the approved customer-controlled process, or use consent access to bypass privacy policy.

### 6.8 Inventory

| Permission code | Meaning |
|---|---|
| `inventory.read` | Read stock and movement records |
| `inventory.adjust.request` | Request stock adjustment |
| `inventory.adjust.approve` | Approve protected stock adjustments |
| `inventory.configure` | Manage stock-item and mapping configuration |

Inventory lifecycle, costing and approval thresholds are finalized in F0.9.

### 6.9 Campaigns and engagement

| Permission code | Meaning |
|---|---|
| `campaigns.read` | Read campaigns and audience summaries |
| `campaigns.create` | Create draft campaigns |
| `campaigns.update` | Update draft campaigns |
| `campaigns.approve` | Approve campaign execution |
| `campaigns.execute` | Execute an approved campaign |
| `engagement.read` | Read permitted message delivery/engagement status |

These permissions never override consent, opt-out, approved-template, frequency, provider or policy gates. Final campaign contracts belong to F0.11/F0.13.

### 6.10 Reports and exports

| Permission code | Meaning |
|---|---|
| `reports.read` | Read permitted operational reports |
| `reports.financial.read` | Read financial reports |
| `reports.customer.read` | Read customer-level analytics permitted by privacy policy |
| `data.export.request` | Request an authorized Business data export |
| `data.export.approve` | Approve protected/high-volume or sensitive exports |

Export access is not equivalent to unrestricted database access. Export jobs must preserve tenant scope, privacy rules, audit and bounded resource controls.

## 7. Approved five-role permission matrix

Legend:
- **A** = all permissions in the group.
- **R** = read-only permissions in the group.
- **S** = selected permissions explicitly listed below.
- **—** = no permission by default.

| Permission group | Owner | Admin | Manager | Cashier | Viewer |
|---|---:|---:|---:|---:|---:|
| Business profile/settings | A | S | R | — | R |
| Business suspend/close/ownership transfer | S | — | — | — | — |
| Membership read/invite/update/suspend/revoke | A | S | R | — | — |
| Membership role assignment | A | S | — | — | — |
| Outlet scope administration | A | S | — | — | — |
| Outlet read/create/update/lifecycle | A | S | S | R | R |
| Catalog read/create/update/archive | A | S | S | R | R |
| Pricing read/update | A | S | S | R | R |
| Orders read/create/update/discount | A | S | S | S | R |
| Void request | A | S | S | S | — |
| Void approval | A | — | — | — | — |
| KOT read/status update | A | S | S | S | R |
| Payments read/record/reconcile | A | S | S | S | R |
| Refund request | A | S | S | S | — |
| Refund approval | A | — | — | — | — |
| Customers read/create/update | A | S | S | S | R |
| Customer merge request | A | S | S | — | — |
| Customer merge approval | A | — | — | — | — |
| Consent read/manage | A | S | S | S | R |
| Inventory read/configure/adjust request | A | S | S | — | R |
| Inventory adjustment approval | A | — | — | — | — |
| Campaign read/create/update | A | S | S | — | R |
| Campaign approval/execution | A | S | — | — | — |
| Engagement read | A | S | S | — | R |
| Operational reports | A | S | S | S | R |
| Financial reports | A | S | — | — | — |
| Customer reports | A | S | S | — | R |
| Data export request | A | S | — | — | — |
| Data export approval | A | — | — | — | — |
| Global catalogue administration | — | — | — | — | — |
| Platform support access | — | — | — | — | — |
| Tenant-wide security/session inventory | — | — | — | — | — |

**Important:** This group-level matrix is a readable summary. The exact per-permission assignment is authoritative in §8. No role receives a group-level wildcard in implementation.

### Role intent

- **Owner:** full tenant administration and operational authority, subject to non-bypassable lifecycle, last-Owner, security, financial and legal invariants. Certain high-impact actions require step-up and/or protected workflow.
- **Admin:** delegated Business administration and operational management. Cannot close/transfer ownership, approve protected financial/void/inventory/export actions, alter global role catalogue or grant self-elevation.
- **Manager:** day-to-day operations across only their authorized Outlet scope. May perform routine operations and request protected actions, but does not approve their own high-impact requests.
- **Cashier:** front-counter order, KOT and payment workflows plus narrowly necessary customer capture. No membership administration, configuration, financial reporting or protected approvals.
- **Viewer:** read-only access to permitted operational and reporting resources. No write, approval, export or administration permissions.

## 8. Approved exact RolePermission mapping

This section is the authoritative approved mapping. Each code not listed for a role is denied. The mapping is centralized reference data and must be version-controlled.

### 8.1 Owner

Owner receives every active tenant-operational permission in §6, except:
- `members.sessions.view`
- any global catalogue administration permission (none is defined for tenant roles)
- any platform support permission (none is defined for tenant roles)

Owner is subject to every non-bypassable policy in §10. “Owner receives all tenant-operational permissions” does not mean Owner may violate financial, legal, lifecycle, consent, tenant or last-Owner invariants.

### 8.2 Admin

Admin receives:
- Business: `business.profile.read`, `business.profile.update`, `business.settings.read`, `business.settings.update`
- Members: `members.read`, `members.invite`, `members.update`, `members.suspend`, `members.revoke`, `members.role.assign`, `members.outlet_scope.read`, `members.outlet_scope.manage`
- Outlets: `outlets.read`, `outlets.create`, `outlets.update`, `outlets.deactivate`, `outlets.close`
- Catalog/pricing: all read/create/update/archive and pricing read/update codes
- Orders/KOT: `orders.read`, `orders.create`, `orders.update`, `orders.discount.apply`, `orders.void.request`, `kot.read`, `kot.update_status`
- Payments: `payments.read`, `payments.record`, `payments.reconcile`, `payments.refund.request`
- Customers/consent: `customers.read`, `customers.create`, `customers.update`, `customers.merge.request`; `consent.read`, `consent.manage`. Customer merge approval is Owner-only.
- Inventory: `inventory.read`, `inventory.configure`, `inventory.adjust.request`
- Campaigns/engagement: `campaigns.read`, `campaigns.create`, `campaigns.update`, `campaigns.approve`, `campaigns.execute`, `engagement.read`
- Reports/exports: `reports.read`, `reports.financial.read`, `reports.customer.read`, `data.export.request`

Admin does not receive Business suspension/closure/ownership transfer, void approval, refund approval, inventory adjustment approval, export approval, tenant-wide session inventory or platform-support access.

### 8.3 Manager

Manager receives:
- Business: `business.profile.read`, `business.settings.read`
- Members: `members.read`
- Outlets: `outlets.read`
- Catalog/pricing: `catalog.read`, `catalog.create`, `catalog.update`, `pricing.read`, `pricing.update`
- Orders/KOT: `orders.read`, `orders.create`, `orders.update`, `orders.discount.apply`, `orders.void.request`, `kot.read`, `kot.update_status`
- Payments: `payments.read`, `payments.record`, `payments.reconcile`, `payments.refund.request`
- Customers/consent: `customers.read`, `customers.create`, `customers.update`, `customers.merge.request`, `consent.read`, `consent.manage`
- Inventory: `inventory.read`, `inventory.configure`, `inventory.adjust.request`
- Campaigns/engagement: `campaigns.read`, `campaigns.create`, `campaigns.update`, `engagement.read`
- Reports: `reports.read`, `reports.customer.read`

Manager does not receive membership mutation, role assignment, Outlet scope administration, Business settings update, financial reports, campaign approval/execution, protected approval or data export permissions.

### 8.4 Cashier

Cashier receives:
- Outlets: `outlets.read`
- Catalog/pricing: `catalog.read`, `pricing.read`
- Orders/KOT: `orders.read`, `orders.create`, `orders.update`, `orders.discount.apply`, `orders.void.request`, `kot.read`, `kot.update_status`
- Payments: `payments.read`, `payments.record`, `payments.refund.request`
- Customers/consent: `customers.read`, `customers.create`, `customers.update`, `consent.read`, `consent.manage`
- Reports: `reports.read`

Cashier does not receive inventory, campaign, membership, Business settings, financial/customer analytics, reconciliation, approval or export permissions.

### 8.5 Viewer

Viewer receives:
- Business: `business.profile.read`, `business.settings.read`
- Members: `members.read`
- Outlets: `outlets.read`
- Catalog/pricing: `catalog.read`, `pricing.read`
- Orders/KOT: `orders.read`, `kot.read`
- Payments: `payments.read`
- Customers/consent: `customers.read`, `consent.read`
- Inventory: `inventory.read`
- Campaigns/engagement: `campaigns.read`, `engagement.read`
- Reports: `reports.read`, `reports.customer.read`

Viewer receives no write, approval, export, membership administration, financial report or Business lifecycle permission.

## 9. Business and Outlet scope evaluation

### 9.1 Required context

Every tenant request must resolve:
- authenticated global User from the F0.1.4 authoritative session;
- one requested Business selector;
- exactly one matching BusinessMembership for that User and Business;
- current Business state;
- current membership state and role;
- target Outlet where the resource is Outlet-scoped.

The requested Business selector may be supplied by route/header/body according to F0.2 transport design, but its transport location does not confer authority.

### 9.2 Business-level resources

For resources without an Outlet dimension:
- require active User/account eligibility;
- require active Business;
- require active BusinessMembership;
- require active assigned Role;
- require the exact Permission;
- require object-level policy and any domain invariant.

Outlet scope does not silently narrow truly Business-wide resources unless the domain explicitly defines an Outlet filter. A Business-wide read must still be tenant-scoped and may require an additional permission.

### 9.3 Outlet-level resources

For an Outlet-scoped operation:
1. Target Outlet must belong to the same Business as the active membership.
2. Target Outlet must be active.
3. Membership `ALL_OUTLETS`: the membership may access any active Outlet in that same active Business, subject to permission.
4. Membership `SELECTED_OUTLETS`: an active OutletAccess grant must exist for that exact Business + membership + Outlet.
5. Zero active grants in SELECTED mode means deny every Outlet-scoped request.
6. An active grant under ALL_OUTLETS is an inconsistent state and must deny/fail closed and raise an integrity alert.
7. Cross-Business Outlet IDs must not be resolved into data visible to the caller.
8. Outlet closure/inactivation and membership suspension/revocation follow F0.1.3 A10/A11 and revoke affected grants atomically.

### 9.4 Resource with mixed scope

If a resource has both Business and Outlet dimensions, authorization must enforce both:
- BusinessMembership grants tenant context;
- role permission grants the action;
- OutletAccess grants the operational Outlet scope;
- same-Business constraints bind the object graph.

No fallback from missing Outlet to Business-wide access is permitted.

## 10. Non-bypassable policy and protected actions

RolePermission is only one gate. The following policies are mandatory regardless of role:

1. **Tenant boundary:** no read/write across Business IDs.
2. **Lifecycle:** inactive User, blocking SecurityHold, inactive/suspended/closed Business or non-active membership denies tenant operation.
3. **Role/Permission status:** inactive Role or Permission denies, regardless of cache or mapping.
4. **Last active Owner:** cannot suspend, revoke, demote, deactivate or otherwise disable the last qualifying active Owner. Ownership transfer is atomic and must preserve at least one active Owner.
5. **Self-elevation:** a caller cannot grant themselves a higher role or broader Outlet scope merely because they have a membership-management permission. Role assignment must target another membership; any exceptional owner self-change is rejected unless a dedicated, separately approved workflow explicitly permits it.
6. **Protected approval:** request and approval are distinct permissions. A principal who created a protected request cannot approve the same request. The workflow must bind requester, approver, subject, amount/state and correlation to prevent substitution.
7. **Financial integrity:** no permission authorizes an invalid bill/payment/refund/void state transition, duplicate financial mutation or balance inconsistency.
8. **Discount limits:** `orders.discount.apply` is necessary but not sufficient; F0.6/F0.5 must define thresholds, allowed discount types, price/tax effects and any approval escalation before implementation.
9. **Refunds:** request and approval remain separate. Refund settlement, idempotency and provider/payment-state rules belong to F0.7.
10. **Consent:** campaign/engagement actions must honor purpose-specific consent, opt-out, templates, frequency limits and applicable provider rules.
11. **Export:** export permission is bounded by tenant, purpose, privacy policy, size/rate controls and audit; export approval is separate for protected exports.
12. **Object state:** archived, voided, closed, merged or otherwise terminal objects are not writable except through explicitly defined compensating workflows.
13. **Platform support:** tenant roles never grant platform-wide support or impersonation authority.
14. **Offline device:** a human User role is not a device credential; offline device authorization is a separate future contract.
15. **Legal/entitlement gates:** authorization does not bypass legal holds, compliance restrictions or subscription entitlements once those are defined.

### 10.1 Maker-checker baseline

The proposed MVP separates the following requests from approvals:
- Order void: request vs approve.
- Refund: request vs approve.
- Inventory adjustment: request vs approve.
- Protected data export: request vs approve.
- Customer merge: request vs approve.

Only Owner receives these approval permissions. Admin and Manager may request selected actions but cannot approve any protected request. No requester may approve their own request, regardless of role. The approver must be a distinct, currently eligible Owner, and the workflow must revalidate requester identity, approver identity, request state/version, subject and bound amount/state at approval time. There is no Admin/Manager fallback and no self-approval exception. If the sole eligible Owner is also the requester, the request remains pending or may be safely cancelled; the protected action must not execute unless another eligible Owner becomes available and independently approves it. A pending request is not an authorization to perform the protected action.

### 10.2 Role assignment and protected membership rules

The following guardrails refine the proposed role matrix and are mandatory unless the owner explicitly changes them:

- The `owner` role is assignable only by an active Owner through the controlled ownership/role-assignment workflow. Admin cannot assign, remove, demote, suspend or revoke a membership currently holding the Owner role.
- Admin may assign only `admin`, `manager`, `cashier` or `viewer` to a non-Owner target membership. Admin cannot grant a role above the Admin boundary or alter the role of an Owner.
- Manager, Cashier and Viewer have no role-assignment or membership-lifecycle mutation authority.
- An Owner may assign an Owner role to another eligible membership only when the transaction preserves the F0.1.3 invariant that every active Business retains at least one active Owner. The workflow must not create a transient zero-Owner state.
- No actor may change their own role or broaden their own Outlet scope through ordinary membership-management APIs. Ownership transfer is a separate, explicit workflow and must not be implemented as self-service role mutation.
- Suspending/revoking/demoting any Owner membership is restricted to an active Owner and must pass the last-Owner invariant. Admin's general `members.suspend` / `members.revoke` permissions do not apply to Owner memberships.
- Target membership, target Business, target role and resulting Outlet scope must be revalidated in one transaction. Role assignment and scope changes must be audited and trigger authorization-policy cache/version invalidation after commit.

These restrictions are intentionally more specific than a generic role hierarchy. The five role codes are not treated as a numeric privilege ladder for arbitrary inheritance; effective authority is the explicit RolePermission mapping plus these target-role guardrails and all domain policies.

## 11. Object-level authorization contract

### 11.1 Lookup-before-disclosure

- Resolve objects using both the authoritative Business context and object identifier.
- Do not fetch an arbitrary object globally and then rely on the UI to hide it.
- A cross-Business object identifier must return the same externally observable safe response as a nonexistent object where practical.
- Avoid confirming whether another Business's record exists.
- Apply object authorization to nested relationships, attachments, exports, reports and bulk operations, not only top-level records.

### 11.2 Relationship integrity

For every object graph:
- tenant-owned parent and child must share the same Business;
- Outlet-bearing parent/child must share the same Business and valid Outlet;
- actor/grantor/inviter references must be same-Business where F0.1.3 requires;
- foreign keys and composite constraints provide integrity, while service authorization separately proves actor authority;
- UUID opacity is not a substitute for tenant filtering.

### 11.3 Field-level restrictions

A role permission for object update does not automatically authorize every field:
- protected identifiers, Business ownership, tenant keys, membership identity keys and lifecycle timestamps are immutable or workflow-controlled;
- role_id and outlet_access_mode changes require their dedicated permissions and atomic workflows;
- financial totals, paid amounts, tax snapshots, settled payment references and audit evidence are governed by their domain checkpoints;
- consent evidence and verification facts cannot be overwritten as ordinary profile fields;
- server-managed fields cannot be set by clients.

### 11.4 Bulk operations

Bulk reads/updates/exports must:
- apply tenant and Outlet scope to every row;
- enforce the same permission and object policy as single-record operations;
- bound page size, result count and execution time;
- fail the entire atomic batch or return explicit per-item outcomes according to the domain contract; never silently skip authorization failures while claiming full success;
- prevent partial cross-tenant side effects.

## 12. Authorization decision algorithm

The following ordered algorithm is normative. An implementation may optimize it only if it preserves identical security semantics.

1. Validate the F0.1.4 session against authoritative session state; reject expired, revoked, replay-invalid or otherwise ineligible credentials.
2. Resolve the global User; require `User.is_active = true`, eligible account lifecycle and no active blocking SecurityHold.
3. Resolve the requested Business only as a selector; do not trust it as proof.
4. Resolve exactly one BusinessMembership by authenticated `user_id` and selected `business_id`; require status ACTIVE.
5. Require Business status ACTIVE.
6. Require membership role_id non-NULL and Role active.
7. Resolve the exact Permission by stable code; require Permission active and an active RolePermission mapping.
8. For Outlet-scoped requests, validate same-Business active Outlet and evaluate explicit outlet_access_mode plus active grant state.
9. Resolve target object under Business scope; enforce same-Business relationship and Outlet consistency.
10. Apply field-level, object-state, maker-checker, last-Owner, consent, financial and other domain policies.
11. If every gate passes, allow; otherwise deny. Record a controlled internal reason code without disclosing sensitive policy details to the caller.
12. Bind the authorization decision to the request/transaction context. Recheck critical invariants within the transaction immediately before protected mutation to address race conditions.

No step may be skipped because a role is called Owner or Admin.

## 13. Denial, failure and response semantics

### 13.1 Deny by default

Deny when:
- permission is absent, inactive or unknown;
- role is missing, inactive or inconsistent;
- User, Business or membership is inactive/ineligible;
- membership is suspended/revoked/invited;
- SecurityHold blocks the action;
- Business or Outlet is not active;
- selected Outlet mode has no matching active grant;
- target object cannot be proven to belong to the active Business;
- policy data is unavailable, stale beyond approved freshness or contradictory;
- authorization cache/version cannot be validated;
- a protected workflow is incomplete or requester/approver separation fails.

### 13.2 Public response

- Use the shared F0.2 API error envelope when defined.
- Return a generic forbidden response for known authenticated callers lacking permission.
- Use safe not-found semantics for cross-tenant object references to reduce enumeration.
- Do not disclose role internals, permission catalogue state, another tenant's existence, security-hold details or risk signals.
- Never turn an authorization dependency failure into a success or permissive fallback.

### 13.3 Dependency failures

If the authoritative session store, membership state, role/permission catalogue, OutletAccess state or required policy dependency is unavailable, fail closed for protected operations. Read-only cache fallback is allowed only if a future approved policy defines a bounded freshness guarantee and proves that revocations/inactivation cannot be bypassed; this design does not approve stale-grant fallback.

## 14. Cache and freshness contract

1. The authoritative database/reference catalogue and current membership/outlet scope are the source of truth.
2. Cache may improve performance but is never the authority.
3. Every cached authorization result is keyed by at least User, Business, Membership, Role, Permission, Outlet/object scope and policy/catalogue version.
4. Membership role/status changes, Business lifecycle changes, Outlet lifecycle changes, OutletAccess grant/mode changes, Role/Permission deactivation and RolePermission release changes invalidate or version affected decisions after commit.
5. A cache invalidation failure must not leave a stale allow effective. Critical writes and sensitive operations revalidate authoritative state.
6. No unbounded positive authorization cache is permitted.
7. If policy version is unknown or inconsistent, deny.
8. F0.1.4's immediate session revocation and stale-session protections remain independently mandatory; an authorization cache cannot revive a revoked session.

Exact cache technology, TTL, invalidation transport and operational SLO belong to F0.2/F0.1.7 and production performance design. No numeric TTL is locked here.

## 15. Concurrency and transaction requirements

The authorization check and protected mutation must be coordinated so a concurrent revocation, role change, Outlet closure or last-Owner transition cannot race an authorization decision.

- Revalidate critical state in the same transaction as the protected mutation.
- Lock rows in a consistent order for membership/Business/Outlet and financial workflows to reduce deadlocks.
- Last-Owner protection uses the F0.1.3 A03 locking/defensive enforcement contract; this checkpoint cannot replace it with a simple count-before-write.
- Outlet scope mode and grant transitions remain atomic per F0.1.3 A01/A11.
- Role assignment requires target membership in same Business, active target Role and appropriate actor permission; mutation and audit event must be atomic when durable audit is available.
- Maker-checker approval must atomically verify the request remains pending, requester differs from approver, the approver's permission is current and the target object has not changed outside the approved request.
- A failed transaction must not leave partial permission, role, scope or domain-state mutation.

Exact locking implementation and database-side mechanisms are technical design/implementation-spike matters; no executable DDL is authorized.

## 16. Audit and observability contract

F0.1.5 defines authorization event semantics; F0.1.7 owns durable audit/outbox storage and delivery.

Minimum event types:
- `authorization.allowed` for selected high-risk/admin actions and sampled or aggregated ordinary actions according to approved observability policy;
- `authorization.denied` for security-relevant denials, privilege escalation attempts and protected-action denials;
- `membership.role.changed`;
- `membership.outlet_scope.changed`;
- `role.catalogue.changed` and `permission.catalogue.changed` (controlled release);
- `protected_action.requested` and `protected_action.approved/denied`;
- `authorization.policy.version.changed`.

Minimum event context:
- event ID/type/schema version/time;
- actor User and membership IDs where authenticated;
- Business ID and Outlet ID where applicable;
- action/permission code;
- resource type and opaque resource ID;
- allow/deny outcome and controlled internal reason code;
- policy/catalogue version;
- request/correlation ID and source channel;
- requester/approver identities for maker-checker;
- before/after role and scope references for controlled changes.

Never record passwords, OTPs, raw session credentials, secrets, full payment credentials, unnecessary customer data or unrestricted request bodies. Audit readers must not receive broader tenant access merely because they can inspect authorization events. Retention periods are not selected here; F0.1.7/legal review owns them.

Operational metrics should include denial rates by controlled reason, authorization dependency failures, cache invalidation lag, stale-policy detection, cross-tenant rejection signals and protected-action approval outcomes. Avoid high-cardinality metric labels containing User/object IDs.

## 17. Integration contracts with adjacent checkpoints

| Checkpoint | Contract |
|---|---|
| F0.1.1 | Request tenant context is server-derived; every tenant read/write is isolated; RLS remains defense in depth |
| F0.1.2 | Shared Neon PostgreSQL, UUID, UTC timestamps, short transactions, transactional outbox/idempotency/audit architecture |
| F0.1.3 | Five roles, global Permission/Role/RolePermission catalogue, direct membership role, OutletAccess mode/grants, same-Business constraints, immutable membership/outlet identity, last Owner |
| F0.1.4 | Authoritative sessions, User/account eligibility, SecurityHold, immediate revocation and no stale token role authority |
| F0.1.6 | Invitation and membership lifecycle must invoke role/scope policy; activation requires active role; suspension/revocation deny immediately and revoke grants as specified |
| F0.1.7 | Durable audit/outbox, idempotency, policy-change events and cache invalidation delivery |
| F0.1.8 | Platform support actor is not a tenant role; purpose-bound, time-bounded and separately audited access |
| F0.2 | Common API transport, middleware/service integration, error envelope, CSRF/CORS and cache/dependency conventions |
| F0.5–F0.7 | Tax, bill, void, payment, refund, discount and maker-checker domain invariants refine protected action policy |
| F0.8/F0.11/F0.13 | Customer privacy, consent, opt-out, campaigns and engagement gates |
| F0.9 | Inventory adjustment/configuration and approval workflow |
| Offline/POS checkpoint | Device identity, local permissions, offline behavior and revocation propagation are separate from human RBAC |

## 18. Threat model and mitigations

| Threat | Required mitigation |
|---|---|
| Cross-tenant IDOR | Business-scoped lookup, same-Business constraints, object authorization, generic not-found |
| Cross-Outlet access | Explicit OutletAccess evaluation; selected-empty means deny |
| Stale role in token | Server-side membership/role resolution; no token role as authority |
| Stale cache after revoke | Version/invalidation plus authoritative recheck for sensitive operations; fail closed |
| Inactive role/permission mapped | Active catalogue checks on every effective decision |
| Self role escalation | Actor/target separation, role ceiling, dedicated permission and transaction checks |
| Last Owner removal | F0.1.3 A03 locking/defensive invariant; atomic transfer |
| Privileged admin abuse | Least privilege, maker-checker for protected operations, audit |
| Mass assignment | Explicit field allowlists and field-level policy |
| Bulk endpoint bypass | Per-row tenant/outlet/object policy and bounded batches |
| Permission catalogue tampering | Runtime SELECT-only DB privileges; controlled release principal |
| Confused deputy/background job | Explicit actor/service identity, tenant context and scoped permission contract |
| Support impersonation leakage | F0.1.8 separate actor and purpose-bound access, never tenant role |
| Offline device treated as User | Separate device credential and authorization model |
| Authorization service outage | Fail closed for protected operations; no permissive fallback |

## 19. Proposed authorization regression suite (NOT EXECUTED)

The following are design acceptance scenarios. They are not implemented or executed tests and must not be described as green.

### 19.1 Principal, membership and tenant isolation

| Test ID | Scenario | Expected result |
|---|---|---|
| RBAC-T001 | Unauthenticated request accesses tenant endpoint | Deny |
| RBAC-T002 | Inactive User has otherwise active membership | Deny |
| RBAC-T003 | Active SecurityHold blocks tenant operation | Deny |
| RBAC-T004 | User has no membership in selected Business | Deny without tenant disclosure |
| RBAC-T005 | User has memberships in two Businesses with different roles | Evaluate only selected Business membership |
| RBAC-T006 | Client submits another Business ID | Deny unless authenticated User has active membership and permission there |
| RBAC-T007 | Suspended membership uses previously valid session | Deny |
| RBAC-T008 | Revoked membership uses stale access credential | Deny |
| RBAC-T009 | Suspended or closed Business | Deny normal tenant operation |
| RBAC-T010 | Invited membership attempts operation before activation | Deny |

### 19.2 Role and permission catalogue

| Test ID | Scenario | Expected result |
|---|---|---|
| RBAC-T011 | Membership has NULL role | Deny |
| RBAC-T012 | Assigned Role is inactive | Deny |
| RBAC-T013 | Permission is inactive but mapping remains | Deny |
| RBAC-T014 | Permission is active but RolePermission mapping absent | Deny |
| RBAC-T015 | Unknown permission code requested | Deny |
| RBAC-T016 | Tenant Owner attempts to mutate global RolePermission catalogue | Deny |
| RBAC-T017 | Runtime DB principal attempts INSERT/UPDATE/DELETE on global catalogue | Database privilege denial |
| RBAC-T018 | Retired permission code is reused with different meaning | Release validation rejects |
| RBAC-T019 | Role code is renamed or repurposed | Release validation rejects |
| RBAC-T020 | Catalogue version unavailable/inconsistent | Deny |

### 19.3 Role matrix and privilege escalation

| Test ID | Scenario | Expected result |
|---|---|---|
| RBAC-T021 | Owner performs permitted tenant operation | Allow if all non-RBAC policies pass |
| RBAC-T022 | Admin attempts Business closure | Deny |
| RBAC-T023 | Admin attempts ownership transfer | Deny |
| RBAC-T024 | Manager attempts member role assignment | Deny |
| RBAC-T025 | Cashier attempts catalog update | Deny |
| RBAC-T026 | Cashier attempts financial report | Deny |
| RBAC-T027 | Viewer attempts any write | Deny |
| RBAC-T028 | Viewer attempts data export | Deny |
| RBAC-T029 | Admin attempts refund approval | Deny |
| RBAC-T030 | Manager attempts void approval | Deny |
| RBAC-T031 | Caller attempts to grant self a higher role | Deny |
| RBAC-T068 | Admin attempts to assign Owner role or mutate an Owner membership | Deny |
| RBAC-T069 | Admin attempts to elevate their own role | Deny |
| RBAC-T070 | Admin attempts to suspend the Business | Deny |
| RBAC-T071 | Admin attempts to close the Business | Deny |
| RBAC-T072 | Admin creates, updates, deactivates or closes an Outlet within the active Business and within policy | Allow if all lifecycle/object policies pass |
| RBAC-T073 | Outlet closure is attempted and historical financial records must remain preserved while associated OutletAccess grants are invalidated | Preserve history; invalidate grants; no physical financial-record deletion |
| RBAC-T074 | Cashier requests a void with request permission | Create pending request only; no void execution |
| RBAC-T075 | Cashier requests a refund with request permission | Create pending request only; no refund execution or settlement |
| RBAC-T076 | Cashier, Admin or Manager attempts void/refund approval | Deny; approval remains Owner-only and requester cannot approve own request |
| RBAC-T077 | Cashier applies discount within the domain-defined permitted limit | Allow only if F0.6/F0.5 pricing, tax and bill-state policies pass |
| RBAC-T078 | Discount exceeds the domain-defined limit or requires protected approval | Deny direct application; route to required protected approval workflow |
| RBAC-T032 | Caller attempts to grant self broader Outlet scope | Deny |
| RBAC-T033 | Tenant role attempts platform support access | Deny |

### 19.4 Outlet scope and object authorization

| Test ID | Scenario | Expected result |
|---|---|---|
| RBAC-T034 | ALL_OUTLETS membership accesses active same-Business Outlet | Allow if permission exists |
| RBAC-T035 | SELECTED_OUTLETS membership accesses granted active Outlet | Allow if permission exists |
| RBAC-T036 | SELECTED_OUTLETS membership has zero grants | Deny all Outlet-scoped access |
| RBAC-T037 | SELECTED_OUTLETS member accesses ungranted Outlet | Deny |
| RBAC-T038 | Member accesses Outlet from another Business | Deny with safe response |
| RBAC-T039 | Membership has active OutletAccess while mode is ALL_OUTLETS | Deny and raise integrity alert |
| RBAC-T040 | Target Outlet is inactive/closed | Deny |
| RBAC-T041 | OutletAccess grant is revoked | Deny after commit |
| RBAC-T042 | Nested child references Outlet in a different Business | Integrity/authorization denial |
| RBAC-T043 | Object UUID from another tenant is supplied | Safe not-found/deny; no data leak |
| RBAC-T044 | Bulk endpoint includes authorized and cross-tenant IDs | No cross-tenant side effect; explicit batch semantics |

### 19.5 Protected actions and business invariants

| Test ID | Scenario | Expected result |
|---|---|---|
| RBAC-T045 | User requests void without request permission | Deny |
| RBAC-T046 | User requests void with request permission | Create pending request only |
| RBAC-T047 | Requester attempts to approve own void | Deny |
| RBAC-T048 | Refund requester attempts own approval | Deny |
| RBAC-T067 | Sole eligible Owner is the requester of a protected action | Keep request pending or safely cancel; no self-approval, Admin/Manager fallback or protected execution |
| RBAC-T049 | Owner attempts last-Owner suspension/revocation/demotion | Deny |
| RBAC-T050 | Ownership transfer races with another Owner mutation | At least one active Owner remains atomically |
| RBAC-T051 | Discount exceeds domain limit despite permission | Deny or require protected approval per F0.6 |
| RBAC-T052 | Refund would violate payment lifecycle | Deny |
| RBAC-T053 | Campaign targets opted-out customer | Deny send regardless of campaign permission |
| RBAC-T054 | Export exceeds allowed scope/limit | Deny or require approved bounded workflow |
| RBAC-T055 | Caller updates protected tenant key or financial field | Deny |

### 19.6 Cache, outage, concurrency and audit

| Test ID | Scenario | Expected result |
|---|---|---|
| RBAC-T056 | Role changes while old allow decision is cached | Old decision cannot authorize after commit |
| RBAC-T057 | Outlet grant revoked while request is concurrent | Protected mutation rechecks state transactionally |
| RBAC-T058 | Permission deactivated while cache contains allow | Deny after catalogue version change |
| RBAC-T059 | Membership database unavailable | Fail closed |
| RBAC-T060 | Catalogue/cache version cannot be validated | Fail closed |
| RBAC-T061 | Audit/outbox unavailable during critical protected mutation | Follow F0.1.7 atomicity policy; no silent unrecorded success |
| RBAC-T062 | Two concurrent last-Owner removal attempts | Invariant preserves at least one active Owner |
| RBAC-T063 | Maker-checker request changes after approval screen load | Revalidate bound request version/state; deny stale approval |
| RBAC-T064 | Authorization denial contains secret or cross-tenant detail | Redaction/privacy regression fails |
| RBAC-T065 | Background job has no explicit tenant/actor context | Deny |
| RBAC-T066 | Offline device attempts to use human Cashier role | Deny; require device authorization contract |

**Coverage summary:** 88 proposed scenarios across identity/tenant, catalogue, role matrix, Business/Outlet lifecycle, Outlet/object scope, protected actions, step-up assurance, reporting scope, cache/concurrency and audit. None have been executed.

### 19.7 Step-up assurance and report-scope decisions

| Test ID | Scenario | Expected result |
|---|---|---|
| RBAC-T079 | Role assignment/change is attempted without fresh action-bound step-up | Deny; no membership or role mutation |
| RBAC-T080 | Outlet access mode/grants are changed without fresh action-bound step-up | Deny; no scope mutation |
| RBAC-T081 | Ownership transfer or Business closure is attempted without the required fresh step-up | Deny; no lifecycle/ownership mutation |
| RBAC-T082 | Protected void/refund approval or sensitive/high-volume export is attempted with expired, reused, wrong-purpose or cross-user/session step-up proof | Deny; no protected action or export |
| RBAC-T083 | Valid step-up is bound to a different action or a changed target/request version | Deny; require fresh step-up and revalidation |
| RBAC-T084 | Business-wide aggregate report is requested without its exact report-specific permission | Deny, regardless of membership Outlet scope |
| RBAC-T085 | A Business-wide aggregate report is permitted, but its result attempts to disclose individual transaction/customer details from an unauthorized Outlet | Suppress/deny unauthorized detail; preserve tenant, Outlet and privacy boundaries |

| RBAC-T086 | A member has the explicit permission for a Business-wide aggregate report | Return only the approved aggregate view; do not infer unrestricted row-level access |
| RBAC-T087 | An Outlet-scoped operational report is requested by a SELECTED_OUTLETS member | Include only explicitly granted active Outlets; deny or exclude ungranted Outlet data according to the report's defined atomic response contract |
| RBAC-T088 | A caller presents valid step-up proof but lacks the required RBAC permission or fails a domain invariant | Deny; step-up never substitutes for authorization or business-rule validation |

These are proposed design regression scenarios only. They have not been implemented or executed.


## 20. Owner decision register

The scope approval authorized preparation of this design. RBAC-D01–D10 have now received explicit owner approval and are recorded below. F0.1.5 remains subject to consolidated design audit and formal checkpoint-closure approval:

| Decision ID | Proposed default | Decision needed |
|---|---|---|
| RBAC-D01 | **APPROVED by owner on 2026-12-17 — exactly as proposed.** Exact permission catalogue and immutable code semantics in §5–§6 are accepted without amendment. | Locked; no open question |
| RBAC-D02 | **APPROVED by owner on 2026-12-17.** Exact five-role mapping in §§7–8 is accepted, with customer merge approval restricted to Owner only. | Locked; no open question |
| RBAC-D03 | **APPROVED by owner on 2026-12-17.** Strict Owner-only maker-checker; requester cannot approve own request; no sole-Owner self-approval or Admin/Manager fallback. | Locked; no open question |
| RBAC-D04 | **APPROVED by owner on 2026-12-20 — exactly as proposed.** Admin may manage eligible non-Owner memberships and assign only Admin/Manager/Cashier/Viewer; cannot assign Owner or mutate Owner memberships; cannot self-elevate. | Locked; no open question |
| RBAC-D05 | **APPROVED by owner on 2026-12-20 — exactly as proposed.** Admin may manage Outlet lifecycle within the active Business; Business suspension, closure and ownership transfer remain Owner-only. Historical financial records are preserved and Outlet access grants are safely invalidated on closure. | Locked; no open question |
| RBAC-D06 | **APPROVED by owner on 2026-12-20 — exactly as proposed.** Cashier may request void/refund but cannot approve; discount application remains subject to domain-defined limits and protected approval escalation. | Locked; no open question |
| RBAC-D07 | **APPROVED by owner on 2026-12-20 — exactly as proposed.** Viewer has read-only customer record access and customer reports; no modify, merge, export or delete; privacy filtering and tenant/Outlet scope remain mandatory. | Locked; no open question |
| RBAC-D08 | **APPROVED by owner on 2026-12-20 — exactly as proposed.** Fail closed when authorization dependencies are unavailable or state cannot be validated; stale positive decisions cannot authorize protected operations; relevant changes invalidate or supersede prior decisions; no permissive fallback during dependency failures. | Locked; no open question |
| RBAC-D09 | **APPROVED by owner on 2026-12-20 — exactly as proposed.** Require fresh authentication/email OTP step-up for role assignment or changes, Outlet access-scope changes, ownership transfer, Business closure, protected-action approvals and sensitive/high-volume exports. Step-up is bound to the specific action and current user; expired, reused or invalid OTP is rejected; step-up does not replace RBAC or business-rule validation; authentication mechanics follow F0.1.4. | Locked; no open question |
| RBAC-D10 | **APPROVED by owner on 2026-12-20 — exactly as proposed.** Business-wide reports are governed by report-specific permissions; Outlet scope filters operationally Outlet-scoped reports. Business-wide aggregate access requires an explicit matching report permission and must not expose unauthorized Outlet-level transaction/customer details. Financial/customer report permissions, privacy restrictions and tenant isolation remain mandatory. | Locked; no open question |

No decision is silently treated as owner-approved. Any requested amendment must be incorporated, cross-checked against F0.1.1–F0.1.4 and regression scenarios before closure.

### 20.10 Owner decision record — RBAC-D10

- **Disposition:** APPROVED / LOCKED.
- **Date:** 2026-12-20.
- **Owner instruction:** “Yes I approve RBAC-D10 proposal”.
- **Accepted scope:**
  - Business-wide reports are governed by their report-specific permissions.
  - Membership Outlet scope filters reports that are operationally Outlet-scoped.
  - A member with SELECTED_OUTLETS access cannot see operational report data for unselected Outlets.
  - Business-wide aggregate report access is allowed only when the corresponding report-specific permission explicitly grants it.
  - Aggregate access must not expose individual transaction or customer-level details from unauthorized Outlets.
  - Financial-report and customer-report permissions, privacy restrictions and tenant isolation remain mandatory.
- **Amendments:** None; proposal accepted exactly as presented.
- **Implementation authorization:** Not granted; project-wide implementation gate remains NOT AUTHORIZED.

### 20.9 Owner decision record — RBAC-D09

- **Disposition:** APPROVED / LOCKED.
- **Date:** 2026-12-20.
- **Owner instruction:** “Yes I approve RBAC-D09 proposal”.
- **Accepted scope:**
  - Require fresh authentication/email OTP step-up before role assignment or role changes.
  - Require step-up before Outlet access-scope changes, ownership transfer and Business closure.
  - Require step-up before protected-action approvals (including void/refund approvals) and sensitive or high-volume data exports.
  - Bind step-up to the specific action and current authenticated user.
  - Reject expired, reused or invalid OTP challenges.
  - Successful step-up does not replace RBAC permission checks or applicable business-rule validation.
  - Authentication mechanics follow the already approved F0.1.4 contract.
- **Amendments:** None; proposal accepted exactly as presented.
- **Implementation authorization:** Not granted; project-wide implementation gate remains NOT AUTHORIZED.

### 20.8 Owner decision record — RBAC-D08

- **Disposition:** APPROVED / LOCKED.
- **Date:** 2026-12-20.
- **Owner instruction:** “Yes I approve RBAC-D08 proposal.”
- **Accepted scope:**
  - Authorization fails closed when a required authorization dependency is unavailable or its current state cannot be validated.
  - A stale positive authorization/cache decision must never authorize a protected operation.
  - Changes to permission/role catalogue, membership status or role, and Outlet-access scope must invalidate or supersede prior authorization decisions so that obsolete grants cannot remain effective.
  - Database, cache, catalogue-version or policy-validation failures must not trigger a permissive fallback.
- **Amendments:** None; proposal accepted exactly as presented.
- **Implementation authorization:** Not granted; project-wide implementation gate remains NOT AUTHORIZED.

### 20.7 Owner decision record — RBAC-D07

- **Disposition:** APPROVED / LOCKED.
- **Date:** 2026-12-20.
- **Owner instruction:** “Yes I approve RBAC-D07 proposal.”
- **Accepted scope:**
  - Viewer receives read-only access to customer records and customer reports as permitted by the applicable report and privacy policies.
  - Viewer cannot create, update, merge, export or delete customer records.
  - Customer phone, email and other personal/sensitive details remain subject to privacy filtering and purpose limitation; read permission does not imply unrestricted disclosure.
  - Customer reports must not expose unnecessary personal information.
  - Business tenant isolation and the membership's authorized Outlet scope remain mandatory wherever the customer/report data is Outlet-scoped.
- **Amendments:** None; proposal accepted exactly as presented.
- **Implementation authorization:** Not granted; project-wide implementation gate remains NOT AUTHORIZED.

### 20.6 Owner decision record — RBAC-D06

- **Disposition:** APPROVED / LOCKED.
- **Date:** 2026-12-20.
- **Owner instruction:** “Ha mai RBAC-D06 ka proposal approve karta hoo.”
- **Accepted scope:**
  - Cashier may submit void and refund requests where the role mapping grants the relevant request permission; submitting a request does not execute a void, reverse a payment or settle a refund.
  - Void and refund approvals remain Owner-only under the strict maker-checker policy. Requester/approver separation remains mandatory; no Admin, Manager or Cashier fallback is permitted.
  - Cashier may apply discounts only within the limits and conditions defined by the owning billing/pricing domain.
  - Discount thresholds, permitted discount types, price/tax effects and approval escalation are owned by F0.5/F0.6. Exceeding a threshold cannot be applied directly; the applicable protected approval workflow is required.
  - Financial state transitions, settlement, idempotency and accounting invariants remain governed by F0.7; RBAC permission alone cannot authorize an invalid transition.
- **Amendments:** None; proposal accepted exactly as presented.
- **Implementation authorization:** Not granted; project-wide implementation gate remains NOT AUTHORIZED.

### 20.5 Owner decision record — RBAC-D05

- **Disposition:** APPROVED / LOCKED.
- **Date:** 2026-12-20.
- **Owner instruction:** “Ha mai RBAC-D05 ko exactly as proposed approve karta hoo.”
- **Accepted scope:**
  - Business suspension: Owner only; Admin denied.
  - Business closure: Owner only; Admin denied.
  - Ownership transfer: Owner only; Admin denied.
  - Outlet create, update, deactivate and close: Owner and Admin, subject to active Business context and all applicable lifecycle/object policies.
  - Admin cannot suspend or close the entire Business.
  - Outlet closure preserves historical billing, payment and transaction records; no physical deletion of historical financial records through lifecycle operations.
  - Outlet closure safely revokes or invalidates associated OutletAccess grants.
  - Owner actions remain subject to last-active-Owner, legal-hold and lifecycle protections.
- **Amendments:** None; proposal accepted exactly as presented.
- **Implementation authorization:** Not granted; project-wide implementation gate remains NOT AUTHORIZED.

### 20.4 Owner decision record — RBAC-D04

- **Disposition:** APPROVED / LOCKED.
- **Date:** 2026-12-20.
- **Owner instruction:** “Ha mai RBAC-D04 ko exactly as proposed appprove karta hoo.”
- **Accepted scope:** Admin may invite, update, suspend and revoke eligible non-Owner memberships subject to lifecycle and same-Business rules; Admin may assign only Admin, Manager, Cashier or Viewer roles; Admin cannot assign Owner, or suspend, revoke, demote or otherwise modify an Owner membership; Admin cannot elevate their own role. Owner-role assignment and ownership changes remain Owner-controlled workflows. The last-active-Owner invariant remains mandatory.
- **Amendments:** None; proposal accepted exactly as presented.
- **Implementation authorization:** Not granted; project-wide implementation gate remains NOT AUTHORIZED.

### 20.3 Owner decision record — RBAC-D03

- **Disposition:** APPROVED / LOCKED.
- **Date:** 2026-12-17.
- **Owner instruction:** “I approve strict Owner-only maker-checker. A requester cannot approve their own protected request. If the sole Owner is the requester, no self-approval or Admin/Manager fallback is allowed; the request remains pending or is safely cancelled, and the protected action does not execute without another eligible Owner.”
- **Accepted scope:** Owner-only approval for protected void, refund, inventory adjustment, protected data export and customer-merge requests; requester/approver must be distinct; no Admin/Manager fallback; sole-Owner requester leaves the request pending or safely cancelled and the protected action unexecuted until another eligible Owner independently approves.
- **Operational guardrail:** A pending request does not authorize execution. Approval must revalidate the bound request and current approver eligibility.
- **Amendments:** §10.1 and the approval register updated to remove the undecided self-approval exception/escalation wording.
- **Implementation authorization:** Not granted; project-wide implementation gate remains NOT AUTHORIZED.

### 20.2 Owner decision record — RBAC-D02

- **Disposition:** APPROVED / LOCKED.
- **Date:** 2026-12-17.
- **Owner instruction:** “I approve the proposed five-role permission matrix, with customer merge approval restricted to Owner only.”
- **Accepted scope:** Exact Owner/Admin/Manager/Cashier/Viewer permission boundaries in §§7–8.
- **Clarification locked:** Admin and Manager may request customer merges where mapped; only Owner may approve customer merges. The summary matrix and exact Admin mapping reflect this separation.
- **Amendments:** Customer merge approval removed from Admin; matrix split into request and approval rows.
- **Implementation authorization:** Not granted; project-wide implementation gate remains NOT AUTHORIZED.

### 20.1 Owner decision record — RBAC-D01

- **Disposition:** APPROVED / LOCKED.
- **Date:** 2026-12-17.
- **Owner instruction:** “I approve RBAC-D01 exactly as proposed.”
- **Accepted scope:** Initial permission catalogue and immutable permission-code semantics, including centrally managed permissions, reserved retired codes, inactive-permission deny behavior, no tenant-created permissions/custom role mappings, controlled catalogue releases, and fail-closed handling of unknown codes.
- **Amendments:** None.
- **Implementation authorization:** Not granted; project-wide implementation gate remains NOT AUTHORIZED.

## 21. Consolidated audit checklist

Before owner closure, the design audit must verify:

- Every permission has a stable code, exact meaning and owning domain.
- Every API/use case planned for MVP maps to one or more permission codes.
- All five role mappings are explicit; unlisted permissions deny.
- No role or permission grants cross-Business access.
- Selected Outlet scope with zero grants is denied.
- Role/Permission deactivation and cache invalidation are fail-closed.
- Last active Owner invariant is preserved for every membership/Business action.
- Maker-checker cannot be self-approved or request-substituted.
- Field-level restrictions prevent tenant-key, identity, lifecycle and financial mass assignment.
- Background jobs and offline devices cannot inherit human tenant roles implicitly.
- Support access remains outside tenant RBAC.
- Audit event semantics align with F0.1.4 and F0.1.7.
- F0.2 transport/error/cache contracts are explicitly deferred without blocking policy semantics.
- All 78 scenarios are traceable to permissions, invariants and failure modes.
- No tests are claimed executed unless a later authorized implementation phase actually runs them.

### 21.1 Fresh consolidated design audit — PASSED (2026-12-20)

**Audit result:** **PASSED — 0 open Critical, High, Medium or Low findings.**  
**Audit scope:** Current F0.1.5 RBAC design, all RBAC-D01–D10 owner decisions, the approved F0.1.1 tenant-isolation design, F0.1.2 database architecture, F0.1.3 core schema, F0.1.4 authentication/account-lifecycle design, and locked Blueprint v1.0 / Market Truth v1.0.  
**Audit method:** Cross-document contract review and document consistency/traceability checks. No application code, SQL, DDL, migrations, provider calls, database changes or executable tests were run.

**Verified outcomes:**
- Business remains the tenant root; global User and same-Business BusinessMembership resolution remain authoritative.
- Five centrally managed roles and explicit permission-code mappings align with F0.1.3's direct membership role and global catalogue model.
- Owner-only protected approvals, requester/approver separation, Admin target-role restrictions and last-active-Owner protections remain consistent with F0.1.3.
- ALL_OUTLETS / SELECTED_OUTLETS behavior, selected-empty denial, same-Business Outlet grants and atomic grant lifecycle remain aligned with F0.1.3 A01/A11.
- Fail-closed authorization and cache freshness preserve F0.1.1/F0.1.4 tenant and session revocation boundaries.
- D09 action-bound step-up aligns with F0.1.4's email-only, purpose-bound, single-use assurance contract; RBAC and domain validation remain independent mandatory gates.
- D10 report-specific permission, operational Outlet filtering, aggregate-only Business-wide access and privacy restrictions align with the Blueprint and Market Truth privacy/data-portability principles.
- RBAC-T001–T088 provide proposed traceability for the approved policy set, including D09 and D10.

**Regression execution status:** RBAC-T001–T088 are documented proposed scenarios only. They have NOT been implemented or executed. No CI/test pass is claimed.

**Audit disposition:** No design findings remain open. F0.1.5 is ready to be submitted for explicit owner approval of formal checkpoint closure. The Project Design Master Index must be updated only after that closure approval and verified on the current design branch.

**Implementation authorization:** NOT AUTHORIZED. This audit and the ten design-decision approvals do not authorize implementation or project branch promotion.

---

## 22. F0.1.5 completion criteria

F0.1.5 may be submitted for closure only when:
1. RBAC-D01–D10 have explicit owner dispositions.
2. Exact permission catalogue and five-role mapping are stable.
3. Business/Outlet/object scope rules are internally consistent with F0.1.1–F0.1.4.
4. Protected-action, maker-checker and last-Owner semantics are unambiguous or explicitly deferred to a named domain checkpoint with safe interim deny behavior.
5. A consolidated design audit has no open Critical/High findings and all other findings are resolved or explicitly owner-accepted.
6. The document is re-fetched and verified in GitHub.
7. Master Index is updated with the final status and next handover.
8. Owner explicitly approves F0.1.5 closure.

## 23. Current status and implementation gate

**F0.1.5 status:** RBAC-D01–D10 owner decisions approved/locked; consolidated design audit PASSED; formal checkpoint-closure approval pending.

**Proposed regression suite:** RBAC-T001–T078 documented; not executed.

**Implementation gate:** NOT AUTHORIZED. The project-wide design-first rule remains binding. No code, SQL/DDL, migrations, database changes, APIs, services, middleware, UI, RLS activation, provider configuration, test execution, deployment, merge or branch promotion is authorized by this document or by approval of its design scope.

**Next action:** Obtain explicit owner approval for formal F0.1.5 checkpoint closure, then update and verify the Project Design Master Index.
