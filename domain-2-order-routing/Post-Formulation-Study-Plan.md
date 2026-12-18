# Post-Formulation Study Plan: Domain 2

## Purpose

Use this plan after completing Domain 2: **Multi-Node Logistics Routing and Freight Optimization**.

The goal is not to memorize carrier zones or rerun the same $8.30 calculation from memory. The goal is to understand how routing engines choose a fulfillment plan from inventory, parcel count, carrier cost, delivery promise, package constraints, and service level. Your strongest advantage will come from explaining why the cost of the whole basket matters more than the distance of one item.

## Current Case Anchor and Evidence Boundary

The modeled basket contains **two Focus Stick Packs and one Adaptogen Tincture** for Bethlehem, PA. Nearby Allentown has the two sticks and no tincture; Reno is the only tincture source and also has the sticks. The declared comparison is **$22.90 for two parcels versus $14.60 for one Reno parcel**, an **$8.30** difference, assuming the same delivery promise and fixed rates. In particular, Reno postage is held at **$10.50** as the parcel grows from one unit to three; actual weight, dimensions, or service changes could cause a re-rate.

The separate 500-order fixture produces **$997.40** modeled savings. The **$728,102/year** scale projection carries the cohort average into a hypothetical annual volume; neither figure is observed merchant savings. The freight suite currently reports 15 passed checks and one skipped independent rate/ZIP-zone verification. It does not validate live ATP, carrier rates, package fit, or delivery promises.

## Priority Order

### 1. Distributed Inventory Fundamentals

Master:

- Available-to-promise (ATP) inventory
- Inventory reservations
- Stock caches and cache freshness
- Per-SKU and whole-basket availability
- Allocation races
- Reservation locking
- Stale or phantom inventory
- Multi-node inventory placement
- Replenishment and cross-dock transfers

Why it matters: Domain 2 is not solved by choosing the nearest warehouse. It requires proving that a node can reserve every line item without committing stock that belongs to another order.

Recommended practice:

- Model Allentown and Reno ATP separately
- Test Allentown with zero tincture inventory
- Verify that Reno can reserve the complete three-unit basket
- Reproduce stale-ATP and reservation-race scenarios
- Define when an allocation must re-query inventory before dispatch

### 2. Basket-First Routing and Consolidation

Master:

- Per-line versus whole-basket routing
- Fulfillment candidate discovery
- Consolidation feasibility
- Parcel-count minimization
- Delivery-promise filtering
- Cost-based candidate ranking
- Proximity as a tie-breaker
- Controlled split fallbacks
- Replenishment and backorder alternatives

Understand the routing decision:

- Allentown is closer, but it has zero tincture stock
- Reno is the sole source of the tincture
- Reno can also supply both stick packs
- The closest-stocked rule assigns two parcels
- The whole-basket rule assigns one parcel

Recommended practice:

- Draw the split and consolidated decisions side by side
- Add a package-fit check
- Add a service-level check
- Define the point where a feasible split becomes cheaper
- Verify that proximity never overrides package, cost, or promise constraints

### 3. 3PL Handling and Carrier Cost Analysis

Master:

- Base order fulfillment fees
- Packaging and corrugate charges
- Additional-pick labor
- Parcel count
- Physical units picked
- Carrier freight by lane and zone
- Ground versus Priority service levels
- Dimensional and weight re-rating
- Landed fulfillment cost
- Break-even analysis

Use the declared fee structure as a calculation model:

- `Handling(P, U) = $2.90P + $0.40U`
- `P` is the dispatched parcel count
- `U` is the total units picked
- Split handling is `$7.00`
- Consolidated handling is `$4.10`
- The extra parcel adds `$2.90` in handling

Recommended practice:

- Reproduce every Bethlehem basket number in a spreadsheet or script
- Change the Reno freight input and observe the plan total
- Compare two local parcels with one cross-country parcel
- Test the Reno Priority Mail disadvantage
- Calculate the `$18.80` modeled Reno postage break-even ceiling

### 4. Carrier and Delivery-Promise Analysis

Master:

- Ground versus expedited service
- Zone and distance concepts
- Transit-time estimates
- Carrier cutoff windows
- Service-level promises
- Package dimensions and dimensional weight
- Commercial tariff assumptions
- Re-rating and surcharge exposure
- Comparison under the same delivery promise

Important distinction:

- A low-price lane is not necessarily a feasible plan
- Priority postage is not the same as guaranteed delivery
- A modeled zone is not a verified carrier ZIP-zone assignment
- A one-box plan is not valid if the package cannot fit or meet the promise
- Ground and Priority comparisons must use consistent basket and service assumptions

Recommended practice:

- Use the fixed Ground and Priority lane values only as scenario inputs
- Reprice the consolidated box after changing package weight or dimensions
- Test both plans at the same delivery promise
- Mark every carrier tariff or zone assumption as modeled until independently verified

### 5. Routing Observability and Auditability

Master:

- Routing decision logs
- Reservation snapshots
- Eligible-node lists
- Cost counterfactuals
- ATP timestamps
- Rejected-routing alternatives
- Parent and child parcel state
- Customer split-shipment disclosure
- Exception and fallback reasons

Use the audit record to show:

- The basket and destination
- The ATP state used for the decision
- Candidate nodes
- Delivery-promise checks
- Parcel count
- Handling and freight
- The selected plan
- The rejected split or consolidated alternative
- The reason a fallback was required

Recommended practice:

- Emit one structured JSON event per routing decision
- Store dollar values with both currency and cents fields
- Keep the alternative plan alongside the selected plan
- Recreate the Bethlehem split and consolidated records
- Verify that a stale ATP decision can be distinguished from a valid split

### 6. Databases and Reservation Safety

Master:

- SQL joins and indexes
- Transaction boundaries
- Unique constraints
- Optimistic and pessimistic locking
- Append-only routing decisions
- Reservation ledgers
- Restart recovery
- Distributed inventory consistency
- Stale-cache detection

Recommended practice:

- Store ATP snapshots independently from routing decisions
- Lock only the nodes and units required for the selected plan
- Prevent two orders from reserving the same stock
- Test retry behavior after a routing timeout or interrupted reservation
- Explain when a cache is sufficient and when a real-time ATP query is required

### 7. Degraded Routing Modes and Governance

Master:

- Controlled split fulfillment
- Authorized short-hold backorders
- Cross-dock replenishment
- Customer shipment disclosure
- Unified parent-order tracking
- SKU affinity analysis
- Replenishment and transfer justification
- Routing exception ownership
- Audit and change control

A backorder or cross-dock transfer can be better than an avoidable split, but it must pass a cost and customer-promise comparison. A controlled split should remain an explicit fallback, not the default result of per-line proximity ranking.

Before calling a split feasible, confirm that every requested SKU is available somewhere in the chosen set of nodes. If a SKU is unavailable at every node, splitting the order does not solve the stockout; model a different source, replenishment, or an authorized backorder. Practice a genuinely fragmented-stock case separately from the Bethlehem fixture.

For the Bethlehem inventory specifically, if Reno loses its only tincture and Allentown still has none, neither node can fulfill that tincture. Do not present an Allentown/Reno split as an immediate solution unless the scenario adds another tincture source or explicitly allows a partial shipment.

## Tools to Learn

### Highest priority

- **JavaScript or Node.js:** Routing fixtures, cost calculations, and executable checks
- **SQL:** ATP queries, reservation records, routing joins, and reconciliation
- **Mermaid:** Cost, inventory, and routing diagrams
- **Shopify Plus:** Routing rules, fulfillment constraints, and location ranking concepts
- **Postman or Insomnia:** API contract and response testing
- **PowerShell:** Local automation and evidence collection
- **Git:** Small commits and reproducible evidence

### Useful later

- Carrier APIs and rated-label workflows
- Package dimensions and weight-validation APIs
- OpenAPI or GraphQL schema validation
- Message queues for inventory and routing events
- Managed databases for reservation consistency
- Monitoring and alerting platforms

You do not need Kubernetes or advanced machine-learning tooling for this domain.

## Certifications and Training

### Highest-priority: CLTD

CLTD is the strongest first credential for this domain because it covers logistics, warehousing, transportation, and distribution concepts.

Domain 2 applications:

- Multi-node inventory placement
- Parcel and handling cost
- Carrier lane tradeoffs
- Warehouse replenishment
- Cross-dock and backorder decisions
- Fulfillment planning and exception handling

Best for: logistics, 3PL operations, fulfillment engineering, transportation, and supply-chain operations roles.

### ITIL 4 Foundation

ITIL remains useful for incident, problem, change, service ownership, and operational governance.

Domain 2 applications:

- A routing defect becomes a problem
- A fee or service-level change becomes controlled change
- A stale ATP incident becomes a coordinated recovery process
- Cost mismatches become escalation cases
- The audit record becomes evidence

### Useful second: Cloud Fundamentals

Choose AWS Certified Cloud Practitioner or Microsoft Certified: Azure Fundamentals.

Learn enough to discuss:

- Managed databases
- Message queues
- API gateways
- Serverless routing checks
- Monitoring and logging
- Identity and access
- Service dependency boundaries

Do not treat a foundation cloud credential as the primary qualification for logistics routing.

### Supply-chain planning: CSCP

CSCP is useful if the role expands beyond fulfillment into procurement, demand planning, supplier strategy, and enterprise supply-chain planning.

Choose CSCP after CLTD if the career target includes broader supply-chain ownership.

### Shopify product knowledge: Shopify Partner Academy

Complete relevant learning on:

- Order routing rules
- Minimize split fulfillments behavior
- Closest-location routing behavior
- Fulfillment constraints
- Location ranking concepts
- Order and fulfillment APIs

Product knowledge should supplement, not replace, a demonstrated understanding of inventory, cost, and delivery constraints.

### Process improvement: Lean Six Sigma

- **Yellow Belt:** useful for process mapping and defect classification
- **Green Belt:** useful for measurable routing or fulfillment improvement work

Use it to improve split-rate measurement, root-cause classification, and control reporting rather than claiming advanced expertise from an introductory credential.

## Recommended Certification Sequence

1. Complete relevant Shopify Partner Academy modules
2. Earn CLTD
3. Earn ITIL 4 Foundation
4. Learn AWS or Azure fundamentals if the target role involves cloud routing infrastructure
5. Earn CSCP only if supply-chain planning becomes a major career direction

## Eight-Week Study Plan

Use 45-minute study blocks:

- **15 minutes:** study or take notes
- **20 minutes:** build or modify a routing fixture
- **10 minutes:** explain the result in plain language

### Week 1: Basket and inventory fundamentals

- Model Allentown and Reno ATP
- Verify the full basket only Reno can reserve
- Add a stale-stock scenario
- Explain why per-line inventory matching differs from whole-basket matching

### Week 2: Split versus consolidation

- Trace the Bethlehem per-line split
- Trace the Reno consolidated route
- Add a whole-basket stock gate
- Explain why one basket can be delivered in one or two parcels

### Week 3: 3PL fee structure

- Build a parcel and unit counter
- Reproduce $3.30, $3.70, $4.10, $7.00 handling values
- Derive `Handling(P, U) = $2.90P + $0.40U`
- Explain why the same units cost less handling in one parcel

### Week 4: Carrier lanes and delivery promises

- Model Allentown Zone 2 and Reno Zone 8 Ground freight
- Compare Ground and Priority rates
- Test both plans against the same delivery window
- Explain that the Bethlehem fixture holds Reno's $10.50 Ground postage constant for one and three units; re-rate when weight, dimensions, service, or package limits change.
- Mark every package or tariff assumption as modeled

### Week 5: Priority Mail stress tests

- Test both plans using Reno Priority
- Test Reno Priority on the consolidated plan while the split uses Ground
- Reproduce the $3.60 net consolidation advantage
- Recalculate the $18.80 break-even Reno postage ceiling

### Week 6: Audit and observability

- Create a routing decision JSON record
- Include ATP, candidate nodes, parcel count, landed cost, and rejected alternative
- Store dollar amounts with currency and cents fields
- Trace one decision from stock discovery through fallback selection

### Week 7: Real-time inventory and recovery

- Reproduce stale ATP
- Lock the selected inventory reservation
- Prevent competing reservations
- Resume one routing operation after an interrupted process
- Model a valid split only when each order line can be sourced from the selected nodes; distinguish a true fragmented-stock case from a total stockout.
- Explain when re-querying ATP is mandatory

### Week 8: 500-order evidence and presentation

- Run `node evidence/freight/calculate_freight.js` from the repository root; use `node evidence/run_all.js` to reproduce all current evidence workstreams.
- Explain 657 versus 541 parcels
- Explain $997.40 in modeled savings
- Present $728,102 as a conditional planning estimate
- State the latest recorded result and the one independent rate/ZIP-zone skip; separate fixture checks from live routing or carrier validation

## Evidence Habit for Every Study

Keep each work sample organized with five fields:

1. **Hypothesis:** What routing behavior might create avoidable cost?
2. **Scenario:** Which basket, stock, lane, service level, and package assumptions are tested?
3. **Observed behavior:** What plan and landed cost did the model produce?
4. **Control:** What routing rule or validation prevented the avoidable split?
5. **Evidence boundary:** What was calculated, simulated, or only inferred from declared inputs?

This makes each study credible and prepares you for architecture reviews, incident discussions, and recruiter or technical interviews.

## Practical End State

At the end of this plan, you should be able to explain:

- Why Reno is the sole tincture source in the fixture
- Why Allentown's proximity does not produce the lower-cost plan
- Why the modeled $8.30 difference depends on fixed Reno postage and an unchanged delivery promise
- How 3PL handling is calculated
- How carrier freight changes each parcel plan
- Why an equal delivery promise is required before comparing options
- Why the Priority Mail disadvantage does not necessarily change the result
- How stale ATP can force a split or reservation failure
- How to distinguish avoidable and justified splits
- How to explain $997.40 as a modeled 500-order result
- How to document evidence without overstating live carrier or 3PL capability

The 15-check freight suite verifies declared fixture calculations, not live fulfillment. The next learning step is to build a defensible validation plan for reservation-time ATP, carrier rating, package fit, and service promises, then explain when a split is truly feasible and justified.
