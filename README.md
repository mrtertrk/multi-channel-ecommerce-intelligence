# Multi-Channel E-Commerce Intelligence

A Power BI report for e-commerce teams deciding which channels to review, which products drive sales and how much extra volume a discount would require. The report uses **fully synthetic data** for five fictional channels over 24 months.

![Executive Overview](screenshots/01-executive-overview.png)

## Business context and objectives

In my marketplace work, I often have to weigh a proposed discount against commissions, logistics and product costs. I built this project to explore those decisions without using company data.

The first four pages help a commercial team trace sales and contribution profit from the overall business down to channels and product families. The final page lets a pricing manager test a proposed promotion against a contribution profit target.

## How much extra volume would a 10% discount require?

In the synthetic pricing scenario on page 5, the goal is €10,000 in contribution profit. Commission is 18% of the actual selling price. Product, logistics and advertising costs total €11.50 per pack.

| Scenario | Selling price | Contribution per pack | Packs needed |
|---|---:|---:|---:|
| List price | €18.00 | €3.260 | 3,068 |
| 10% discount | €16.20 | €1.784 | 5,606 |

The discount requires **2,538 additional packs (+82.7%)** to reach the same target. Before approving the promotion, I would compare that threshold with expected demand and available inventory. The calculation holds unit costs constant and does not predict demand.

The model rounds up to whole packs. At the discounted price, each pack contributes €16.20 × (1 − 0.18) − €11.50 = €1.784. Dividing €10,000 by €1.784 gives a minimum of 5,606 packs.

To reproduce it, open **Scenario & What-if Analysis** and change the discount from 0% to 10%, leaving the other defaults in place.

## Channel findings and next steps

| Finding in the synthetic data | What I would check before acting |
|---|---|
| Amazon Vendor accounts for 66.22% of net sales. | Check which product families account for that concentration and how exposed each is to a decline in channel sales. |
| Direct Website has the highest contribution margin at 24.38%. | Compare advertising cost per sale and returns across similar products before shifting budget. |
| Marketplace B has a 7.20% contribution margin. | Compare commission, logistics and advertising as a share of sales for the same product mix before proposing price changes. |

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

## Scope and limitations

The pricing simulator uses per-pack assumptions independent of historical sales. It holds non-commission costs per pack constant. The required volume is a threshold. Whether a promotion can reach it requires a separate demand estimate and a stock check.

## Development process and AI assistance

I imported and transformed the CSV files in Power Query, set up table relationships, implemented DAX measures, built visuals and tested pricing scenarios in Power BI Desktop. I used AI for technical guidance, DAX development, troubleshooting, validation and programmatic layout adjustments.

One practical lesson was to define the unit behind each metric. An order can contain multiple sales lines, so the cancellation rate uses distinct orders. The pricing simulator uses packs because the costs and selling price are specified per pack.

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

