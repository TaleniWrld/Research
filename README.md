# Millenium, Centurion and Gold News

I built automated trading systems in MQL5 for MetaTrader 5. For Millenium and Centurion I used Python to prepare the data, C++ to run simulations and the MT5 Strategy Tester to check the builds. CPI Follow and NFP Reversal are gold experts around two U.S. news releases. Their published figures are offline deposit tests.

[View Weyulu](https://github.com/TaleniWrld) · Data analyst and automation builder · Windhoek, Namibia

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.png">
  <img src="assets/overview.png" width="100%" alt="In the selection period Millenium grew from N$120,000 to N$263,149. In Centurion's offline test at 0.5 basis points of extra cost, 62.7% reached N$1,000. The median miss left N$12.53.">
</picture>

## Backtest reports

The charts show the original main tests. The reports also cover the later checks that changed how I read those results.

| System | What I tested | Main result | Where it struggled |
| --- | --- | --- | --- |
| [**Millenium**](reports/millenium.md) | Eight strategies across FX, equity indices and metals. How much did costs, the deposit and the test period change the result? | **+N$143,149** from N$120,000 in the original MT5 main test, profit factor 1.86, 13.3% max drawdown. A later 120,000 ZAR run of the current settings made **+N$122,555**. | The later 120,000 ZAR test lost **N$7,096** from October to December 2026. On 10,000 ZAR, shortened overnight stops let every strategy trade, then the same late window lost **N$858** with **32.43%** drawdown. |
| [**Centurion**](reports/centurion.md) | Four strategies across FX and equity indices. How often did a small balance double, how deep did the path go and what was left when it failed? | The default preset doubled **62.7%** of 606 offline runs from N$500. The Steady preset doubled **80.7%**, with a median hit of **15.4 days**. On an eight-week score, Steady ended below 20% of a N$500 start in **107 of 604** runs, against **221** for the default. | At 0.5 basis points of extra cost, a default miss from N$500 left a median of **N$12.53**. A Steady miss left a median of **N$17.64**. Of 24 default MT5 runs, 15 hit the target, but only 8 did so with drawdown below 50%. |
| [**CPI Follow and NFP Reversal**](reports/gold-news.md) | Two gold experts around the monthly CPI and Employment Situation releases. What did a fresh small deposit do, and what happened if one account kept trading? | A fresh N$500 deposit finished up on **18 of 33** trades. The median finish was **N$930.79** and the average was **N$599.69**. | One N$500 account left running had **N$7.76** after the first trade. From 2025, 3 of 8 fresh N$500 trades finished up, with a median of **N$111.03**. Extra slippage hit NFP Reversal harder than CPI Follow. |

## Gold news deposits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/goldnews-ends-dark.png">
  <img src="assets/goldnews-ends.png" width="100%" alt="Thirty-three fresh N$500 gold-news deposits. Eighteen finished above N$500. Fifteen finished below it, many of them close to zero.">
</picture>

## How I tested them

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/process-dark.png">
  <img src="assets/process.png" width="100%" alt="Four steps: Python prepares price data, C++ runs simulations, MQL5 builds the system and MT5 verifies it. Differences found in MT5 go back into the simulation.">
</picture>

The process chart is the Millenium and Centurion path. The gold-news figures come from an offline replay of saved quotes, not from that MT5 check.

## What I checked

- **Data and costs.** I compared the Millenium and Centurion offline estimates with MT5, tested additional trading costs and kept the weaker periods in the reports. The gold-news test adds a higher slippage setting and keeps the later 2025–26 trades in the report.
- **Order handling.** Millenium and Centurion require a protective stop and guard against duplicate orders. On a chart, they require a matching account login and currency. Both default to `AllowReal=false`, which blocks new real-account entries. They can still manage exits on existing positions when trading permissions allow. CPI Follow and NFP Reversal default to observation only.
- **Risk.** Centurion’s default strategies budget 45% to 75% of the balance per trade. A minimum order can raise planned risk to 95%. Millenium can take a minimum lot when the stop loss stays within 10% of the sizing balance and the shared index budget. CPI Follow and NFP Reversal use the whole deposit on each trade, sized as if leverage were 1:500.
- **Restarts.** After Centurion has traded, moving to another terminal requires restoring its saved run file. The [methods](METHODOLOGY.md#restarts-and-exits) explain how the systems handle blocked entries.

## What I learned along the way

Before settling on the current systems, I built several earlier Millenium and Centurion versions and retired them.

- **Concentration hides weakness.** An earlier Millenium portfolio earned 83% of its profit from one asset class. Once I added a small extra cost, the rest of it lost money. Millenium spreads that risk across eight strategies.
- **One metric can mislead.** Tuning an earlier short-horizon Millenium for the highest median made the typical result look better, while the share of runs that lost more than half the balance rose from 1 in 53 to 12 in 53.
- **Fast growth came with deep falls.** An earlier continuous Millenium had a typical largest fall of 82% within a year in simulation. I kept that level of risk out of the long-running portfolio.
- **Ambitious targets fail often.** An earlier Centurion aimed for more than three times the starting balance and succeeded in about one run in three. Centurion aims for double.
- **A smaller account is a different system.** On 10,000 ZAR, original Millenium stops left four strategies unable to trade. Shortening some overnight stops restored those trades and raised drawdown.
- **A hit rate can hide the path.** Centurion can double and still fall more than halfway along the way. I now score severe losses beside the doubling rate.
- **Timing is not the same as exposure.** On the small Millenium account, gold's long-window timing was often matched by random long entries. The late gold loss was worse than most of those random schedules.
- **One good window is not a new rule.** An earlier exit and a new intraday index rule helped one Millenium window and failed or stayed unconfirmed in another. I left both out of the live settings.
- **A fresh deposit is not a running account.** Restarting N$500 before every gold-news trade made the middle finish look close to a double. Leaving one N$500 account running left N$7.76 after the first trade.

[Methods and data sources](METHODOLOGY.md) · [Monthly balances](data/millenium-monthly.csv) · [Later Millenium checks](data/millenium-later.csv) · [Annual target counts](data/centurion-annual.csv) · [Steady counts](data/centurion-steady.csv) · [Eight-week scores](data/centurion-horizon.csv) · [Gold-news deposits](data/goldnews-deposits.csv) · [Gold-news experts](data/goldnews-events.csv) · [Gold-news ending balances](data/goldnews-ends.csv)

The systems are closed source. I publish aggregate results here and keep the trading rules, code and execution records private. The gold-news ending balances are listed without dates, prices or order records. [All rights reserved](LICENSE).

**These are historical simulations. They do not show live returns or predict future results. This is not financial advice.**
