# Asynchronous Order Mutation

## Recruiter Brief

> **Independent simulated case study — not a live incident or production integration.** Order details, timestamps, carrier events, and financial outcomes are scenario inputs.

### At a glance

- **Focus:** E-commerce order changes across storefront and warehouse systems
- **My contribution:** Reconstructed a staged failure, mapped the operational risks, modeled the recovery costs, and designed a safer coordination workflow
- **Demonstrated skills:** Workflow analysis, API and state reasoning, failure handling, test design, cost modeling, and operational communication
- **Evidence:** 34 local coordinator checks passed; see the [coordinator evidence summary](../dossier-viewer/?file=evidence/latency/summary.md)

## The problem

A customer requests a shipping-address change after checkout. Shopify accepts the edit, but the warehouse has not confirmed a physical hold and retains the original destination. The hold request times out with an unknown outcome. Without reconciliation before the warehouse cutoff, the order can proceed to picking with mismatched storefront and warehouse records.

The central lesson: **a storefront success response does not prove that the warehouse has stopped or updated the parcel.**

## What I designed

The proposed **Hold → Confirm → Update → Verify → Release** workflow:

1. Persist one operation ID, shipment identity, expected revision, and intended address.
2. Request a warehouse hold and proceed only after confirming the operation owns it and picking has not begun.
3. Update Shopify, then read back and compare the normalized destination.
4. Update the warehouse destination and verify it with a read-back.
5. Release only this operation’s hold after both destinations match. Reconcile an unknown release result instead of assuming success.

The design treats a `504` as **unknown**, not as success or failure. A post-cutoff `422 PONR_EXCEEDED` blocks further address mutation and routes the case to recovery.

## Evidence and modeled impact

- **Local software checks:** 34 coordinator checks cover selected ownership, revision, cutoff, replay, reconciliation, and recovery behavior. They run against a local simulator—not live Shopify or warehouse services.
- **Modeled recovery costs:** Under the declared scenario inputs, the recovery branch adds **$98.60** in costs and moves contribution from **+$54.76 to −$43.84** if the sale is retained. These are calculations, not observed business results. See the [cost evidence summary](../dossier-viewer/?file=evidence/costs/summary.md).
- **Not verified live:** The complete Shopify–WMS saga, vendor-side atomicity, distributed lease recovery or fencing, authenticated UPS requests, and physical parcel recovery.

## Why it matters

The workflow makes ownership and warehouse state explicit before changing an order. It also gives support and operations a clear response when the result is uncertain: preserve the operation identity, reconcile the physical state, and escalate before the fulfillment cutoff.

## Explore the technical detail

- [Full Capstone study](../dossier-viewer/?file=capstone/TechnicalStudy-Capstone-AsynchronousOrderMutation.md) — staged incident, recovery analysis, coordinator design, queue proposal, and evidence boundaries
- [Coordinator checks](../dossier-viewer/?file=evidence/latency/summary.md) — local functional checks and simulator limits
- [Cost model](../dossier-viewer/?file=evidence/costs/summary.md) — declared inputs and calculated recovery economics
