# Millenium and Centurion

I built two automated trading systems in MQL5 for MetaTrader 5. I use Python to prepare the data, C++ to run simulations and the MT5 Strategy Tester to check what the finished systems actually do.

[View Weyulu](https://github.com/TaleniWrld) · Data analyst and automation builder · Windhoek, Namibia

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.png">
  <img src="assets/overview.png" width="100%" alt="In the selection period Millenium grew from N$120,000 to N$263,149. In Centurion's offline test at 0.5 basis points of extra cost, 62.7% reached N$1,000. The median miss left N$12.53.">
</picture>

## Backtest reports

| System | What I tested | Main result | Where it struggled |
| --- | --- | --- | --- |
| [**Millenium**](reports/millenium.md) | Eight strategies across FX, equity indices and metals. How much did costs and the choice of test period change the result? | **+N$143,149** from N$120,000 in MT5, profit factor 1.86, 13.3% max drawdown. | It lost **N$8,152** in the later MT5 test, from October to December 2026. |
| [**Centurion**](reports/centurion.md) | Four strategies across FX and equity indices. How often did a small balance double, how long did it take and what was left when it failed? | **62.7%** of 606 offline runs from N$500 doubled. | At 0.5 basis points of extra cost, **226 of 606** runs from N$500 missed the target. The median loss on those runs was **97.5%**. |

## What I checked

- **Data and costs.** I compared the offline estimates with MT5, tested additional trading costs and kept the weaker periods in the reports.
- **Order handling.** Both systems default to demo trading, check the account, require a protective stop on each order and guard against duplicate orders.
- **Restarts.** A separate code review flagged problems with saved state. I changed how the systems recover after a restart and retested them.

[Methods and data sources](METHODOLOGY.md) · [Monthly balances](data/millenium-monthly.csv) · [Annual target counts](data/centurion-annual.csv)

The systems are closed source. I publish aggregate results here and keep the trading rules, code and execution records private. [All rights reserved](LICENSE).

**These are historical simulations. They do not show live returns or predict future results. This is not financial advice.**
