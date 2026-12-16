# Multi-Channel E-Commerce Intelligence

A hands-on Power BI project exploring sales performance, channel economics, product concentration, contribution profitability and pricing decisions across five fictional e-commerce channels.

![Executive Overview](screenshots/01-executive-overview.png)

## How much extra volume would a 10% discount require?

In the synthetic pricing scenario on page 5, the goal is €10,000 in contribution profit. Commission is 18% of the actual selling price. Product, logistics and advertising costs total €11.50 per pack.

| Scenario | Selling price | Contribution per pack | Packs needed |
|---|---:|---:|---:|
| List price | €18.00 | €3.260 | 3,068 |
| 10% discount | €16.20 | €1.784 | 5,606 |

The discount requires **2,538 additional packs (+82.7%)** to reach the same target. Before approving the promotion, I would compare that threshold with expected demand and available inventory. The calculation holds unit costs constant and does not predict demand.

To reproduce it, open **Scenario & What-if Analysis** and change the discount from 0% to 10%, leaving the other defaults in place.

## Business questions

- How are net sales trending against revenue targets?
- Which sales channels contribute the most revenue and profit, and at what margin?
- Which product families drive revenue concentration or need closer profitability review?
- How do product costs, commission, logistics and advertising affect contribution profit?
- What selling price or sales volume is needed to reach a specified profit or margin?

## Dataset and tools

| Scope | Detail |
|---|---|
| Sales period | January 2024 – December 2025 |
| Sales lines / distinct orders | 100,000 / 79,356 |
| Channels | 5 |
| Product SKUs / families / categories | 150 / 40 / 8 |
| Return events | 3,628 (including January 2026 returns) |
| Advertising records | 10,200 monthly channel-SKU records |
| Target records | 120 monthly channel records |
| Tools | Power BI Desktop, Power Query (M), DAX, CSV, PBIP/JSON report editing |
| Currency | EUR, excluding VAT |

All data is synthetic. Channel names are illustrative; the project does not represent actual company results or marketplace fees.

## Dashboard pages

### 1. Executive Overview
Revenue, contribution profit and margin, order value, units, target achievement and recent monthly growth. The trend chart covers the 24 sales months.

### 2. Marketplace Performance
Channel-level revenue mix, contribution margin, costs, ROAS, returns, cancellations and target achievement.

![Marketplace Performance](screenshots/02-marketplace-performance.png)

### 3. Product Intelligence
Product-family performance, revenue ranking, cumulative revenue share, Pareto analysis and ABC classification.

![Product Intelligence](screenshots/03-product-intelligence.png)

### 4. Profitability Analysis
Contribution profit bridge from net sales through product costs, commission, logistics and advertising. Cost-to-sales ratios support comparison across periods and segments.

![Profitability Analysis](screenshots/04-profitability-analysis.png)

### 5. Scenario & What-if Analysis
An interactive per-pack simulator for pricing, discounts, commission, unit costs, target contribution margin and target contribution profit. It calculates break-even price, required selling price and required sales volume.

![Scenario & What-if Analysis](screenshots/05-scenario-analysis.png)

## Selected findings (synthetic data)

| Metric | Result |
|---|---:|
| Gross revenue | €17.56M |
| Net sales | €16.82M |
| Contribution profit | €2.91M |
| Contribution margin | 17.29% |
| Units sold | 3,054,780 |
| Cancellation rate | 3.45% |
| Target achievement | 97.58% |
| December 2025 MoM / YoY net sales growth | 3.59% / 9.37% |

- Amazon Vendor represents approximately 66.22% of modeled net sales. Direct Website has the highest contribution margin (24.38%). Revenue concentration and margin should therefore be evaluated separately.
- Marketplace B has a contribution margin of 7.20%, highlighting the value of reviewing the cost structure, rather than judging channels on sales alone.
- The example scenario (€18 selling price, 18% commission, €8 product cost, €2.50 logistics, €1 advertising, no discount) produces €3.26 contribution per pack and an 18.11% margin. A 20% target margin requires a pre-discount price of approximately €18.55; a €10,000 contribution target requires 3,068 packs at the current simulated economics.

## Development approach

The project was developed through hands-on implementation in Power BI Desktop, including importing and transforming data, establishing relationships, implementing measures, building visuals, and testing scenarios. AI assistance was used for technical guidance, DAX development, troubleshooting, validation, and programmatic report-layout refinement. The focus was on business logic, practical problem-solving, and checking the results rather than memorizing syntax.

## Open the report

1. Download the repository and open the [Power BI Desktop file](power-bi/Multi-Channel%20E-Commerce%20Intelligence.pbix) in a compatible version of Power BI Desktop.
2. The PBIX contains an imported data model. To refresh it, extract the included `dataset/` folder and set the `DatasetPath` text parameter in Power Query (Transform Data → Manage Parameters) to that folder. The default is `C:\EcommerceDataset`; it must contain the CSV files and the `Sales/` subfolder.
3. Apply changes and refresh. Use the month, channel and category slicers to explore supported segments.

GitHub does not render an interactive PBIX report; the screenshots above provide a static preview. Some UI-generated labels and number formats reflect the Turkish locale of the authoring environment.

## Technical notes

- [Data model and refresh guide](documentation/data-model.md)
- [KPI definitions and assumptions](documentation/kpi-definitions.md)
- [Validation and limitations](documentation/validation.md)
- [Original synthetic dataset notes](dataset/README.txt)
