# Post-Formulation Study Plan: Domain 1

## Purpose

Use this plan after completing Domain 1: **Order Lifecycle and Warehouse Exceptions**.

The goal is not to memorize Shopify, ShipBob, or WMS terminology. The goal is to understand how independent systems fail, retry, disagree, and recover. Your strongest advantage will come from explaining how operational controls protect an order as it moves from checkout to physical fulfillment.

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

- The order may be mutable at the storefront
- The warehouse may require a queue lock
- A wave allocation may close SKU edits
- A physical pick may close storefront mutation
- Carrier manifesting may leave only intercept or reverse logistics

Recommended practice:

- Expand the Domain 1 state model from Pre-Drop through Manifested
- Define each stage's permitted mutations
- Document the physical event that closes each mutation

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

- Model stages 0 through 4 explicitly
- Add invalid-transition checks
- Define which mutations remain valid at each stage

### Week 2: Cutoffs and shipping priority

- Model standard versus expedited timing
- Add fraud-clear and WMS-drop events
- Identify when dashboard order age misleads operators

### Week 3: Idempotency

- Reproduce duplicate ticket delivery
- Verify the second delivery does not fork an operation
- Add duplicate-outcome tests

### Week 4: Retry ambiguity

- Reproduce warehouse API timeouts
- Keep `PENDING / UNKNOWN` distinct from definite failure
- Verify stale or unowned hold outcomes do not confirm ownership

### Week 5: Physical boundaries

- Model wave allocation
- Model physical pick
- Model manifested state
- Test the behavior at each PONR boundary

### Week 6: Observability

- Create a reconciliation report
- Correlate Gorgias, Shopify, coordinator, and WMS events
- Reproduce `200`, `504`, and `422 PONR_EXCEEDED` behavior

### Week 7: Restart recovery

- Stop and restart the coordinator
- Resume the original operation
- Prove no competing hold or mutation is created

### Week 8: Incident presentation

- Write a one-page incident SOP
- Define escalation thresholds
- Present what happened, how the control worked, and why it mattered
- State all simulation and evidence boundaries honestly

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
- How a hold moves across separate systems
- Why HTTP success is not the same as physical execution
- Why retries require operation identity
- How PONR closes mutations
- How to distinguish confirmed, unknown, stale, failed, and unowned outcomes
- How to document modeled evidence without overstating production capability

The existing 34-check Domain 1 simulation is already stronger than many portfolio projects. The next step is to improve its coverage, recovery behavior, and explanation quality rather than expanding into unrelated technologies.
