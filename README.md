# Millenium and Centurion

I built two automated trading systems in MQL5 for MetaTrader 5. I used Python to prepare the data, C++ to run simulations and the MT5 Strategy Tester to check earlier versions.

[View Weyulu](https://github.com/TaleniWrld) · Data analyst and automation builder · Windhoek, Namibia

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.png">
  <img src="assets/overview.png" width="100%" alt="In the selection period Millenium grew from N$120,000 to N$263,149. In Centurion's offline test at 0.5 basis points of extra cost, 62.7% reached N$1,000. The median miss left N$12.53.">
</picture>

## Backtest reports

The charts and tables come from earlier tests. They do not verify the current releases, Millenium 1.26 and Centurion 2.25.

| System | What I tested | Main result | Where it struggled |
| --- | --- | --- | --- |
| [**Millenium**](reports/millenium.md) | Eight strategies across FX, equity indices and metals. How much did costs and the choice of test period change the result? | **+N$143,149** from N$120,000 in MT5, profit factor 1.86, 13.3% max drawdown. | It lost **N$8,152** in the later MT5 test, from October to December 2026. |
| [**Centurion**](reports/centurion.md) | Four strategies across FX and equity indices. How often did a small balance double, how long did it take and what was left when it failed? | **62.7%** of 606 offline runs from N$500 doubled. | At 0.5 basis points of extra cost, **226 of 606** runs from N$500 missed the target. The median loss on those runs was **97.5%**. |

## How I tested them

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/process-dark.png">
  <img src="assets/process.png" width="100%" alt="Four steps: Python prepares price data, C++ runs simulations, MQL5 builds the system and MT5 verifies it. Differences found in MT5 go back into the simulation.">
</picture>

## What I checked

- **Data and costs.** I compared the offline estimates with MT5, tested additional trading costs and kept the weaker periods in the reports.
- **Order handling.** Both systems require a protective stop and guard against duplicate orders. On a chart, they require a matching account login and currency. Both default to `AllowReal=false`, which blocks new real-account entries. They can still manage exits on existing positions when trading permissions allow.
- **Risk.** Centurion’s default strategies budget 45% to 75% of the balance per trade. A minimum order can raise planned risk to 95%.
- **Restarts.** After Centurion has traded, moving to another terminal requires restoring its saved run file. The [methods](METHODOLOGY.md#restarts-and-exits) explain how the systems handle blocked entries.

## What I learned along the way

Before settling on these two, I built several other versions and retired them.

- **Concentration hides weakness.** An earlier portfolio earned 83% of its profit from one asset class. Once I added a small extra cost, the rest of it lost money. Millenium spreads that risk across eight strategies.
- **One metric can mislead.** Tuning a short-term version for the highest median made the typical result look better, while the share of runs that lost more than half the balance rose from 1 in 53 to 12 in 53.
- **Fast growth came with deep falls.** A continuous compounding version had a typical largest fall of 82% within a year in simulation. I kept that level of risk out of the long-running portfolio.
- **Ambitious targets fail often.** An earlier target system aimed for more than three times the starting balance and succeeded in about one run in three. Centurion aims for double.

[Methods and data sources](METHODOLOGY.md) · [Monthly balances](data/millenium-monthly.csv) · [Annual target counts](data/centurion-annual.csv)

The systems are closed source. I publish aggregate results here and keep the trading rules, code and execution records private. [All rights reserved](LICENSE).

**These are historical simulations. They do not show live returns or predict future results. This is not financial advice.**
