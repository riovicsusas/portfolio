# Multi-Node Routing: Why the Closest Node Wasn't Cheapest

## Recruiter Brief

> **Independent modeled case study — not a live merchant order or carrier quote.** Inventory, rates, package fit, and delivery-promise details are declared scenario inputs.

### At a glance

- **Focus:** Basket-level fulfillment routing across two warehouse nodes
- **My contribution:** Built a basket-first routing specification, landed-cost comparison, split fallback, audit protocol, and paired-cohort cost model
- **Evidence:** 15 freight checks passed; one carrier-rate and ZIP-zone verification was skipped
- **Demonstrated skills:** Inventory reasoning, cost modeling, routing controls, exception handling, and evidence-boundary communication

## The problem

For a three-unit Bethlehem basket, Allentown is only 12 miles away and stocks the two stick packs, but has no tinctures. Reno is farther away, but it is the only node with tinctures and can fulfill the whole basket.

A closest-stocked, per-line rule splits the order into two parcels for **$22.90**. A whole-basket route sends all three units from Reno in one parcel for **$14.60**—a modeled saving of **$8.30 (36.2%)**, assuming the same delivery promise and declared rates.

## What I designed

A basket-first decision sequence:

1. Identify nodes that can fulfill the complete basket.
2. Check stock reservation, package fit, and delivery-promise eligibility.
3. Compare landed cost, including parcel count, handling, and freight.
4. Use a split only when consolidation is infeasible, and record why the fallback was selected.

This prevents proximity alone from overriding whole-order availability, cost, or delivery constraints.

## Evidence and limits

- **Executed offline:** 15 checks cover declared fixture arithmetic and routing outcomes; 0 failed and 1 was skipped for independent carrier-rate and ZIP-zone verification.
- **Separate cohort model:** The 500-order fixture calculates a **$997.40 modeled difference** from supplied split counts and freight inputs. It is not a reconstruction of historical orders or observed savings.
- **Not verified live:** Real ATP feeds, package dimensions, carrier tariffs, negotiated rates, ZIP-zone assignments, and live delivery promises.

## Why it matters

The study demonstrates how to evaluate fulfillment cost at the basket level while preserving service constraints and making unavoidable splits explainable.

## Explore the technical detail

- [Full Domain 2 study](../dossier-viewer/?file=domain-2-order-routing/TechnicalStudy-Domain2-MultiNodeLogisticsRouting.md)
- [Freight checks and scenario calculations](../dossier-viewer/?file=evidence/freight/summary.md)
- [Evidence run instructions](../dossier-viewer/?file=evidence/README.md)
