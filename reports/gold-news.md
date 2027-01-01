[Overview](../README.md) / [Methods](../METHODOLOGY.md) / [Millenium](millenium.md) / [Centurion](centurion.md)

# CPI Follow and NFP Reversal

CPI Follow and NFP Reversal are two gold experts for MetaTrader 5. CPI Follow looks for a confirmed gold move after the monthly U.S. CPI release. NFP Reversal waits for gold to reverse after the monthly Employment Situation release. Each trade uses the whole deposit. The size is capped as if leverage were 1:500, even when the account offers more. A protective stop is set when the trade opens. After the trade is up 100%, the stop trails 15% behind the best gain and cannot fall below +50%. There is no profit cap. Any open trade closes 60 minutes after the release.

**A fresh N$500 deposit finished up on 18 of 33 trades. The middle finish was N$930.79 and the average was N$599.69.** Those figures treat every trade as a new deposit. One N$500 account left running through the same trades had **N$7.76** after the first trade.

The entry rules were chosen on these same dates, and 33 trades is a small sample. This does not show that either expert will make money.

## What a fresh N$500 deposit did

The main test sizes each trade from a new N$500 deposit at 1:500, with 10 cents of slippage each way. The first trade is 3 October 2014. The last is 10 November 2026.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/goldnews-ends-dark.png">
  <img src="../assets/goldnews-ends.png" width="100%" alt="Thirty-three fresh N$500 deposits. Eighteen finished above N$500, mostly near a double. Fifteen finished below N$500, many of them close to zero.">
</picture>

| Fresh N$500 deposit at 1:500 | Result |
| --- | ---: |
| Trades | 33 |
| Finished up | 18 of 33 |
| Median finish | **N$930.79** |
| Average finish | **N$599.69** |
| Stopped trades | 15 |
| Average finish on a stopped trade | **N$49.19** |
| Finished below N$50 | 7 |
| Paid in, if each trade is a new deposit | N$16,500 |
| Got back, on the same assumption | N$19,789.70 |

The middle result looks close to a double because the winning trades clustered there. The average is lower because a stopped trade often left only a small remainder. Two of the 33 deposits finished at N$0.

[Check the 33 ending balances](../data/goldnews-ends.csv)

## CPI and payrolls

CPI Follow took more of the trades and finished higher on average. NFP Reversal won half of its trades and was more sensitive to extra slippage.

| Expert, N$500 at 1:500 | Trades | Wins | Average finish | With 50 cents of slippage | Wins since 2025 |
| --- | ---: | ---: | ---: | ---: | ---: |
| CPI Follow | 19 | 11 | N$647.46 | N$640.40 | 1 of 5 |
| NFP Reversal | 14 | 7 | N$534.86 | N$456.91 | 2 of 3 |

From 2025 onward, 3 of 8 fresh N$500 trades finished up. The median finish in that later stretch was **N$111.03**. The average was N$461.55, lifted by a few larger wins.

[Check the expert totals](../data/goldnews-events.csv)

## Other deposits and the 1:200 comparison

I repeated the same trades at other starting amounts. At 1:500, N$100 was too small for 8 of the 33 signals. From N$200 every signal could trade.

| Start | Trades | Wins | Median finish | Average finish | Paid in | Got back |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| N$200 | 33 | 17 | N$372.31 | N$234.27 | N$6,600 | N$7,731.06 |
| N$300 | 33 | 18 | N$553.70 | N$360.82 | N$9,900 | N$11,907.12 |
| N$500 | 33 | 18 | N$930.79 | N$599.69 | N$16,500 | N$19,789.70 |
| N$1,000 | 33 | 19 | N$1,864.07 | N$1,226.35 | N$33,000 | N$40,469.52 |
| N$2,000 | 33 | 19 | N$3,755.67 | N$2,448.43 | N$66,000 | N$80,798.26 |
| N$5,000 | 33 | 19 | N$9,366.72 | N$6,089.43 | N$165,000 | N$200,951.06 |

Paid in and got back again treat every trade as a separate deposit. They are not the path of one account.

The experts also log a 1:200 comparison. That comparison never places an order. On a fresh N$500 deposit at 1:200, 20 of 33 trades finished up. The median finish was N$644.15 and the average was N$578.57. No trade in that 1:200 N$500 test finished at or below N$1. Smaller deposits skipped more signals: N$200 at 1:200 could take only 17 of 33.

[Check the deposit table](../data/goldnews-deposits.csv)

## Extra slippage

Raising slippage from 10 cents to 50 cents each way lowered the N$500 average finish from N$599.69 to **N$562.56**. The median stayed close, at N$919.66. The damage was uneven. CPI Follow’s average finish moved from N$647.46 to N$640.40. NFP Reversal’s average finish fell from N$534.86 to **N$456.91**, and its median finish fell from N$526.50 to **N$93.22**.

On N$200 at 1:500 and 50 cents of slippage, the median finish was **N$93.29**, below the start, even though the average finish was N$220.59.

## One account left running

The fresh-deposit tables restart the balance after every trade. I also ran the same N$500 start as one account, putting the whole remaining balance into the next trade. At 1:500 and 10 cents of slippage, the first trade left **N$7.76**. The account could not take the later trades. At 50 cents of slippage that first trade left **N$0**.

That is the result that matches the way the experts size a live account. The fresh-deposit averages describe each trade in isolation. They do not describe leaving one small account running through this history.

## What this test used

Gold prices are saved Dukascopy quotes. From 2023 the spread is the one Exness recorded for that minute. Earlier years assume 20 cents. Orders fill 200 milliseconds late. The main figures use 10 cents of slippage each way. Dollar profit is converted to rand. These are offline results. I did not publish an MT5 Strategy Tester check for these two experts.

Both experts default to observation only. Orders stay off unless they are turned on for a bound demo account.

Source · Offline deposit results for each starting amount, leverage and slippage setting. [Read the methodology](../METHODOLOGY.md).

*Each trade can lose the whole deposit. Historical simulations only. This is not financial advice.*
