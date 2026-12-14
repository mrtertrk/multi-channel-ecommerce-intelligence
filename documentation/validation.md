# Validation and limitations

## Source-data reconciliation

The supplied synthetic CSV files were independently aggregated for this portfolio package. The following all-data results agree with the displayed report values within display rounding.

| Measure | Source-data result |
|---|---:|
| Sales lines | 100,000 |
| Distinct OrderLineID | 100,000 |
| Distinct OrderID | 79,356 |
| Distinct cancelled orders | 2,738 |
| Gross Revenue | €17,559,651.76 |
| Net Sales | €16,816,526.33 |
| Net COGS | €11,429,037.65 |
| Net Commission | €690,717.97 |
| Logistics Cost | €897,608.84 |
| Advertising Cost | €890,829.61 |
| Contribution Profit | €2,908,332.26 |
| Contribution Margin | 17.29% |
| Units Sold | 3,054,780 |
| AOV | €223.41 |
| Cancellation Rate | 3.45% |
| Return Rate | 1.54% |
| ROAS | 3.32 |
| Target Achievement | 97.58% |

The cancellation measure was revised from line count to distinct order count. All orders in the synthetic source have consistent status across their lines. Growth was revised from a single-month-only measure to a latest-selected-sales-month comparison. December 2025 net sales (€727,856.27) compared with November 2025 (€702,632.02) and December 2024 (€665,524.00) yield 3.59% MoM and 9.37% YoY growth. The final user-provided screenshots show those revised values. An unused measure was removed in the supplied DAX revision.

## Interpretation and scope

- Sales cover 2024–2025. Returns extend to January 2026, when no sales are recorded; net sales for that month are −€5,808.64. The executive trend excludes that return-only month, but all-data financial totals include those returns. Hence the trend's visible months do not reconcile exactly to the full-period total.
- Target achievement in the implemented report uses net sales, although the original dataset notes propose pre-return revenue. This is a deliberate documented reporting difference; confirm the target basis before adapting the model to real business use.
- Advertising and targets are monthly. Do not interpret daily figures as allocated daily budgets. Targets have no product grain; promotion filtering is not a complete cross-fact attribution model.
- Period return rate is not a matched order-cohort return rate and may vary with the timing of refunds.
- Vendor wholesale revenue is not comparable to end-consumer retail turnover without adjusting the business basis. The model uses fictional company revenue and costs.
- Contribution profit is not net income; fixed overheads, tax and other unmodeled costs are excluded.
- Product ranking and ABC classification are meaningful at product-family grain; aggregate table rows are not meaningful ABC segments.
- The scenario tool assumes constant unit economics and no demand response. It excludes other unmodeled costs and is not a forecast.

## Verification boundaries

The final PBIX archive was checked for ZIP integrity and the five report page definitions were found. The author supplied screenshots from Power BI Desktop after the final revisions. The CSV results above were recomputed separately. Power BI Desktop was not executed during packaging, and the embedded binary model was not independently evaluated for every DAX expression, relationship or filter combination. Refresh paths are local and must be updated on another computer. The original PBIX is included unchanged; review local source paths and file metadata before making the repository public.
