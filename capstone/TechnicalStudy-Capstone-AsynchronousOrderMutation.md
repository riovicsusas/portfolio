# Asynchronous Order Mutation: Staged Failure and Recovery

**How two timed-out webhook requests turned a $98.00 flagship sale into a cross-country mis-shipment, an SOP-directed bundle write-off, and a modeled -$43.84 contribution.**

*Synapse Botanicals Systems Architecture | Riovic Matthew | Technical Study — Capstone*

---

For the recruiter-focused overview, read the [Recruiter Brief](../dossier-viewer/?file=capstone/scan-first-capstone.md).



---

## 1. What Happened?

*Reconstructs how a customer's address correction became a parcel traveling to the old destination.*

### 1.1 Incident Summary

At 13:15:10 EST on November 7, 2026, **Elena Vance** bought a $98.00 botanical starter bundle. Shopify Pay filled in her Philadelphia address, which she noticed at 13:30 — ten seconds before the 15-minute edit window closed. She contacted support at 13:32:15, after the order entered Reno's queue but before picking began; a confirmed warehouse hold could still protect the change.

At 13:35:08, the agent changed the address in Shopify to San Francisco and reassured Elena. The warehouse hold request, sent at 13:35:12, timed out three seconds later. A retry at 13:40:15 also timed out, but no alert or reconciliation stopped Wave Plan #8812 from releasing at 13:42 with the Philadelphia address. The label printed six minutes later, and Elena discovered the mis-shipment at the Philadelphia hub 44 hours after the trailer left Reno.

### 1.2 Incident Timeline

*All event timestamps follow the incident scenario in EST (UTC−05:00). Order placement is T+0.*

| Timestamp | Elapsed | Actor / System | Real-World Operational Event | State / Result |
| :--- | :---: | :--- | :--- | :---: |
| **13:15:10** | T+0m | Customer / Shopify | Elena places Order #35070 with standard ground shipping. Shopify Pay fills in her saved Philadelphia address. Shopify captures $98.00, and the 15-minute edit window opens. | 200 OK |
| **13:30:00** | T+14m50s | Customer | Elena reviews order confirmation email and notices the Philadelphia destination | — |
| **13:30:10** | T+15m00s | Middleware / WMS | The 15-minute edit window closes. Synapse sends the order to Reno, where it waits unassigned for Wave Plan #8812. | `OPEN / UNALLOCATED` |
| **13:32:15** | T+17m05s | Customer / Gorgias | Elena initiates live chat; support ticket #T-10842 opened: address change requested to SF | Ticket Created |
| **13:33:30** | T+18m20s | Gorgias Agent | Agent accepts ticket, locates Order #35070, and confirms San Francisco destination with Elena | Agent Engaged |
| **13:35:08** | T+19m58s | Shopify Admin | Agent mutates shipping address directly in Admin UI *(see Note below)* | Address Updated |
| **13:35:10** | T+20m00s | Gorgias Agent | Agent observes green success banner, reassures Elena (*"All set! Updated to San Francisco."*), and marks ticket `Solved` | Ticket Solved (False Reassurance) |
| **13:35:10** | T+20m00s | Middleware Bus | `orders/updated` webhook fires downstream integration | Execution Started |
| **13:35:11** | T+20m01s | Shopify Core | Action 1: Flow applies internal tag `flow-hold:customer-edit` | 200 OK |
| **13:35:12** | T+20m02s | WMS Adapter | **Action 2: Adapter attempts Step 1 of sequential script: POST /1.0/webhook/order/hold** | Request Dispatched |
| **13:35:15** | T+20m05s | Cloudflare Gateway | **Hold request times out (3.0s). Sequential script aborts before sending Step 2 (Address Update). Buffer remaining: 6m45s** | **504 Gateway Timeout** |
| **13:40:15** | T+25m05s | Retry Transport | **Retry Attempt 2 dispatches; times out. Buffer remaining: 1m45s** | **504 Gateway Timeout** |
| **13:42:00** | T+26m50s | ShipBob WMS | **Wave Plan #8812 auto-releases: Order allocated to batch pick with original Philadelphia address** | **AUTOMATED CUTOFF CROSSED; PONR NOT YET CROSSED** |
| **13:45:00** | T+29m50s | Warehouse Floor | Floor technician picks Starter Bundle into Tote #44 | **HARD PONR CROSSED (Picked)** |
| **13:48:00** | T+32m50s | Pack Bench | Barcode scanned; thermal label prints: **Philadelphia, PA** | `PACKED` |
| **13:48:45** | T+33m35s | Outbound Sorter / WMS | Carton placed onto Gaylord sort lane; status advances to `READY_FOR_DISPATCH` | Staged for Carrier |
| **13:50:15** | T+35m05s | Retry Transport | **Retry Attempt 3 arrives at WMS adapter after physical pick; rejected. Error logged to stdout without alerting operations.** | **422 PONR_EXCEEDED (Silent)** |
| **13:50:16** | T+35m06s | Architecture | **"Zombie Order" state established: Digital and physical states permanently diverged** | **DIVERGED** |
| **17:30:00** | T+4h14m50s | UPS Line-Haul | UPS Line-Haul Trailer #NV-402 departs Reno DC — physical warehouse dock retrieval no longer possible; parcel in transit | Departed |
| **November 9, 13:30** | T+48h14m50s (44h post-departure) | Customer / Operations | Elena checks tracking: *"In Transit: Arrived at UPS Facility — Philadelphia, PA"*; contacts support. Intercept window opens. | Incident Discovered |

> [!NOTE]
> **Frontline process flaw.** At 13:35:08, the agent saved the San Francisco address directly in Shopify Admin while the Reno warehouse queue was still active — before the warehouse hold was confirmed. The proposed five-step mutation protocol is detailed in Section 6.1.

### 1.3 Storefront-Warehouse Divergence

The systems stopped agreeing when Shopify saved Elena's San Francisco destination while Reno still held the Philadelphia address. The hold request followed four seconds later, but its timeout gave the caller no confirmation that the warehouse had frozen the shipment.

| Time (EST) | Shopify / integration record | Reno WMS / parcel state |
| :--- | :--- | :--- |
| **13:35:08** | Shopify saves the San Francisco address. | Reno still has the Philadelphia destination. |
| **13:35:12-13:35:15** | Hold request is dispatched, then returns `504 Gateway Timeout`. | No hold is confirmed; the outcome remains unknown to the caller. |
| **13:42:00** | No downstream reconciliation or alert has stopped the workflow. | Wave Plan #8812 releases the order with the Philadelphia destination. |
| **13:48:00** | Shopify still records San Francisco. | The label prints for Philadelphia. |
| **13:50:15** | The late retry is rejected as `422 PONR_EXCEEDED`; no alert reaches the operator. | Physical picking has already crossed the mutation boundary. |

This summary shows the mismatch. Section 2 examines the records that establish each side of it.

---

## 2. How Did It Happen?

*Compares the customer-facing record, the warehouse record, and network responses to establish how the parcel kept its original destination.*

The system did not detect the mismatch. Elena found it **44 hours after the trailer left Reno**, when tracking showed the parcel at the Philadelphia sorting facility. That scan left an intercept window open. The checks below compare what each system recorded and what its responses meant.

### 2.1 Did Shopify Record the Edit?

Forensic diagnosis requires comparing what the support agent saw against what downstream infrastructure recorded. The divergence was invisible in the store UI because Shopify Admin and the integration middleware maintain separate logs:

**Record A: What Frontline Support Saw (Shopify Order Timeline, `Admin → Orders → #35070`):**

| Time (EST) | Event Displayed in Shopify Admin UI | Operational Takeaway for Agent |
|---|---|---|
| **13:15:10** | Order #35070 placed; payment captured ($98.00). Shipping address: Philadelphia, PA. | Order active. The standard 15-minute edit window opened at checkout. |
| **13:35:08** | Shipping address updated to 820 Market St, Suite 400, San Francisco, CA. | Green success badge displayed: *"Shipping address updated."* |

At 13:35:10, having seen Shopify report clean success, the agent responded in Gorgias: *"All set, Elena! Your order has been updated to Market St, San Francisco"*, and closed ticket #T-10842 as `Solved`.

**Record B: What TechOps Later Reconstructed (Middleware Adapter & Edge Gateway Ingress Logs):**

| Time (EST) | Downstream Integration & Network Event | System State & Result |
|---|---|---|
| **13:35:10** | `orders/updated` webhook delivered to integration middleware bus. | Ingestion 200 OK; execution started. |
| **13:35:12** | Adapter initiates Step 1 of chained script: `POST /1.0/webhook/order/hold` to Reno WMS. | Hold request dispatched to Cloudflare proxy. |
| **13:35:15** | Cloudflare Edge Gateway terminates upstream connection after 3000ms. | **HTTP 504 Gateway Timeout.** Chained script aborts; Step 2 (address update) never sent. |

**Diagnostic Finding:** Shopify committed the address before the warehouse hold was even dispatched. Because Shopify Admin never surfaces downstream integration timeouts, the agent received false positive confirmation. The customer was reassured, the ticket was closed, and the integration failed silently in background infrastructure.

### 2.2 Did the Warehouse Confirm the Hold?

**Diagnostic Finding:** The warehouse hold never landed on the application layer. Forensic inspection of ShipBob WMS ingress gateway access logs and internal audit tables confirmed that neither the initial hold request nor the 13:40:15 retry ever generated an entry in ShipBob's `order_holds` table. Both requests terminated at the Cloudflare edge proxy due to a 3000ms upstream gateway timeout. Consequently, WMS allocation records confirmed the order transitioned directly from `UNALLOCATED` to `ALLOCATED` during the 13:42:00 wave release with `hold_state: null`.

When Attempt 3 arrived post-wave at 13:50:15, the warehouse rejected it with `422 PONR_EXCEEDED`. Crucially, because the legacy adapter implemented a naive sequential pipeline (`Hold` → `Update Address` → `Release`), the timeout on Step 1 aborted the chained script immediately—ensuring the San Francisco address mutation payload was never even dispatched to the warehouse.

### 2.3 Where Was the Parcel Actually Going?

**Shopify Admin GraphQL Fulfillment Order Query:**

```graphql
query inspectFulfillmentOrderState {
  order(id: "gid://shopify/Order/5920194812") {
    name
    displayFulfillmentStatus
    fulfillmentOrders(first: 5) {
      edges {
        node {
          id
          status
          assignedLocation { name }
          destination { address1 city province zip }
          fulfillments(first: 5) {
            edges {
              node {
                trackingInfo { number url }
              }
            }
          }
        }
      }
    }
  }
}
```

**Worked example — destination excerpts for Order #35070**

Before the agent saved Elena’s correction, the query would show the Philadelphia address from checkout.

```json
{
  "destination": {
    "address1": "1420 Chestnut St",
    "city": "Philadelphia",
    "province": "PA",
    "zip": "19102"
  }
}
```

When Ops checked the same fulfillment order during triage, Shopify showed the corrected destination.

```json
{
  "destination": {
    "address1": "820 Market St",
    "city": "San Francisco",
    "province": "CA",
    "zip": "94102"
  }
}
```

* **Diagnostic Finding.** Shopify’s record explained why the agent told Elena the change had worked. Reno’s shipping manifest showed that **Philadelphia, PA** went on the box. The latest UPS scan placed the carton at the Philadelphia hub before final-mile dispatch, while Ops could still request an intercept.

Triage confirmed the physical parcel had reached the wrong coast while Shopify reported success. To understand how the system allowed this divergence to occur, Section 3 compares the HTTP 504 and HTTP 422 outcomes and traces the contributing failures.

---

### 2.4 Interpreting HTTP 504 and 422 PONR_EXCEEDED

| Status Code & Error | Semantic Meaning | Correct Architectural Response | Operational Failure in Scenario |
| :--- | :--- | :--- | :--- |
| **HTTP 504 Gateway Timeout** | The gateway timed out before the warehouse outcome was known. | Keep the edit blocked, alert operations, and reconcile the original hold before any replay. | The 13:40:15 retry also timed out. The warehouse released the wave at 13:42:00 with the hold still unconfirmed. |
| **HTTP 422 PONR_EXCEEDED** | The warehouse rejected the hold after the first physical pick scan, the defined PONR. | Stop retrying the mutation and hand the shipment to recovery for a carrier eligibility check. A wave-only refusal before pick requires an authenticated supervisor queue freeze, not this hard-lockout branch. | The rejection arrived at 13:50:15, after the 13:45 physical pick and the 13:48 label print. |

> [!IMPORTANT]
> **A 504 leaves the result unknown. A 422 with `PONR_EXCEEDED` closes the edit path.**
>
> The system treated the first like a reason to wait, and by the time it heard the second, waiting had already cost the order.



---

## 3. Why Did It Happen?

*Follows the decisions and missing controls that let the digital address change get ahead of the warehouse.*

### 3.1 The Failure Chain Behind Elena's Mis-Shipment

The mis-shipment began when the agent changed the address directly in Shopify at **13:35:08**, before any Reno hold had been confirmed. Shopify showed a green success message, so the agent reassured Elena and closed the support ticket. That confirmation described the Shopify write; it said nothing about the parcel already in Reno's queue.

The downstream integration tried to acquire a warehouse hold at **13:35:12**. The gateway returned `504` at **13:35:15**. That response meant the hold outcome was unknown, but the legacy workflow treated the timeout as a failed step and stopped the address-update sequence. No reconciliation check established whether the warehouse had accepted the hold.

The retry policy followed elapsed time rather than the warehouse cutoff. Attempt 2 went out at **13:40:15** and also timed out, leaving **1 minute 45 seconds** before the **13:42:00** wave release. The system did not alert an operator to inspect the order or request a supervisor freeze. Reno therefore released the order with the Philadelphia destination. The first physical pick at **13:45:00** crossed the hard mutation boundary.

Attempt 3 arrived at **13:50:15**, after the pick and label print. Reno rejected it with `422 PONR_EXCEEDED`; the rejection went to transient application output without a durable incident, queue escalation, or support-ticket update. The parcel left on the **17:30** trailer, and the customer's tracking report exposed the failure the integration had not surfaced.

The contributing defects were linked: Shopify allowed the address write before the physical hold; the workflow could not distinguish an unknown outcome from a safe-to-retry failure; retry timing ignored the wave deadline; and no alert made the uncertainty visible while a warehouse intervention was still possible. The first timeout created risk. The missing reconciliation and escalation let that risk pass the cutoff.

---

## 4. What Effects Did It Make?

*Separates the modeled financial result from the customer-trust consequences of a false confirmation.*

### 4.1 Financial Effect and Customer Trust Risk

Starter Bundle COGS is modeled at **$28.40** (Focus Sticks $8.50, AM Tincture $12.50, Precision Tumbler $7.00, kitting $0.40, per [BOM inputs](../evidence/costs/bom_inputs.json)). Payment gateway processing is 2.9% of the $98.00 payment plus $0.30, rounded half-up to **$3.14**.

The recovery in Section 5 adds **$98.60 in incremental modeled costs**: $45.20 for intercept, return freight, replacement handling, and replacement air freight; $28.40 for the fresh kit; and $25.00 for goodwill. This model conservatively expenses the store credit's full face value at issuance. Actual credit redemption and settlement belong in the credit ledger. The original kit's $28.40 cost is already in the baseline and is counted once. Under those declared inputs, recovery drives contribution from **+$54.76 to -$43.84**.

```text
NORMAL ORDER ECONOMICS (#35070 Baseline):
  Gross Merchandise Value (GMV):                +$98.00
  Cost of Goods Sold (BOM + Packaging):         -$28.40
  3PL Warehouse Fulfillment (Pick/Pack/Box):    -$4.50
  Carrier Outbound Ground Freight:              -$7.20
  Credit Card Gateway Processing (2.9% + $0.30):-$3.14
  ─────────────────────────────────────────────────────
  NET UNIT CONTRIBUTION:                        +$54.76 (+55.9% Contribution Margin)

ZOMBIE ORDER RECOVERY LEDGER (Replacement Branch):
  Gross Merchandise Value Collected:            +$98.00
  Original Parcel COGS (Quarantined / Scrap):   -$28.40
  Original 3PL Pick/Pack Handling:              -$4.50
  Original Outbound Freight (Zone 8 to PA):     -$7.20
  Modeled Intercept Fee (Confirmed Return):     -$17.50
  Carrier Return-to-Sender Freight:             -$8.40
  Replacement Parcel COGS (Reshipped from NV):  -$28.40
  Replacement 3PL Pick/Pack Handling:           -$4.50
  Replacement Outbound Air Freight (Expedited): -$14.80
  Customer Goodwill Credit (Concession):        -$25.00
  Payment Gateway Transaction Processing:       -$3.14
  ─────────────────────────────────────────────────────
  FINAL ORDER CONTRIBUTION:                     -$43.84
  TOTAL INCREMENTAL DAMAGE CONTROL COST:         $98.60
```

#### Customer impact and churn risk

Elena was told the address had been updated, then learned from tracking that the parcel had reached Philadelphia. The replacement, courtesy credit, and proactive tracking are intended to repair the service failure. A single staged case cannot establish that Elena or other customers will churn; it does show a credible trust risk when the store confirms a change that the parcel does not reflect.

#### Conditional dispute and scale scenarios

The **lost-dispute branch** assumes the customer disputes the sale, the merchant loses the dispute, and all declared recovery costs remain incurred. Reverse the $98.00 principal and add the modeled $15.00 dispute fee. Opening a dispute alone does not establish this loss:

$$\text{Lost-Dispute Contribution} = -\$43.84 - \$98.00 \text{ (Principal Reversal)} - \$15.00 \text{ (Dispute Fee)} = -\mathbf{\$156.84}$$

At a declared scale of **1,000 orders/day (30,000 orders/month)**, a **0.5% address-change rate** produces 150 modification requests per month. The sensitivity below varies the failure rate **among those address changes** and assigns the same $98.60 retained-sale recovery toll to each failed change. These are modeled contribution reductions against successful fulfillment.

| Failure Rate Among Address Changes | Expected Incidents / Mo | Modeled Monthly Contribution Erosion | Annualized Exposure |
| :--- | :---: | :---: | :---: |
| **Low Defect (10%)** | 15 | **$1,479.00** | $17,748 / year |
| **Moderate Defect (25%)** | 37.5 | **$3,697.50** | $44,370 / year |
| **Full-Failure Ceiling (100%)** | 150 | **$14,790.00** | $177,480 / year |

$$150 \text{ incidents} \times 100\% \times \$98.60 = \mathbf{\$14,790.00 / \text{month ceiling}} \quad (\mathbf{\$177,480 / \text{year}})$$

Quantifying the $98.60 damage-control cost establishes the case for both immediate recovery and prevention.

---

## 5. What Can We Do to Fix It Now?

*Sets out immediate recovery choices, then explains the product controls that apply if the parcel comes back.*

### 5.1 Returned-Supplement Quarantine and Disposition

#### Bundle contents and modeled cost

Order #35070 is Elena Vance's $98.00 Daily Protocol Starter Bundle, shipped by standard ground from Reno Distribution Center (`LOC-NV-02`). It was addressed to Philadelphia (Zone 8 from Reno); Elena requested San Francisco (Zone 2).

The bundle contains two ingestible supplements and a tumbler. Its **$28.40** kitted cost is used in the recovery ledger. If returned, the supplements require QA disposition and cannot automatically return to sellable stock.

| Bundle component | SKU | Cost |
| :--- | :--- | ---: |
| Focus Stick Packs 30-Pack (Matcha Yuzu) | `SYN-FSTK-MY` | $8.50 |
| Adaptogen Tincture 60ml (AM Focus) | `SYN-TNCT-AM` | $12.50 |
| Precision Insulated Tumbler 500ml (Matte Obsidian) | `SYN-TMBL-MO` | $7.00 |
| Kitting material allowance | — | $0.40 |
| **Kitted bundle COGS** | — | **$28.40** |

The item costs and bundle total match the [BOM inputs](../evidence/costs/bom_inputs.json). Postal validation can confirm that an address is deliverable; it cannot confirm that the customer intended that destination. Elena must confirm the requested address.

If the parcel is returned to Reno, identify and quarantine both returned supplements, the tincture and the stick packs, until quality control records its material review and disposition. The table specifies the receiving and QA workflow; it does not represent a completed physical recovery test.

| Step | Regulatory Protocol | Execution Responsibility | System Record |
| :---: | :--- | :--- | :--- |
| **1** | Receiving scan flags return parcel | Reno Inbound Receiving | ShipBob WMS Inbound Scan |
| **2** | Auto-route to Quarantine Zone A | Automated sorter | WMS Location: `LOC-NV-QUAR-A` |
| **3** | Inspect packaging & tamper-evident seals | Quality Assurance Officer | Physical Inspection Form |
| **4** | Review available transit and handling records; document missing thermal evidence | QA Officer | Material-review record, including evidence gaps |
| **5** | Record returned lot codes for `SYN-TNCT-AM` and `SYN-FSTK-MY` | QA Compliance | ERP Lot Traceability Ledger |
| **6** | Quality control approves and records scrap disposition under SOP-QA-402; warehouse executes it | QA / Warehouse Operations | QA disposition and inventory record ($28.40 original kit cost) |

> [!NOTE]
> **The Whole-Bundle Salvage Trade-Off (Why the Tumbler Was Scrapped).**
> **21 CFR Part 111, Subpart N permits controlled supplement salvage.** Section 111.510 requires quarantine until quality control completes its review. Sections 111.515 through 111.525 allow QC-approved salvage or reprocessing; reprocessed supplements must meet established specifications before QC releases them. Synapse's declared **SOP-QA-402** sets a stricter rule for this scenario: destroy returned combination kits containing supplements after recording the QA disposition.
>
> The kit's tamper-evident presentation box and molded inserts make the tumbler a rework decision. Declared salvage costs are $3.50 to un-kit, $2.50 for sanitary cleaning and QA inspection, and $1.00 for replacement packaging: **$7.00 to recover a $7.00 component**. That leaves zero modeled benefit before further supplement testing or reprocessing. The receiving inspection determines seal condition and records any damage; this scenario does not establish a broken seal, leak, or confirmed contamination. Apply the declared scrap rule and record the full $28.40 kit disposition. The recovery ledger already includes that original cost.

### 5.2 Recovery Paths: Intercept, Replacement, Credit, and Communication

The pinned [UPS Delivery Intercept v2 contract](../evidence/carrier-recovery/contracts/ups_delivery_intercept_v2.openapi.json#L2549) provides three primary electronic disposition request types for eligible shipments before delivery: Return to Sender (`RS`), Alternate Address Redirect (`AA`), or Will Call (`WC`). Operations explicitly selected **Return to Sender (`RS`) + Priority Reshipment from Reno** over an in-flight alternate address redirect (`AA`):

1. **Transit time and customer recovery:** In modeled carrier ground freight transit, redirecting (`AA`) a ground package already at the destination hub across the continent back to California is estimated to add 5–6 additional business days of freight and hub re-sorting, pushing delivery out to November 16–17 (9–10 calendar days after checkout). By contrast, the staged recovery path dispatched a fresh replacement bundle (`#35070-R`) directly from Reno DC via **UPS Next Day Air**, achieving confirmed customer delivery in San Francisco the very next afternoon (November 10).
2. **Product-quality considerations:** Another cross-country leg extends the returned kit's exposure to handling and uncontrolled transit conditions. The scenario contains no verified temperature record or potency test establishing damage or proving that another trip is acceptable. Dispatching a fresh kit from Reno avoids recirculating the returned stock and supports the modeled delivery recovery. QA still owns product release against documented specifications; a fresh seal alone does not certify potency.

For an eligible shipment with active tracking, the proposed workflow submits a return request (`RS`) and tracks the carrier response against the internal operation ID. The JSON below is the checked-in offline fixture. It uses a separate tracking number and the fixture’s canceled-shipment reason `AM`. The adapter stores `idempotency_key` internally, outside the UPS request body.

```json
{
  "method": "POST",
  "path": "/api/deliveryintercept/v2/return/1Z4096YY0316914058",
  "headers": {
    "Authorization": "Bearer OFFLINE-PLACEHOLDER-NOT-A-CREDENTIAL",
    "Content-Type": "application/json",
    "transId": "SIIReturn",
    "platformType": "XOLT",
    "inquiryType": "U"
  },
  "body": {
    "requestType": "RS",
    "specialInstructions": "Offline canceled-shipment fixture",
    "requesterContactInfo": {
      "name": "Sandbox Operator",
      "telephone": "+12010000000"
    },
    "reasonForReturn": "AM"
  }
}
```

The pinned contract uses HTTP 200 for the response examples. The simulator checks the `success` field for electronic acceptance and waits for a separate carrier event before recording a recovery.

| Offline input | Simulator outcome | Modeled fee |
|---|---|---:|
| HTTP 200 with `success: false` | `REJECTED` | $0.00 |
| HTTP 200 with `success: true` and no recovery event | `ACCEPTED`, awaiting a carrier event | $0.00 |
| Accepted request followed by `INTERCEPT_CONFIRMED` | `SUCCEEDED`, with one modeled fee | $17.50 |
| Accepted request followed by `INTERCEPT_FAILED` | `FAILED` | $0.00 |

> [!NOTE]
> **Carrier Physics Reality**: An electronic intercept request does not stop a trailer in transit on I-80. Interception occurs only when the parcel is physically scanned at the carrier's destination sort facility (e.g., Philadelphia hub). If the package is sorted to "Out for Delivery" before the intercept scan executes, interception fails and the parcel delivers to the old address.
>
> The $17.50 and $0.00 values are scenario assumptions. The checked-in suite skips authenticated UPS CIE execution and physical recovery. [Request and response fixtures](../evidence/carrier-recovery/fixtures.json) · [Carrier verification scope](../evidence/carrier-recovery/summary.md)

#### Replacement, credit, and communication

1. Dispatch an immediate expedited replacement from Reno to San Francisco (`SYN-BNDL-MAO`) via Next-Day Air.
2. Issue the **$25.00 store courtesy credit**. For this contribution model, expense its full face value at issuance as a conservative scenario convention. Track actual credit settlement and redemption separately.
3. Notify customer via Gorgias Macro M-04 with active replacement tracking.
4. Record customer outreach and replacement tracking to support a potential payment dispute response.


### 5.3 Residual Product-Safety and Customer Risks

If the carrier cannot return the parcel, the business may not be able to verify who received it, how it was handled, or whether the ingestible products were used. Treat that as a product-safety and traceability exposure: preserve tracking and customer-contact records, document the disposition as unknown, and follow the company's quality and escalation process. A lawsuit is a possible liability concern in some circumstances, not an established result of this scenario; any legal conclusion depends on the facts and should be reviewed by qualified counsel.

Prompt, accurate customer updates and a replacement can reduce additional service harm, but cannot guarantee that the customer will remain. Section 4 describes that as a churn risk, not a measured outcome.

---

## 6. What Can We Do to Avoid This in the Future?

*Defines the mutation controls, exception path, and queue escalation that keep an unknown outcome from silently reaching the warehouse floor.*

### 6.1 Five-Step Mutation Protocol

The standard path acquires the warehouse hold before wave release. Wave release is the automated cutoff, not the PONR: after wave assignment but before the first physical pick scan, only the authenticated supervisor exception in Domain 1 can freeze the queue and authorize a correction:

1. **Persist the Mutation Intent:** Record an immutable `operation_id`, shipment identity, expected revision, and address fingerprint before dispatch. Replays consult the stored outcome; a changed payload under the same key is a conflict, and competing intents must serialize on the shipment.
2. **Acquire and Confirm the Physical Hold:** Call `POST /1.0/webhook/order/hold`. Require an authenticated WMS response confirming this operation owns the queue lock and that picking has not begun. An HTTP 200 without that state does not clear the gate.
3. **Mutate and Verify Shopify:** Execute `orderUpdate`, check `userErrors`, then query the persisted `shippingAddress`. Compare the six normalized destination fields with the recorded intent before touching the WMS destination.
4. **Mutate and Verify WMS:** Execute `PUT /orders/{id}/address`, then `GET /orders/{id}`. Compare Street, Suite, City, State, ZIP, and Country with the same recorded intent. A transport acknowledgment does not establish destination equality.
5. **Release This Operation's Hold:** After both read-backs match and ownership remains valid, issue `DELETE /order/hold?op={operation_id}`. Preserve unrelated holds. A release timeout enters `RELEASE_UNCONFIRMED`; reconcile the operation-owned hold before declaring completion.

**Production contract.** Require the WMS to arbitrate hold acquisition atomically against wave and pick transitions. Keep one active mutation intent per shipment, control support and app write paths, and stop on ownership or revision conflicts. Define hold expiry, worker takeover, and direct Admin edit handling before deployment. These controls bound the saga's safety claim; the local harness does not establish vendor-side atomicity, lease recovery, or distributed fencing.

**Proposed reconciliation endpoint (not a verified ShipBob API):**

```http
GET /v1/shipments/{shipment_id}/holds/{operation_id}
```

Return HTTP 200 for a known shipment, including when the operation-owned hold does not exist. The response is a strongly consistent, operation-scoped read:

```json
{
  "shipment_id": "shp_881920149012",
  "operation_id": "op_hold_5920194812_881920",
  "hold_state": "ACTIVE",
  "hold_owner_operation_id": "op_hold_5920194812_881920",
  "expected_revision": "rev-42",
  "shipment_revision": "rev-42",
  "wave_state": "NOT_RELEASED",
  "pick_state": "NOT_STARTED",
  "updated_at": "2026-11-07T13:40:16-05:00"
}
```

`hold_state` is `ACTIVE`, `RELEASED`, or `NOT_FOUND`; `wave_state` is `NOT_RELEASED` or `RELEASED`; and `pick_state` is `NOT_STARTED`, `IN_PROGRESS`, `PICKED`, or `PACKED`. A timeout, revision mismatch, or inconclusive response remains `UNKNOWN`: do not replay writes or infer that the hold is active or released. If the hold is `NOT_FOUND` while the wave is released but picking has not started, require the authenticated supervisor freeze; after the first physical pick scan, the coordinator rejects mutation with `422 PONR_EXCEEDED` and routes to recovery.

The failure matrix below maps the coordinator's response to partial writes and network edge cases:

### 6.2 Failure and Exception Handling

A timeout during hold acquisition must be reconciled before any writes. After release dispatch, a timeout is `RELEASE_UNCONFIRMED`; use the proposed operation-scoped reconciliation endpoint rather than assuming the hold remains active.

| Phase & Step | Failure Mode / HTTP Status | Idempotency Ledger State | Coordinator Defensive Action | Frontline & Operational Resolution |
| :--- | :--- | :---: | :--- | :--- |
| **Phase 1: Lock** | `HTTP 504 Gateway Timeout` (3.0s) | `UNKNOWN` | Halts execution immediately; does **not** write to Shopify or WMS. | Triggers immediate Sev-1 alert; TechOps reconciles Reno queue state within the remaining 6m45s buffer before wave release. |
| **Phase 1: Lock** | `HTTP 422 PONR_EXCEEDED` | `PONR_BREACHED` | Halts execution; marks order ineligible for automated modification. | Helpdesk displays `"PONR_EXCEEDED"`; triggers the Section 5.2 recovery workflow. |
| **Phase 2: Shopify** | `HTTP 504 / Connection Timeout` | `SHOPIFY_SYNC_PENDING` | Reads the persisted `shippingAddress` for the order and checks the recorded intent. Release remains blocked under the confirmed operation-owned WMS hold. | If the requested destination is confirmed and ownership/revision checks still pass, proceed to WMS synchronization. Otherwise reconcile before any same-intent retry or escalate to TechOps. |
| **Phase 2: Shopify** | GraphQL `userErrors` (e.g., postal invalid) | `SHOPIFY_MUTATE_FAILED` | Halts mutation chain. Warehouse hold remains **LOCKED**. | Displays specific validation error to agent; Reno queue stays frozen until resolved or released. |
| **Phase 2: WMS** | HTTP 5xx, timeout, or 6-field read-back mismatch | `WMS_SYNC_FAILED` | Halts execution before release. Warehouse hold remains **LOCKED**. | Prevents order from entering picking wave with mismatched address; alerts Reno DC queue manager for manual sync. |
| **Phase 3: Release** | `HTTP 504 / Gateway Timeout` | `RELEASE_UNCONFIRMED` | Treats release status as unknown. Polls `GET /v1/shipments/{shipment_id}/holds/{operation_id}`; does not replay the address writes. | Both destinations were verified before release dispatch. Confirm that this operation's hold cleared before marking `MUTATION_COMPLETED`. If it remains active, reconcile the owned release; if lookup remains inconclusive, escalate to TechOps without assuming held or released. |

### 6.3 Proposed Work-Queue and DLQ Flow

The worker records the hold outcome before acknowledging the queue message and reconciles an unknown result before replay.

#### Proposed queue settings

The coordinator defines the mutation state; the queue provides durable delivery and escalation when the warehouse outcome is uncertain.

| Parameter | Proposed Value | Architectural Rationale |
| :--- | :---: | :--- |
| **Visibility Timeout** | 30 seconds | Gives the worker time to record the outcome before the message can be delivered again. |
| **Max Receive Count** | 3 | Bounded retries prevent poison-pill message looping. |
| **Alerting Trigger** | **First uncertain result** | The first 504 leaves 6 minutes 45 seconds for a warehouse state check before cutoff. |
| **DLQ Message Retention** | 14 days from original enqueue | SQS Standard queue retention does not restart on transfer to the DLQ; persist incident payload and history in the ticket store until disposition. |
| **Message Retention** | 4 days | Sets the retention window for unconsumed work messages. |

```text
┌────────────────────────────────────────────────────────┐
│  HELPDESK / ADAPTER: Address-Change Request Received   │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│  MIDDLEWARE ADAPTER (Proposed Ingestion Contract)      │
│  • Authenticates mutation request payload              │
│  • Assigns immutable operation_id                      │
│  • Target acknowledgment to Helpdesk / Client: < 60 ms │
└───────────────────────────┬────────────────────────────┘
                            │ Enqueues with durable operation ID
                            ▼
┌────────────────────────────────────────────────────────┐
│  AMAZON SQS STANDARD WORK QUEUE                        │
│  • Visibility Timeout: 30 seconds                      │
│  • maxReceiveCount: 3 (1 initial delivery + 2 retries) │
└─────────────┬────────────────────────────┬─────────────┘
              │ Normal Flow                │ Exhausted Receives (3x)
              ▼                            ▼
┌───────────────────────────┐ ┌──────────────────────────┐
│ WMS HOLD WORKER CONSUMER  │ │ DEAD-LETTER QUEUE (DLQ)  │
│ • Validates PONR status   │ │ • Up to 14 days from     │
│ • Executes physical lock  │ │   original enqueue       │
│ • ACKs recorded outcome   │ │ • EventBridge Trigger    │
│                           │ │ • TechOps Incident Queue │
└─────────────┬─────────────┘ └──────────────────────────┘
              │
              ▼ [FIRST UNCERTAIN HOLD RESULT (504)]
┌────────────────────────────────────────────────────────┐
│  SEV-1 OPS ALERT BUS: Slack Webhook + Gorgias Escalation│
│  "HOLD UNCONFIRMED on Order #35070 — Cutoff in 6m45s"  │
│  Worker extends visibility timeout; TechOps reconciles │
└────────────────────────────────────────────────────────┘
```

When an uncertain outcome (`HTTP 504`) occurs, the worker does not delete the message; it extends the message visibility timeout (`ChangeMessageVisibility`) and dispatches a Sev-1 alert to the Ops Alert Bus. If manual reconciliation confirms the hold landed, the worker marks `LOCK_ACQUIRED` and acknowledges the message. If the message reaches the `maxReceiveCount` limit (3 receives: 1 initial delivery plus 2 retries) without resolution, SQS transfers the message from the active work queue to the DLQ; the transfer removes it from the source queue but does not itself purge the payload. For this Standard queue, its 14-day expiration is measured from the original enqueue time, so time already spent in the source queue counts toward the retention window. EventBridge creates a **TechOps Incident Ticket** with the operation ID and payload; that durable ticket store preserves the incident history until disposition and requires human sign-off before any re-drive.

The coordinator and queue controls establish the preventive operating model.

---

### 6.4 Four Operating Principles

*Distills the case into three prevention rules and one recovery rule, each tied back to the section where its gap appeared.*

Looking across this architectural autopsy, the first three laws govern prevention before the cutoff; the fourth governs recovery afterward:

1. **The Law of Confirmed Physical Holds:** Never mutate a digital order state in an e-commerce platform until the physical warehouse management system has returned an explicit confirmation that the picking wave is frozen. *(Closes the gap in Section 6.1: the missing coordinator).*
2. **The Law of Idempotent Retries:** Keep the operation ID and payload identity across retries. Check the stored outcome before dispatching a second warehouse action. *(Closes the gap in Section 3.1: blind retries across state seams).*
3. **The Law of Urgent Uncertainty:** A network timeout (`504 Gateway Timeout`) is a question, not an excuse to wait. The system must treat unknown outcomes as actionable high-priority exceptions and alert human operators before the warehouse cutoff expires. *(Closes the gaps in Sections 3.1 and 6.3: missed cutoff and late alert).*
4. **The Law of Carrier Bifurcation:** Track the carrier request, electronic acceptance, and confirmed recovery separately. In the pinned HTTP 200 response fixture, `success: true` moves the simulator to `ACCEPTED`. A separate confirmed-return event moves it to `SUCCEEDED`. *(Closes the gap in Section 5.2: mistaking digital intent for physical recovery).*

These laws establish the engineering boundaries for order mutations. Section 7 documents which parts of the design were tested locally and which remain staged or proposed.

---

### 6.5 Closing Takeaway

*Why distributed order mutations fail at the seams of network uncertainty, and why resilient architecture prioritizes visibility over blind retries.*

The operational lesson is to make uncertainty visible, assign an owner, and reconcile before the warehouse cutoff.

> **A timeout is a question. Build the system that answers it before the warehouse does.**


---

## 7. Deliverables and Offline Verification Scope

*Pairs each claim in this Capstone with how it was checked, from integer-cent ledger arithmetic to staged traces and design specifications.*

A warehouse diagram is a deployment contract, not an execution log. The local coordinator verifies operation ownership, revision checks, and conditional hold acquisition, with selected duplicate, cutoff, reconciliation, and restart cases. It does not execute the complete Shopify–WMS address-update saga, six-field vendor read-backs, lease recovery, or distributed fencing. The matrix below separates those deployment specifications from the local behaviors and arithmetic the repository actually checks.

### 7.1 Evidence and Verification Matrix

The cases below illustrate different failures and controls. Order numbers, timings, and costs belong to the named scenarios. The [offline evidence suite](../evidence/README.md) verifies the fixture arithmetic and software behavior identified in each row.

| Technical Deliverable | Inputs, decision, and result | Verification scope | Related reading and evidence |
| :--- | :--- | :--- | :--- |
| **Capstone recovery ledger** | Order #35070 starts at $54.76 contribution on a $98.00 sale. The replacement branch adds $98.60 of recovery costs, leaving −$43.84 if the sale is retained. Section 4.1 itemizes the modeled recovery branch. | Modeled ledger checked in integer cents | [Cost reconciliation](../evidence/costs/summary.md) |
| **Point-of-No-Return Engine** | In Order #18404, the warehouse queue lock is confirmed 18 seconds after the ticket arrives. The coordinator verifies the lock, updates the address, and releases the specific hold at 133 seconds. Wave release is the automated cutoff; the PONR is the first physical pick scan. Between them, only a supervisor queue freeze can authorize a correction. | Staged trace. Local fixtures test cutoff rejection and selective release. | [Domain 1 Sections 3 and 4](../domain-1-order-lifecycle/TechnicalStudy-Domain1-UILieBlindspot.md) · [Coordinator checks](../evidence/latency/summary.md) |
| **Multi-Node Freight Waterfall** | For a separate Bethlehem, PA basket, the closest stocked node sends two Focus Stick packs from nearby Allentown ($5.40 freight + $3.70 handling). Only Reno has the tincture ($10.50 freight + $3.30 handling). The two parcels cost $22.90. Reno also stocks the sticks and can ship all three items together for $10.50 freight + $4.10 handling = $14.60, saving $8.30 under the same delivery promise. | Modeled allocation and arithmetic on declared stock and rates | [Domain 2 Section 3](../domain-2-order-routing/TechnicalStudy-Domain2-MultiNodeLogisticsRouting.md) · [Freight checks](../evidence/freight/summary.md) |
| **GraphQL Order State Query** | Shopify returned San Francisco as the destination, while the WMS manifest still showed a Philadelphia label. The comparison exposes the state divergence. | Diagnostic example | Section 2.3 |
| **Carrier Intercept Integration** | The simulator keeps an electronically accepted request pending until a recovery event arrives. The confirmed-return fixture records one $17.50 fee. | Pinned contract checks and local event fixtures | Section 5.2 · [Carrier recovery checks](../evidence/carrier-recovery/summary.md) |
| **Amazon SQS DLQ Topology** | The proposed queue keeps the operation ID across deliveries, checks the physical outcome before replay, and sends exhausted retries to a dead-letter queue. | Architecture specification | Section 6.3 |

---

*Synapse Botanicals Systems Architecture | Riovic Matthew | Technical Study - Capstone*
