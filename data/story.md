## The headline
The stock tokens were actually trading this Sunday night. Last week's reading was almost all faucet handouts. This week between 68.5% and 74% of each token's latest transfers were non-faucet, and when I traced them, nearly all were legs of swaps on a Uniswap-style exchange (PLTR also had some ordinary wallet transfers).

## What the chain shows
**NFLX.** Still the most-borrowed token: 58.6% utilization, up 0.38 points since Nov 9 as another 194.5 tokens were borrowed. Borrowers pay 66% a year, lenders earn 33%, and borrowers (10,806) outnumber suppliers (4,462). That's 33.8 points above the peer median of 24.8%.

**AMD.** Second at 41.4% utilization and a 6.4% borrow APR, with 12,241 borrowers against 7,426 suppliers. It had the fastest non-faucet flow, 51.1 transfers an hour.

**AMZN.** Exactly the peer median: 24.8% utilization and a 3.8% borrow APR, with the slowest non-faucet flow at 40.8 an hour.

**PLTR.** 23.9% utilization and a 3.7% borrow APR. Last week it was the only token with real activity. This week it's the median, at 45.7 non-faucet transfers an hour.

**TSLA.** Least borrowed at 15% utilization and a 2.3% borrow APR, and the only token with supply-side lending moves in the sample (6 supplies, 4 withdrawals).

The swap pace is nearly the same for all five tokens (40.8 to 51.1 an hour), and each gained almost the same number of holders since Nov 9 (1,320 to 1,365). That fits wallets doing a round of swaps in every token to farm testnet rewards better than it fits opinions about individual stocks. JEV, the labeling model, is paused, so the order is by borrow utilization.

## How you could get alpha from this
1. **Weekend borrow demand leads Monday.** If a stock token's utilization rises between Friday's close and Sunday night, the stock underperforms SPY on Monday. Wrong if, across twenty weekends of mainnet data, the change shows no rank correlation with Monday's excess return. My readings are a week apart, so they can't isolate the weekend yet.
2. **Borrow-rate spikes mark crowding.** When a token's borrow APR sits far above its peers (NFLX at 66%), the stock outperforms SPY over the next five trading days as the crowded side unwinds. Wrong if spike weeks do no better than random weeks.
3. **Weekend swap direction leads the open.** If weekend swaps are net sales of a stock token, the stock opens lower on Monday. Wrong if net swap direction is unrelated to Monday's opening gap. The pipeline doesn't measure swap direction yet.

## What this can't tell you
It's a testnet: free tokens, reward farming, no real money. The lending market's price feed is fixed (TSLA has read $425 in every snapshot), so nothing here reacts to real prices. Each reading covers only the latest 200 transfers per stock, about 3 hours this time, and one swap can count as more than one transfer. Treat all of it as hypotheses for mainnet, not signals.
