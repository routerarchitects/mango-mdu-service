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
- **MDU-MDU-02:** Support assign/read/revoke tenant using immutable occupancy ID, external occupancy reference, approved email, effective dates and version/ETag. Reject stale updates, conflicts and future occupancy before eligibility/prior cleanup. Do not activate network access for a replacement occupancy until the previous occupancy's credentials have been revoked and all associated network sessions have been disconnected or isolated.
- **MDU-MDU-03:** Use idempotent scoped PMS operations. Move-out invalidates pending registration, association and access; retain history and fence stale work against replacement occupancy.

### Durable registration

- **MDU-MDU-04:** Independently validate resolved onboarding context, apartment membership, active occupancy and approved email. Create/resume durable registration; call authorized OWPROV signup with stable workflow reference. Reject new registration when the supplied email address belongs to an existing identity, regardless of subscriber type, operator or previous occupancy. Identity reuse, subscriber migration and re-registration after move-out are outside the initial release scope.
- **MDU-MDU-05:** Persist OWPROV signup ID and OWSEC subscriber UUID before association. Consume proposed USER_SIGNUP_COMPLETED; confirm email ownership/password setup and OWPROV signup completion, revalidate occupancy/version. USER_CREATED or USER_EMAIL_VERIFIED alone is insufficient.
- **MDU-MDU-06:** Commit subscriber-to-occupancy association idempotently; create/resolve Billing account using UUID as tenant_id and operator as parent_tenant_id. Mark COMPLETED only after verified identity, completed OWPROV signup, valid occupancy, association and Billing linkage. No plan/PPSK/internet during registration.
- **MDU-MDU-07:** Return own registration status by authenticated UUID even without association; reconcile lost signup response, duplicate identity, delayed verification, billing outage and restart. No passwords, codes or plaintext PPSKs in workflow data. Distinguish an existing identity created by the same authorized registration workflow from an unrelated existing identity. Allow recovery of the former and reject the latter.

### Dashboard and authorization

- **MDU-MDU-08:** Resolve own current occupancy and authorized display details from OWPROV; distinguish NONE/REVOKED from outage and do not expose former apartment details. Apartment operations require complete registration and active verified occupancy; network operations require entitlement.
- **MDU-MDU-09:** Provide separate subscription summary (Billing authoritative) and network summary (MDU authoritative). Preserve independent failure handling and distinguish no plan/no entitlement from dependency failure.
- **MDU-MDU-10:** Return internetEntitlement, localNetworkEntitlement, provisioningStatus. Initial confirmed no entitlement returns illustrative NONE/NONE/NOT_STARTED. Readiness derives from entitlement and confirmed provisioning, not live connectivity. Historical billing separately authorized.

### Operator plans and purchase

- **MDU-MDU-11:** Validate operator RBAC and network policy; persist draft network policy, create commercial plan through Billing, mark READY only after success; retry same plan code and reject conflicts. Version material commercial/network changes using immutable plan codes.
- **MDU-MDU-12:** Use Billing property-level assignments; no duplicate MDU property assignment table. Validate property scope, operator ownership and READY policy. Removal stops new purchases while preserving existing subscriptions/renewals per recommended policy.
- **MDU-MDU-13:** List eligible plans for current occupancy by combining enabled assigned commercial plans and READY MDU network policy; match operator/currency; empty catalogue differs from failure. Initial release fixed-price monthly unlimited data with upload/download caps.
- **MDU-MDU-14:** Revalidate registration, occupancy, property eligibility, plan version and terms before purchase. Ensure subscriber-level assignment via Billing. Reject conflicting purchases; pass idempotency key and return authoritative hosted checkout.
- **MDU-MDU-15:** Before payment durably bind purchase intent to authorized occupancy ID/version and retain correlation to Billing purchase/subscription. Authorize status reads by ownership. A delayed entitlement for old occupancy must not activate a new one; missing/ambiguous binding fails closed until reconciled. Generate and persist a stable purchase correlation identifier alongside the occupancy ID and version before initiating the Billing purchase request. Reuse the same identifier during retries and reconciliation to recover the original purchase binding when the Billing response is lost.

### Commercial entitlement consumption

- **MDU-MDU-16:** Consume BILLING_ENTITLEMENT_CHANGED as sole commercial authority for network decisions; raw payment/subscription events informational. Deduplicate eventId, reject stale tenant resourceVersion, persist entitlement/work before offset commit; reconcile with Billing on missing/ambiguous events and periodically. Reconcile previously scheduled entitlement operations when a newer resourceVersion is received. Invalidate any scheduled operations superseded by the newer entitlement.
- **MDU-MDU-17:** Respect effectiveFrom and validUntil; no early future change. PENDING grants no initial internet/PPSK; ACTIVE grants/extends eligible entitlement; SUSPENDED blocks internet while retaining LAN/PPSK; TERMINATED revokes internet, LAN retention subject to valid occupancy/policy. Persist future-effective entitlement operations across service restarts. Before execution, revalidate the operation against the current authoritative commercial entitlement and reject superseded or invalid operations.
- **MDU-MDU-18:** Validate original purchase binding and current occupancy/version before activation/retries. Payment after move-out must not activate access; escalate commercial compensation/refund as appropriate, with Billing owning commercial lifecycle.

### Activation and recovery

- **MDU-MDU-19:** Use direct authorized RADIUS management API to create/ensure occupancy PPSK and VLAN mapping; persist safe reference and require successful application confirmation. No new PPSK on retry, renewal or suspension.
- **MDU-MDU-20:** Resolve existing apartment venue/VLAN/OLG from OWPROV, request desired policy with bandwidth and Billing deadline through OWPROV → OWGW. Internet stays blocked until policy ready. Ensure apartment internet access remains blocked until the authorized gateway policy is successfully applied. Partial activation, configuration failure or gateway unavailability must not grant unauthorized internet or private LAN access.
- **MDU-MDU-21:** Consume confirmed OWGW application result using dedicated consumer group; persist progress before offset commit. Confirm serial, occupancy/generation, included required policy, current deadline and RADIUS provisioning before COMPLETED. A newer UUID alone is insufficient.
- **MDU-MDU-22:** Maintain durable activation workflow with restart/resume and completed steps; reconcile missing/ambiguous results via REST, no continuous polling. Use backoff with jitter 15/30/60/120/240 seconds capped at 300; revalidate each retry and avoid duplicate deployment in flight.
- **MDU-MDU-23:** Track temporary retry versus permanent intervention, expose operator failure step/error/retry count/next retry/elapsed time and manual retry same workflow. Recommended notification after five minutes without stopping recovery. No new charge or PPSK on recovery.
- **MDU-MDU-24:** Move-out revokes PPSK, disconnects sessions and removes occupancy-specific access while preserving apartment VLAN. Fence downstream side effects and reconcile stale in-flight operations. Detailed renewal/change/refund/move-out execution remains separate. Require confirmation of credential revocation and session disconnection or isolation before marking move-out network cleanup as completed. Persist incomplete cleanup and retry until successful.

## 3. Interfaces and communication

| Interface | Requirement |
| --- | --- |
| `PUT/GET/DELETE /api/v1/properties/{propertyId}/apartments/{apartmentId}/tenant` | PMS occupancy assignment/read/revocation; Idempotency-Key and If-Match/If-None-Match as applicable. |
| OWSUB → MDU | Registration start/status, occupancy, subscription/network summaries, plans, purchase/status; internal paths TBD. |
| MDU → OWPROV | Context, property/apartment validation, signup, infrastructure and desired policy. |
| MDU → Billing | Subscriber linkage, commercial plans/assignments, purchase, subscription summary and reconciliation. |
| MDU → RADIUS | Direct credential management API, confirmation and reconciliation; routes TBD. |
| Kafka → MDU | OWSEC signup completion; `billing_lifecycle`; `device_event_queue` application results. |

Registration states: STARTED → OCCUPANCY_VALIDATED → SIGNUP_REQUESTED → AWAITING_VERIFICATION → IDENTITY_VERIFIED → APARTMENT_ASSOCIATED → BILLING_LINKED → COMPLETED; BLOCKED/CANCELLED as applicable.

Activation states: NOT_STARTED → PENDING → PROVISIONING_RADIUS → PROVISIONING_GATEWAY → WAITING_FOR_CONFIRMATION → ACTIVE; RETRY_PENDING, FAILED, CANCELLED. API provisioning status is a summary, with exact enum mapping TBD.

## 4. Data ownership and persistence

| Logical record | Required ownership/data |
| --- | --- |
| tenant_occupancies | Property/apartment, external tenant/occupancy, approved email, effective dates, status/version. |
| subscriber_associations | Occupancy, subscriber UUID, verified state; unique active financially responsible association per occupancy. |
| registration_workflows | Workflow, occupancy/version, profile/signup/subscriber references, state/retry/error. |
| network_service_policies | Operator, immutable plan code, upload/download kbps, readiness; no price/currency copy. |
| Purchase binding | Durable original occupancy ID/version before payment, purchase/subscription correlation. |
| subscriber_network_entitlements | Subscriber, occupancy/version, subscription/plan, Billing version, commercial and desired/applied state, deadline, safe PPSK reference. |
| network_activation_workflows | Workflow, occupancy/subscription, generation, expected config, completed steps and retry data. |
| Idempotency/inbox/outbox | Durable deduplication and publication where used. |

Opaque cross-service references; no cross-database foreign keys or plaintext secrets.

## 5. Dependencies and implementation boundaries

OWSEC identity; OWPROV subscriber/infrastructure and desired config; Billing commercial plans/payment; RADIUS credential persistence; OWGW delivery/application results; OLG enforcement. PMS-free registration is a proposed alternative requiring approval, not current baseline.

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
| AC-MDU-09 | RADIUS and actual gateway confirmation both required; retries never create new charge/PPSK (P08–P10, P14). |
| AC-MDU-10 | Suspension retains LAN and PPSK, internet blocked; summary retains separate entitlements (P12). |
| AC-MDU-11 | Operator retry resumes existing workflow; history remains separately accessible (P14–P15). |
| AC-MDU-12 | A future-effective renewal followed by subscription termination must not restore network access when the previously scheduled renewal becomes due. |
| AC-MDU-13 | Successful RADIUS provisioning followed by gateway configuration failure must not grant unauthorized internet or private LAN access. Activation remains pending until the required policies are successfully applied. |
| AC-MDU-14 | When Billing successfully creates a purchase but its API response is lost, MDU can recover the original purchase-to-occupancy binding without creating a duplicate purchase or activating a different occupancy. |
| AC-MDU-15 | New registration using an existing subscriber email is rejected. Retrying the original authorized registration workflow succeeds without creating duplicate identities or subscriber records. |
| AC-MDU-16 | Replacement occupancy network activation remains blocked until previous occupancy credential revocation and session disconnection or isolation are confirmed. |

## 7. Contract finalization / open items

Finalize API/event contracts, purchase correlation mechanism, exact state enums, PMS identity linking/invitations, timeout/retention, credential generation/storage/access and confirmation contracts. Detailed renewal, change, refund, move-out and PPSK rotation workflows remain separate.
