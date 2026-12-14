# Data model and refresh guide

The report uses a star-schema-style model with shared dimensions and separate fact tables at their respective grains. The product mapping resolves channel-specific SKU identifiers to a common ProductID.

| Table / source | Grain and purpose |
|---|---|
| FactSales | One order line; 24 monthly CSV files appended from a folder |
| FactReturns | One return event; return date, refunded amount, recovered COGS and commission credits |
| FactAdvertising | Month × channel × product; spend and attributed revenue |
| FactTargets | Month × channel; revenue plan |
| DimProduct | One sellable pack SKU; family, category and pack size |
| DimChannel | One sales channel |
| DimDate | One calendar day |
| DimPromotion | One promotion |
| ProductMapping | One channel × platform SKU mapping; merged into sales |
| ProductCostHistory | Historical reference; sales already contain historical COGS snapshots |

## Modeling approach

- Dimensions filter relevant fact tables through one-to-many relationships; sales and returns are not joined directly for report filtering.
- Sales use order date, returns use return date, and monthly facts use MonthStart.
- ProductMapping is a staging lookup for the sales merge on ChannelID and PlatformSKU. Source validation found 750 unique mapping rows and no unmatched sales rows.
- Base units are derived from fulfilled pack quantities and the matching product's PackSize.
- What-if inputs and the profitability bridge use disconnected calculation tables.

## Power Query workflow

Combine the monthly sales CSVs, set data types explicitly, merge ProductMapping, then load fact and dimension tables. For monetary fields and decimal rates stored with a dot decimal separator, use an appropriate source culture (the project uses en-US) rather than relying on the desktop locale.

## Refresh on another computer

The CSV and folder source definitions, including the sales import helper query and product mapping, were updated to reference a shared text parameter, `DatasetPath`, with default `C:\EcommerceDataset`. In Power BI Desktop, open Transform Data → Manage Parameters, set `DatasetPath` to the extracted `dataset` directory (containing the CSV files and `Sales/`), apply changes and refresh. The author refreshed the revised project and the displayed executive KPIs remained unchanged. The project does not use a shared online data endpoint. A refresh on another computer has not been independently tested.
