# Post-Formulation Study Plan: Domain 1

## Purpose

Use this plan after completing Domain 1: **Order Lifecycle and Warehouse Exceptions**.

The goal is not to memorize Shopify, ShipBob, or WMS terminology. The goal is to understand how independent systems fail, retry, disagree, and recover. Your strongest advantage will come from explaining how operational controls protect an order as it moves from checkout to physical fulfillment.

## Current Case Anchor and Evidence Boundary

This plan follows the modeled Order **#18404** address-change scenario: checkout is around `10:03:00`; expedited fulfillment reaches the Allentown WMS queue at `10:04:12`; support receives the address-change ticket at `10:14:00`; the WMS lock is confirmed at `10:14:18`; and release is confirmed at `10:16:13`.

Keep the clocks separate: the workflow lasts **133 seconds** from ticket intake to release confirmation; **18 seconds** pass before the physical lock is confirmed, and **115 seconds** pass after that lock. The ticket arrives **588 seconds** after WMS drop, while the lock is confirmed at **606 seconds**. The 600-second figure is a design budget, not a guaranteed safe editing window. The 34 coordinator checks exercise a local SQLite/WMS simulator; they do not verify live Shopify or ShipBob operations.

## Priority Order

### 1. Distributed Workflow Fundamentals

Master:

- State machines and state transitions
- Transactions and partial failures
- Compensation
- Idempotency keys
- Duplicate delivery
- Retry, timeout, and backoff behavior
- Eventual consistency
- At-least-once versus exactly-once delivery
- Operation ownership and stale outcomes

Why it matters: Domain 1 works because storefront success, warehouse confirmation, and physical warehouse state are three different kinds of truth.

Recommended practice:

- Draw each order state and every valid transition
- Add invalid-transition tests
- Reproduce duplicate webhook delivery
- Reproduce timeout ambiguity
- Keep the original idempotency key and payload across retries

### 2. Order and Fulfillment Lifecycles

Master:

- Checkout
- Fraud review
- Inventory allocation
- WMS intake
- Queue assignment
- Wave creation
- Pick, pack, and label generation
- Carrier manifesting
- Address changes
- SKU changes
- Cancellation
- Refund and return workflows
- Shipping cutoffs
- Expedited-order SLA bypass

Understand the Point of No Return (PONR):

- **Stage 0 — Pre-Drop:** the WMS has no order record yet; storefront edits remain within the modeled pre-export path.
- **Stage 1 — In Queue:** the WMS has the order; confirm an operation-owned queue lock before mutation.
- **Stage 2 — Wave Batch:** SKU swaps are closed at wave allocation. An address correction needs an authenticated WMS supervisor freeze before picking.
- **Stage 3 — Picked / Packed:** the first physical pick scan closes storefront mutation. Check whether the parcel is still in warehouse custody before deciding the recovery path.
- **Stage 4 — Manifested:** distinguish a parcel still on the dock from one handed to the carrier. Warehouse retrieval may remain possible before handoff; carrier recovery applies after handoff.

Keep the **automated wave cutoff** separate from the **physical-pick PONR**. They are different events and have different recovery options.

Recommended practice:

- Rebuild the five-stage matrix using the current names: Pre-Drop, In Queue, Wave Batch, Picked / Packed, and Manifested.
- For each stage, record the permitted address and SKU actions, required authority, and evidence needed to proceed.
- Mark wave allocation as the automated SKU-change cutoff and the first physical pick as the hard storefront-mutation boundary.
- Add a separate branch for warehouse retrieval before carrier handoff and carrier recovery after handoff.

### 3. API and Integration Analysis

Master:

- REST and GraphQL basics
- Webhooks and correlation IDs
- API contract validation
- HTTP 200, 400, 422, 429, and 504 behavior
- Request ownership and operation identity
- Payload and response schema validation
- Vendor-system-of-record boundaries
- Middleware state versus authoritative state

Important distinction:

- `200 OK` proves transport or accepted input, not physical completion
- `504 Timeout` means `PENDING / UNKNOWN`, not necessarily failure
- `422 PONR_EXCEEDED` means a physical boundary was crossed
- `SHIPMENT_ON_HOLD` requires the expected warehouse state and operation ownership

For a production-ready address change, treat the Shopify write and WMS destination update as separate effects. Read back both destinations against the same normalized intent before releasing the operation-owned hold. A storefront read-back alone does not prove that the warehouse has the updated address.

Treat this as a production-readiness question when studying the dossier: the local coordinator checks do not exercise a live Shopify-to-WMS destination update or vendor-side lock.

Recommended practice:

- Add mock Shopify and WMS adapter scenarios
- Build one contract test for each response class
- Trace an operation by one correlation ID across every component

### 4. System Observability

Master:

- Structured logging
- Immutable audit trails
- Correlation across systems
- Before-state, during-state, and after-state capture
- Explicit outcome modeling
- Reconciliation between the storefront and warehouse
- Incident timelines and root-cause analysis

Use these outcome states:

- `CONFIRMED`
- `PENDING`
- `UNKNOWN`
- `FAILED`
- `REJECTED`
- `STALE`
- `UNOWNED`

Recommended practice:

- Produce a report showing Shopify state, WMS state, and operation state
- Explain discrepancies without using HTTP status alone
- Build one restart-recovery scenario

### 5. Databases and Persistence

Master:

- SQL joins and indexes
- Transactions
- Unique constraints
- Pessimistic and optimistic locking concepts
- Append-only operational history
- Restart recovery
- Migration safety
- Reading basic execution plans

Recommended practice:

- Continue using SQLite for local truth, but understand when PostgreSQL or a managed database would add value
- Store operation identity separately from shipment state
- Verify duplicate operations cannot create competing effects

### 6. Warehouse and 3PL Operations

Master:

- Inventory availability
- Node allocation
- Digital queues
- Wave assignment
- Pick totes and pick sheets
- Pick confirmation
- Box and label state
- Carrier manifesting
- Supervisor overrides
- Physical freeze versus digital stop

A Boolean override is not a warehouse lock. A supervisor action must be authenticated, shipment-scoped, and tied to an operation.

### 7. Operational Governance

Master:

- Incident and problem management
- Controlled change
- Compensation and rollback
- Escalation ownership
- Evidence retention
- SOP creation
- Risk scoring
- Regulatory context as a process boundary

FDA and tax discussions should remain precise:

- Do not infer a blanket recall or retrieval duty from a single regulatory citation
- Separate returned-product handling from outbound shipping controls
- Identify the exact rule or policy that applies before claiming a compliance outcome

## Tools to Learn

### Highest priority

- **Shopify:** Admin, fulfillment holds, GraphQL concepts, webhooks, and Shopify Flow
- **Postman or Insomnia:** API tracing and response testing
- **Node.js:** Exception simulators and test tooling
- **SQL:** State queries, reconciliation, constraints, and recovery
- **Mermaid:** State diagrams and incident sequences
- **Git:** Small commits and reproducible evidence
- **PowerShell:** Local automation and evidence collection

### Useful later

- Docker for repeatable environments
- OpenAPI or GraphQL schema validation
- Basic queue concepts
- Prometheus or application logging platforms
- Basic authentication and secrets management

You do not need to learn Kubernetes or become a frontend developer for this domain.

## Certifications and Training

### Highest-priority: ITIL 4 Foundation

ITIL is a strong first credential because it teaches incident, problem, change, service ownership, and operational governance.

Domain 1 applications:

- A support ticket becomes an incident
- A coordinator action becomes a controlled change
- A repeated mismatch becomes a problem
- Shopify, Gorgias, and ShipBob become dependent services
- Logs and reconciliations become evidence
- Uncertain WMS outcomes become escalation cases

Best for: Technical operations, systems operations, service management, and process automation roles.

### Useful second: Cloud Fundamentals

Choose one foundation-level cloud certification:

- AWS Certified Cloud Practitioner
- Microsoft Certified: Azure Fundamentals

Learn enough to discuss:

- Managed databases
- Message queues
- Serverless workflows
- API gateways
- Monitoring
- Identity and access
- Service dependency boundaries

Do not take this as the primary credential for an order-lifecycle role. It is supporting infrastructure knowledge.

### Logistics-focused: CLTD or CSCP

- **CLTD:** emphasizes logistics, warehousing, transportation, and distribution
- **CSCP:** broader supply-chain planning, suppliers, logistics, and operations

Choose CLTD first if warehouse, 3PL, freight, or distribution is the target role.

Choose CSCP if the role covers the entire supply-chain ecosystem.

### Shopify product knowledge: Shopify Partner Academy

Complete relevant learning on:

- Shopify APIs
- Webhooks
- App and integration architecture
- Order and fulfillment behavior
- Commerce operations

This is not equivalent to a universal technical certification, but it can add practical product credibility.

### Process improvement: Lean Six Sigma

- **Yellow Belt:** good introduction to process mapping and defects
- **Green Belt:** useful for measurable improvement projects

Avoid claiming Deep Six Sigma expertise from a Yellow Belt. Use it to improve diagramming, defect classification, and control measurement.

### Supplement and quality context

Consider regulated-product training only when the role requires it:

- FDA 21 CFR Part 111 training
- Quality-system and returned-product procedures
- ASQ Certified Quality Engineer, if quality engineering becomes a career target

Do not lead with a regulatory certificate for Domain 1. The more valuable immediate skill is translating a regulatory or operational requirement into a precise system control.

## Recommended Certification Sequence

1. Complete relevant Shopify Partner Academy modules
2. Earn ITIL 4 Foundation
3. Learn AWS or Azure fundamentals if the target role involves cloud integrations
4. Earn CLTD or CSCP only if logistics becomes the main career direction
5. Add Lean Six Sigma Green Belt if process improvement becomes a measurable part of the role

## Eight-Week Study Plan

Use 45-minute study blocks:

- **15 minutes:** study or take notes
- **20 minutes:** build or modify a simulation
- **10 minutes:** explain the result in plain language

### Week 1: State machines

- Rebuild the current five-stage order/warehouse matrix.
- Mark valid address edits, SKU swaps, holds, and recovery actions at each stage.
- Test invalid transitions, especially SKU changes after wave allocation and storefront edits after physical pick.

### Week 2: Cutoffs and shipping priority

- Reconstruct Order #18404 from checkout through queue re-entry.
- Compare the 15-minute standard edit policy with the expedited WMS drop at `10:04:12`.
- Explain why the ticket at `10:14:00` is 588 seconds into the WMS queue and why the 600-second design budget is not a guaranteed buffer.
- Calculate the 133-second full workflow, 18-second time to lock confirmation, and 115 seconds after lock confirmation.

### Week 3: Idempotency

- Reproduce duplicate ticket delivery
- Verify the second delivery does not fork an operation
- Add duplicate-outcome tests

### Week 4: Retry ambiguity

- Reproduce warehouse API timeouts
- Keep `PENDING / UNKNOWN` distinct from definite failure
- Verify stale or unowned hold outcomes do not confirm ownership

### Week 5: Physical boundaries

- Model wave allocation and the first physical pick as separate boundaries.
- Allow only an authenticated supervisor-gated address correction in the wave-to-pick window; close SKU swaps at wave allocation.
- Add a post-pick branch that checks custody: warehouse retrieval before carrier handoff, carrier recovery after handoff.
- Test each boundary with explicit state and ownership evidence.

### Week 6: Observability

- Create a reconciliation report for Gorgias, Shopify, coordinator, and WMS events.
- Compare the normalized address stored in Shopify with the WMS destination before release.
- Reproduce `200`, `504`, and `422 PONR_EXCEEDED`; explain why receipt, unknown outcome, and physical rejection mean different things.

### Week 7: Restart recovery

- Stop and restart the coordinator
- Resume the original operation
- Prove no competing hold or mutation is created
- Run `node evidence/latency/coordinator_simulator.js` from the repository root and distinguish functional checks from local timing measurements.

### Week 8: Incident presentation

- Write a one-page incident SOP
- Define escalation thresholds
- Present what happened, which clock mattered, how the physical lock changed the decision, and why it mattered.
- Explain which parts are staged scenario inputs, which behaviors the local simulator checks, and which live integrations remain unverified.
- Rehearse answers about the 600-second budget, physical pick, custody, and cross-system read-back.

## Evidence Habit for Every Study

Keep each work sample organized with five fields:

1. **Hypothesis:** What could fail?
2. **Scenario:** Which states, events, and delays were tested?
3. **Observed behavior:** What did the system actually do?
4. **Control:** What rule or mechanism stopped the failure?
5. **Evidence boundary:** What was modeled, simulated, or only inferred?

This makes each study credible and prepares you for architecture reviews, incident discussions, and recruiter or technical interviews.

## Practical End State

At the end of this plan, you should be able to explain:

- Why a green storefront status does not prove warehouse action
- Why the 133-second workflow and 18-second lock confirmation describe different intervals
- Why the 600-second figure is a planning budget rather than a promised edit window
- How a hold moves across separate systems
- Why Shopify and WMS destination read-backs are both needed before release
- Why HTTP success is not the same as physical execution
- Why retries require operation identity
- How PONR closes mutations
- Why wave allocation and physical pick are separate boundaries
- Which recovery option remains before and after carrier handoff
- How to distinguish confirmed, unknown, stale, failed, and unowned outcomes
- How to document modeled evidence without overstating production capability

The checked-in 34 functional checks verify selected behavior in a local SQLite coordinator and virtual WMS. The next step is to explain each assertion, identify gaps such as live Shopify/WMS destination synchronization, and practice a realistic verification plan for an authorized integration environment.
