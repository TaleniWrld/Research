[Overview](../README.md) / [Methods](../METHODOLOGY.md) / [Millenium](millenium.md) / [Gold News](gold-news.md)

# Centurion

Centurion runs four strategies across FX and equity indices. It tries to double a small balance, then stops. The system has no deadline. Each simulation can only run as far as its historical data allows. The default risk budgets range from 45% to 75% of the balance per trade. A minimum order can raise planned risk to 95%.

The default preset is the original offline test below. A later Steady preset uses lower risk, turns one FX strategy off and aims for the same double. I kept Steady as a separate preset.

**The cost of missing the target stayed high.** Of 606 offline runs starting with N$500 at 0.5 basis points of extra cost, 380 default runs reached N$1,000. The other 226 finished with a median of **N$12.53**. That is a loss of about **97.5%**. Steady reached the target more often and still left a median of **N$17.64** on a miss.

## How long the default took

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

## Steady, a slower preset

Steady was chosen on the same history as the default, so its higher hit rate is optimistic. From N$500 at 0.5 basis points of extra cost, **489 of 606** runs doubled (**80.7%**). The median hit took **15.4 days**, against **4.3 days** for the default. Ninety percent of Steady hits needed **93 days**.

| From N$500 | Default +0.5 bp | Steady +0.5 bp | Default +1 bp | Steady +1 bp |
| --- | ---: | ---: | ---: | ---: |
| Within 7 days | 41.6% | 23.6% | 39.6% | 23.3% |
| Within 14 days | 52.8% | 39.4% | 50.5% | 37.8% |
| Within 28 days | 58.9% | 54.8% | 56.1% | 51.3% |
| Reached by end of data | 62.7% | **80.7%** | 59.1% | **76.2%** |
| Median time on a hit | 4.3 days | 15.4 days | 4.0 days | 15.0 days |
| Median balance on a miss | N$12.53 | **N$17.64** | N$11.67 | **N$18.24** |

From 21 December 2025, 16 of 22 weekly starts doubled with Steady, against 7 of 22 with the default. In July–December 2026, 14 of 15 starts doubled, against 8 of 15. Those starts overlap heavily. At N$200 the gain was smaller: 71.1% against 60.7% at 0.5 bp.

[Check the Steady counts](../data/centurion-steady.csv)

## A balance floor

I also tested a floor that ends a run once the account is flat and the balance is at or below 20% of the start. A trade can still take the balance below that level. The floor is off by default.

| From N$500 at +0.5 bp | Reached target | Median balance on a miss |
| --- | ---: | ---: |
| Default, no floor | 62.7% | N$12.53 |
| Default, 20% floor | 58.1% | N$71.35 |
| Steady, no floor | 80.7% | N$17.64 |
| Steady, 20% floor | 71.1% | N$83.53 |

The floor keeps more of a failed run and gives up some recoveries.

## MT5 Strategy Tester sample

I started 24 separate N$500 default tests at four-week intervals from 7 July 2024 to 12 April 2026. Each had up to 70 days of history.

MT5 recorded **15 target hits in 24 runs (62.5%)**. The median time among hits was **3.43 days**. The 9 remaining runs ended with a median of **N$16.14**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/centurion-mt5-dark.png">
  <img src="../assets/centurion-mt5.png" width="100%" alt="Ending balances for 24 MT5 tests. The tester recorded 15 target hits. The other 9 runs had a median ending balance of N$16.14.">
</picture>

This is a shorter, more recent sample with different start dates and no extra cost, so its hit rate is not directly comparable with the offline results.

On 12 of those N$500 starts, from July 2024 to March 2026, Steady doubled **11** times and the default doubled **7**. Two Steady hits took 117 and 165 days and fell more than 90% along the way.

## Doubling is only one score

A hit can still be a deep loss along the way. Of the 24 default MT5 runs, 15 reached the target, but only **8** reached it with equity drawdown below 50%.

I then scored both presets on a common eight-week horizon, so an early start did not get years to recover while a late start had weeks. Ending below 20% of the start counted as a severe loss. The 20% line is a measurement. The presets have no default deadline.

| Start | Extra cost | Preset | Doubled | Ended below 20% |
| --- | ---: | --- | ---: | ---: |
| N$300 | 0.5 bp | Default | 383 of 604 | 213 of 604 |
| N$300 | 0.5 bp | Steady | 366 of 604 | 120 of 604 |
| N$500 | 0.5 bp | Default | 370 of 604 | 221 of 604 |
| N$500 | 0.5 bp | Steady | 405 of 604 | 107 of 604 |
| N$300 | 1 bp | Default | 368 of 604 | 231 of 604 |
| N$300 | 1 bp | Steady | 351 of 604 | 136 of 604 |
| N$500 | 1 bp | Default | 349 of 604 | 247 of 604 |
| N$500 | 1 bp | Steady | 383 of 604 | 127 of 604 |

At N$500 and 0.5 bp, Steady added 35 doubles and avoided 114 severe losses. At N$300 it traded 17 doubles for 93 fewer severe losses. Even Steady had a median closed drawdown above 50% in these pooled comparisons. Intratrade equity can fall further.

Turning off one FX strategy on the default preset did not reduce severe losses. At N$300 and 0.5 bp that change moved severe losses from 213 to 220 of 604. The Steady result came from the whole allocation, not from that one switch. Removing the overnight FX sell from Steady saved a few severe losses and gave up many doubles.

On four selected 2026 MT5 starts, Steady doubled all four runs at both N$300 and N$500. The default doubled three of four. The March default runs ended at **N$13.93** and **N$12.94**. Steady ended those same March starts at **N$606.94** and **N$1,006.24**, after taking minimum-lot trades above the listed budget. The sample was chosen to include a known miss, so it does not estimate the odds of doubling.

[Check the eight-week scores](../data/centurion-horizon.csv)

## The weak stretch in early 2026

The five MT5 default runs starting from December 2025 onward all missed. The offline simulation missed on the same five dates. Across 22 weekly offline starts from 21 December 2025, **7 doubled (32%)**, compared with 78% earlier in the same data period.

Spreads were no higher than before. The two FX strategies lost money on average during this stretch, while the index strategies stayed positive. Similar stretches appear earlier in the history: about 7% of 20-start windows had seven or fewer hits. In a separate offline period from July to December 2026, 8 of 15 default starts doubled.

## How sensitive it was to execution

I reran eight 2026 default starts on recorded tick data with a 200 ms delay on each order. All eight ended the same way as on one-minute bars: seven hits and one miss. One hit took about six days longer. I chose most of these starts from dates that had succeeded offline, so this sample tests execution only.

A later tick check started N$500 and N$300 runs on 18 October 2026. Both Default and Steady doubled. Default reached the target in about 5 days. Steady took about 23 days. That window does not measure a failed attempt.

I also tested a stricter sizing rule on Steady. It skipped a trade when the broker minimum would exceed the strategy budget. On eight tick starts, Steady doubled all eight. The stricter rule doubled six. The two March starts ended at **N$79.20** and **N$115.21**, with drawdown above 80%. Steady had doubled those same March starts in about 5.6 days by taking minimum-lot trades above the listed budget. I left the stricter rule in research.

The tester discarded recorded FX ticks in most of the later 2026 runs. October was the clean start. A report that shows 100% history quality can still have used generated prices for missing minutes.

Sources · MT5 Strategy Tester run summaries and C++ simulation results by start date, initial balance and cost. [Read the methodology](../METHODOLOGY.md).

*High risk of losing the entire balance. Historical simulations only. This is not financial advice.*
