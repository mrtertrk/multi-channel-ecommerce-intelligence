# KPI definitions

The following definitions describe the implemented model, rather than universal marketplace accounting conventions. Amounts exclude VAT.

| KPI | Calculation / interpretation |
|---|---|
| Gross Revenue | Sum of gross sales before discounts and returns |
| Sales Before Returns | Gross sales less discounts |
| Net Sales | Sales before returns less refunds, on the respective event dates |
| Total Orders | Distinct fulfilled OrderID |
| Average Order Value | Sales before returns / distinct fulfilled orders |
| Units Sold | Fulfilled packs × product PackSize, summed across lines; not net of returns |
| Net COGS | Sales COGS less recovered COGS on returns |
| Net Commission | Sales commission less commission credits |
| Logistics Cost | Outbound logistics plus return logistics |
| Advertising Cost | Sum of modeled ad spend |
| Contribution Profit | Net sales − net COGS − net commission − logistics − advertising |
| Contribution Margin | Contribution profit / net sales |
| ROAS | Modeled attributed advertising revenue / ad spend |
| Revenue Target | Sum of monthly channel revenue targets |
| Target Achievement | Net sales / revenue target (implemented definition) |
| Cancellation Rate | Distinct cancelled orders / distinct total orders |
| Return Rate | Returned packs in the selected period / fulfilled packs in that period |
| Revenue Share | Channel net sales / net sales across channels |
| Product Rank | Dense rank by net sales among selected product families |
| Product Revenue Share | Family net sales / total for selected families |
| Cumulative Revenue Share | Share of net sales from families with sales at least as high as the current family |
| ABC Classification | A: cumulative share ≤80%; B: >80% and ≤95%; C: >95% |
| MoM / YoY Growth | Latest selected sales month compared to the previous month / same month of the prior year |
| Cost Ratios | Respective cost / net sales |

## What-if calculations

Let P = list selling price, d = discount rate, c = commission rate, m = target margin, and K = product cost + logistics + advertising per pack. Rates are fractions.

- Effective selling price = P × (1 − d)
- Simulated contribution profit = effective selling price × (1 − c) − K
- Simulated contribution margin = simulated contribution profit / effective selling price
- Break-even list price = K / ((1 − c) × (1 − d))
- Required list price = K / ((1 − c − m) × (1 − d))
- Required sales volume = target contribution profit / simulated contribution per pack, rounded up to a whole pack; blank if per-pack profit is non-positive.

The simulator uses fixed per-pack costs and commission on the discounted price; it is not a demand model or a full financial forecast.
