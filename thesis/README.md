# Market Making: an integrated study of five books

## Abstract

A dealer sells the right to trade immediately and at a known price. It earns the quoted concession only on the shares that reach its order and bears the risk of finding the next counterparty. Following cash and inventory through that transfer connects the economics of the spread to three measurable quantities: the probability of execution, the price change conditional on a fill and the cost of closing the resulting position. The same public bid can be profitable at the front of a queue and costly farther back. A model of optimal quotes assigns a value to one more share at each inventory, then compares that value with the concession and arrival rate on each available side. A fixed tick, scarce hedge liquidity, an approaching deadline or a client’s benchmark can change which action implements the model’s decision. Evidence from queues, parent orders, fragmented venues and stressed markets shows how to test that decision, including the orders that missed and the inventory still to be sold. The thesis reconciles the five books where their assumptions coincide and identifies the observations needed where they imply different trading decisions.

## Sources

Citations use the book key followed by the chapter number or appendix letter and the printed page. L0 denotes the unnumbered introduction. G7A denotes the impact-estimation appendix to chapter 7.

| Key | Book |
|---|---|
| H | Larry Harris, *Trading and Exchanges: Market Microstructure for Practitioners* |
| B | Jean-Philippe Bouchaud, Julius Bonart, Jonathan Donier and Martin Gould, *Trades, Quotes and Prices: Financial Markets Under the Microscope* |
| C | Álvaro Cartea, Sebastian Jaimungal and José Penalva, *Algorithmic and High-Frequency Trading* |
| G | Olivier Guéant, *The Financial Mathematics of Market Liquidity: From Optimal Execution to Market Making* |
| L | Charles-Albert Lehalle and Sophie Laruelle, eds., *Market Microstructure in Practice*, 2nd ed. |

Guéant’s printed p. 191 jumps to p. 210. Figures 9.8–9.9 on p. 191 and 10.5–10.6 on p. 212 retain their captions alone. PDF pp. 220–302 are blank. The following works supply evidence for the missing topics. Their keys always refer to their own printed pages or lecture slides.

| Key | Authors | Document |
|---|---|---|
| GLF | Olivier Guéant, Charles-Albert Lehalle and Joaquin Fernandez-Tapia | [Dealing with the Inventory Risk: A Solution to the Market Making Problem](https://arxiv.org/pdf/1105.3115v5) (1105.3115v5) |
| GOM | Olivier Guéant | [Optimal Market Making](https://arxiv.org/pdf/1605.01862v5) (1605.01862v5) |
| GPU | Olivier Guéant and Jiang Pu | [Option Pricing and Hedging with Execution Costs and Market Impact](https://arxiv.org/pdf/1311.4342v8) (1311.4342v8) |
| GPR | Olivier Guéant, Jiang Pu and Guillaume Royer | [Accelerated Share Repurchase: Pricing and Execution Strategy](https://arxiv.org/pdf/1312.5617v4) (1312.5617v4) |
| GASR | Olivier Guéant | [Optimal Execution of ASR Contracts with Fixed Notional](https://arxiv.org/pdf/1410.1481v2) (1410.1481v2) |
| GEX | Olivier Guéant | [Optimal Execution and Block Trade Pricing: A General Framework](https://arxiv.org/pdf/1210.6372v6) (1210.6372v6) |
| GLP | Olivier Guéant, Jean-Michel Lasry and Jiang Pu | [A Convex Duality Method for Optimal Liquidation with Participation Constraints](https://arxiv.org/pdf/1407.4614v4) (1407.4614v4) |
| WUT | Alexander Wolitzky | [Expected Utility Theory](https://ocw.mit.edu/courses/14-121-microeconomic-theory-i-fall-2015/2cdfea3bb4b483f46c573a5a2ed4cc1d_MIT14_121F15_5S.pdf) (MIT 14.121, lecture 8) |
| WAR | Alexander Wolitzky | [Attitudes toward Risk](https://ocw.mit.edu/courses/14-121-microeconomic-theory-i-fall-2015/07a559609869398fc6f98e550a9d2d80_MIT14_121F15_6S.pdf) (MIT 14.121, lecture 9) |
| BV | Stephen Boyd and Lieven Vandenberghe | [Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/bv_cvxbook.pdf) (Stanford-hosted edition) |
| ROC | R. Tyrrell Rockafellar | [Conjugate Convex Functions in Optimal Control and the Calculus of Variations](https://sites.math.washington.edu/~rtr/papers/rtr034-ConjConFnsOptimalControl.pdf) (journal pagination) |
| SUB | Stephen Boyd, John Duchi, Mert Pilanci and Lieven Vandenberghe | [Subgradients](https://web.stanford.edu/class/ee364b/lectures/subgradients_notes.pdf) (Stanford EE364b, 2022) |

## Contents

- Part I, chapters 1–4. The market maker’s world.
- Part II, chapters 5–8. What the data show.
- Part III, chapters 9–10. The economics of the spread.
- Part IV, chapters 11–14. Optimal quoting.
- Part V, chapters 15–16. Unwinding and pricing liquidity.
- Part VI, chapters 17–20. The market as it is.
- Part VII, chapters 21–22. Synthesis.

| Ch | Title | File | Words | Status |
|---|---|---|---|---|
| 1 | The market-making problem | [ch01-the-market-making-problem.md](ch01-the-market-making-problem.md) | 2132 | drafted |
| 2 | Markets, orders and rules | [ch02-markets-orders-and-rules.md](ch02-markets-orders-and-rules.md) | 3559 | drafted |
| 3 | Who trades and why | [ch03-who-trades-and-why.md](ch03-who-trades-and-why.md) | 2310 | drafted |
| 4 | Liquidity and its suppliers | [ch04-liquidity-and-its-suppliers.md](ch04-liquidity-and-its-suppliers.md) | 2096 | drafted |
| 5 | Prices and volatility | [ch05-prices-and-volatility.md](ch05-prices-and-volatility.md) | 2433 | drafted |
| 6 | The limit order book | [ch06-the-limit-order-book.md](ch06-the-limit-order-book.md) | 4444 | drafted |
| 7 | Order flow | [ch07-order-flow.md](ch07-order-flow.md) | 4441 | drafted |
| 8 | Price impact | [ch08-price-impact.md](ch08-price-impact.md) | 4380 | drafted |
| 9 | Why there is a spread | [ch09-why-there-is-a-spread.md](ch09-why-there-is-a-spread.md) | 5270 | drafted |
| 10 | Whether market making pays | [ch10-whether-market-making-pays.md](ch10-whether-market-making-pays.md) | 5081 | drafted |
| 11 | Mathematical tools | [ch11-mathematical-tools.md](ch11-mathematical-tools.md) | 4886 | drafted |
| 12 | Inventory risk and optimal quotes | [ch12-inventory-risk-and-optimal-quotes.md](ch12-inventory-risk-and-optimal-quotes.md) | 4763 | drafted |
| 13 | Fill probability and quote placement | [ch13-fill-probability-and-quote-placement.md](ch13-fill-probability-and-quote-placement.md) | 5207 | drafted |
| 14 | Adverse selection, signals and several assets | [ch14-adverse-selection-signals-and-several-assets.md](ch14-adverse-selection-signals-and-several-assets.md) | 6709 | drafted |
| 15 | Optimal execution | [ch15-optimal-execution.md](ch15-optimal-execution.md) | 5444 | drafted |
| 16 | Pricing liquidity | [ch16-pricing-liquidity.md](ch16-pricing-liquidity.md) | 3621 | drafted |
| 17 | Fragmentation, routing and dark liquidity | [ch17-fragmentation-routing-and-dark-liquidity.md](ch17-fragmentation-routing-and-dark-liquidity.md) | 3700 | drafted |
| 18 | Market design | [ch18-market-design.md](ch18-market-design.md) | 3694 | drafted |
| 19 | Stress, manipulation and stability | [ch19-stress-manipulation-and-stability.md](ch19-stress-manipulation-and-stability.md) | 3120 | drafted |
| 20 | Measuring the business | [ch20-measuring-the-business.md](ch20-measuring-the-business.md) | 4088 | drafted |
| 21 | The market maker end to end | [ch21-the-market-maker-end-to-end.md](ch21-the-market-maker-end-to-end.md) | 2097 | drafted |
| 22 | What the five books add up to | [ch22-what-the-five-books-add-up-to.md](ch22-what-the-five-books-add-up-to.md) | 1872 | drafted |

Every source assignment fits chapters 1–20. The two synthesis chapters follow the source-based drafts. The notation, section-by-section comparison, and source coverage have separate indexes. [Notation](notation.md) · [Concordance](concordance.md) · [Coverage](coverage.md)

## Chapter abstracts

### 1. The market-making problem

A dealer sells the customer a choice of time and side and acquires the problem of trading out of the resulting position. Following cash and shares through each fill separates the spread earned at the instant of execution from the subsequent change in inventory value. The customer’s reason for accepting the price and the quantity available for an unwind determine whether that concession pays for the service. These distinctions supply the accounting and the empirical questions for the later quoting models.

### 2. Markets, orders and rules

An order gives a broker or matching engine authority over price, quantity, timing and the fate of its remainder. Working the same instructions through a continuous book and a batch auction shows how priority and pricing determine both fills and the surplus traders realize. A bond request for quotes changes what the dealer knows before responding and how much an indication commits it to trade. The chapter follows the resulting trade through clearing and settlement, establishing which observations and obligations can enter a model of executions.

### 3. Who trades and why

A trader can buy the same security to hedge an exposure, to speculate on a revision in value, or to get ahead of someone else’s order. Each interpretation predicts a different relation between the first fill, subsequent flow and the price at which a dealer can unwind. Worked examples connect a physical hedge to cash margin and the profitability of private research to executable size. Prices formed in those trades also guide investment and the allocation of capital.

### 4. Liquidity and its suppliers

The quantity a dealer can trade depends on the price concession it accepts and how long it can wait. A negotiated bond purchase and a stock block sale identify who finds the counterparty, who carries inventory and who ultimately absorbs the risk. Displayed depth and turnover measure different stages of this process. Its benefits can reach an issuer raising capital and customers whose supplier uses a hedge to specialize in production.

### 5. Prices and volatility

Successive transaction prices can reverse because counterparties alternate even when fundamental value barely moves. A volatility signature asks how the variance per unit time changes with the sampling interval, while tail probabilities and clusters of activity describe risks that the variance alone misses. Daily regressions, intraday transitions and asynchronously observed hedges show which facts a dealer can use at the instant of quoting. The evidence constrains forecasts of returns more directly than it identifies fundamental value.

### 6. The limit order book

A feed can reveal which order canceled, only that a price level lost shares, or simply that a trade took place. Each observation supports a different account of the quantity in front of a resting dealer. Starting with one queue, the chapter derives the conditions for finite depth and finite mean time to depletion, then follows the two sides as they compete to set the next price. A calibrated model of the whole book shows why matching the spread distribution still leaves the profitability of quoting unresolved.

### 7. Order flow

A dealer can forecast the time of the next trade, its direction and the price after it using different observations. Feedback among arrivals lengthens a burst, while interleaving the children of long trading programs can preserve directional memory in trade time. Measuring arrivals against the time spent in each book state separates exposure from the probability of seeing a particular state at a trade. A decaying forecast of net external buying then supplies a price drift for a dealer reducing inventory.

### 8. Price impact

A dealer can measure what happened after a fill, but estimating how much of the price change it caused requires a comparison with the same trading opportunity left unexecuted. Broker records, investment signals and subsequent order flow show why the move at the end of a parent order can differ from both the average cost of its fills and the price that remains days later. Models of trade signs, book events and latent supply then give different accounts of impact and its decay. A flat-to-flat trading strategy tests whether a proposed pricing rule could let a customer profit from the dealer’s own adjustments.

### 9. Why there is a spread

The same quoted spread can pay for a temporary inventory imbalance, for the news conveyed by an arriving customer, or for keeping a firm price available while values change. Risk sharing gives the price and quantity at which dealers accept an early seller’s inventory. Conditioning on order flow gives a different pair of break-even prices and connects their width to trade-sign persistence and price variance per trade. Patient public traders can undercut a dealer when the compensation for posting covers their fees, monitoring and exposure.

### 10. Whether market making pays

A dealer at the best price earns a return on the orders that reach it and carries their inventory until it can reverse the trades. The chapter derives how that return depends on queue rank, the horizon over which inventory is reduced and the fee or rebate on each fill. Broker payments and competition can redistribute the proceeds of apparently identical executions. Concentration of turnover across stocks helps identify where enough trades can support the expense of supplying liquidity.

### 11. Mathematical tools

A certainty equivalent puts the risk of a future position in the same units as the cash paid for it. Conditioning on the next price change or fill gives a backward equation for a fixed policy and a decision rule when the dealer can choose its next action. The chapter derives how to verify a candidate rule and how a right to stop changes its boundary conditions. For a mandated liquidation, convex duality supplies a marginal cost even at a spread kink and a numerical way to satisfy the inventory endpoints.

### 12. Inventory risk and optimal quotes

A fill earns an immediate price concession and changes what the dealer can earn on its remaining inventory. Solving for the value of each feasible position gives a pair of quote prices, the correct one-sided rule at a hard limit and the effect of a costly closing trade. A long-horizon approximation shows how volatility and the opportunity to trade again jointly determine the inventory skew. When the tick fixes the price, the same comparison determines whether to join each side and how much to show.

### 13. Fill probability and quote placement

The value of a resting quote depends on what happens after both a fill and a miss. A measured fill rate depends on the submitted cohort, the time at risk and the volume with better priority. Conditional on those inputs, a dealer can choose a price, retain or surrender queue position, or switch to an immediate trade as a deadline approaches. A worked three-venue order shows how different amounts of opposing flow and different queue burdens determine the fastest passive split.

### 14. Adverse selection, signals and several assets

An arriving order can change the reference price immediately or change the drift a dealer earns on its remaining position. Comparing a fill with a miss under the same news identifies when to charge a markout and when to withdraw a side. A second asset offers a hedge only to the extent that its relationship with the first survives execution, funding and the time required for convergence. A joint inventory calculation then shows how one customer fill can change several quotes and how a costly hedge changes the path out of a position.

### 15. Optimal execution

A committed parent order forces a dealer to balance the price impact of demanding liquidity against the risk of keeping the remaining position open. A schedule trades off those costs under the client’s benchmark, time horizon, risk tolerance and feasible trading speeds. A price signal, an unexpected change in volume or a missed passive fill can alter the next decision while the parent mandate stays fixed. Comparing arrival, close and average-price instructions explains why the same market move can reward one execution desk and penalize another.

### 16. Pricing liquidity

A block’s value depends on the shares a dealer must actually warehouse and the cost and risk of selling them. The same valuation of residual inventory prices a guaranteed average execution and distinguishes two options with identical cash payoffs but different delivery requirements. An accelerated repurchase also gives the dealer a choice of settlement date. Working through these contracts shows where standard replication fails and why a dealer must quote the size, benchmark and settlement terms together.

### 17. Fragmentation, routing and dark liquidity

A sale at the public bid can reward a dealer that matched the price while the trader who established it remains in the queue. Venue-share measures and actual routing examples distinguish displayed depth, the quantity reachable before a cancellation, and trades reported after the fact. Routers that favor reliable fills can change where liquidity appears next. A dealer seeking a hidden cross must also choose a lit schedule that can finish the sale if a match never arrives.

### 18. Market design

A market rule determines what a dealer must concede for priority and what it risks by leaving a firm price available. Moving an auction from a floor to an engine improves the record of executions while changing how counterparties discover concealed interest. Tick sizes, fees and call auctions change the terms on which customers can compete with dealers to supply liquidity. For a designated specialist, the value of privileged order flow must be assessed against the additional liquidity it supplies when others withdraw.

### 19. Stress, manipulation and stability

A price move can reveal news, reflect a financing constraint or attract trades that make the original move appear justified. Following a suspected promotion to its final cash proceeds and a forced sale through the dealers who hedge it gives different tests for these explanations. The 1987 and 2010 dislocations show how executable depth can disappear while orders and trades continue arriving. A pause changes when and where participants can react, with consequences for the customer, the dealer and the clearing system.

### 20. Measuring the business

A favorable fill can conceal a costly order. Comparing the actual position with the position authorized at decision time reveals the effects of delay, partial execution and the benchmark the customer chose. Trade records, synchronized venue data and a history of comparable instructions then support estimates of what the next order might cost. The same care with exposure, selection and sampling is needed before attributing returns to a desk's skill or committing more capital to it.

### 21. The market maker end to end

A dealer buys at its bid and sells at its next ask, yet finishes the round trip with a cash loss. Following those two decisions links the inventory account to the price forecast, fill probability, queue priority and executable hedge. Comparing the realized cash with the alternatives available at the time identifies which assumption the next quote should revise.

### 22. What the five books add up to

Two dealers at the same bid can earn opposite returns because they face different sellers and different costs of exit. The common economic argument survives a change of venue, while its predictions for price, size and participation depend on how the next execution is allocated. Disagreements about volatility, impact and the benefits of speed point to different measurable outcomes. The chapter distinguishes questions that need better trading data from those that need the missing pages of Guéant.

## Revision log

| When | Pass | Chapters | What changed |
|---|---|---|---|
| 2026-12-11 04:57 | 1 Accuracy | 1–20 | Reopened the cited book pages, Cartea scans and Guéant substitute documents. Corrected the queue rebate denominator, spread and adverse-selection conditions, liquidation calibration, option-hedge assumptions and measurement conventions. |
| 2026-12-11 05:01 | 2 Completeness | 1–20 | Compared all 484 source-section rows and 713 chapter-note rows with their destinations. Expanded cross-references for material split between chapters, restored liquidation and queue-risk details, and distinguished the evidence for book depth from the observations used to infer it. |
| 2026-12-11 05:20 | 3 Integration | 1–22 | Consolidated repeated explanations of inventory, queue priority, impact and benchmarks. Distinguished the client’s side from the aggressor’s side in spread accounting. Reconciled notation for ticks, midpoint jumps and trading rates, and wrote the two synthesis chapters and the abstract. |
