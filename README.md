# Tariffquake

What did the April 2025 tariff shock do to the UK's biggest companies, and how fast did the index recover? This Excel workbook analyses 104 trading days, from 1 April to 29 August 2025.

![Daily closing level](figures/closing-level.png)

## What I found

- **Fear came in one burst.** Daily volatility was 2.06% in April and between 0.32% and 0.50% in every later month.
- **The recovery was strong.** The index rose 21% from its low of 7,679 on 9 April to 9,321 on 22 August.
- **Trading was busiest when prices were lowest.** Volume peaked at 2.0 billion shares on 7 April. Price and volume had a correlation of -0.51.

![Volatility by month](figures/monthly-volatility.png)

## What's here

| Path | Contents |
|---|---|
| [`tariffquake.xlsx`](tariffquake.xlsx) | Data, statistics, monthly summary and charts |
| [`figures/`](figures) | The four charts as images |

Open the workbook in Excel 2019 or later. Every statistic is a live formula, so replacing the rows on the *Data* sheet updates the results for the same 104 rows.

## Limits

Five months is a short window chosen around one event. The index excludes dividends, and correlation doesn't show that low prices caused the heavy trading.

Prices come from [Investing.com](https://www.investing.com/indices/uk-100-historical-data). This is not financial advice.
