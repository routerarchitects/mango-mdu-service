# Mango Cloud MDU — MDU Service Requirements Specification

**Version:** 0.1  |  **Status:** For engineering review  
**Target repository:** `routerarchitects/mango-mdu-service`  
**Design baseline:** Mango Cloud MDU – Subscriber Lifecycle and Network Activation Design Specification v0.2 (27 November 2026)

## 1. Purpose and scope

Own occupancy projection, registration orchestration, network policy, purchase-to-occupancy binding, network entitlement and durable activation. Do not own identity, commercial billing or physical infrastructure.

This document specifies required behavior, not verified existing functionality. New API paths, schemas and event names are proposed unless identified as existing in the baseline. Implementation details remain subject to contract finalization.

## 2. Functional requirements

### PMS and occupancy

- **MDU-MDU-01:** Require PMS verification in current baseline. Validate property/apartment via OWPROV and authorized PMS scope; one current eligible occupancy per apartment. Tenant ID/apartment number is not a credential.
- **MDU-MDU-02:** Support assign/read/revoke tenant using immutable occupancyId, external occupancy reference, approved email, effective dates and PMS occupancyVersion/ETag for optimistic record concurrency. MDU, not PMS, owns accessGeneration: initialize it at occupancy creation and increment it when current authorization is invalidated by move-out, administrative revocation or replacement of the authorized resident. Atomically persist invalidation, the incremented accessGeneration and durable downstream cleanup intent. Ordinary metadata changes and lease extensions that preserve authorization must not increment accessGeneration. Reject stale PMS writes, conflicts and future occupancy before eligibility/prior cleanup, and do not activate replacement access until previous-occupancy downstream revocation fencing, credential revocation and session disconnection/isolation are confirmed.
- **MDU-MDU-03:** Use idempotent scoped PMS operations. Move-out invalidates pending registration, association and access; retain history and fence stale work against replacement occupancy.

### Durable registration

- **MDU-MDU-04:** Treat registration start/resume as an explicitly authorized pre-authentication workflow, not as an authenticated subscriber operation. Independently revalidate resolved onboarding context, apartment membership, active occupancy and approved email on submission. Create/resume durable registration using service identity plus stable workflow proof; call authorized OWPROV signup with stable workflow reference. Reject new registration when the supplied email belongs to an existing identity, regardless of subscriber type, operator or previous occupancy. Identity reuse, subscriber migration and re-registration after move-out are outside the initial release scope.
- **MDU-MDU-05:** Persist OWPROV signup ID and OWSEC subscriber UUID before association. Consume proposed USER_SIGNUP_COMPLETED; confirm email ownership/password setup and OWPROV signup completion, then revalidate current occupancy eligibility using occupancyId, PMS occupancyVersion/ETag for record concurrency and accessGeneration for authorization fencing. PMS never supplies or manages accessGeneration. USER_CREATED or USER_EMAIL_VERIFIED alone is insufficient.
- **MDU-MDU-06:** Commit subscriber-to-occupancy association idempotently; create/resolve Billing account using UUID as tenant_id and operator as parent_tenant_id. Mark COMPLETED only after verified identity, completed OWPROV signup, valid occupancy, association and Billing linkage. No plan/PPSK/internet during registration.
- **MDU-MDU-07:** Return own registration status either from trusted subscriber identity derived from a validated token or, before authentication, from narrowly scoped initiating-workflow proof. Never trust a caller-supplied UUID as ownership proof. Reconcile lost signup response, duplicate identity, delayed verification, billing outage and restart. No passwords, codes or plaintext PPSKs in workflow data. Distinguish an existing identity created by the same authorized registration workflow from an unrelated existing identity; allow recovery of the former and reject the latter.

### Dashboard and authorization

- **MDU-MDU-08:** Independently authenticate OWSUB service identity and, for every subscriber-initiated operation, require the original independently verifiable subscriber access token; service authentication alone is insufficient. Validate the token through the existing OWSEC subscriber-token mechanism subject to its intended audience/scope, derive trusted subscriber UUID from validated identity, resolve authoritative subscriberType/operator scope through OWPROV, and validate subscriber-to-occupancy association from MDU-owned records. Independently enforce subscriber type, operator scope, resource ownership, occupancy authorization, commercial/network entitlement and operation-level permission as applicable. Reject missing, invalid, expired, revoked or inappropriate credentials; cross-subscriber/cross-operator access; and browser/unverified metadata claiming subscriber UUID, tenant ID, role, operator, type or ownership. Subscribers may access only their own authorized registration, occupancy, subscription, purchase, network and PPSK information. Preserve authorized PMS, pre-auth registration, Billing event consumption, registration orchestration and background reconciliation under their own service/workflow authorization without requiring an interactive subscriber token. Distinguish NONE/REVOKED from outage, do not expose former apartment details, require completed registration/active occupancy for apartment operations and entitlement for network operations.
- **MDU-MDU-09:** Provide separate subscription summary (Billing authoritative) and network summary (MDU authoritative). Preserve independent failure handling and distinguish no plan/no entitlement from dependency failure.
- **MDU-MDU-10:** Return internetEntitlement, localNetworkEntitlement, provisioningStatus. Initial confirmed no entitlement returns illustrative NONE/NONE/NOT_STARTED. Readiness derives from entitlement and confirmed provisioning, not live connectivity. Historical billing separately authorized.

### Operator plans and purchase

- **MDU-MDU-11:** Validate operator RBAC and network policy; persist draft network policy, create commercial plan through Billing, mark READY only after success; retry same plan code and reject conflicts. Version material commercial/network changes using immutable plan codes.
- **MDU-MDU-12:** Use Billing property-level assignments; no duplicate MDU property assignment table. Validate property scope, operator ownership and READY policy. Removal stops new purchases while preserving existing subscriptions/renewals per recommended policy.
- **MDU-MDU-13:** List eligible plans for current occupancy by combining enabled assigned commercial plans and READY MDU network policy; match operator/currency; empty catalogue differs from failure. Initial release fixed-price monthly unlimited data with upload/download caps.
- **MDU-MDU-14:** Revalidate registration, occupancy, property eligibility, plan version and terms before purchase. Ensure subscriber-level assignment via Billing. Reject conflicting purchases; pass idempotency key and return authoritative hosted checkout.
- **MDU-MDU-15:** Before payment, durably bind purchase intent and its stable correlation identifier to occupancyId and accessGeneration, not to a general PMS record version, and retain correlation to the Billing purchase/subscription. Continue checking current occupancy eligibility/effective dates and use Billing resourceVersion for commercial-event ordering. Authorize status reads by ownership. A delayed entitlement for an invalidated occupancy must not activate a replacement; missing/ambiguous binding fails closed until reconciled. Reuse the same purchase correlation identifier during retries and reconciliation to recover the original purchase without duplication. Benign PMS metadata updates or lease extensions that preserve authorization do not invalidate the binding.

### Commercial entitlement consumption

- **MDU-MDU-16:** Consume BILLING_ENTITLEMENT_CHANGED as sole commercial authority for network decisions; raw payment/subscription events informational. Deduplicate eventId, reject stale tenant resourceVersion, persist entitlement/work before offset commit; reconcile with Billing on missing/ambiguous events and periodically. Reconcile previously scheduled entitlement operations when a newer resourceVersion is received. Invalidate any scheduled operations superseded by the newer entitlement.
- **MDU-MDU-17:** Respect effectiveFrom and validUntil; no early future change. PENDING grants no initial internet/PPSK; ACTIVE grants/extends eligible entitlement; SUSPENDED blocks internet while retaining LAN/PPSK; TERMINATED revokes internet, LAN retention subject to valid occupancy/policy. Persist future-effective entitlement operations across service restarts. Before execution, revalidate the operation against the current authoritative commercial entitlement and reject superseded or invalid operations.
- **MDU-MDU-18:** Validate the original purchase binding against current occupancyId/accessGeneration, occupancy eligibility/effective dates and authoritative Billing entitlement/resourceVersion before activation and every retry. PMS occupancyVersion/ETag controls concurrent PMS record mutation but is not the authorization fence. Subscription renewal, plan change or commercial entitlement transition does not by itself increment accessGeneration. Payment after authorization invalidation must not activate access; escalate commercial compensation/refund as appropriate, with Billing owning commercial lifecycle.

### Activation and recovery

- **MDU-MDU-19:** For initial activation, call the authenticated RADIUS management API with occupancyId/accessGeneration to idempotently prepare and persist one occupancy-associated PPSK/VLAN mapping with `permanent_users.active = 0` (or the equivalent existing inactive mechanism). Persist only its safe reference and preparation confirmation; do not expose the prepared PPSK to the subscriber and do not authorize authentication yet. After gateway policy application and immediate revalidation, explicitly enable that same credential and persist a separate enablement confirmation. Retry/reconciliation must reuse the prepared credential; no new PPSK on uncertain response, renewal, plan change, suspension or reactivation.
- **MDU-MDU-20:** Resolve the existing apartment venue/VLAN/OLG and request the complete desired policy with occupancyId/accessGeneration, bandwidth and Billing deadline through OWPROV → OWGW. Apartment internet is blocked by default and initial private PPSK authentication remains disabled until actual policy application is confirmed. Gateway deployment failure or unavailability leaves the prepared PPSK disabled; forwarding restrictions alone must not be treated as sufficient protection against unauthorized Layer 2 communication. After successful initial activation, preserve existing authorized private LAN/PPSK during renewal, plan change, suspension and reactivation according to entitlement policy.
- **MDU-MDU-21:** Consume confirmed OWGW application results using a dedicated consumer group and persist progress before offset commit. Correlate activation to the existing uCentral configuration `uuid`, gateway serial, occupancyId/accessGeneration and the required apartment policy. Ignore stale notifications; a numerically newer UUID alone is insufficient. Accept a superseding applied configuration only when durable correlation proves it contains the required current authorized policy. Immediately before credential enablement and again before COMPLETED, revalidate occupancy authorization, authoritative commercial entitlement and applicable policy. Initial activation completes only after both actual gateway policy application and separate RADIUS enablement confirmation.
- **MDU-MDU-22:** Maintain a durable initial-activation state machine covering credential preparation, gateway deployment, actual application confirmation, credential enablement and completion, with separate confirmations and restart/resume checkpoints. Reconcile missing/ambiguous outcomes via REST without continuous polling; use backoff with jitter 15/30/60/120/240 seconds capped at 300. Retry the same prepared credential and configuration intent, avoid duplicate deployment in flight, and recover uncertain enablement by querying/reissuing the same idempotent operation—never generate another PPSK or complete stale activation.
- **MDU-MDU-23:** Track temporary retry versus permanent intervention, expose operator failure step/error/retry count/next retry/elapsed time and manual retry same workflow. Recommended notification after five minutes without stopping recovery. No new charge or PPSK on recovery.
- **MDU-MDU-24:** On move-out, administrative revocation or resident replacement, atomically invalidate occupancy authorization, increment accessGeneration and persist durable cleanup intent before downstream work. Propagate occupancyId/accessGeneration to OWPROV and RADIUS; require their persisted revocation fences, credential revocation and session disconnection/isolation/network cleanup confirmation before marking cleanup complete or allowing replacement activation. An accepted MDU revocation does not itself prove existing sessions are disconnected. Preserve apartment VLAN infrastructure, reconcile stale in-flight operations and retry incomplete cleanup until confirmed.

## 3. Interfaces and communication

| Interface | Requirement |
| --- | --- |
| `PUT/GET/DELETE /api/v1/properties/{propertyId}/apartments/{apartmentId}/tenant` | PMS occupancy assignment/read/revocation; Idempotency-Key and If-Match/If-None-Match as applicable. |
| OWSUB → MDU | Subscriber-facing operations carry independently authenticated OWSUB service identity plus the original subscriber token; MDU validates both and derives identity. Pre-auth registration/status uses separately authorized workflow proof; internal paths TBD. |
| MDU → OWPROV | Context, property/apartment validation, signup, infrastructure and desired policy; occupancy-specific mutations carry occupancyId/accessGeneration. |
| MDU → Billing | Subscriber linkage, commercial plans/assignments, purchase, subscription summary and reconciliation. |
| MDU → RADIUS | Direct idempotent prepare/status, enable/status, revoke and replace API; occupancyId/accessGeneration and separate confirmations required; routes TBD. |
| Kafka → MDU | OWSEC signup completion; `billing_lifecycle`; `device_event_queue` application results. |

Registration states: STARTED → OCCUPANCY_VALIDATED → SIGNUP_REQUESTED → AWAITING_VERIFICATION → IDENTITY_VERIFIED → APARTMENT_ASSOCIATED → BILLING_LINKED → COMPLETED; BLOCKED/CANCELLED as applicable.

Initial activation states: NOT_STARTED → PENDING → PREPARING_CREDENTIAL → CREDENTIAL_PREPARED_DISABLED → DEPLOYING_GATEWAY → WAITING_FOR_GATEWAY_APPLICATION → ENABLING_CREDENTIAL → COMPLETED; RETRY_PENDING, FAILED and CANCELLED as applicable. Renewal, plan change, suspension and reactivation of an already provisioned occupancy preserve the authorized private LAN and existing PPSK according to entitlement policy rather than replaying initial activation. API provisioning status is a summary, with exact enum mapping TBD.

## 4. Data ownership and persistence

| Logical record | Required ownership/data |
| --- | --- |
| tenant_occupancies | Property/apartment, immutable occupancyId, external reference, approved email, effective dates, authorization state, MDU-owned accessGeneration and PMS occupancyVersion/ETag concurrency metadata. |
| subscriber_associations | Occupancy, subscriber UUID, verified state; unique active financially responsible association per occupancy. |
| registration_workflows | Workflow, occupancyId/accessGeneration, profile/signup/subscriber references, state/retry/error; PMS version only where needed for a concurrent record write. |
| network_service_policies | Operator, immutable plan code, upload/download kbps, readiness; no price/currency copy. |
| Purchase binding | Durable original occupancyId/accessGeneration before payment, stable purchase and Billing subscription correlation. |
| subscriber_network_entitlements | Subscriber, occupancyId/accessGeneration, subscription/plan, Billing resourceVersion, commercial and desired/applied state, deadline and safe PPSK reference. |
| network_activation_workflows | Workflow, occupancyId/accessGeneration, subscription, prepared credential reference, distinct preparation/enablement confirmations, required policy, expected/applied uCentral UUID and retry data. |
| Idempotency/inbox/outbox | Durable deduplication and publication where used. |

Opaque cross-service references; no cross-database foreign keys or plaintext secrets.

## 5. Dependencies and implementation boundaries

OWSEC owns identity/authentication; OWPROV owns subscriber profiles, infrastructure and desired gateway configuration; MDU owns occupancy, accessGeneration, registration and activation orchestration; Billing owns commercial entitlement and resourceVersion; RADIUS owns credential persistence/authentication state; OWGW owns device communication/delivery; OLG enforces gateway policy. PMS-free registration is a proposed alternative requiring approval, not current baseline.

## 6. Acceptance criteria

| ID | Scenario and expected result |
| --- | --- |
| AC-MDU-01 | PMS cross-property/stale/conflicting update rejected; approved email required (R04–R05, R11). |
| AC-MDU-02 | Verified resident creates one association/customer without gateway; retries and outages resume same workflow (R07–R09). |
| AC-MDU-03 | Pending registration status available by UUID before association (D03). |
| AC-MDU-04 | Move-out during registration blocks late completion (R10). |
| AC-MDU-05 | No plan initial network summary valid, no internet; dependency errors distinct (D06, D09). |
| AC-MDU-06 | Only eligible property plans with READY policy offered; conflicting purchases rejected (P01–P05). |
| AC-MDU-07 | Purchase bound before payment; delayed old-occupancy entitlement cannot activate new occupancy (P13). |
| AC-MDU-08 | Duplicate/stale billing events cannot restore access; payment alone insufficient (P04, P07). |
| AC-MDU-09 | Initial activation requires separate disabled-credential preparation, actual gateway policy application and enablement confirmations; retries never create a new charge/PPSK (P08–P10, P14). |
| AC-MDU-10 | Suspension retains LAN and PPSK, internet blocked; summary retains separate entitlements (P12). |
| AC-MDU-11 | Operator retry resumes existing workflow; history remains separately accessible (P14–P15). |
| AC-MDU-12 | A future-effective renewal followed by subscription termination must not restore network access when the previously scheduled renewal becomes due. |
| AC-MDU-13 | Successful disabled credential preparation followed by gateway failure grants neither private LAN nor internet access; recovery enables the original prepared credential without duplication. |
| AC-MDU-14 | When Billing successfully creates a purchase but its API response is lost, MDU can recover the original purchase-to-occupancy binding without creating a duplicate purchase or activating a different occupancy. |
| AC-MDU-15 | New registration using an existing subscriber email is rejected. Retrying the original authorized registration workflow succeeds without creating duplicate identities or subscriber records. |
| AC-MDU-16 | Replacement occupancy network activation remains blocked until previous-occupancy downstream fences, credential revocation and session disconnection/isolation are confirmed. |
| AC-MDU-17 | Successful gateway application followed by RADIUS enablement failure leaves activation incomplete; uncertain enablement is reconciled against the same credential and cannot complete stale activation. |
| AC-MDU-18 | Occupancy revocation during activation increments accessGeneration and prevents delayed credential enablement; old operations cannot restore or modify replacement access after downstream fencing, including after service restart. |
| AC-MDU-19 | Benign PMS metadata changes or lease extensions do not cancel purchase/activation, while renewal, plan changes and suspension/reactivation preserve the existing authorized PPSK/private LAN and do not automatically increment accessGeneration. |
| AC-MDU-20 | Duplicate credential preparation and enablement requests are idempotent, and a prepared but unauthorized PPSK is never exposed to the subscriber. |
| AC-MDU-21 | Delayed/stale application notification cannot complete invalidated activation; a newer uCentral UUID lacking the required current policy is rejected. |
| AC-MDU-22 | Valid OWSUB service authentication without a valid subscriber token cannot authorize protected MDU operations; missing, invalid, expired or revoked tokens are rejected. |
| AC-MDU-23 | Subscriber A cannot access Subscriber B's registration, occupancy, purchase, subscription, network or PPSK information, and cross-operator access is rejected. |
| AC-MDU-24 | Browser-supplied subscriber UUID, tenant ID, role, subscriber type or operator scope cannot override identity/type/scope derived from OWSEC, OWPROV and MDU-owned association records. |
| AC-MDU-25 | MDU subscribers cannot invoke Residential-only or shared-infrastructure administration operations; existing authorized Residential operations remain compatible through their established services. |
| AC-MDU-26 | Authorized PMS, pre-auth registration, Billing event and background provisioning/reconciliation workflows remain functional using service/workflow authorization without an interactive subscriber token. |

## 7. Contract finalization / open items

Finalize API/event contracts, accessGeneration propagation/fencing semantics, purchase correlation, exact state enums, PMS identity linking/invitations, timeout/retention, credential preparation/secure disclosure/enablement confirmation and uCentral UUID-to-policy reconciliation contracts. Confirm that the existing OWSEC subscriber-token audience/scope permits direct validation by MDU alongside independent OWSUB service authentication; if unsupported, finalize that existing contract rather than weakening validation or inventing an MDU-specific token/delegation mechanism. Detailed renewal, change, refund, move-out and PPSK rotation execution remains separate, subject to the preservation rules above.
