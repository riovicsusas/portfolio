# Closest Isn't Cheapest

**How an avoidable second carton drove fulfillment from $14.60 to $22.90, and why checking the whole basket recovered $8.30, a 36.2% saving against the split baseline.**

*Synapse Botanicals Systems Architecture | Logistics & Order Routing Engineering | Technical Study — Domain 2*

---

## The Short Version

Sarah Jenkins places a three-unit order in Bethlehem, PA. Allentown sits only 12 miles away and holds the two stick packs, but it has **zero tincture stock**. **Reno is the sole facility with the Adaptogen Tincture**, and because it also has both stick packs, it can fulfill the complete three-unit basket. A closest-stocked, per-line routing rule ignored that basket-level fact and dispatched one local parcel plus one mandatory Reno parcel: **$22.90** total. Whole-basket allocation ships all three units from Reno in one parcel: **$14.60** total, saving **$8.30** or **36.2%**.

The failure is not a software crash or an inventory outage. It is a routing heuristic that optimizes each SKU instead of the basket, ignores the fixed carton and handling penalty, and never asks whether one eligible node can fulfill the order in a single parcel.

This study models the Bethlehem basket, a 500-order paired cohort, and a basket-first routing model. The basket, stock positions, zone rates, handling terms, and delivery-promise assumptions are declared inputs. The offline freight suite verified 15 checks with 0 failures and 1 carrier-rate/ZIP-zone skip.

## Words You'll See

- **ATP (Available-to-Promise):** unreserved inventory that a node can commit to an order.
- **3PL:** a third-party logistics provider handling pick, pack, warehousing, and carrier handoff.
- **Whole-basket routing:** assigning the entire order to one eligible fulfillment node instead of routing each line independently.
- **Split shipment:** one customer order dispatched in multiple parcels, which adds handling and can add carrier postage.
- **Landed fulfillment cost:** modeled carrier freight plus warehouse handling for one routing plan.
- **Consolidation waterfall:** a staged decision: find complete-basket candidates, verify the delivery promise, compare costs, then retain an unavoidable split fallback.
- **Stale ATP:** inventory that may already be reserved elsewhere but has not been refreshed in the routing cache.

## Project Snapshot

- **Sandbox:** Sarah Jenkins's Bethlehem basket and both routing plans are modeled scenarios, not a live merchant order.
- **My contribution:** Built a basket-first routing specification, cost decomposition, consolidation bound, audit protocol, and paired 500-order sensitivity model.
- **Evidence boundary:** The offline freight suite checks the fixture arithmetic and routing outcomes. Live carrier invoices, negotiated rates, real ATP feeds, package dimensions, and carrier-zone validation were not tested.

Need a quick lookup table instead of the narrative? Jump to [Quick Reference](#quick-reference) near the end.

---

## 1. Twelve Miles Away, $8.30 Lost: The Split-Shipment Surcharge Leak

### 1.1 The Proximity Illusion: How Getting Closer Doubled the Invoice

Customer **Sarah Jenkins** orders two **Focus Stick Packs** and one **Adaptogen Tincture** for Bethlehem, PA. The order-routing engine receives the full basket, but it evaluates each SKU as though the other items do not matter.

Following the proximity rule, Allentown (`LOC-PA-01`) is only 12 miles from Bethlehem and holds stick pack stock. Reno (`LOC-NV-02`) is 2,400 miles away, but it is the **sole facility that has the tincture** and also holds both stick packs. The per-line proximity rule therefore assigns the sticks to Allentown and the tincture to Reno. Every reservation succeeds, both labels print, and both cartons meet the modeled delivery promise, but the basket now requires two parcels.

Reno's tincture parcel is mandatory. The avoidance opportunity is that the two stick packs can be added to that same carton for only $0.80 of incremental pick labor. Instead, sending those sticks from Allentown adds a second corrugated box, warehouse handling, and a separate $5.40 carrier charge. The diagram compares the story's split allocation with the basket-first route.

```mermaid
flowchart LR
    B["Bethlehem Basket<br>2 × Stick Packs<br>1 × Tincture"]

    subgraph Inventory[Reservation-time inventory]
        PA["Allentown · LOC-PA-01<br>2 sticks · 0 tinctures"]
        NV["Reno · LOC-NV-02<br>2 sticks · 1 tincture"]
    end

    B --> PA
    B --> NV

    PA -. "Closest for sticks" .-> P1["Parcel 1 · Allentown<br>2 sticks · $9.10"]
    NV -. "Sole source for tincture" .-> P2["Parcel 2 · Reno · $13.80<br>1 tincture"]

    NV ==> P3["Consolidated Parcel · Reno<br>All 3 units · $14.60"]

    P1 --> SPLIT["Split invoice · $22.90"]
    P2 --> SPLIT
    P3 --> SAVE["One-box invoice · $14.60<br>Save $8.30 (36.2%)"]

    style P1 fill:#fff3cd,stroke:#ffc107,stroke-width:2px
    style P2 fill:#f8d7da,stroke:#dc3545,stroke-width:2px
    style P3 fill:#d4edda,stroke:#28a745,stroke-width:2px
    style SPLIT fill:#f8d7da,stroke:#dc3545,stroke-width:2px
    style SAVE fill:#d4edda,stroke:#28a745,stroke-width:2px
```

The closest-stocked rule creates two parcels because Allentown is selected for the sticks and Reno is mandatory for the tincture. Consolidating the sticks into the already-required Reno parcel removes a second carton, $5.40 in freight, and $2.90 in handling. This is **split-shipment surcharge leakage**: avoidable cost created through routing logic, despite a successful modeled delivery. Both plans preserve the same modeled delivery promise.

> [!CAUTION]
> **Modeled Scenario Boundary**: The basket, stock, rates, and zone buckets are declared inputs. The three units fit in one box, both plans meet the same delivery promise, and Reno’s modeled $10.50 freight applies to either plan. Section 10 documents what the offline suite checks.

The routing engine didn't fail because of an unhandled exception or an inventory outage. It failed because it was blind to contractual physics: in modern 3PL fee structures, injecting an extra corrugated carton into a distribution network costs far more than carrier mileage across state lines. To understand why proximity misled the algorithm, we must dissect the fee structures governing warehouse labor and freight.

---

## 2. Why Cardboard Beats Mileage: The 3PL Rate Card and Carrier Tariffs

*The first task is to distinguish where the money comes from: one part is warehouse and carton handling, and the other is carrier postage. This section calculates both, then combines them into landed fulfillment cost.*

The modeled routing decision has two kinds of cost:

1. **Warehouse handling**, charged by the 3PL for the parcel and its picked units.
2. **Carrier freight**, charged for moving each parcel from its fulfillment node to Bethlehem.

$$\text{Landed Fulfillment Cost}=\text{Warehouse Handling}+\text{Carrier Freight}$$

Those two costs are independent in this scenario. Consolidating units does not change the units themselves or the Reno freight assumption, but it does remove one parcel. The value of this section is to show exactly how much the removed parcel costs.

### 2.1 Reading the 3PL Handling Fee Structure

The 3PL billing model has three price components:

| Component | Declared Price | What It Represents |
|---|---:|---|
| Base order fulfillment | $2.50 | Warehouse order-processing charge for a parcel |
| Packaging and corrugate | $0.80 | Box and packaging material |
| Extra unit pick | $0.40 each | Labor for every unit after the first unit in the parcel |

The base and packaging charges occur once per parcel. Together, they make the **$3.30 first-pick cost** of one parcel:

$$\$2.50 + \$0.80 = \$3.30$$

After the first physical unit, each additional unit adds $0.40 in pick labor. This is why a one-unit parcel costs $3.30, a two-unit parcel costs $3.70, and a three-unit parcel costs $4.10:

| Parcel Contents | Calculation | Total Handling |
|---|---|---:|
| 1 unit | $3.30 base + 0 extra picks | **$3.30** |
| 2 units | $3.30 base + 1 × $0.40 extra pick | **$3.70** |
| 3 units | $3.30 base + 2 × $0.40 extra picks | **$4.10** |

These values are intentionally easy to check. The parcel number is what creates the $3.30 base cost; the unit count is what creates the extra $0.40 pick charges.

#### Apply the Fee Structure to the Bethlehem Basket

The closest-stocked plan has two parcels:

- **Allentown parcel:** 2 Focus Stick Packs
  - $3.30 for the first unit and parcel
  - $0.40 for the second unit
  - Handling: **$3.70**
- **Reno parcel:** 1 Adaptogen Tincture
  - $3.30 for the one-unit parcel
  - No extra unit charge
  - Handling: **$3.30**
- **Split total:** $3.70 + $3.30 = **$7.00 handling**

The consolidated plan has one parcel from Reno containing all three units:

- $3.30 for the parcel and first unit
- $0.40 for the second unit
- $0.40 for the third unit
- **Handling: $3.30 + $0.80 = $4.10**

The handling equation summarizes the same calculation:

$$\text{Handling}(P,U)=\$2.90P+\$0.40U$$

Here, `P` is the number of parcels and `U` is the number of physical units. The compact equation comes from treating the first-unit charge in $3.30 as a credit to the per-unit term:

$$\$3.30P+\$0.40(U-P)=\$2.90P+\$0.40U$$

For the split basket, `P = 2` and `U = 3`, so handling is **$7.00**. For the consolidated basket, `P = 1` and `U = 3`, so handling is **$4.10**. Because both plans pick the same three units, the $0.40 per-unit term cancels when the plans are compared. The difference is the parcel term:

$$\$7.00-\$4.10=\$2.90$$

In other words, under this fee structure, every extra parcel adds **$2.90 of handling**. These are declared fixture assumptions, not live 3PL charges.

### 2.2 Reading the Carrier Lane Table

The 3PL handling is one cost. Carrier freight is a second cost based on the origin, destination, and service level.

For the Bethlehem fixture, the modeled Ground Advantage lanes are:

| Fulfillment Lane | Modeled Zone | Ground Advantage Freight |
|---|---|---:|
| Allentown → Bethlehem | Zone 2 | $5.40 |
| Reno → Bethlehem | Zone 8 | $10.50 |

Priority Mail uses different modeled rates:

| Fulfillment Lane | Modeled Zone | Priority Mail Freight |
|---|---|---:|
| Allentown → Bethlehem | Zone 2 | $7.80 |
| Reno → Bethlehem | Zone 8 | $15.20 |

The important difference in this fixture is that the Allentown lane is local and the Reno lane is cross-country. In the Ground Advantage comparison:

- The Allentown local parcel costs $5.40.
- The Reno cross-country parcel costs $10.50.
- The split incurs both charges.
- The consolidated plan incurs only the Reno charge.

This fixture assumes that adding two stick packs to the Reno parcel does not change the $10.50 Reno freight. It also assumes that the package remains within the modeled service, weight, and dimensional limits. Section 10 identifies these as declared scenario boundaries rather than carrier-confirmed values.

### 2.3 Combining Handling and Freight into Landed Cost

The plan's landed fulfillment cost is:

$$\text{Landed Cost}=\text{3PL Handling}+\text{Carrier Freight}$$

#### Split Plan

The split plan dispatches two cartons:

| Split Parcel | Handling | Carrier Freight | Parcel Cost |
|---|---:|---:|---:|
| Allentown, 2 stick packs | $3.70 | $5.40 | $9.10 |
| Reno, 1 tincture | $3.30 | $10.50 | $13.80 |
| **Split Total** | **$7.00** | **$15.90** | **$22.90** |

#### Consolidated Plan

The consolidated plan dispatches one Reno carton with all three units:

| Consolidated Parcel | Handling | Carrier Freight | Parcel Cost |
|---|---:|---:|---:|
| Reno, 3 units | $4.10 | $10.50 | **$14.60** |

#### Why the Consolidated Plan Saves $8.30

The split plan and consolidated plan contain the same units and preserve the same modeled delivery promise. The difference is one extra parcel and therefore two kinds of avoided cost:

- Handling: $7.00 split minus $4.10 consolidated = **$2.90**
- Freight: $15.90 split minus $10.50 consolidated = **$5.40**
- Total landed-cost difference: $2.90 + $5.40 = **$8.30**

$$\$22.90-\$14.60=\mathbf{\$8.30}$$

The savings are not a claim that Reno's cross-country mile is free or that every warehouse has identical pricing. They apply only to the declared fixture: fixed handling terms, fixed lane rates, equal delivery promises, and a Reno package that can carry all three units without re-rating.

---

## 3. Anatomy of an $8.30 Leak: The Bethlehem Collision Trace

*A side-by-side trace of the same order under two routing policies, with a full cost ledger and the audit record each decision should leave.*

From Bethlehem, PA, Allentown is the nearer warehouse (modeled Zone 2). Reno is the farther warehouse (modeled Zone 8). Both policies see the same inventory and delivery promise. They ask different questions of that inventory.

### 3.1 Routing Decision Trace

Both routing policies start with the same facts: Sarah's basket has 3 units, Allentown holds 2 sticks and no tincture, and Reno holds 2 sticks and the only available tincture.

```mermaid
flowchart TD
    START["Bethlehem basket<br>2 sticks + 1 tincture"] --> SPLIT{"Closest-stocked policy"}
    START --> CONSOL{"Whole-basket policy"}

    SPLIT --> STICKS["Send sticks from closer Allentown"]
    STICKS --> TINCTURE["Send tincture from sole-source Reno"]
    TINCTURE --> TWO["Result: 2 parcels<br>Allentown $9.10 + Reno $13.80<br>Total: $22.90"]

    CONSOL --> BASKET["Can one node reserve all 3 units?"]
    BASKET --> RENO["Reno qualifies<br>2 sticks + 1 tincture"]
    RENO --> PROMISE["Verify one-box size and delivery promise"]
    PROMISE --> ONE["Result: 1 parcel from Reno<br>Total: $14.60"]

    TWO --> WHY["One extra carton adds handling and local freight"]
    ONE --> SAVE["Avoid $8.30 in modeled landed cost"]

    style TWO fill:#f8d7da,stroke:#dc3545,stroke-width:2px
    style ONE fill:#d4edda,stroke:#28a745,stroke-width:2px
    style SAVE fill:#d4edda,stroke:#28a745,stroke-width:2px
```

The difference is not in inventory. Reno is mandatory in both paths because Allentown has no tincture. The difference is the question the engine asks:

- **Closest-stocked policy:** “Where is the nearest location for each SKU?” This sends the sticks to Allentown and the tincture to Reno.
- **Whole-basket policy:** “Can one location fulfill the complete basket at the required promise?” Reno qualifies, so both stick packs remain with the tincture in one carton.

The trace therefore ends in two materially different operational outcomes despite identical stock. The per-line policy buys a second parcel, while the whole-basket policy pays for only the already-required Reno parcel.

### 3.2 The Decision as an Auditable Record

To guarantee financial traceability, every routing decision must emit an auditable JSON event logging both the chosen routing vector and the counterfactual alternative rejected by the engine:

```json
{
  "order_id": "ORD-2026-8812",
  "order_basket": [
    {"sku": "SYN-FSTK-MY", "qty": 2},
    {"sku": "SYN-TNCT-AM", "qty": 1}
  ],
  "destination": {
    "city": "Bethlehem",
    "state": "PA",
    "postal_code": "18018",
    "modeled_zone_from_allentown": 2,
    "modeled_zone_from_reno": 8
  },
  "currency": "USD",
  "routing_trace": {
    "consolidation_candidates": ["LOC-NV-02"],
    "delivery_promise_met": true,
    "one_box_cost": {"amount": "14.60", "cents": 1460},
    "split_cost": {"amount": "22.90", "cents": 2290},
    "split_fallback_triggered": false
  },
  "decision": {
    "action": "ROUTE_ALL_TO_LOC-NV-02",
    "total_parcels": 1,
    "modeled_landed_cost": {"amount": "14.60", "cents": 1460}
  },
  "rejected_counterfactual": {
    "policy": "closest_stocked_node_per_line",
    "stick_pack_node": "LOC-PA-01",
    "tincture_node": "LOC-NV-02",
    "total_parcels": 2,
    "modeled_landed_cost": {"amount": "22.90", "cents": 2290},
    "modeled_savings": {"amount": "8.30", "cents": 830}
  }
}
```

Logging the alternative gives operations and finance a ledger they can audit. They can see why Allentown was a valid choice for the sticks and how much consolidating avoided under the recorded assumptions.

Saving $8.30 on a single basket in Bethlehem proves the concept for Zone 2 versus Zone 8 Ground Advantage. The next section tests whether that answer changes when Reno requires faster or more expensive postage.

---

## 4. When Does Consolidation Stop Winning?

*This section asks how expensive the Reno lane or service level has to become before a split shipment is cheaper.*

### 4.1 Read These Terms First

**Declared model:** a set of example assumptions used for the calculation. It is not a live carrier quote or a production bill. Here, it assumes the fixed 3PL handling, the listed freight rates, and the one-box package size.

**Bound:** a limit on the result under those assumptions. It tells us how far a cost can change before the cheaper routing plan changes. A bound is not a guarantee about every real shipment.

**Equal delivery promise:** both plans must arrive by the same promised date. The comparison does not choose the cheaper route if it would arrive later or miss the customer's delivery window.

**Priority Mail:** in this model, a faster and more expensive postal service than Ground Advantage. The fixture assigns Reno `Zone 8` Priority postage of $15.20, compared with $10.50 for Ground.

The central question is simple: does the cost of a second parcel outweigh the extra postage and handling of sending the whole basket farther from Reno?

### 4.2 Start with the Base Comparison

For the baseline Bethlehem order:

| Plan | Reno Freight | Allentown Freight | Handling | Landed Cost |
|---|---:|---:|---:|---:|
| **Split: 2 parcels** | $10.50 | $5.40 | $7.00 | **$22.90** |
| **Consolidated: 1 Reno parcel** | $10.50 | $0.00 | $4.10 | **$14.60** |

The split keeps the Reno lane, then adds an Allentown parcel. That extra parcel costs:

- $2.90 in added 3PL handling
- $5.40 in Allentown carrier freight
- **$8.30 total**

The consolidated plan wins in this base case because the extra $5.40 Allentown box and $2.90 handling charge cost more than keeping both stick packs in Reno.

### 4.3 Stress Test 1: Both Plans Use Priority from Reno

This scenario gives neither plan a lane advantage. Suppose the delivery promise requires Reno to use Priority Mail, regardless of whether Reno carries the tincture or the full basket:

| Plan | Carrier Postage | 3PL Handling | Landed Cost |
|---|---:|---:|---:|
| **Split**: Allentown Ground + Reno Priority | $5.40 + $15.20 = $20.60 | $7.00 | **$27.60** |
| **Consolidated**: Reno Priority | $15.20 | $4.10 | **$19.30** |

Consolidation still avoids one parcel, so it saves:

$$\$27.60-\$19.30=\mathbf{\$8.30}$$

This is the same $8.30 advantage: Priority postage is paid by both plans, while the split alone pays for Allentown's parcel and duplicate handling.

### 4.4 Stress Test 2: Only the Consolidated Reno Parcel Uses Priority

This is deliberately the harder case for consolidation. The split can keep the Reno tincture parcel on Ground, while the consolidated Reno carton must use Priority to meet the same delivery promise:

| Plan | Carrier Postage | 3PL Handling | Landed Cost |
|---|---:|---:|---:|
| **Split**: Allentown Ground + Reno Ground | $5.40 + $10.50 = $15.90 | $7.00 | **$22.90** |
| **Consolidated**: Reno Priority | $15.20 | $4.10 | **$19.30** |

The consolidated plan pays a $4.70 Reno service penalty:

$$\$15.20-\$10.50=\mathbf{\$4.70}$$

It still saves $3.60:

$$\$22.90-\$19.30=\mathbf{\$3.60}$$

The result comes from subtracting the Priority penalty from the $8.30 split disadvantage:

$$\$8.30-\$4.70=\mathbf{\$3.60}$$

### 4.5 The Reno Postage Break-even

**Break-even** means the Reno postage price at which both plans cost the same. The split costs $22.90, while a one-box Reno plan always uses $4.10 in handling. Its break-even postage ceiling is:

$$\$22.90-\$4.10=\mathbf{\$18.80}$$

- At Reno postage below $18.80, one Reno box is cheaper.
- At Reno postage above $18.80, the split can become cheaper.
- At exactly $18.80, both plans tie before other cost differences are considered.

This ceiling is conditional. A heavier package, dimensional-weight charge, special handling, or missed delivery promise can change the real answer.

### 4.6 What if Allentown Stocks the Tincture Too?

If replenishment moves the tincture to Allentown, the whole basket can ship from Zone 2:

$$\$5.40\text{ Zone 2 freight}+\$4.10\text{ handling}=\mathbf{\$9.50}$$

That lowers the modeled fulfillment cost from $22.90 to $9.50, a saving of **$13.40**.

---

## 5. Three Questions That Expose a Leaking Network: The Split-Shipment Audit Protocol

*Three sequential questions that separate avoidable splits from justified ones, and how to price the leak on real orders.*

Fulfillment engineering teams do not need complex algorithms to identify whether their logistics network is bleeding margin. Auditing any order cohort requires asking three sequential questions:

```mermaid
flowchart TD
    Q1{"**Question 1**<br>Did the order ship in > 1 parcel?"}
    Q1 -- No: Single Box --> OK["No split surcharge to audit"]
    Q1 -- Yes: Split Parcels --> Q2{"**Question 2**<br>Could any single node have<br>fulfilled 100% of items at assignment?"}
    Q2 -- "Yes: Reprice the basket" --> Q3{"**Question 3**<br>Could one box cost less and<br>meet the delivery promise?"}
    Q2 -- "No: Check fallback" --> MIN["Check split cost and record why one box was infeasible"]
    Q3 -- "Yes" --> LEAK["**AVOIDABLE SPLIT**<br>Split cost minus feasible one-box cost"]
    Q3 -- "No" --> KEEP["Record the rate or service reason for the split"]
```

### 5.1 Did the order ship in more than one box?
Calculate the macro **Parcel-to-Order Ratio**:

$$\text{Parcel Ratio} = \frac{\text{Total Dispatched Parcels}}{\text{Total Customer Orders}}$$

In the separate 500-order model, the ratio is **1.314** for Model Alpha (657 parcels) and **1.082** for Model Beta (541 parcels). The fixture counts each split as two parcels, so subtracting 1 from the ratio gives split rates of 31.4% and 8.2%. With stable basket sizes, a rising ratio is a reason to check for avoidable splits.

### 5.2 Could one node have fulfilled it all?
For each split order, audit the unreserved ATP (available-to-promise inventory) at each node at the exact moment of order assignment. Record three discrete facts:
1. The routing decision timestamp.
2. The ATP snapshot timestamp for each regional facility.
3. The unreserved quantity per SKU at each facility.

This telemetry uncovers two distinct failure modes:
- **Missed Consolidation Candidate**: One node held the entire basket at assignment. Check its one-box rate and delivery promise before classifying the split as avoidable.
- **Data Freshness Failure**: The ATP snapshot exceeded the declared staleness threshold, or stock was claimed in an un-isolated race condition. The candidate set itself was stale or incomplete.

### 5.3 What would one parcel have cost?
Reprice the best eligible one-box plan for the same delivery promise. Subtract it from the split cost:

$$\text{Avoidable split cost} = \text{Modeled split cost} - \text{Modeled one-box cost}$$

$$\text{Bethlehem basket: } \$22.90 - \$14.60 = \mathbf{\$8.30}$$

In the Bethlehem fixture, Reno had the inventory and the one-box cost came in $8.30 lower. Applied to actual orders, the same audit uses reservation-time stock, rated parcel costs, and the original delivery promise to estimate recoverable spend.

The three-question audit protocol identifies orders where a single box was feasible but missed by software heuristics. But what happens when physical reality intervenes—when inventory is genuinely depleted, and no single warehouse holds the full basket?

---

## 6. Fault-Tolerant Degraded Modes: Managing Unavoidable Split Exceptions

*Architectural controls when no single facility can fulfill the entire basket: least-cost parcel fallbacks, customer state synchronization, and automated replenishment economics.*

When inventory stockouts or packaging constraints make single-carton consolidation physically impossible, the routing engine must transition into a controlled degraded mode. In the Bethlehem scenario, if Reno's tincture inventory had been depleted, an unconstrained split becomes the only immediate fulfillment path.

### 6.1 Mitigation Architectures for Partitioned Inventory

| Mitigation Architecture | Primary Trigger Criteria | Cost & Customer Trade-Off | Operational Execution |
|---|---|---|---|
| **Controlled Split** | A single box fails stock, dimensional, or delivery SLA check | Incurs $2.90 handling penalty plus dual freight; preserves fulfillment velocity | Price all feasible parcel combinations; select lowest-cost multi-node vector |
| **Authorized Short-Hold Backorder** | Inbound replenishment container actively receiving at primary hub | Defers dispatch 24–48 hours; avoids second parcel expense ($8.30 savings) | Holds wave allocation; issues customer opt-in notification for consolidated delivery |
| **Automated Cross-Dock Transfer** | Chronic split SKU pairing identified in rolling 7-day velocity telemetry | Absorbs bulk freight to eliminate recurring parcel penalties on companion SKUs | Triggers inter-facility pallet transfer from Reno to Allentown |

### 6.2 Graceful Degradation & Customer State Synchronization
When an order must split across multiple facilities, the customer-facing interface and tracking systems must maintain state parity to prevent support ticket escalation:
1. **Upfront Delivery Window Disclosure**: The storefront checkout and confirmation webhook must explicitly disclose multi-parcel dispatch, presenting independent delivery windows for each shipment.
2. **Authorized Backorder Selection**: Where a 24–48 hour inbound receiving hold enables single-node consolidation, present the customer with an opt-in "Ship Together" choice as the default alternative to split packaging.
3. **Unified Parent Order Tracking**: The customer portal must link all outbound tracking identifiers to the single parent order record, preventing customers from assuming an item was omitted.

### 6.3 Automated Replenishment & Cross-Dock Economics
Unavoidable splits indicate upstream inventory placement imbalances. The routing coordinator feeds split telemetry directly into replenishment workflows:
1. **Affinity Pairing Telemetry**: Track co-ordered SKU clusters. When two SKUs repeatedly force multi-node splits, log the frequency and calculate cumulative split penalties.
2. **Transfer Justification Hurdle**: Authorize inter-facility cross-dock transfers only when aggregate bulk freight is less than the cumulative split surcharge:
   $$\text{Transfer Justified if: } \text{Bulk Freight} < \sum (\text{Split Landed Cost} - \text{Consolidated Landed Cost})$$
3. **Post-Replenishment Verification**: Following receipt of a transfer, verify that subsequent checkout cohorts achieve Tier 1 single-box consolidation.

Mitigating unavoidable splits through backorders and replenishment handles physical inventory scarcity. But in automated fulfillment networks, the vast majority of split shipments are not caused by warehouse stockouts—they are caused by systemic flaws in software architecture.

---

## 7. Four Ways Routing Leaks Margin: Root-Cause Failure Mode Matrix

*Four root causes of split-shipment leakage, which are preventable at routing time, and which one is decisive.*

A comprehensive systems analysis of multi-node order routing identified four primary systemic vulnerability modes:

| # | Root-Cause Failure Mode | Architectural Mechanism | Preventable at Routing Time? | Remediation Control |
|---|---|---|:---:|---|
| **1** | **Independent Per-Line Evaluation** | Routing heuristics optimize individual SKU distance rather than aggregate basket parcel count | **Yes** | **Consolidation Gate**: Enforce Tier 1 whole-basket availability check before proximity ranking |
| **2** | **Omission of Warehouse Handling in Cost Logic** | Routing algorithms optimize purely for carrier postage, ignoring 3PL pick/pack/box fee structures | **Yes** | **Landed Cost Routing**: Incorporate $\$2.90P + \$0.40U$ into real-time decision functions |
| **3** | **Unbalanced Catalog Placement** | High-velocity companion SKUs segregated into disparate regional nodes during replenishment | **Partly** | **Affinity-Based Staging**: Warehouse replenishment bundling paired SKUs in identical facilities |
| **4** | **Stale Distributed ATP Data** | Inventory caches desynchronize during flash sales, causing phantom stock splits at wave creation | **Yes** | **Transactional Locking**: Validate unreserved real-time stock balances immediately prior to assignment |

The decisive flaw is **Failure Mode #1**. The other three amplify the damage, but #1 is a pure design choice. Prevention requires evaluating whole-basket consolidation *before* geographic proximity.

While an $8.30 leakage on Sarah Jenkins's basket in Bethlehem illustrates the mechanics of Failure Mode #1, enterprise executives evaluate architectural risk in aggregate P&L exposure. To understand why proximity routing is an existential margin threat, we scale the model across a verified 500-order cohort.

---

## 8. From $997 to a Modeled $728K: The 500-Order Paired-Cohort Simulation

*A paired comparison of a high-split and a low-split model across 500 orders, then projected to larger volumes as planning estimates, not audited figures.*

The Bethlehem order explains how a split happens. This separate 500-order simulation shows how parcel counts and freight inputs affect fulfillment spend at scale. The two models use the same 1,190 units and take their split counts and freight totals as inputs.

### 8.1 Cohort Baseline Parameters

- **Cohort Size**: 500 multi-item customer checkouts.
- **Basket Complexity**:
  - 2-unit orders: 62% (310 orders $\times$ 2 units = 620 units)
  - 3-unit orders: 38% (190 orders $\times$ 3 units = 570 units)
  - **Total Units Picked**: **1,190 units** (identically matched between test models).

### 8.2 Benchmark Results: Model Alpha vs. Model Beta

```text
COHORT PARCEL & HANDLING ARITHMETIC:
  Model Alpha Parcels: 500 orders + 157 split orders = 657 parcels
  Model Beta Parcels:  500 orders +  41 split orders = 541 parcels
  Eliminated Parcels:  657 - 541 = 116 parcels (73.89% relative split reduction)

  Handling, Alpha: $2.90 × 657 + $0.40 × 1,190 = $1,905.30 + $476.00 = $2,381.30
  Handling, Beta:  $2.90 × 541 + $0.40 × 1,190 = $1,568.90 + $476.00 = $2,044.90
  Handling Saving: 116 parcels × $2.90 = $336.40

  Freight, Alpha:  $5,190.20
  Freight, Beta:   $4,529.20
  Freight Saving:  $5,190.20 - $4,529.20 = $661.00

  Total Fulfillment Saving: $336.40 handling + $661.00 freight = $997.40
  Per-Order Saving:         $997.40 / 500 = $1.9948 per order
  Relative Split Reduction: 116 / 157 = 73.89%
  Absolute Split Reduction: 31.4% - 8.2% = 23.2 percentage points
```

| Performance Metric | Model Alpha (Higher Split Rate) | Model Beta (Lower Split Rate) | Modeled Change |
|---|---:|---:|---:|
| **Split Orders** | 157 (31.4%) | 41 (8.2%) | **-116 orders (-73.89% / -23.2 pp)** |
| **Total Dispatched Parcels** | 657 parcels | 541 parcels | **-116 parcels (-17.7%)** |
| **Parcel-to-Order Ratio** | 1.314 | 1.082 | -0.232 |
| **Total Units Picked** | 1,190 units | 1,190 units | Balanced Baskets |
| **3PL Handling Fee Expense** | $2,381.30 | $2,044.90 | **-$336.40 (-14.1%)** |
| **Carrier Freight Expense** | $5,190.20 | $4,529.20 | **-$661.00 (-12.7%)** |
| **Total Landed Fulfillment** | **$7,571.50** | **$6,574.10** | **-$997.40 (-13.2%)** |
| **Fulfillment Cost Per Order** | **$15.1430** | **$13.1482** | **-$1.9948 per order** |

Under the declared inputs, 116 fewer splits and $661.00 less freight produce **$997.40 in modeled savings** across the 500 orders.

### 8.3 Planning Scale Sensitivity Projections

Model Beta costs **$997.40 less than Model Alpha** across the same 500 orders, a difference of **$1.9948 per order**. The table projects that difference at several order volumes, assuming the same savings per order.

| Operational Planning Scale | Monthly Checkouts | Annual Dispatched Orders | Arithmetic Calculation | Modeled Annualized Savings |
|---|---:|---:|---|---:|
| **Modeled Benchmark Cohort** | — | 500 | $\$1.9948 \times 500$ | **$997.40** |
| **Mid-Market Brand (1.7k/mo)** | 1,700 | 20,400 | $\$1.9948 \times 1,700 \times 12$ | **$40,693.92 / year** |
| **Growth Stage (5k/mo)** | 5,000 | 60,000 | $\$1.9948 \times 5,000 \times 12$ | **$119,688.00 / year** |
| **High-Volume Scale (15k/mo)** | 15,000 | 180,000 | $\$1.9948 \times 15,000 \times 12$ | **$359,064.00 / year** |
| **Enterprise Fleet (1k/day)** | ≈30,417 average monthly checkouts | 365,000 | $\$1.9948 \times 365,000$ | **$728,102.00 / year** |

*Note: Projections represent conditional sensitivity calculations based on the declared cohort numerator. They illustrate systemic financial exposure rather than audited historical accounting ledgers.*

At 365,000 orders per year, that difference would translate to **$728,102 in annual fulfillment savings**.

---

## 9. Check, Price, Protect, Explain: Four Principles for Multi-Node Fulfillment Governance

*Four rules for multi-node fulfillment, drawn from the routing and cost model shown earlier.*

1. **Check the whole basket first.** Never allow an independent line item to select a regional facility before verifying whether another eligible facility can ship 100% of the customer's cart in a single carton.
2. **Price every parcel.** Evaluate landed fulfillment cost dynamically across both carrier freight and 3PL handling. Never assume geographic proximity saves money without accounting for the irreducible $\$2.90$ fixed handling toll of a second carton.
3. **Protect the delivery promise.** Compare eligible candidates strictly within the committed customer delivery window. Proximity is a tie-breaker among plans with identical landed cost, not a primary sorting filter.
4. **Explain every split.** Never permit a split shipment to dispatch without emitting an auditable telemetry record documenting why consolidation was infeasible. Use recurring SKU-pair split patterns to drive data-backed replenishment.

In Shopify Plus, a comparable implementation starts with **Minimize split fulfillments** ahead of **Ship from closest location**, then adds external landed-cost and ATP checks before reserving the winning node.

---

## 10. 15 Checks, 0 Failures, 1 Honest Skip: Evidence Scope and Verification Status

*Which results were verified by the offline freight suite, which inputs are declared scenario assumptions, and what the checks do not establish.*

To preserve complete engineering credibility, this case study strictly distinguishes between what has been verified through offline, reproducible test suites and what represents modeled scenarios or architectural specifications.

All offline verification tests are fully reproducible via the repository test suite summarized in [Freight Scenario Evidence](../evidence/freight/summary.md), and the overarching test harness is documented in the [Reproducible Evidence Suite](../evidence/README.md).

### 10.1 Evidence Scope & Verification Status Matrix

| Deliverable / Artifact | Location | Evidentiary Status | Verification Source |
|---|---|---|---|
| **Network Topology & Inventory Profiles** | Section 1.1 | Declared Scenario Model | Defined network model (`LOC-PA-01`, `LOC-NV-02`) |
| **Bethlehem Basket Autopsy ($22.90 vs $14.60)** | Section 3 | **Verified in Test Suite** | The nearest-stocked rule sends the sticks from Allentown for $9.10 and the tincture from Reno for $13.80. Reno can ship all three units for $14.60. [Freight Scenario Evidence](../evidence/freight/summary.md) |
| **Bethlehem Priority Mail Comparisons** | Section 4 | Modeled Scenario | Section 2.2 scenario rates and Section 2.3 landed-cost calculations |
| **Ground Advantage Cost Comparison** | Section 4 | **Verified in Test Suite** | [Freight Scenario Evidence](../evidence/freight/summary.md) |
| **500-Order Cohort Simulation ($997.40)** | Section 8 | **Verified in Test Suite** | [Freight Scenario Evidence](../evidence/freight/summary.md) |
| **Carrier Scenario Rates** | Section 2.2 | Declared Model Inputs | Fixed rate and zone assumptions. Carrier rate and ZIP-zone verification skipped. |

### 10.2 Executed Freight Checks

Run `node evidence/freight/calculate_freight.js` from the repository root. The freight suite passed **15 checks**, with **0 failures** and **1 skip** for independent rate and ZIP-zone verification. [Executable freight checks](../evidence/freight/calculate_freight.js) · [Full results and run metadata](../evidence/freight/summary.md)

| Check | What it verifies |
|---|---|
| Nearest stocked node per line | Allentown gets the sticks and Reno gets the tincture. Reversing the distance ranking sends both lines from Reno. |
| Whole-basket stock | Only Reno can reserve all three units in the Bethlehem fixture. Allocating the tincture to Allentown is rejected. |
| Parcel arithmetic | The split costs $22.90. A single Reno box costs $14.60, leaving $8.30 in modeled savings. |
| Consolidation cost comparison | The fixed Bethlehem scenario compares $22.90 split versus $14.60 consolidated Ground Advantage costs. |
| Paired cohort | Both models ship 1,190 units. The supplied split and freight inputs yield a $997.40 difference over 500 orders. |

### 10.3 Boundary Statement

The offline suite verifies allocation and arithmetic under the declared Bethlehem inputs: Allentown has the sticks, Reno has the only tincture and can fill the full basket, and both plans meet the modeled delivery promise. Reno freight remains $10.50 in both plans. Actual package dimensions, weight, carrier rates, discounts, and delivery promises may change the result.

No live carrier invoices, negotiated commercial discounts, physical mis-shipments, or carrier claims are inferred from these calculations.

---

## Quick Reference

Compact lookup tables for the Bethlehem basket and the routing decision.

### Routing Plan Cheat Sheet

| Plan | Stock Result | Parcel Count | 3PL Handling | Carrier Freight | Landed Cost |
|---|---|---:|---:|---:|---:|
| **Closest-stocked split** | Allentown: sticks; Reno: tincture | 2 | $7.00 | $15.90 | **$22.90** |
| **Consolidated Reno basket** | Reno: all three units | 1 | $4.10 | $10.50 | **$14.60** |
| **Modeled savings** | No units duplicated or omitted | 1 fewer parcel | $2.90 less | $5.40 less | **$8.30 / 36.2%** |

### Routing Decision Cheat Sheet

| Routing Condition | Required Action | Audit Output |
|---|---|---|
| **One node can fulfill 100% and meet the promise** | Price the whole-basket plan; compare it with the best feasible split | Selected node, stock snapshot, parcel count, landed cost |
| **Multiple nodes can fulfill 100%** | Compare landed cost; use proximity only as a tie-breaker | Eligible nodes and cost ranking |
| **No node can fulfill 100%** | Evaluate the least-cost justified split or authorized backorder | Feasible parcel vectors and fallback reason |
| **ATP is stale or allocation races** | Re-query unreserved balances before reservation | ATP timestamps and lock result |

### Handling Formula

$$\text{Handling}(P,U)=\$2.90P+\$0.40U$$

Where $P$ is dispatched parcel count and $U$ is physical units picked. The second carton adds $2.90 in handling under the declared fee structure, independent of the distance it travels.

---

*Compiled: 2026-11-10 | Synapse Botanicals Systems Architecture | Logistics & Order Routing Engineering*
