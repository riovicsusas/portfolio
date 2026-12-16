# Order Lifecycle and Safe Address Changes

## Recruiter Brief

> **Independent simulated case study — not a live incident or production integration.** Order #18404, its timeline, and its customer details are scenario inputs.

### At a glance

- **Focus:** Order-state visibility and safe post-checkout changes across a storefront and warehouse
- **My contribution:** Designed a lock-before-mutate workflow and implemented a local SQLite coordinator simulation with virtual WMS state
- **Evidence:** 34 local functional checks passed for selected coordinator behavior
- **Demonstrated skills:** Workflow analysis, state modeling, API reasoning, retry and cutoff handling, test design, and operational communication

## The problem

In the staged Order #18404 scenario, Shopify displays `In Progress` while the warehouse has already received the order. An expedited-shipping path bypasses the normal 15-minute buffer. A support agent can see a saved address in Shopify without knowing whether the warehouse has physically stopped the parcel.

The risk is a false confirmation: storefront state changes while the warehouse continues to act on the old destination.

## What I designed

The proposed **Freeze → Verify → Mutate → Release** workflow:

1. Place a Shopify fulfillment hold and request a shipment-scoped warehouse lock.
2. Proceed only after the WMS confirms the physical lock and the operation's ownership.
3. Validate and update the address, then read back the destination from the relevant systems.
4. Release only the hold owned by this operation after verification.
5. If the result is unknown or the parcel has crossed the physical-pick boundary, stop mutation, reconcile, and escalate or route to recovery.

The key control is that a storefront status or HTTP acknowledgement is not proof of a physical warehouse stop.

## Evidence and limits

- **Executed locally:** 34 coordinator checks cover selected ownership, cutoff races, uncertain outcomes, scoped hold release, and restart recovery.
- **Staged:** The 133-second Order #18404 trace and its operational events are scenario details, not measured production timing.
- **Not verified live:** Shopify/ShipBob integration, warehouse physical locks, vendor timing, and production outcomes.

## Why it matters

This case demonstrates how to turn an ambiguous support request into a stage-aware operational decision, with explicit confirmation and safe handling for uncertain outcomes.

## Explore the technical detail

- [Full Domain 1 study](../dossier-viewer/?file=domain-1-order-lifecycle/TechnicalStudy-Domain1-UILieBlindspot.md)
- [Coordinator checks and simulator limits](../dossier-viewer/?file=evidence/latency/summary.md)
- [Evidence run instructions](../dossier-viewer/?file=evidence/README.md)
