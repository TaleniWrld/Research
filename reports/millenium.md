[Overview](../README.md) / [Methods](../METHODOLOGY.md) / [Centurion](centurion.md)

# Millenium

Millenium runs eight strategies across FX, equity indices and metals. I wanted to know whether the portfolio still made money after adding costs and testing other periods.

**The period I used to choose the strategies earned N$143,149 in MT5. The later MT5 test lost N$8,152.** The first result is optimistic because I used that history during development.

The charts and tables come from earlier tests. They do not verify the current Millenium build or its [manage-only exits](../METHODOLOGY.md#restarts-and-exits).

## What happened in MT5

The main test started on 1 July 2024 with N$120,000. The tester's end date was 15 July 2026, so the last day included was 14 July.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/millenium-balance-dark.png">
  <img src="../assets/millenium-balance.png" width="100%" alt="The closed balance rose to N$263,149 in MT5. Deducting one extra basis point per trade lowered it to N$242,728. Both curves dipped in early 2026.">
</picture>

| Main test | Result |
| --- | ---: |
| Net profit | +N$143,149 |
| Profit factor | 1.86 |
| Maximum equity drawdown | 13.29% |
| Winning trades | 502 of 871 (57.6%) |
| Worst month | July 2024 (−N$7,121) |

I counted 502 of 871 trades as wins because their net profit after swap, commission and fees was above zero. The MT5 summary counts 504 wins, including two break-even trades.

The chart tracks closed trades. The drawdown includes open positions, so the curve alone understates the risk.

I deducted another basis point of position value from every completed trade. That took **N$20,421** off the result, leaving **N$122,728** in net profit. This check keeps the recorded trades and position sizes fixed.

[Check the monthly balances and costs](../data/millenium-monthly.csv)

## Where the profit came from

All eight strategies made money in the main test before the extra cost. Equity indices contributed just over half of the total.

| Asset class | Net profit |
| --- | ---: |
| Equity indices | +N$72,780 |
| Metals | +N$46,439 |
| FX | +N$23,931 |

The three amounts are rounded separately, so they add up to N$1 more than the rounded total.

## What changed outside the main period

| Period | Test and use | Net result | Profit factor | Max drawdown |
| --- | --- | ---: | ---: | ---: |
| 2018–2019 | Offline · partial holdout | +N$33,008 | 1.14 | 10.0% |
| 2020–2021 | Offline · selection | +N$80,911 | 1.48 | 7.5% |
| 2022–March 2024 | Offline · selection | +N$125,054 | 1.58 | 7.3% |
| 12 Oct–24 Dec 2026 | MT5 · forward check | **−N$8,152** | **0.55** | **9.79%** |

I used both selection windows to choose the final strategies. Offline drawdown uses closed balances, while MT5 measures equity. The windows differ in length and each starts a separate test.

**2018–2019.** I froze the final rules before this check. An earlier screen had included some of this history, so the holdout was only partly unseen. With the extra basis point, net profit fell to **N$6,658** and drawdown rose to **15.1%**.

**October–December 2026.** I had seen this window once with an earlier build. Index history was incomplete at the start, and minimum order sizes prevented some trades. The portfolio lost money even before I added any extra cost.

## How sensitive it was to execution

I reran six of the eight strategies on recorded tick data with a 200 ms delay on each order. Tick history was unavailable for the other two.

| Window | One-minute bars | Real ticks + 200 ms |
| --- | ---: | ---: |
| 5 Jan–1 Apr 2026 | +N$11,378 | +N$11,535 |
| 1 Apr–15 Jul 2026 | +N$4,986 | +N$4,950 |
| 12 Oct–24 Dec 2026 | +N$3,134 | +N$2,988 |
| **Total** | **+N$19,498** | **+N$19,474** |

The more realistic fills changed the total by N$24. These figures leave out two strategies, including the one behind most of the forward-test loss, so they only show how execution affected the remaining six.

Source · MT5 Strategy Tester summaries, daily closed balances and offline validation summaries. [Read the methodology](../METHODOLOGY.md).

*Historical simulations only. This is not financial advice.*
