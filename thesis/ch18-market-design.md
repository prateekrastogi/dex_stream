# Chapter 18: Market design

*Sources: H1, H3, H6, H9, H10, H11, H15, H18, H24, H26, H27, B1, B3, B4, B22, BA, C3, G2, L0, L1, L2, L3, LA*

An investor improves the bid. What must the next buyer pay to step ahead? Can an exchange member intercept the next sale, and what liquidity must it supply in return? These rules determine how much a dealer will show and how long its quote survives. [H6 pp. 112–115; H9 pp. 216–218; H24 pp. 509–511; B22 pp. 406–408; L1 pp. 74–78]

## 18.1 Whose interests does an exchange rule serve?

Protecting dealer revenue benefits customers only insofar as they would otherwise lose liquidity. The historical US Manning Rule limited trading ahead of customer orders at the same price. The 1997 Order Handling Rules required display of qualifying customer orders at the best price. Customers could then compete to provide liquidity. Harris ranks investors’ funding and risk-sharing needs first (§4.7). That welfare judgment can be evaluated using observable spreads and fill probabilities. [H1 pp. 9–10; H3 pp. 59–61; H9 pp. 216–218; B22 pp. 406–407]

To evaluate a rule, compare the additional information it induces with the additional losses on orders traded against that information. Releasing a report to everyone simultaneously lets simple news enter quotes immediately. Difficult news still rewards research, but competing analysts shorten its exclusive life. Better public data can make research on smaller errors worthwhile while protecting stale quotes. [H9 pp. 216–218; H10 pp. 241–242]

US stock spreads averaged about 60 basis points (0.60% of price) over 1900–1980 and later fell to a few basis points in liquid stocks where the tick permitted. This reduced costs at the touch and compensation for standing there. From 1992 to 2013, about 2.7% of trading days had at least one S&P 500 stock with an absolute daily return above ten times its own daily volatility estimated for that year. That market-wide frequency showed no clear trend. Ordinary spread compression, tail frequency and available depth during stress require different measurements. [H3 p. 61; B22 pp. 406–408]

Legislatures delegate to agencies, which approve exchange or clearinghouse rules. Members bearing settlement losses support capital/reporting requirements. Certification and expulsion deter only while membership is worth more than misconduct. The early New York exchange illustrates how incumbents could restrict competition. Its 24 founding brokers and merchants fixed a quarter-percent commission floor. Insurers and reporting bodies influence access through private contracts. International associations can coordinate without power to compel adoption. [H3 pp. 59–66]

Brazil’s 0.38% transaction tax in 1997 made New York depositary receipts an alternative. São Paulo daily turnover fell from 1.2 billion reais in 1997 to 350 million in 2001, amid a financial crisis. Within markets, exchanges may own rival pools, brokers operate crosses, and large proprietary clients link venues. Privileged early access can profit a venue and client at other investors’ expense. Identify who receives fees and information, who can move, and who enforces the historical rule. [H1 pp. 9–10; H3 pp. 63–67; L0 pp. 25–27]

## 18.2 What changes when an auction moves off the floor?

On a floor, bypassing a superior public bid invites challenge, but a seller gains little from honoring time priority at equal prices. The first bidder may have to repeat and defend its quote. After its first fill others may rank equally. A tiny tick lets competitors displace it cheaply, a very large one makes genuine improvements expensive. An engine can retain exact local priority from submission through execution. Ranking across venues remains a separate problem (§17.1). [H6 pp. 112–115; H26 pp. 533–537; H27 pp. 543–546]

A customer rolling ten Dow futures contracts wanted to buy June and sell September at least 75 points higher. The first report put June at 11,060 and September at 11,130. The five missing points produced a \$500 shortfall at \$10 per point per contract. The corrected September sale at 11,137 implied a 77-point premium. Harris favored a transcription error, but subsequent reassignment could yield the same tickets. An engine preserves the submission, matching and correction history. It cannot reveal a broker’s conduct before submission or equalize communications latency. [H27 pp. 544–546; H27 pp. 549–551]

A shout is quick. Locating the best competing price, hearing the match and recording parties, price and size during a rush are harder. Electronic records automate matching and publication, permit remote consultation and save floor labor. Authentication, capacity for bursts, backup power, independent links and recoverable records still cost money. A lost acknowledgment can conceal a fill. A break between hedge legs leaves outright risk. Before retrying establish acceptance, filled size and remaining live quantity. [H27 pp. 546–547; H27 pp. 549–553]

Two traders can privately enlarge a deal to the last size both accept. A confidential engine can match the smaller hidden quantity, but cannot certify that another order will not follow. A known broker stakes reputation on total size and can find an interested holder who has submitted nothing (§16.1). Personal search and electronic execution can coexist. [H27 pp. 547–549; H27 pp. 551–553]

Paris gained French stock trading from London as its electronic book grew, but a French transaction tax was also repealed in 1994. German banks coordinated migration of German bond futures to electronic DTB. Neither venue-share change identifies the effect of technology alone. [H27 pp. 543–544; H27 pp. 552–553]

## 18.3 When does a tick ration execution by queue position?

At full spread $s_t=a_t-b_t=\Delta_{\rm tick}$, improving best bid $b_t$ by one tick buys at ask $a_t$. A passive buyer must join the queue. Time priority rewards earlier arrivals and quick cancellations protect stale quotes (§13.2). Pro rata rewards displayed size, exposing an inflated posting to a sweep. Minimum resting times make size firmer but extend its exposure to news. Wide ticks can attract deep queues while deterring the less-informed takers who support them. [B3 p. 54; B22 pp. 412–414; G2 pp. 25–28; L1 pp. 74–77; L1 pp. 88–90; L2 p. 148]

In the Federation of European Securities Exchanges’ tick table 4 (2015), a €40 stock had a half-cent tick, a €100 stock five cents. A split can change relative tick size. Distinguish fraction of time, trades or traded value at one tick. Spare ticks are $s_t/\Delta_{\rm tick}-1$. Bid–ask bounce creates transaction volatility even at fixed quotes (§5.1). Across 120 liquid Nasdaq names in 2015, high-price spreads averaged roughly one thousandth of midpoint. Below \$10 this would breach the cent tick. Mean order size divided by mean best depth was typically under 10% in large-tick and above one half in small-tick stocks. The ratio cannot identify an individual fill probability. [G2 p. 25; L1 pp. 74–80; B4 pp. 69–72; BA p. 422]

A finer grid reduces the cost of stepping ahead of a resting order. A patient investor whose orders increasingly miss execution may respond by crossing more often. Across extreme FTSE 100 deciles sorted by volume-weighted spread in ticks in April 2012, typical best order size fell nearly threefold while first-five-level updates per trade rose about half. After NYSE decimalization, one reconstruction found more depth within 15 cents and less beyond. Almost no submitted marketable orders crossed so far. Unsubmitted blocks are missing, 15 cents varies in basis points, and adding mirrored quotes overcounts accessible depth (§17.5). [L1 pp. 75–76; L1 pp. 80–87; L1 pp. 88–90]

In the fourth quarter of 2013, the median daily fraction of 100-millisecond intervals ending with a changed bid was 3.84% for AAPL and 0.41% for ORCL. At about \$500 versus \$40 the same cent represented 0.2 versus 2.5 bp, but AAPL’s dollar turnover was also tenfold. On 30 July 2013, the next nonzero bid change after an AAPL uptick was downward in 63.5% of observations. Equal endpoint quotes can hide lost priority between samples. [C3 pp. 56–60; L1 pp. 80–84]

In the Harris model presented by Lehalle and Laruelle, latent width $Y>0$ in old ticks rounds to the nearest integer, minimum one. For stock $j$ and day $d$ with one active tick, fit a gamma distribution with mean $A T_j^{b_T}\sigma_{j,d}^{b_\sigma}P_{j,d}/\Delta_{\rm tick}$, using stock-level mean turnover $T_j$, daily relative volatility $\sigma_{j,d}$, mean price $P_{j,d}$, scale $A$ and elasticities $b_T,b_\sigma$. Integrate the gamma density over $(0,1.5)$ for one tick and $(k-0.5,k+0.5)$ for $k>1$. Counts $n_{j,d,k}$ give log likelihood $\sum n_{j,d,k}\log p_{j,d,k}$ for these bin probabilities. If the new tick is the old tick divided by $h$, multiply latent width by $h$ to express it in new ticks. Round to an integer, impose a one-tick minimum, then divide by $h$ to report the expected width in old ticks [L1 pp. 74–77; LA pp. 266–273]

$$
\frac{1}{h}\,\mathbb E\!\left[\max\!\left(1,\left\lfloor hY+\tfrac12\right\rfloor\right)\right],\qquad h\geq1. \tag{18.1}
$$

For the 60 most liquid FTSE names in April 2012, estimated widths fell with turnover and rose with volatility (in-sample pseudo-$R^2=0.8$). At $h=1$, the prediction less mean $Y$ measures rounding cost. With $h=5$, widths near one tick sometimes fell about half an old tick. Several-tick spreads changed little. Holding economic width fixed excludes supplier withdrawal. Some high-priced, thinly traded US stocks displayed unchanged or wider spreads after tick cuts. [LA pp. 270–273; L1 pp. 79–82; B22 pp. 412–414]

## 18.4 Who gains when venues compete on tick size and fees?

Historical US cent quoting at prices of at least \$1 allowed wholesalers to execute at a subpenny improvement. Just above \$1 the cent approached 1%, so cheaply bypassing the displayed queue was valuable. In March 2010 negligible improvements accounted for 10% of traded value in stocks just above that threshold. A midpoint fill shares half the spread. A nominal improvement leaves nearly all with the wholesaler. [G2 pp. 25–26; L1 pp. 91–93]

Some UK and Italian stocks faced 10 bp ticks when Turquoise cut ticks for five UK blue chips on 8 June 2009. A week later it added five UK and five Italian names. BATS matched the Turquoise and Chi-X schedules. Routers shifted orders toward better prices. Five venues harmonized discrepancies on 22 June. FESE announced domestic tables on 30 June. Temporary share gains show responsiveness to price, but evaluating the benefit also requires accessible size and routing cost. [L1 pp. 93–97; G2 pp. 25–26; L3 pp. 236–238]

At €100, a fee difference of 0.1 basis point saves a tenth of a eurocent per share. This can break a price tie but rarely pays for crossing an extra tick (§17.5). Posting subsidies need takers willing to pay. Alternative exchanges have rewarded takers or subsidized Spanish connectivity to attract the missing side. More volatility increases the compensation needed to induce makers to wait. [L3 pp. 236–238; G2 pp. 26–28; B22 pp. 415–416; L2 pp. 148–151]

In the speed model, $M$ makers and $N$ buyers compete for a trade whose buyer values the share $g$ above a common reference. The maker charges premium $h_{\rm price}$. Signed per-share fees $f_M,f_T$ sum to fixed $\bar f$, leaving $h_{\rm price}-f_M$ and $g-h_{\rm price}-f_T$ to maker and buyer. Independent Poisson response rates $\mu_i,\tau_j$ sum to $\bar\mu,\bar\tau$ within each side. A match waits for both sides in succession. Reciprocal mean total waiting time gives [LA pp. 250–252; L2 pp. 148–151]

$$
R=\frac{\bar\mu\bar\tau}{\bar\mu+\bar\tau}. \tag{18.2}
$$

Maker $i$ wins a fraction $\mu_i/\bar\mu$ of matches. Its profit per unit time is that fraction times $R(h_{\rm price}-f_M)$ less its speed cost $\beta_M\mu_i^2/2$. Buyer $j$ similarly earns its share $\tau_j/\bar\tau$ of $R(g-h_{\rm price}-f_T)$ less $\beta_T\tau_j^2/2$. Here $\beta_M,\beta_T>0$ measure each side’s technology costs. The venue earns $R\bar f$. Doubling the speed of the fast side buys little throughput when the other side supplies almost all the waiting time in (18.2). With each side choosing its technology investment, the model gives the efficient split [LA pp. 251–254; L2 pp. 149–151]

$$
 f_M^*=h_{\rm price}-\frac{g-\bar f}
 {1+[(M/N)(\beta_T/\beta_M)]^{1/3}},
 \qquad f_T^*=\bar f-f_M^*. \tag{18.3}
$$

To read (18.3), subtract the maker’s fee from its price premium. That difference is the maker’s share of the surplus $g-\bar f$ left after venue fees. If the two groups are equally numerous with equal technology costs, each receives half. With positive surplus, fewer makers or costlier maker technology increase the maker share, and the efficient maker fee can become a rebate. Costly taker technology can reverse the subsidy. Bouchaud proposes rewarding existing as well as new quotes as spreads widen, conditional on makers changing cancellation behavior. Transaction taxes of 10–20 bp instead penalize repeated inventory turns, encouraging wider quotes and reducing discretionary trades. Swedish taxes, stock splits and Paris tick bands give little support for lower volatility. A price-changing trade across a wider spread can look more informative. [LA pp. 252–254; L2 pp. 148–151; B22 pp. 415–418]

After NYSE eighths became sixteenths, one study found higher costs for urgent, high-participation blocks. Institutions could trade smaller children over longer periods or route electronically. A later decimalization sample contained more such worked orders. One study found lower specialist profit per trade but more trades (§18.8). Compare whole-parent cost and time, touch improvement, quote size and updates. Small ticks relative to spread reduced the predictive power of the best quote in one study, particularly material to clients lacking deeper feeds. Lehalle and Laruelle favored gradual cuts until another reduction ceased narrowing spreads. [L1 pp. 88–90; L1 pp. 97–102; B22 pp. 417–418]

## 18.5 What price and priority should clear a concentration of orders?

A fixing is a call auction that executes eligible orders together at a single price. A fund judged at the primary close can match its benchmark by trading in that fixing. A derivatives hedger instead needs its contract’s settlement window. These deadlines attract counterparties. In August 2012 fixings accounted for 26% of Deutsche Börse primary-market DAX volume. In the CAC 40 sample triple-expiry fixing volume was about half continuous volume. London convened an extra third-Friday intraday call. [L2 pp. 117–121]

At candidate price $p$, count eligible buy and sell shares $Q_b(p),Q_a(p)$, including market orders. Maximize matched size $M_{\rm fix}$, then minimize absolute excess shares $|U_{\rm fix}|$ among the tied prices, giving [H6 pp. 116–118; L2 pp. 121–122]

$$
\begin{aligned}
M_{\rm fix}(p)&=\min\{Q_b(p),Q_a(p)\}, & U_{\rm fix}(p)&=Q_b(p)-Q_a(p),\\
\mathcal P_1&=\arg\max_p M_{\rm fix}(p), &
\mathcal P_2&=\arg\min_{p\in\mathcal P_1}|U_{\rm fix}(p)|.
\end{aligned}\tag{18.4}
$$

Zero volume everywhere gives no fixing. With excess buying at every surviving price choose the highest, with excess selling the lowest. If imbalances vanish or switch sign use the last trade, possibly from the prior session. Imbalance is in shares, surplus in money (§2.5). Harris’s call matches seven shares for 1.6 in gains against eleven continuous trades for 1.0 by pairing a late seller with a high-valuing earlier buyer. This assumes limit valuations, assigned value for the market buy and no cost of waiting. A dealer can bridge the arrivals. [L2 pp. 121–123; H6 pp. 123–132]

Strict time priority ranks every order. Floor priority can protect just the first. Display precedence ranks the exposed tranche above reserve. Under pro rata, the 10- and 20-contract bids of §2.5 receive the same fraction filled, encouraging oversized postings that a sweep can execute in full. [H6 pp. 115–118; B22 p. 413]

Pre-auction messages for the FTSE 100, FTSE MIB, SBF 120, DAX and OMXS 30 stocks (1 January–30 March 2011) reported hypothetical fixing price, match and excess side/size. For indicative volume $V_t^{\rm fix}$ and final $V_T^{\rm fix}>0$, the ex-post match curve $(V_t^{\rm fix}-V_T^{\rm fix})/V_T^{\rm fix}$ can be zero despite turnover in order identity. Crédit Agricole’s median opening match grew fastest late, while the closing match recovered most of its shortfall early. A closing benchmark has no subsequent continuous session that day. [L2 pp. 123–125; L2 pp. 127–129]

In the German closing auctions the upper quartile of the indicative-volume curve rose above zero, meaning that the indicated match could exceed what ultimately traded. Adding an unchanged-price-grid order cannot reduce maximum volume, so a cancellation or revision must have followed. Participants saw the indication and had only partial information about the underlying book. Testing how the indication reacted was one possible motive. Deutsche Börse accepted submissions during a random extension up to 30 seconds, possibly longer after interruptions. New York’s opening print could follow its 9:30 submission cutoff. Deadline for entry differs from time of execution. [L2 pp. 122–128]

Entering a cross after its reference is known lets informed traders hit a stale price. Committing first creates an incentive to influence the forthcoming observation. Historical POSIT reduced that opportunity through confidential orders, random midpoint time and delayed reporting (§17.7). [H6 pp. 134–136; L2 pp. 118–121]

## 18.6 What kinds of competition should a trading rule encourage?

A trader stepping one tick ahead of an exposed bid gives an incoming seller a better price. The trader also acquires an exit opportunity if the original bid survives a fall in value. The seller receives the price improvement while the original bidder bears the cost of exposing its intention. Patient bidders may hide, split or withdraw orders. The same distinction matters for price discovery. Anticipating an informed purchase brings some information into price earlier, but reduces the return available to fund the next investigation. Anticipating an uninformed purchase accelerates a price move with no corresponding news. A venue comparing priority rules must account for the future orders it induces as well as the immediate price improvement on trades that occur. [H11 pp. 250–251; H18 pp. 389–391; B22 pp. 412–413]

A negotiated block pits a different investment against the displayed quote. A broker who has found both sides wants to keep the cross together. Standing traders supplied a price before the broker arrived. In Harris's historical US listed-equity example a member brought the matched orders to an exchange during market hours. A cross **exceeding 25,000 shares** could bypass earlier orders *at* its price. Better-priced standing orders participated at the block price and displaced part of the broker's match. This preserved a reward for improving the quote while leaving a reason to search for substantial undisplayed interest. Brokers could print at a regional exchange with fewer standing orders, so the protection depended partly on venue choice. The negotiated futures procedures in §16.1 used eligibility, size and reasonable-price requirements to address the related risk of a broker favoring a counterparty. [H15 pp. 333–335]

Time precedence and an economically meaningful tick make stepping ahead costly. In 1994–95 data from Paris and Toronto, large traders used undisclosed orders more often when the minimum increment was small relative to price. Enabling hidden orders lets an incoming trader discover a firm counterparty by committing to trade. A fill-or-kill instruction can keep an unsuccessful inquiry from becoming a displayed order. Detailed audit trails help identify brokers trading ahead of customers. Some venues also restricted members from acting as both broker and dealer. Delaying a block report can protect a dealer still acquiring or selling inventory, whereas other traders lose timely evidence of what traded. When the broker has already matched the whole position, that particular inventory justification for delay largely disappears. [H18 pp. 389–391; H15 pp. 333–336]

Minimum resting time increases reachable depth but exposes the maker on news, which can widen quotes or reduce size. IEX’s 350-microsecond fiber delay changes which latency investments pay. Discrete calls instead pool flow, helping quantities small relative to ordinary inter-call volume. Bouchaud estimates a 100-ms batch might change a routing race but intervals of minutes would be needed to reduce impact on 1% of daily volume. Longer batches delay cross-asset price discovery and invite other venues to trade between them. [B22 pp. 413–415]

A halt can ease a one-sided market if slower value buyers commit at reopening or the forced selling subsides. Anticipation of losing access can accelerate sales and draw prices toward the trigger. Unlike a scheduled expiry call, suspension alone guarantees no two-sided demand (§19.6). [H6 p. 130; B22 pp. 414–418; L2 pp. 119–121]

## 18.7 What does a designated dealer owe the market?

In the historical NYSE and American systems the designated specialist had to maintain meaningful two-sided prices for specified size even when others withdrew. It need not absorb a block or defend a stale price against news. Its quotes can coordinate auction submissions before trading, and its inventory can fill an imbalance. Public-book suppliers can perform either role voluntarily (§4.4). Designation assigns the duty when profits disappear. [H24 pp. 496–498; B1 pp. 8–10]

Suppose the book offers two contracts at 22.3 and eight at 22.7, with five bid at 22.2. A four-contract market buy lifts two at each offer. Selling two next prints 22.2 without new information. A specialist selling the second pair at 22.4 and repurchasing at 22.3 improves both customers’ prices and earns 0.1 each, provided the offset arrives before adverse news. Spread, size and reversal statistics cannot alone distinguish a liquidity gap from changed value. Live bids and offers give customers a better comparison than smooth last trades. [H24 pp. 497–498]

The negative obligation gave equal or better public orders first claim to incoming flow and discouraged the specialist from taking resting orders. A seller at 50 could otherwise lose a race to cancel on good news. These rules respectively protect the right to *supply* and the opportunity to revise before a better-informed trader *takes*. Regional restrictions and guarantees to fill customer limits differed. [H24 pp. 498–500]

The auctioneer enforced fair representation and conducted the open using displayed imbalances, without a separate fee. Some options classes instead had several capital providers or rotated unclaimed obligations electronically. A committee could select a sole specialist or send finalists to the issuer. Review combined spread, size, reversals, improvement and broker reports. Reassignment for poor service or misconduct was rare, while routing entrenched the incumbent’s information advantage (§17.1). [H24 p. 496; H24 p. 501; H24 pp. 509–510]

Rival dealers can take normal profitable flow yet use the designated dealer’s capital in stress. Capital requirements retain earnings for that obligation. Small market orders can receive improved prices while resting traders lose favorable fills. The venue collecting the revenue and the customers benefiting from continuity need not coincide. [H24 pp. 510–512]

## 18.8 How much discretion pays for the obligation?

A public seller commits before seeing the buyer. The specialist saw the book, incoming system orders and some floor interest, and could improve one tick for small favorable buys while passing suspected informed flow to public offers. A deep public bid cushioned purchases ahead of it, conditional on bids surviving and rules permitting use. The dealer had to show the public best and aggregate size, but could add personal size or commit at a better price. [H24 pp. 501–505]

At one tick wide, taking an incoming sale ahead of the public bid requires paying the ask. A finer tick lowers the price of selecting flow. Harris reports participation and profitability rising across eighths, sixteenths and pennies. A decimalization study reviewed by Lehalle and Laruelle found smaller trades, lower profit per trade and unchanged total profits despite higher participation. Reconciling them needs the period, size and net earnings on additional trades. [H24 pp. 499–500; H24 pp. 502–504; L1 pp. 88–90]

A *stop order* activates at a trigger. In Harris’s historical SPDR example another dealer improved the bid, frustrating a hedge premised on triggering a known sell stop. *Stopping an incoming order* guaranteed execution. With a bid of 50 and an ask of 50.10, a specialist stopped a ten-lot buy at 50.05 and displayed that bid. An incoming sale could meet it. Otherwise the specialist had to sell by day-end. It could sell sooner on bad news or wait for another seller on good news. [H24 pp. 503–507]

The stopped buyer obtains improvement, and a seller who already wished to trade may too. A seller induced by the bid takes the position the specialist preferred to avoid. The resting offer at 50.10 loses an especially favorable fill if price falls. Count this lost opportunity alongside incoming-order improvements. Commissions on agency orders and a thin-market dealer’s regular trading income offer alternative compensation without the same right of selection. [H24 pp. 500–501; H24 pp. 505–509]

In the opening call the specialist could decide **how much** to trade after seeing everyone else's instructions. Let $Q_b(p)$ and $Q_a(p)$ count eligible public buy and sell lots at price $p$, and suppose the dealer adds $z$ lots for sale at any candidate price in the example. For a given dealer quantity the executable total from §18.5 is [H24 pp. 508–509; B1 pp. 8–10]

$$
M_{\rm fix}(p;z)=\min\{Q_b(p),Q_a(p)+z\}. \tag{18.5}
$$

At 35.2 the public opening book has 30 bid and 15 offered. One tick lower the totals are 31 bid and 14 offered. One tick higher they are 18 bid and 34 offered. Without the dealer, 35.3 maximizes trades at 18. Selling 15 lets 30 cross exactly at 35.2. Selling its preferred 16 instead permits 30 trades at *both* 35.1 and 35.2, with one excess bid below or offer above. At 35.1, selling 16 adds to 14 public sells, leaving one of 31 public bids unfilled. At 35.2, it adds to 15 public sells, leaving one sell unmatched against 30 bids. Harris uses 35.1 and notes that selling 17 there could clear the last bid. The table leaves the tie to the rules or auctioneer. Selling 15 at 35.2 gives up one lot to preserve a tick on all the others, illustrating the value of choosing last. [H24 pp. 508–509; B1 pp. 8–10]

## 18.9 Across the five books

**Overlap.** Harris’s floor priority, Bouchaud’s continuous queue and Lehalle and Laruelle’s depth evidence connect the cost of stepping ahead to the size worth posting. A longer queue can attract takers but also presents informed traders with a larger stale order. Measure what survives until execution. [H6 pp. 113–115; H24 pp. 509–511; B22 pp. 412–414; L1 pp. 99–102]

**Extension.** Lehalle and Laruelle find that institutional parent orders can be worked in smaller children over longer periods even as the displayed spread narrows. During a call their order messages distinguish shares added or withdrawn from the final print. A benchmark can compel execution there even when waiting is costly. [H6 pp. 123–132; C3 pp. 56–60; B22 pp. 413–415; L1 pp. 97–101; L2 pp. 117–129]

**Disagreement and gaps.** Small immediate trades and large urgent parents can experience opposite cost changes after a tick cut. Specialist earnings results also differ with the sample although participation rises in both studies. Whether compulsory liquidity in stress justifies those normal-time privileges requires observing what voluntary suppliers would otherwise provide. [L1 p. 90; L1 pp. 97–102; H24 p. 500; H24 pp. 509–511; B22 pp. 406–408; B22 pp. 413–415]

## 18.10 Summary for the market maker

- Evaluate a rule by the incremental cost or benefit to the customer, the public liquidity supplier and the dealer. Identify who can move the trade elsewhere. (§18.1)
- Before replacing a missing order, establish what the venue accepted and matched. Distinguish equal application of a rule from equal access to the feed and matching engine. (§18.2)
- Compare the tick with the spread the instrument could support, then examine the priority and exposure of the quantity accumulating at the touch. (§18.3)
- Measure fees and price improvements on the complete instruction. Keep execution time and the fate of unfilled shares visible when comparing price grids. (§18.4)
- Establish how the auction treats a marginal order at the clearing price, when the last revision can arrive and which interests must participate at the fixing. (§18.5)
- Check whether a proposed priority or timing rule attracts a durable counterparty for the size required. Include the option to trade elsewhere between calls. (§18.6)
- Value a formal obligation at the times when ordinary dealers would withdraw. Identify the flow and capital available to support it then. (§18.7)
- Audit how a specialist's discretionary trade changes both its own inventory and the price and allocation that the public orders would otherwise receive. (§18.8)
