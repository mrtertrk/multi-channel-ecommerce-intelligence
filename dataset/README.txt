MULTI-CHANNEL E-COMMERCE PERFORMANCE & PROFITABILITY INTELLIGENCE
Synthetic portfolio dataset | All values fictional | EUR, excluding VAT

Sales: 100,000 order lines across 24 monthly files (2024–2025). 150 sellable SKUs, 40 product families, 5 channels. Returns: 3,628; advertising: 10,200 monthly channel-SKU rows; targets: 120 monthly channel rows.

START: Import Sales via Folder in Power BI. Other CSVs are separate tables. Do not append dimension tables to sales. Merge ProductMapping into Sales using ChannelID + PlatformSKU to obtain ProductID; validate uniqueness and unmatched rows. ProductCostHistory is an audit/reference table; sales already contain historical COGS snapshots.

GRAIN: Sales = one order line; OrderID may repeat. Product = one sellable pack SKU; PackSize converts packs to base units. Returns = one return event per affected line; date is actual return date, possibly January 2026. Advertising = month/channel/SKU; Targets = month/channel only (not SKU). Date = one day. Mapping = one channel/SKU pair.

METRICS: GrossSales = fulfilled packs x list price; SalesBeforeReturns = GrossSales minus Discount. Net Sales = SalesBeforeReturns minus Refund. Net COGS = COGS minus RecoveredCOGS; net commission = Commission minus CommissionCredit. Contribution = Net Sales minus net COGS, net commission, outbound and return logistics, and AdSpend. Cancelled orders have zero fulfilled revenue/cost. AOV uses fulfilled distinct OrderID; define return date reporting explicitly. Targets compare with SalesBeforeReturns (planned revenue before refunds). ROAS = attributed revenue / spend; attributed revenue is modeled separately, not additive to sales. Advertising and targets are monthly; do not interpret daily allocations or SKU targets. Vendor sales are wholesale, not end-consumer retail; channel comparison is company revenue on the modeled basis.

ASSUMPTIONS: Fictional rates/prices, package sizes, returns recovery, promotional discounts, seasonal ad spend and targets. No demand elasticity model: What-if pricing is a static-volume sensitivity, not a forecast. No actual company data.
