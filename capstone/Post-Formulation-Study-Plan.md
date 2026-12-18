# Post-Formulation Study Plan: Capstone

## Purpose

Use this plan after reading **Asynchronous Order Mutation: Staged Failure and Recovery**. The goal is to explain how a customer request crossed storefront, integration, warehouse, carrier, support, and finance boundaries—and how to design controls that make an uncertain outcome visible before the warehouse cutoff.

Study the Capstone as one connected incident. Learn to separate the staged timeline from locally tested software, the base sale from incremental recovery cost, and electronic acceptance from physical carrier recovery.

## Case Anchor and Evidence Boundary

The case is a modeled incident involving Elena Vance's **Order #35070**, a **$98.00** starter bundle ordered to Philadelphia and later requested for San Francisco. The order details, timestamps, vendor events, and recovery costs are scenario inputs, not a live merchant incident.

Keep the operational clocks distinct:

- **Customer clock:** Checkout is at `13:15:10` on November 7, 2026. Elena notices the saved Philadelphia address at `13:30:00`, ten seconds before the scenario's 15-minute edit window closes, and contacts support at `13:32:15`.
- **Warehouse clock:** The order is sent to Reno at `13:30:10` and waits unassigned for Wave Plan #8812 until `13:42:00`. The first pick occurs at `13:45:00`. The edit-window policy is not a WMS polling interval; the modeled handoff and scheduled wave explain the wait.
- **Retry clock:** The first hold is dispatched at `13:35:12` and times out at `13:35:15`, leaving 6 minutes 45 seconds before wave release. Attempt 2 at `13:40:15` leaves 1 minute 45 seconds. Attempt 3 arrives at `13:50:15`, after physical pick, and receives `422 PONR_EXCEEDED`.
- **Customer-discovery clock:** The trailer leaves Reno at `17:30` on November 7. Elena discovers the Philadelphia tracking scan on November 9 at `13:30`, 44 hours after departure.

The first timeout is **unknown at the time it occurs**. Later scenario records establish that no hold was written into the WMS application table. Do not confuse those two points in time or say the initial `504` itself proved that the hold failed.

The offline evidence checks local simulators, declared cost fixtures, and selected carrier-contract behavior. It does not establish production Shopify or ShipBob integration, deployed SQS behavior, authenticated UPS CIE execution, physical interception, or invoice accuracy.

## Priority Order

### 1. Incident Story and Timeline Reconstruction

Master:

- The customer's original checkout address and when she noticed it
- The support contact and the agent's direct Shopify edit
- The order's WMS handoff and scheduled wave release
- The difference between the 15-minute edit policy, WMS wait, retry intervals, and carrier transit
- The point when the customer learns about the mis-shipment

Recommended practice:

- Build a one-page timeline with separate columns for customer, storefront, middleware, WMS, carrier, and support events.
- Label every timestamp as an input, a modeled event, or a later forensic finding.
- Explain why the hold dispatch to wave-release interval is 6 minutes 48 seconds, while the first timeout to wave release is 6 minutes 45 seconds.
- Explain the 11-minute-50-second interval between WMS handoff and the scheduled wave without calling it an edit buffer.

### 2. Cross-System State and API Outcomes

Master:

- Shopify's order address versus the WMS manifest destination
- Why an Admin success banner confirms a Shopify write only
- The difference between request dispatch, gateway response, application commit, and physical state
- HTTP `504` as an unknown outcome at response time
- HTTP `422 PONR_EXCEEDED` after the first physical pick
- How the later WMS records resolve the earlier unknown result

Recommended practice:

- Make a two-column state table showing Shopify and WMS at checkout, after the address edit, at wave release, after label print, and after the late retry.
- Read the GraphQL query in Section 2.3 and identify which fields help locate the fulfillment order, assigned node, destination, and tracking details.
- For each status code, write the evidence it provides and the evidence it does not provide.
- Never treat a transport response by itself as proof that the physical parcel changed destination.

### 3. Failure Chain, Retries, and Deadline-Aware Operations

Master:

- The direct Admin edit before warehouse hold confirmation
- Sequential workflow behavior when the first call times out
- The difference between retry delay and warehouse cutoff
- Operation identity, idempotency, reconciliation, and duplicate delivery
- Escalation while a warehouse intervention is still possible
- Durable incident records versus errors written only to transient output

Recommended practice:

- Draw the causal chain from premature Shopify write through the silent `422` and customer discovery.
- Mark the second attempt's 1-minute-45-second remaining buffer and explain why a timer-only retry policy ignores the warehouse deadline.
- Design a decision table for `ACTIVE`, `RELEASED`, `NOT_FOUND`, and `UNKNOWN` hold outcomes.
- Keep one operation ID and payload across retry and reconciliation paths; specify when another write is safe.

### 4. Financial Model and Customer Impact

Master:

- Kitted bundle COGS of **$28.40** and payment processing of **$3.14**
- Baseline contribution of **$54.76** on the $98.00 sale
- **$98.60** of modeled incremental recovery costs
- Retained-sale recovery contribution of **−$43.84**
- The **−$156.84** lost-dispute result as a separate conditional branch
- The difference between calculated exposure and measured customer churn

Recommended practice:

- Rebuild the baseline and recovery ledgers independently in a spreadsheet or script.
- Show why baseline contribution minus incremental recovery cost gives `+$54.76 − $98.60 = −$43.84`.
- Keep the original parcel costs in the baseline once; identify the fresh replacement COGS as an additional cost.
- Recalculate the dispute branch only after stating that the dispute is lost, the $98.00 principal is reversed, and the modeled $15.00 fee applies.
- Explain the 1,000-orders-per-day projection as a conditional sensitivity model, not an audited forecast or observed failure rate.

### 5. Product Disposition and Customer Recovery

Master:

- Why returned supplements need documented quality disposition before restock
- The modeled quarantine, inspection, salvage, and scrap assumptions
- Return to Sender versus Alternate Address as different recovery choices
- Replacement, goodwill credit, and customer communication
- Product-safety and traceability exposure without asserting that harm or liability occurred

Recommended practice:

- Trace what happens to each bundle component after return and identify which decisions require QA.
- Compare the modeled Return to Sender plus replacement path with an in-flight redirect.
- Separate the carrier request from electronic acceptance and from confirmed physical recovery.
- Write a short customer update that states what is known, what remains uncertain, and when the next update will arrive.

### 6. Preventive Architecture and Operational Controls

Master the five-step mutation protocol in Section 6.1:

1. Persist the mutation intent and operation identity.
2. Acquire and confirm the physical WMS hold.
3. Update Shopify and read back the saved destination.
4. Update the WMS destination and read back all six normalized fields.
5. Release only the operation-owned hold after both destinations match.

Also master:

- The automated wave cutoff at `13:42` versus the physical-pick PONR at `13:45`
- The authenticated supervisor freeze for the wave-to-pick exception
- The failure table for hold, Shopify update, WMS update, and hold release
- SQS Standard queue concepts: visibility timeout, receive count, retry, and DLQ
- First-uncertain-result alerting and human ownership of unresolved operations
- Which timings and queue values are proposed design inputs rather than deployed behavior

Recommended practice:

- Draw the happy path and the timeout path separately; put both system read-backs before release.
- Mark the cutoff and PONR on the same timeline but label them as separate events.
- For every failure row, name the operation state, blocked side effect, responsible owner, and next safe action.
- Explain why local SQLite checks do not prove SQS delivery guarantees, vendor-side atomic locking, or production failover.

### 7. Evidence and Verification Scope

Learn which evidence supports each claim:

| Workstream | Reproduction command from the repository root | What it checks | What it does not prove |
|---|---|---|---|
| Full offline suite | `node evidence/run_all.js` | Current freight, coordinator, cost, and carrier-recovery suites | Live platform behavior, vendor service levels, or physical recovery |
| Coordinator | `node evidence/latency/coordinator_simulator.js` | Local SQLite operation ledger and virtual WMS behavior | SQS delivery, distributed locks, or Shopify / ShipBob calls |
| Cost model | `node evidence/costs/run_cost_model.js` | Integer-cent arithmetic and declared scenario branches | Historical invoices, realized savings, or actual redemption of credit |
| Carrier recovery | `node evidence/carrier-recovery/test_recovery.js` | Selected pinned contract constraints and local event-driven state changes | Authenticated CIE execution, carrier scans, intercept success, or billing |

Use Node.js 24 or later as documented by the repository's evidence guide. Run each suite, inspect its summary and recorded skips, and describe the actual run rather than copying an old count. The Capstone's stated outcomes remain scenario inputs even when their arithmetic or local simulator behavior is reproducible.

## Tools and Concepts to Learn

### Highest priority

- **Node.js and JavaScript:** read the coordinator and evidence runners; understand assertions and input fixtures.
- **SQL and SQLite:** inspect operation ownership, persisted outcomes, and restart recovery.
- **HTTP, GraphQL, and OpenAPI:** read request and response examples; distinguish transport, application, and physical outcomes.
- **Queues:** understand SQS Standard delivery, visibility timeout, receive count, and DLQ as a proposed architecture.
- **Incident analysis:** build timelines, state comparisons, escalation decisions, and a concise incident record.
- **Financial modeling:** work in cents, trace cost inclusion, and label sensitivities as conditional.
- **Mermaid and Markdown:** communicate state machines, sequence flows, and evidence boundaries.

### Useful later

- Postman or Insomnia for contract-based request rehearsal
- Cloud queue labs in a non-production sandbox
- Basic alerting and log-query tools
- A small web interface for interactive scenario exploration

Do not treat a locally mocked service as a live vendor integration. The Capstone's queue and WMS contracts are design proposals until exercised in their authorized environments.

## Training and Credential Focus

No Capstone-specific certificate is needed before you can explain this study. Prioritize applied learning in commerce APIs, incident handling, asynchronous queues, and warehouse operations. A credential should support the roles you are applying for; it cannot replace the ability to defend the chronology, arithmetic, and verification boundaries in this case.

## Eight-Week Study Plan

Use 45-minute sessions:

- **15 minutes:** study the relevant section and mark unfamiliar ideas.
- **20 minutes:** reconstruct a timeline, ledger, state table, or failure path.
- **10 minutes:** explain the result aloud in plain language.

### Week 1: Customer story and operational clocks

- Rebuild the timeline from checkout through customer discovery.
- Separate the edit-policy clock, WMS handoff and wave clock, retry clock, and carrier-discovery clock.
- Explain why Elena contacted support after the edit window had closed but before the warehouse picked the order.
- Deliverable: one-page annotated timeline.

### Week 2: State divergence and diagnosis

- Compare the Shopify destination with the Reno manifest and carrier tracking evidence.
- Read the GraphQL example and identify its diagnostic purpose.
- Distinguish what was visible to the agent from what TechOps reconstructed later.
- Deliverable: a system-by-system state table with timestamps and source of each fact.

### Week 3: Timeout semantics and failure chain

- Explain the first `504`, the second timeout, the wave release, the physical pick, and the later `422` in order.
- Build a retry decision table for known success, known absence, and unknown outcome.
- Identify where the workflow should have blocked the Shopify edit, reconciled state, and alerted an operator.
- Deliverable: one causal diagram and one safe retry policy.

### Week 4: Unit economics and customer risk

- Recalculate the $54.76 baseline and $98.60 incremental recovery ledger.
- Verify the −$43.84 retained-sale result and the separate conditional −$156.84 lost-dispute branch.
- Explain which costs are modeled inputs and why churn is a risk rather than a measured result.
- Deliverable: a two-branch contribution worksheet with assumptions labeled.

### Week 5: Recovery and product disposition

- Trace the returned bundle through receipt, quarantine, QA, and disposition.
- Compare Return to Sender with alternate-address redirection under the declared scenario.
- Map UPS electronic acceptance to a later carrier recovery event; explain why acceptance alone is not physical success.
- Deliverable: a recovery decision tree and a concise customer update sequence.

### Week 6: Mutation protocol and queue design

- Recreate the five-step sequence from persistent intent through owned-hold release.
- Put Shopify and WMS read-backs before release.
- Diagram the work queue, first uncertain-result alert, retry limit, and DLQ escalation.
- Label the wave cutoff, physical PONR, and all proposed queue settings.
- Deliverable: a sequence diagram plus a failure-response table.

### Week 7: Reproducible evidence

- Run the targeted coordinator, cost, and carrier-recovery commands; optionally run the full offline suite.
- Read the generated summaries and identify executed checks, skips, inputs, and scope limits.
- Match each claim in the Capstone to its evidence type: local check, scenario input, calculation, or architecture proposal.
- Deliverable: a claim-to-evidence matrix for the incident.

### Week 8: Technical defense

- Give a 7–10 minute walkthrough: customer action, system divergence, retry failure, impact, recovery, prevention, and evidence limits.
- Practice answering: Why did the order wait for the 13:42 wave? What did the 504 mean at the time? Why did the 422 arrive too late? What makes the contribution negative? What did the local tests actually prove?
- Keep Order #35070's chronology and economics separate from the Domain 1 Order #18404 trace and the separate Bethlehem routing fixture listed in the evidence matrix.
- Deliverable: a recorded walkthrough and a one-page defense sheet.

## Optional Interactive Practice

After mastering the written case, build a small local scenario explorer. Let a reader change the address-edit time, hold outcome, retry times, wave-release time, pick state, and carrier event. Show the resulting order state, remaining time to cutoff, allowed next action, and modeled recovery branch. Keep inputs declared and synthetic; the tool should teach the decision logic, not present itself as a production integration or proof of live carrier behavior.

## Evidence Habit for Each Study Session

Record five items:

1. **Question:** What operational decision are you trying to understand?
2. **Input:** Which timestamp, state, price, or fixture value does the answer depend on?
3. **Reasoning:** What calculation or state transition connects the input to the result?
4. **Evidence:** Which local check, source record, or scenario statement supports it?
5. **Limit:** What remains modeled, proposed, or unverified?

## Practical End State

After completing this plan, you should be able to:

- Tell the customer's story without mixing the edit, warehouse, retry, and carrier clocks.
- Reconstruct why Shopify and the WMS held different destinations.
- Explain what the `504` and `422` establish—and what they do not.
- Recalculate the baseline and recovery economics without double-counting original costs.
- Explain the product disposition and customer recovery choices without overstating harm or legal conclusions.
- Defend the five-step protocol, its hold ownership, dual read-backs, and release gate.
- Describe the SQS/DLQ flow as a proposed design and the local tests as simulator evidence.

The goal is not to memorize every number. It is to explain which input produced each number, which system owned each state, and what evidence would be required before calling the design production-verified.
