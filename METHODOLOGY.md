[Overview](README.md) / [Millenium](reports/millenium.md) / [Centurion](reports/centurion.md)

# How I tested the systems

I prepared historical price data in Python, ran batches of tests offline and checked the MQL5 systems in the MetaTrader 5 Strategy Tester. I kept the results separate because the two methods can give different answers.

For example, Millenium's offline simulation estimated **N$170,496** in net profit for the original main period. MT5 reported **N$143,149**. The offline model used fixed spreads and omitted overnight financing and minimum order rounding. I use the MT5 result for that test.

## Sources and checks

| Source | What I used it for | What you can check |
| --- | --- | --- |
| MT5 Strategy Tester summaries and daily closed balances | Millenium's original main and forward results, drawdown and cost check | Sum the net column in the [monthly data](data/millenium-monthly.csv). Add N$120,000 to reconcile the closing balance. July 2026 is partial. |
| Later MT5 summaries | Millenium's later 120,000 ZAR runs, the 10,000 ZAR deposit tests and the later tick windows | The [later Millenium table](data/millenium-later.csv) lists the rounded public figures. |
| Offline validation summaries | Millenium's selection periods and earlier holdout | The [period table](reports/millenium.md#what-changed-outside-the-main-period) labels which data influenced selection. |
| C++ simulation run summaries | Centurion's target counts, elapsed days and balances at the end of each run | Divide the hits in each [annual row](data/centurion-annual.csv) by that year's starts. For the overall rate, sum hits and starts separately before dividing. |
| Later Centurion summaries | Steady, the balance floor, the eight-week scores and the stricter sizing check | The [Steady table](data/centurion-steady.csv) gives the N$500 counts at each extra cost. The [eight-week table](data/centurion-horizon.csv) counts doubles and endings below 20% of the start. |

The public tables contain aggregates. The source code, raw reports and individual trades stay private, so readers can check the arithmetic and cannot rerun the systems from this repository. The original charts remain the first published main tests. The reports now include the later checks as well.

## Restarts and exits

With a matching account login and currency, both current systems can start in manage-only mode when the account is unauthorized for new entries. They can still close their own positions if the terminal is connected and trading permissions allow. Both default to `AllowReal=false`.

After Centurion has traded, a new terminal needs the latest saved run file. If the file is missing, only the original terminal can start a new run without it, and only when there are no open positions or pending orders and the new run number exceeds the last one it remembers. With unresolved state, Centurion manages exits while positions or orders remain. If the account is flat, startup fails.

## Reading the figures

- **Money.** I show amounts in Namibian dollars (N$), treating one South African rand in the tester as N$1. Calculations use the exported precision before display rounding.
- **Costs.** One basis point (bp) is 0.01% of position value. Millenium's main cost check subtracts 1 bp of position value once per completed trade (one-way), keeping the recorded trades and sizes fixed. Centurion reruns the simulation at each additional cost.
- **Median balance on a miss.** For N$500 starts, I used end balances exported to two decimal places. Both default miss counts are even, so I averaged the two middle balances at each cost. The averages of N$12.525 at +0.5 bp and N$11.665 at +1 bp round up to N$12.53 and N$11.67. The Steady miss count at +0.5 bp is odd, so that median is the middle exported balance. The Steady miss count at +1 bp is even, so that median is the average of the two middle balances.
- **Profit factor** divides gross profit by the absolute value of gross loss. Below 1, losses exceeded gains.
- **Drawdown** measures the largest percentage drop from a previous peak. Closed balance excludes open positions. MT5 equity includes them.
- **Centurion.** Weekly starts span 6 January 2013 to 17 May 2026, with gaps between data windows. I count a miss when a run never doubles during its available history. Elapsed days are approximate because the simulator can record a target inside a trade at the start of that trade. Overlapping runs share data and are not independent trials.
- **Later Millenium tests.** The later 120,000 ZAR and 10,000 ZAR windows reuse history I had already seen. A strategy counts as traded if it filled at least once.

## Limits

I used some of the history to choose strategies. Even the out-of-sample checks have limits, which I describe in the reports. The original main MT5 tests used one-minute price bars without execution delays. Later checks used recorded ticks and a 200 ms delay on shorter 2026 windows. Recorded gold ticks began only on 11 December 2026, and several later FX runs discarded recorded ticks and generated substitutes. The original main MT5 tests used a tester leverage high enough that margin never limited entries, matching the leverage reported by a read-only check of the demo account. Lower live leverage can prevent entries that the tests allowed.

Centurion's default preset budgets 45% to 75% of the balance per trade, depending on the strategy. A minimum order can take up to twice that budget, subject to the remaining daily budget and a 95% limit on planned open risk. Actual losses can exceed the planned amount. In the 24 historical MT5 runs, 11 of 285 entries risked more than 75%, and one risked 91.95%. The offline simulator allows exposure up to 1,000 times the balance and omits margin calls and forced liquidations. Added costs cannot capture every difference between a simulation and live execution.

Millenium on 10,000 ZAR is a separate test. Original stops left four strategies unable to trade. Shortened overnight stops restored those trades and raised drawdown. A shorter stop keeps the minimum lot and cuts the distance to the exit, so the trade itself changes. Research changes that improved one late window and reduced long-window profit stayed unpublished as live settings. I compared gold timing with random long entries, and I compared a timed overnight exit with neighboring hours, before leaving those ideas in research.

Centurion's eight-week scores use overlapping weekly starts. I also checked non-overlapping schedules. A high doubling rate can sit next to a high severe-loss rate. I treat endings below 20% of the start as a separate result from a miss on the open-ended test.

The code review covered the trading logic and order handling. It was not an audit of returns.

**These are historical simulations and do not predict future performance. You can lose the entire balance. This is not financial advice.**
