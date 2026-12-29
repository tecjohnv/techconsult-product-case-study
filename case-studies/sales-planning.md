# Sales planning: from cost calculator to business decision tool

**Role:** Founder / product lead, requirements, product design, acceptance and release decisions  
**Context:** TechConsult, an integrated business management platform  
**Status:** Implemented and released in a controlled production environment in December 2026; ongoing product validation.

## The problem

The initial calculator estimated production capacity and ingredient cost. A sales-planning extension added the number of sales needed to cover expenses. During validation, I recognised an incorrect assumption for multi-item businesses: the calculation assigned all shared fixed expenses to whichever product was selected.

A single-service professional may reasonably analyse all business expenses against one service. A bakery, retailer or mixed service business cannot make the same assumption. I wanted the interface to explain the calculation without requiring a background in accounting.

## Product decision

- **Item:** show price, direct cost, other per-sale spending and contribution to shared business expenses. Only a genuinely single-item business can include all fixed expenses in this view.
- **Category:** use the customer's existing commercial categories and add each item's contribution, retaining distinct prices and costs.
- **Whole business:** sum the contributions of items and services, then deduct shared expenses once. Do not invent an allocation to individual products.
- Use contextual labels for products, services and business types. Keep formulas visible but secondary in visual hierarchy. Make explanations available on demand.

## Example (illustrative figures)

| Item | Planned quantity | Price | Direct cost | Other spending | Contribution |
| --- | ---: | ---: | ---: | ---: | ---: |
| Cheese bread | 30 | €1.80 | €0.90 | €0.80 | €3.00 |
| Coffee | 300 | €2.50 | €0.50 | €0.20 | €540.00 |
| **Total before shared expenses** | | | | | **€543.00** |

If the business includes €400 of fixed expenses for the selected period, the projected amount remaining is €143. The individual item and category views do not deduct those expenses a second time. These numbers illustrate the logic, not actual trading results.

## Integration and acceptance criteria

1. Short and full SKU search identify the same registered product; service identity remains distinct.
2. Use existing catalogue categories and cost references, not hard-coded business assumptions or duplicate records.
3. Treat unknown costs differently from confirmed zero. Never present incomplete estimates as complete.
4. Production-cost review returns to the selected planning context. Finance consultation is manual and preserves the simulation. No automatic financial entries or inventory movements result from using the planner.
5. The interface preserves readable visual hierarchy on different screen sizes and uses accessible language and optional explanations.

## Lessons

A technically correct formula can still communicate an incorrect business assumption. Product validation must examine both the technical result and the customer's interpretation. A prototype made it possible to explore the three levels before integrating them with real application data.
