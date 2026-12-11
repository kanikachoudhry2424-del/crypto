# Crypto Market Data Analysis

This project contains cryptocurrency market data sourced from CoinGecko and a Power BI report used to analyze the top coins by market capitalization.

## Overview

The analysis explores:

- Market capitalization ranking
- Current cryptocurrency prices
- 24-hour market value changes
- Percentage changes across selected time periods
- Coin names, symbols, and logos
- A combined total for the selected market values

## Data Source

The raw data was collected from the CoinGecko public API:

<https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=market_cap_desc&per_page=100&page=1&price_change_percentage=24h,7d&authuser=1>

The API request returns the top 100 coins by market capitalization in US dollars, including 24-hour and seven-day price-change fields.

> Cryptocurrency values are market data and may change frequently. Check the source API or refresh the report before using the figures for decisions.

## Project Structure

```text
crypto/
|-- raw_data/
|   |-- cleandata_set.xlsx
|   `-- raw_data_url
|-- analysis/
|   `-- market powerbi.pbix
|-- results/
|   `-- Screenshot 2026-12-11 142518.png
|       Screenshot 2026-12-11 142548.png
|       Screenshot 2026-12-11 142652.png
|       Screenshot 2026-12-11 142840.png
|       Screenshot 2026-12-11 142848.png
|       Screenshot 2026-12-11 142902.png
`-- README.md
```

## Files

| File | Description |
| --- | --- |
| `raw_data/cleandata_set.xlsx` | Cleaned dataset used by the Power BI report |
| `raw_data/raw_data_url` | CoinGecko API endpoint used to obtain the source data |
| `analysis/market powerbi.pbix` | Power BI report containing the cryptocurrency visualizations |
| `results/*.png` | Screenshots of the report and its key views |

## Power BI Report

Open `analysis/market powerbi.pbix` in Microsoft Power BI Desktop.

The report includes views for:

- **Market Cap:** Ranks coins and compares market capitalization and 24-hour market-cap change
- **Price Table:** Lists cryptocurrency names and current prices
- **Total Amount:** Displays the combined value for the currently selected data
- **Coin Filters:** Allows users to filter the report by individual cryptocurrency

## Updating the Data

1. Open the CoinGecko endpoint listed above in a browser or API client.
2. Export or save the returned JSON data.
3. Transform the fields as required and update `raw_data/cleandata_set.xlsx`.
4. Open `analysis/market powerbi.pbix` in Power BI Desktop.
5. Use **Refresh** to load the updated values.
6. Verify that data types and currencies remain in US dollars.

## Typical Fields

The source dataset commonly contains fields such as:

- `id`
- `symbol`
- `name`
- `image`
- `current_price`
- `market_cap`
- `market_cap_rank`
- `market_cap_change_24h`
- `market_cap_change_percentage_24h`

Exact field availability can vary as the CoinGecko API changes.

## Requirements

- Microsoft Power BI Desktop
- Access to the CoinGecko API for refreshes
- Microsoft Excel for editing the cleaned workbook
