[Overview](../README.md) / [Methods](../METHODOLOGY.md) / [Millenium](millenium.md)

# Centurion

Centurion runs four strategies across FX and equity indices. It tries to double a small balance, then stops. The system has no deadline. Each simulation can only run as far as its historical data allows. The default risk budgets range from 45% to 75% of the balance per trade. A minimum order can raise planned risk to 95%.

The figures below come from earlier simulations and tester runs. They do not verify the current Centurion build or its [restart behavior](../METHODOLOGY.md#restarts-and-exits).

**The cost of missing the target was high.** Of 606 offline runs starting with N$500 at 0.5 basis points of extra cost, 380 reached N$1,000. The other 226 finished with a median of **N$12.53**. That is a loss of about **97.5%**.

## How long it took

I ran the same weekly starts twice, changing only the extra cost. Each column uses all 606 starts for its percentages. The median time includes only runs that reached the target.

| From N$500 to N$1,000 | +0.5 bp | +1 bp |
| --- | ---: | ---: |
| Within 7 days | 41.6% | 39.6% |
| Within 14 days | 52.8% | 50.5% |
| Within 28 days | 58.9% | 56.1% |
| Reached by end of data | **380 (62.7%)** | **358 (59.1%)** |
| Median time on a hit | 4.33 days | 4.04 days |
| Missed by end of data | 226 | 248 |
| Median balance on a miss | **N$12.53** | **N$11.67** |

The higher cost produced 22 fewer hits. Its shorter median describes a smaller group of successful runs.

## How much the start year mattered

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/centurion-annual-dark.png">
  <img src="../assets/centurion-annual.png" width="100%" alt="Annual share of N$500 runs reaching N$1,000 under both cost assumptions. At 0.5 bp the rate ranged from 79.5% in 2018 to 35.0% in the partial 2026 sample.">
</picture>

In 2018, 35 of 44 starts reached the target under both cost assumptions. In the partial 2026 sample, only 7 of 20 did. The last start was 17 May 2026. The windows overlap, so consecutive starts often share market history.

Higher costs can occasionally turn a miss into a hit. Lot rounding can change the size of the next trade and the path of the run. In 2022, 32 of 43 N$500 starts hit the target at +0.5 bp and 35 of 43 at +1 bp. Four misses became hits and one hit became a miss.

[Check the annual counts](../data/centurion-annual.csv)

## Other starting balances

I repeated the same 606 starts at each balance. The target was always twice the starting balance.

| Start | Target | Reached at +0.5 bp | Reached at +1 bp |
| ---: | ---: | ---: | ---: |
| N$200 | N$400 | 60.7% | 59.1% |
| N$300 | N$600 | 64.7% | 62.2% |
| N$500 | N$1,000 | 62.7% | 59.1% |
| N$1,000 | N$2,000 | 64.2% | 59.7% |
| N$2,000 | N$4,000 | 64.9% | 59.4% |
| N$5,000 | N$10,000 | 66.0% | 59.6% |

## MT5 Strategy Tester sample

I started 24 separate N$500 tests at four-week intervals from 7 July 2024 to 12 April 2026. Each had up to 70 days of history.

MT5 recorded **15 target hits in 24 runs (62.5%)**. The median time among hits was **3.43 days**. The 9 remaining runs ended with a median of **N$16.14**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/centurion-mt5-dark.png">
  <img src="../assets/centurion-mt5.png" width="100%" alt="Ending balances for 24 MT5 tests. The tester recorded 15 target hits. The other 9 runs had a median ending balance of N$16.14.">
</picture>

This is a shorter, more recent sample with different start dates and no extra cost, so its hit rate is not directly comparable with the offline results.

## The weak stretch in early 2026

The five MT5 runs starting from December 2025 onward all missed. The offline simulation missed on the same five dates. Across 22 weekly offline starts from 21 December 2025, **7 doubled (32%)**, compared with 78% earlier in the same data period.

Spreads were no higher than before. The two FX strategies lost money on average during this stretch, while the index strategies stayed positive. Similar stretches appear earlier in the history: about 7% of 20-start windows had seven or fewer hits. In a separate offline period from July to December 2026, 8 of 15 starts doubled.

## How sensitive it was to execution

I reran eight 2026 starts on recorded tick data with a 200 ms delay on each order. All eight ended the same way as on one-minute bars: seven hits and one miss. One hit took about six days longer. I chose most of these starts from dates that had succeeded offline, so this sample tests execution only.

Sources · MT5 Strategy Tester run summaries and C++ simulation results by start date, initial balance and cost. [Read the methodology](../METHODOLOGY.md).

*High risk of losing the entire balance. Historical simulations only. This is not financial advice.*
