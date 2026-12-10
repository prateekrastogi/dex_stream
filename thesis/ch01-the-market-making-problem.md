# Chapter 1: The market-making problem

*Sources: H1, H2, H13, B1, C1, C10, G1, L0*

A customer sells a share to a dealer at 35.00, when the dealer’s ask is 35.30. Bad news arrives before the next buyer. The dealer moves its quotes to 34.60 and 34.90 and sells at 34.90. Two customers traded when they wanted, and the dealer lost ten cents. Earning the original thirty-cent spread required an opposite-side customer while those prices still held. [H13 pp. 278–281; H1 p. 5; B1 pp. 13–15; L0 pp. 1–4]

The maker sells immediacy. To price it, the maker needs to know who can reach its quote, what their decision to trade predicts, and what it can do with the shares afterward. Each question depends on the instrument, size, trading rules and horizon. [H1 pp. 3–4; H1 pp. 7–9; B1 pp. 13–17; C10 pp. 234–235; G1 pp. 10–14; L0 pp. 17–20]

## 1.1 What the customer buys

Even investors wanting exactly opposite transfers must find each other, agree on terms and trade at a time both accept. A patient seller can post an offer. An impatient one can pay a broker to search or sell to a dealer before the ultimate buyer arrives. The broker earns a commission for arranging the match. The dealer commits capital and quotes terms for carrying the shares. A single firm can supply both services. [H1 pp. 3–5; H13 pp. 278–281; B1 pp. 8–11; L0 pp. 3–4]

A quote has a side, price, size and lifetime. The bid is what the dealer pays, the ask what it receives. A firm quote binds the dealer for its live quantity. Excess size needs a new agreement. An indicative quote can guide a search while leaving even the stated terms subject to confirmation. [H13 pp. 280–281; B1 pp. 8–10; L0 pp. 9–10]

A visible quote can also help two other traders meet. In a batch auction, incompatible limits can prevent interested buyers and sellers from matching. A two-sided indication helps them choose compatible prices. If quantities still differ at clearing, the dealer can take the imbalance into inventory. Public limit orders can contribute to price discovery or risk bearing in the same way. [B1 pp. 8–11; H1 pp. 5–7; L0 pp. 3–4]

Relative trading gains net to zero across participants, yet both parties can benefit. A household sells shares to consume today. An importer pays to fix its future currency bill. A manufacturer values protection when an input becomes expensive. A dealer selling protection offsets exposures across clients and hedges the remainder. Where a trading strategy reproduces the promised payoff, its cost gives the claim’s price. Finite liquidity makes the price at which the hedge can actually trade part of that calculation (§16.5). [H1 pp. 6–8; C1 pp. 19–21; B1 pp. 10–11; G1 pp. 5–7; G1 pp. 13–14]

Fungible units attract buyers and sellers to a common market. A visible offer reaches more potential customers but also gives more traders a chance to act when the price is stale. A large seller may withhold size if showing it reveals a continuing need to sell. Who sees an order and who can trade on it therefore affect supply itself. [H1 pp. 5–8; B1 pp. 8–10; L0 pp. 17–21]

## 1.2 Following cash and shares through a fill

A market buy can stop at cheaper offers or at a trader farther forward in the same queue. In Cartea’s baseline the dealer quotes one share at $S_t+\delta_t^a$ and one at $S_t-\delta_t^b$. Here $S_t$ is the reference midpoint, and the depths $\delta_t^a,\delta_t^b$ are in currency per share. [C1 p. 21; C10 p. 234]

Buy orders follow a Poisson process: over disjoint intervals their counts are independent, and the expected count is the arrival rate times the interval length. For nonnegative ask depth the fraction reaching the offer is $e^{-\kappa^a\delta_t^a}$, where $\kappa^a$ measures sensitivity to depth and has units of inverse price. Multiply this fraction by the market-buy arrival rate to get the dealer’s ask-fill rate. The bid has its own sensitivity and flow. Moving the quotes changes both fill counts. [C10 p. 234]

Let $N^a_t,N^b_t$ count the maker’s ask and bid fills, $X_t$ its cash and $q_t$ its inventory. At the bid the dealer spends cash and acquires a share. At the ask it receives cash and delivers a share:

$$
dX_t=(S_t+\delta^a_t)\,dN^a_t-(S_t-\delta^b_t)\,dN^b_t,
\qquad dq_t=dN^b_t-dN^a_t.
$$

Starting with inventory $q_0$, the maker holds $q_t=q_0+N^b_t-N^a_t$ when both counts start at zero. [C10 p. 234]

Marking inventory at $S_t$ gives wealth $X_t+q_tS_t$. With the mark fixed, a bid fill spends $S_t-\delta_t^b$ and adds a share worth $S_t$, earning $\delta_t^b$. An ask fill earns $\delta_t^a$. Between fills the position carried into the price change earns $q_{t-}\,dS_t$. For the continuous Brownian midpoint these terms sum to

$$
d(X_t+q_tS_t)=\delta^a_t\,dN^a_t+\delta^b_t\,dN^b_t+q_{t-}\,dS_t.
$$

The position carried between trades can erase the entire concession. Chapter 14 (§14.1) extends the accounting to a price jump at the fill. [C10 p. 234]

Buy at $t$ and sell at $u$. Subtracting the two ticket prices gives the round-trip cash gain $\delta_t^b+\delta_u^a+S_u-S_t$. A fall exceeding the two concessions produces a loss even when each execution beat its contemporaneous midpoint. [C10 pp. 234–235]

If shares remain at the deadline $T$, Cartea assigns final cash $X_T+q_TS_T-\alpha q_T^2$, where $\alpha\geq0$ prices the final execution. The objective also charges $\phi\int_t^T q_u^2\,du$, with $\phi\geq0$ expressing the dealer’s aversion to open exposure. Two paths ending with the same cash and inventory can carry different running charges because one held more shares for longer (§12.2). [C10 p. 235]

A manufacturer needed £5 million for its Scottish payroll and rent. Its bank sold the pounds at 1.4477 dollars per pound against a wholesale offer of 1.4475. The gross markup at that mark was $5{,}000{,}000(1.4477-1.4475)=1{,}000$ dollars. The bank bought most of the pounds wholesale and delivered the remainder from inventory. Actual trading profit depends on the value assigned to those pounds. The bank supplied immediacy on one leg and paid for it on the other. [H2 pp. 29–30; C1 pp. 20–21]

## 1.3 The value of a fill

At a \$54.50 bid and \$55.50 ask, a dealer buying one share can mark a fifty-cent gain against the \$55 midpoint. Whether it can realize that gain depends on the next buyer. An ask fill exposes the dealer to the opposite risk of replacing stock after a rise. [B1 pp. 14–16; C10 pp. 234–235]

Let the dealer trade at the touch, the best public bid $b_t$ or ask $a_t$. The midpoint is $m_t=(a_t+b_t)/2$ and the full spread is $s_t=a_t-b_t$. The taker’s sign $\varepsilon$ equals $+1$ for a buy and $-1$ for a sell. Measured against the midpoint $h$ later, a dealer sale earns $a_t-m_{t+h}$ and a purchase earns $m_{t+h}-b_t$. Substituting the two quotes gives [B1 pp. 13–16]

$$
\text{dealer gain per filled share at horizon }h
= \frac{s_t}{2}-\varepsilon(m_{t+h}-m_t).
$$

A price move in the taker’s direction reduces the maker’s gain. At constant spread the expected gain per filled share is $s/2-\mathcal R_\infty$, where $\mathcal R_\infty$ is the average long-horizon signed move. Break-even compares this move with a half-spread since only one side has filled. [B1 pp. 15–16]

Estimate both terms over the maker’s actual fills using pre-fill midpoints, initiating signs and a common horizon. A buyer stopped at a cheaper ask never paid this maker. A short mark can capture temporary depletion, while a later mark allows time for replenishment. Neither observation alone reveals the trader’s information or the price attainable for the entire inventory (§20.3). [B1 p. 11; B1 pp. 15–16; C10 p. 234; L0 pp. 27–31]

## 1.4 Who accepts a standing price

One seller needs cash. Another knows of an earnings disappointment and values the stock at \$50. Each can hit the dealer’s \$54.50 bid, but the second has more reason to do so. Marking to \$50 loses \$4.50 on each share acquired. This is adverse selection: the fill makes an unfavorable valuation more likely. Informed trades contribute to price discovery. When the spread covers their cost, a seller trading for cash pays part of that cost too. [H1 pp. 5–6; B1 p. 11; B1 pp. 13–16; G1 p. 10]

After several purchases the dealer can lower both prices, discouraging further sales to its bid and attracting a buyer to its ask. Widening instead raises the possible concession but invites a competitor inside the spread. Suppose independent trades anticipate a jump $J$ in their direction with probability $p_J$ and otherwise predict no move. Mean adverse movement is $p_JJ$, giving break-even spread $2p_JJ$. Even at break-even the rare loss can dwarf an ordinary gain. Priceline and Intel round-trip returns also have a longer loss tail. The calculation in §9.1 gives the skewness that makes the size of a firm quote matter. [B1 pp. 14–17]

A hedger can supply liquidity. An investor protecting 2,000 Microsoft shares saw January puts at \$4.20 bid and \$4.50 offered, and bid \$4.40 for twenty contracts. Three traders sold to her. By confirmation the stock had risen and the put was \$4.00 bid and \$4.30 offered. She saved ten cents against the earlier offer while paying above the later one. Neither comparison discloses the sellers’ motives. [H2 pp. 26–27; C1 pp. 19–21; B1 p. 11; B1 pp. 13–14]

A redemption sale can convey little about earnings while predicting further sales by the same fund. The dealer needs to know whether that flow will still depress the price when it sells its inventory. The investor’s reason for trading and the maker’s exposure horizon enter the same calculation (§3.5). [C1 pp. 19–21; B1 p. 11; B1 pp. 13–16; L0 pp. 17–20]

## 1.5 From an executable quote to a completed order

An immediate round trip of a given size costs the amount paid across the offers less the proceeds available across the bids. Divide by shares and repeat across sizes. The resulting cost curve starts at the quoted spread and widens as the order reaches worse prices. [L0 pp. 1–3; C10 pp. 234–235]

At 15:41 Central European Time on 28 December 2012, the Crédit Agricole book implied a round trip of roughly €0.005 per share for 10,000 shares and €0.012 for 60,000. Six times the quantity raised the implied total cost from €50 to €720. A seller working the block over time might find fresh bids or competing sellers. The snapshot prices immediate execution against displayed orders. [L0 pp. 1–4; C10 pp. 234–235]

Disclosing a rebalancing order helps a broker search for the other side. It also lets another trader buy first and sell back to the fund. Confidential matching trades away some immediacy to protect the parent’s remaining quantity (§17.7). [C1 pp. 19–21; L0 pp. 17–20; G1 pp. 11–13]

In a bilateral request, selected dealers see the client’s inquiry and may retain last look. On a central book, the arriving order reaches a firm quote only if cancellations, earlier trades and higher-priority orders have left enough size. The same price difference therefore implies different probabilities of execution (§2.7). [L0 pp. 9–11; B1 pp. 8–10; C10 p. 234]

Arbitrage links low offers on one venue to high bids on another, benefiting participants connected to fewer venues. The price must last until the order arrives. Identical fill prices can also entail different settlement costs, and separate derivatives clearinghouses can prevent netting across venues (§17.1). [L0 pp. 11–13; L0 pp. 17–19; G1 pp. 10–12]

Trading depends on individual suppliers as well as platforms. In August 2007 one participant accounted for 80% of trades on Chi-X Amsterdam. In March 2009 Turquoise lost share when market-making agreements expired. Market share records where orders traded. Prices, sizes and waiting times are needed to judge the benefit to investors (§17.4). [L0 pp. 14–19]

Two dealers can give the same seller an immediate fill. One holds the shares until a buyer arrives. The other sells a related stock to hedge and transmits pressure to its market. A print records the initial transfer. The outstanding quantity, later executable prices and persistence of price pressure distinguish risk absorption from risk transfer (§4.6). [B1 pp. 13–17; L0 pp. 3–4; L0 pp. 18–19; L0 pp. 24–25; L0 pp. 27–31]

## 1.6 Choosing what the quote must account for

Falling prices after customer sales can justify a lower bid, but the reason matters. An informed seller conveys bad news. A dealer with excess inventory can lower both prices to attract buyers even if expected future cash flows are unchanged. The same historical association can therefore predict different responses to a change in priority or disclosure. [H1 pp. 5–8; B1 pp. 14–16; C10 pp. 234–235; G1 pp. 10–13]

The long dealer can lower the bid to reduce its rate of buying, improve the ask to attract a customer or sell immediately against available depth. Choosing among them needs the price and probability of the dealer’s next fill, the exposure until then and the attainable cost of closing now. Low volatility can still be expensive if the position takes long enough to sell. [H13 pp. 278–281; B1 pp. 14–17; C10 pp. 234–235; G1 pp. 11–13; L0 pp. 1–4]

An execution desk has a fixed quantity to complete. A two-sided dealer has an uncertain future position whose sign depends on who accepts its quotes. Buying an entire block changes the problem: before acceptance the maker must price the commitment, afterward it must execute the unwind. Writing an option can require a sequence of such inventory adjustments. [H13 pp. 278–280; C10 pp. 234–235; G1 pp. 11–14; L0 pp. 2–4]

The market rules establish which orders can reach a quote (§2.5). Arrival and price data constrain the forecast of what a fill is worth (§7.7). The spread must pay for that exposure (§9.5), and inventory changes the quote a dealer will accept (§12.3). The resulting trades enter the same accounts against which the business is measured (§20.1). [H1 pp. 3–4; H1 pp. 8–9; B1 pp. 13–17; C10 pp. 234–235; G1 pp. 10–14; L0 pp. 17–25]

## 1.7 Across the five books

**Overlap.** Harris’s firm quote, Bouchaud’s auction and Lehalle and Laruelle’s displayed depth all supply immediacy for finite size. Cartea records the resulting inventory explicitly. Guéant’s execution problem starts when that inventory has to be transferred again. [H1 p. 5; H13 pp. 278–281; B1 pp. 8–10; C10 pp. 234–235; G1 pp. 10–13; L0 pp. 1–4]

**Extension.** Harris’s two customer tickets explain how a dealer can lose despite a positive spread. Bouchaud’s signed subsequent price change estimates that exposure across fills. Cartea lets the dealer control its future fill rates. Guéant prices a full unwind, and Lehalle and Laruelle measure how its immediately executable cost grows with size. [H13 p. 280; B1 pp. 15–17; C10 pp. 234–235; G1 pp. 12–14; L0 pp. 1–4; L0 pp. 17–20]

**Disagreement and gaps.** Cartea’s baseline lets quote distance determine whether an order reaches the maker while the price evolves continuously. Bouchaud’s rare-news trade predicts a jump precisely when the maker fills. The inventory model needs a conditional price response to value that loss. A bond dealer’s bilateral response and an equity maker’s place in a public queue also require different evidence about which orders can fill. [B1 pp. 14–17; C10 pp. 234–235; G1 pp. 12–13; L0 pp. 9–11]

## 1.8 Summary for the market maker

- Specify the side, price, firm size and lifetime of the promise a customer can accept. (§1.1)
- Keep separate cash and share accounts after every fill, then value the remaining position and the cost of closing it. (§1.2)
- Compare the concession earned on each fill with the later price change signed in the direction of the initiating order. (§1.3)
- Examine why the other side chose this particular quote and what it could have known at the time. (§1.4)
- For an order larger than the displayed size, estimate the prices and quantities available over its execution horizon. (§1.5)
- Identify which inputs the trading rule controls and which outcomes depend on customers, competing quotes and the cost of the eventual hedge. (§1.6)
