[Overview](../README.md) / [Methods](../METHODOLOGY.md) / [Centurion](centurion.md) / [Gold News](gold-news.md)

# Millenium

Millenium runs eight strategies across FX, equity indices and metals. I wanted to know whether the portfolio still made money after adding costs, testing other periods and changing the deposit.

**The original period I used to choose the strategies earned N$143,149 in MT5. The later 120,000 ZAR check of the current settings made N$122,555 over the same long window and lost N$7,096 from October to December 2026.** The first result is optimistic because I used that history during development.

The chart and the first tables are the original main test. The later sections report the checks that came after it.

## What happened in the original MT5 test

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
| 12 Oct–24 Dec 2026 | MT5 · original forward check | **−N$8,152** | **0.55** | **9.79%** |

I used both selection windows to choose the final strategies. Offline drawdown uses closed balances, while MT5 measures equity. The windows differ in length and each starts a separate test.

**2018–2019.** I froze the final rules before this check. An earlier screen had included some of this history, so the holdout was only partly unseen. With the extra basis point, net profit fell to **N$6,658** and drawdown rose to **15.1%**.

**October–December 2026.** I had seen this window once with an earlier Millenium build. Index history was incomplete at the start, and minimum order sizes prevented some trades. The portfolio lost money even before I added any extra cost.

## Later 120,000 ZAR checks

A later isolated MT5 run used the current settings on the same long window. It took **892** trades and made **+N$122,555**, with profit factor **1.67** and **14.99%** equity drawdown. The later October–December window lost **N$7,096** on **84** trades, with **8.88%** drawdown.

Those later figures differ from the original main and forward tests because the later build can take a minimum lot when the stop loss stays within the sizing caps. I keep the original chart because that is the published main test. The later run is the closer reading of the current 120,000 ZAR settings on history I had already seen.

A research change that counted open index risk and left gold stops unshortened barely moved the long 120,000 ZAR result, to **+N$123,075**. The same change made the late window worse, at **−N$8,339**. I left that change in research.

## A 10,000 ZAR account

From 5 January to 15 July 2026, original stops on a 10,000 ZAR deposit traded **4 of 8** strategies and made **+N$621**, with **9.66%** drawdown. Gold and the three overnight index strategies could not buy the broker minimum lot inside the risk caps. From 40,000 ZAR all eight strategies traded in that window.

I then tested a 10,000 ZAR preset that can shorten some overnight stops so the minimum lot fits. All eight strategies traded.

| Window | Stops | Strategies | Trades | Net result | Max drawdown |
| --- | --- | ---: | ---: | ---: | ---: |
| 1 Jul 2024–15 Jul 2026 | Shortened overnight | 8 of 8 | 921 | +N$19,146 | 28.54% |
| 5 Jan–15 Jul 2026 | Original | 4 of 8 | 180 | +N$621 | 9.66% |
| 5 Jan–15 Jul 2026 | Shortened overnight | 8 of 8 | 233 | +N$3,648 | 14.31% |
| 12 Oct–24 Dec 2026 | Original | 4 of 8 | 63 | +N$172 | 5.44% |
| 12 Oct–24 Dec 2026 | Shortened overnight | 8 of 8 | 87 | **−N$858** | **32.43%** |

In the late window with shortened stops, all six gold trades lost money. Together they lost **N$2,548**. The shorter stop changes the trade: a position that used to ride through a reversal can close at a loss.

A later research candidate kept the original gold stops and counted open index risk. On 10,000 ZAR it made **+N$1,715** in the late window with **11.62%** drawdown, and **+N$9,731** over the long window with **20.50%** drawdown. The long result was about half the shortened-stop book because gold rarely traded. I left that candidate in research.

## What the later checks changed

**A shorter stop is a different trade.** On the 10,000 ZAR book with shortened overnight stops, the median fitted stop kept only part of the original minimum-lot risk: about 29% on one index overnight strategy, 10% on another, 18% on a third and 30% on gold. In the late window the gold figure fell to about 12%. The order still used the minimum lot. The protective stop sat much closer, so a reversal that the original stop would have survived could close the trade at a loss.

**Gold fitting decided both the long profit and the late loss.** On 10,000 ZAR, turning only gold fitting off left two long-window gold trades and none in the late window. Long net fell from **+N$19,146** to **+N$10,988**, and drawdown fell from **28.54%** to **20.51%**. Late net rose from **−N$858** to **+N$1,589**, and drawdown fell from **32.43%** to **11.62%**. Removing the late window's best week still left that gold-unfitted book at **−N$108**.

**Subtracting gold trades is not the same as removing gold from the book.** In the late shortened-stop run, gold itself lost **N$2,548**. Taking gold out of the book improved the full result by **N$2,447**. The other trades changed once gold was gone. In the long run, gold earned **N$8,247** and accounted for 43% of that book's net gain.

**Gold timing did not clearly beat simply being long.** I replayed the actual 10,000 ZAR gold buys against random long entries with the same stop width, weekday and quarter. Over the long window the actual trades made **+19.15R**. The random median was **+17.66R**, and 4,444 of 10,000 random schedules matched or beat the actual result. In the late window the actual trades made **−5.31R**, against a random median of **−2.77R**. One R is the entry-to-stop distance. These checks ignore later sizing and the other markets.

**One overnight index strategy earned most of its gain before mid-morning.** On the long 10,000 ZAR index-fit book, that strategy's price profit was positive up to a mid-morning New York mark and negative after it, in both halves of the sample. A timed exit at that hour raised the all-fit long book from **+N$19,146** to **+N$20,554** and lowered drawdown from **28.54%** to **21.45%**. Neighboring hours also beat the control. The four later trades in that strategy were too few to confirm the exit. The other US index overnight strategy still earned after the same mark, so I left its exit unchanged.

**A late positive result can rest on one entry.** The late index-fit book made **+N$1,589**. Two overnight index trades opened together and earned **N$1,905**. Removing those two booked profits left **−N$315** at unchanged sizes.

**A new intraday index rule stayed in research.** Isolated historical tests were positive before higher costs. The partial 2026 sample turned negative once costs doubled, and the result depended on a few strong days. Inside the 10,000 ZAR book the rule added a little long-window profit and lost money in the late window. On a paired 120,000 ZAR late-window check it made the portfolio worse. I did not add it to the live portfolio.

**Two smaller filters did not improve both windows.** Raising the cost hurdle on one FX strategy, or turning the other FX strategy off, reduced the 10,000 ZAR long book. Changing the dates of the overnight FX sell did not clearly beat the existing schedule. I left those settings unchanged. One weak late window is not enough to drop a rule that still helped elsewhere.

## How sensitive it was to execution

I first reran six of the eight strategies on recorded tick data with a 200 ms delay on each order. Tick history was unavailable for the other two.

| Window | One-minute bars | Real ticks + 200 ms |
| --- | ---: | ---: |
| 5 Jan–1 Apr 2026 | +N$11,378 | +N$11,535 |
| 1 Apr–15 Jul 2026 | +N$4,986 | +N$4,950 |
| 12 Oct–24 Dec 2026 | +N$3,134 | +N$2,988 |
| **Total** | **+N$19,498** | **+N$19,474** |

The more realistic fills changed the total by N$24. These figures leave out two strategies, including the one behind most of the original forward-test loss, so they only show how execution affected the remaining six.

A later full-portfolio tick check ran from 25 October to 20 December 2026, with a 200 ms delay and ordinary account leverage. On 10,000 ZAR the shortened-stop settings lost **N$145** with **30.64%** drawdown. The gold-unshortened research candidate made **+N$2,089** with **10.07%** drawdown. On 120,000 ZAR the current settings lost **N$6,178**.

Recorded gold ticks began only on 11 December 2026. Most gold trades in that window used generated ticks. I treat those fills as incomplete tick evidence.

[Check the later Millenium figures](../data/millenium-later.csv)

Source · MT5 Strategy Tester summaries, daily closed balances and offline validation summaries. [Read the methodology](../METHODOLOGY.md).

*Historical simulations only. This is not financial advice.*
