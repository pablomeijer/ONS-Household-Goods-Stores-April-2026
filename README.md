# ONS Household Goods Stores: April 2026 source data

Public data used to nowcast the ONS Retail Sales Index for Household Goods
Stores (Volume, Seasonally Adjusted, series EAPY) for April 2026.

All files are kept in their original downloaded format. The folder structure
is by data source.

## Folders

### `ons-retail-sales-index/`
Full ONS Retail Sales Index time-series dataset (DRSI). The target series is
EAPY: *Household goods stores, volume, seasonally adjusted, index 2022 = 100*.
Other series in the file cover food, clothing, non-food, etc.

Source: https://www.ons.gov.uk/businessindustryandtrade/retailindustry/datasets/retailsales

### `google-trends/`
Monthly UK interest-over-time for 13 home-improvement search queries from
January 2018 to April 2026. Each value is 0-100, scaled relative to that
query's own peak over the requested window. One CSV per query.

Queries: home improvement, home renovation, bathroom renovation, bathroom
tiles, kitchen renovation, kitchen tiles, flooring, paint colours, garden
decking, loft conversion, extension cost, planning permission, find a builder.

Source: https://trends.google.com (region: United Kingdom).

### `gfk-consumer-confidence/`
UK GfK Consumer Confidence Barometer, headline index, monthly. Negative
values indicate net pessimism.

### `hmrc-property-transactions/`
HMRC monthly UK residential property transactions for properties valued
£40,000 or above. The workbook contains both seasonally adjusted and
not-seasonally-adjusted series, plus a provisional flag.

Source: https://www.gov.uk/government/statistics/monthly-property-transactions-completed-in-the-uk-with-value-40000-or-above

### `met-office-sunshine/`
UK areal monthly total bright sunshine hours from HadUK-Grid, 1910 to present.
Used to compute a seasonal anomaly (April hours minus the 1991-2020 April mean).

Source: https://www.metoffice.gov.uk/pub/data/weather/uk/climate/datasets/Sunshine/date/UK.txt

### `epc-lodgements/`
Monthly count of domestic Energy Performance Certificate lodgements in
England and Wales. Aggregated by lodgement date from the MHCLG bulk
register (~29.4 million certificates). Only the monthly counts are stored
here because the raw register is ~6 GB.

Source: https://epc.opendatacommunities.org/

## Licence

All data is publicly available under the Open Government Licence or
equivalent public-data terms. Google Trends data is provided under
Google's Terms of Service for personal and educational use.
