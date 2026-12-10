# Chapter 19: Stress, manipulation and stability

*Sources: H7, H9, H11, H12, H13, H28, H29, B10, B19, B20, B22, L2, LA*

After a sharp price move, a dealer may be facing informed orders, forced liquidation, or customers reacting to the move itself. The distinction determines whether to buy at a concession or withdraw a stale bid. Order records, funding constraints and independent valuations distinguish mechanisms that can leave similar price paths. [H12 pp. 259–264; H13 p. 294; B22 pp. 406–410; L2 pp. 169–172]

## 19.1 How can a dealer distinguish manufactured demand from new information?

In Harris’s stock promotion, filings already disclosed a proposed expansion in China. A buyer lifted prices after the announcement; observers read the rise as confirmation of unexpected news and bought too. Routing through several brokers made one source of buying look like several. Count only independent evidence when interpreting price, reported news and volume. [H12 pp. 259–263; H13 p. 294]

In one ending the promoter bought 250,000 shares for \$1.625m and resold them for \$2.675m, clearing \$1.05m. In another, analysts valued the technology and found stock to short; some lenders sold their holdings instead. Left with 400,000 shares costing \$3.1m, the promoter received just \$1.9m on exit and lost \$1.2m. Correction requires finance, stock borrow and an edge large enough to pay for research. A short seller faces genuine news risk as well as the cost of waiting. [H12 pp. 260–264; H12 pp. 268–269]

In the 1888 Chicago wheat corner a participant held September futures and controlled physical grain available for delivery. Shorts lacked an affordable way to buy back or deliver; wheat rose from about \$1 to \$2 between September 22 and 30. Correct valuation likewise cannot replace recalled stock for a small-float short. Clustered stops create another compulsory flow after a trigger, sometimes furnishing an exit for an initiator. Confidential triggers and deeper books limit that risk. [H11 pp. 254–257; H12 pp. 268–269]

Evidence that the news was fabricated, that trades left beneficial ownership unchanged, or that accounts coordinated to create false activity can establish deception. Buying, publishing genuine research and later selling can yield the same prints. Profit alone proves little about intent. A separate test uses flat-to-flat cash costs (§8.8). Inconsistent permanent revisions per anonymous share can reward a round trip even without information. [H12 pp. 265–270; H13 p. 294; B19 pp. 361–362]

In the slow, linear-response regime of the latent book (§8.7), buy steadily to $T$, then sell equally fast to $2T$. After $T$ this equals continuing the original square-root buy response plus a sell response at twice that rate starting at $T$. Relative to peak displacement $x^*(T)$ this gives

$$
\frac{x^*(t)}{x^*(T)}
  =\frac{\sqrt{t}-2\sqrt{t-T}}{\sqrt T},\qquad T\leq t\leq 2T.
\tag{19.1}
$$

At the zero crossing $\sqrt t=2\sqrt{t-T}$. Squaring gives $t=4(t-T)$, hence $t=4T/3$. Reversing at the same speed takes an additional $T/3$ to undo the price displacement. Bouchaud’s p. 361 gives $T/4$ in the text. The figure and linear kernel agree with (19.1). Fast buying leaves less latent demand underneath, permitting faster reversal. Cash cost integrates displacement against *all* signed purchases. In the nonlinear model the realized interaction kernel factors into a kernel times its complex conjugate with nonnegative weights, giving nonnegative cost for every closed schedule. An asymmetric price path need not yield a profitable round trip. [B19 p. 357; B19 pp. 360–362; H13 p. 294]

Match instructions, times, contemporaneous quotes, fills and account allocations. Reassigning the better of two fills later leaves the tape unchanged, leaking a block can worsen its next price, and failing to expose a cross can reward a favored counterparty. Confirmations reveal unauthorized trading; a client may authorize every fill and still be churned for commissions. Turnover alone establishes neither. Independent custody permits settlement across brokers; capital, reconciliation and protection in failure address whether assets can be returned. [H7 pp. 163–168; H7 pp. 169–171]

## 19.2 Which trades raise a problem of inside information?

A stock analyst’s independent conclusion from public facts and a printer’s inference from a confidential takeover document both predict prices. The material information would move price if generally known, but its origin and the duties owed differ. Passing a tip along does not make it public; a newspaper can own the content and timing of an unpublished column based on public facts. Both orders can cause the same dealer loss (§9.5). [H29 pp. 584–587]

Executives also diversify or raise cash. Harris describes plans adopted before learning material information, post-announcement windows, trade reporting, repayment of covered short-swing profits within six months and restrictions on shorting one’s firm. The US disclosure rules in Harris’s account required simultaneous public release for intentional selective disclosure and prompt release after unintended disclosure. These historic rules address different kinds of discretion. [H29 pp. 585–588; H9 p. 217]

Align who had access, when, which related instruments traded and when news became public. Before Colt’s 1986 recapitalization, roughly \$38,000 of options became worth \$1.5m. Access and transmission mattered more than a winning forecast or a social connection. Research kept secret for months may leave no identifiable announcement. Deterrence depends on detection as well as penalty size; ethics can sustain compliance, but selective enforcement and visible violations erode it. [H29 pp. 588–591; H29 p. 595]

A cheap public offer fills before good news, while a patient buyer may miss the same gain. Dealers widen quotes and outside investors demand a discount, raising the issuer’s capital cost. A lone funded insider can extract rents slowly; racing insiders reveal news faster. Value earlier prices by the decisions changed before disclosure. Trades easiest to detect precede imminent announcements, yielding the shortest advance. Moreover the private value of trading a secret can delay publication. [H29 pp. 591–595]

Trading privileges may replace salary and raise reported earnings, but shareholders trading frequently bear disproportionate execution losses. Risky gains are imperfect salary for a risk-averse manager. Withholding information from directors, choosing projects for tradable secrets or anticipating the firm’s repurchase can erode shareholder value. [H29 pp. 592–595]

A manager buying before project success risks personal losses and signals conviction; taking options in lieu of salary can do likewise. Buying after success is known gives upside without that discipline and can encourage excessive risk. Shorting one’s own firm reverses the incentive. The order’s exposure and timing determine its information content. [H29 pp. 595–599]

## 19.3 When can trading on prices amplify a valuation error?

A rise can draw buyers copying the price and dealers canceling asks. Buyers who cancel bids to cross the ask deplete both sides. Trend followers may anticipate that response. A skeptical seller needs stock to borrow and capital to survive a further rise that can force it to cover. Shared reactions to price, activity and volatility can synchronize independent firms before a value seller arrives. [H28 pp. 555–559; B22 pp. 406–411; B22 p. 418]

Let trader $i$ estimate unobserved value $V_t$ at $f_{i,t}$, with nonnegative weights $w_i$ summing to one and price $p_t=\sum_iw_if_{i,t}$. Its error $e_{i,t}=f_{i,t}-V_t$ retains fraction $\rho_e$ of its past value and copies market error $e_t=p_t-V_t$ with coefficient $\gamma_0-\gamma_2 e_t^2$ ($\gamma_0\ge0$, $\gamma_2>0$): extreme prices inspire less confidence. Add centered independent error $\eta_{i,t}$ and response $\beta_{i,t}$ to centered news $\xi_t^V=V_{t+1}-V_t$. A unit response incorporates that news increment in full. An existing error in the trader’s price estimate can still survive the update. Summing errors gives $r_e=\rho_e+\gamma_0$, $\bar\beta_t=\sum_iw_i\beta_{i,t}$ and [B20 pp. 372–374; H28 pp. 556–557]

$$
 e_{t+1}=r_e e_t-\gamma_2e_t^3+
             \sum_i w_i\eta_{i,t}+(\bar\beta_t-1)\xi_t^V. \tag{19.2}
$$

With private error variances bounded by $C$, their weighted average has variance at most $C\sum_iw_i^2\le C\max_iw_i$, vanishing for dispersed weights. Common overreaction remains. Near zero without shocks, errors multiply by $r_e$; for $0<r_e<1$ the time to 37% is $-1/\log r_e$, about 9.5 updates at 0.9 and 99.5 at 0.99. Above one, $e=r_e e-\gamma_2 e^3$ also admits $e=\pm\sqrt{(r_e-1)/\gamma_2}$. Slope $3-2r_e$ makes both locally attractive for $1<r_e<2$. Weak noise can sustain persistent misvaluation; with a large trader even its private error persists (§5.6). [B20 pp. 372–375; H28 pp. 556–558]

A stop or margin call can trigger another sale as its own impact crosses the next threshold. October 1987 portfolio insurance replicated a protective put by selling equity after falls and buying after rises. Harris’s \$100bn insured, 0.4% reduction per 1% decline and \$40 share price imply ten million shares to sell, 6.25% of normal 160m-share daily volume. Bouchaud instead uses \$80bn insured: a hypothetical 5% *hedge adjustment* gives \$4bn, 80% of \$5bn daily turnover. Neither measures actual sales on 19 October or immediate buying capacity. [H28 pp. 559–562; B22 pp. 409–412]

Private insurance totals were less visible than listed open interest. Anticipators could sell first and potential buyers wait for completion. SuperDot printers at times lagged over an hour, inviting duplicate telephone sales. Before the 19 October close futures traded more than 10% below the reported cash index, but stale stock prices prevented assured arbitrage (§14.4). US news, common global ownership and earlier falls in Asia and Europe leave multiple explanations for transmission. [H28 pp. 560–564; B22 pp. 411–412]

Falling marks can trigger other managers’ margin calls and sales even in unrelated holdings, as in August 2007 quantitative portfolios. Dealers cutting related bids can propagate falls without a call. In Bouchaud’s illustration, 1% of a company’s capitalization at 2% daily volatility liquidates about 1.5% below the holding’s mark. Applying that haircut elsewhere requires turnover and impact calibration (§8.2), plus risk while liquidating (§16.3). [B22 p. 412; B22 pp. 418–419; H28 pp. 563–564]

Palladium rose about 24% in three weeks after the March 1989 cold-fusion claim, then fell as replication failed: two fundamental revisions can resemble a bubble. Late-1990s Nasdaq fund inflows instead financed buying of the same low-float holdings that produced their reported gains. Iomega traded near a thousand times prior-year earnings in early 1996. Leverage in 1929 and cheap domestic funding in Japan before its end-1989 peak financed further demand. October 1989’s failed UAL financing explained takeover-stock declines more readily than a broad fall in thin trading; investigations produced no public evidence of the rumored manipulation. A contrarian needs independent value evidence and funding through the next adverse move. [H28 pp. 555–559; H28 pp. 564–571; B20 pp. 372–375; B22 pp. 409–412]

## 19.4 What evidence connects fragmentation to fragility?

A maker unwinding within minutes faces intraday price ranges; a close-valued fund also faces overnight news. Lehalle and Laruelle therefore ask whether fragmentation changed short-horizon volatility relative to daily risk, or changed correlations relevant to feasible hedges. [L2 pp. 169–174]

Spain’s Iberclear retained registration-code issuance until June 2011 despite MiFID from November 2007. Alternatives could arrange end-of-day BME crosses at extra cost. Chi-X first exceeded 0.5% of IBEX 35 trading in August 2009, well after entry in Britain. FTSE 100 and CAC 40 trade counts grew faster than IBEX 35 counts; counts proxy high-frequency activity but rise when identical size splits into more prints. [L2 pp. 169–172]

The authors estimate each 15-minute volatility as the square root of half the squared high–low range less $(2\log2-1)$ times squared close–open change, divided by mean price. They average across intervals and stocks and smooth over 20 trading days. UK minus Spain, rebased on 6 June 2007, was positive mostly until February 2010, then oscillated around zero with negative excursions. Normalizing by each market’s daily volatility left the difference near baseline until February 2010. The later break and unequal sovereign-debt exposures prevent identification of a MiFID effect. [L2 pp. 172–174]

Split log returns into previous close to open and open to close. Average within-index pair correlations in successive six-month windows. In CLES 60, DAX, CAC 40 and IBEX 35, overnight co-movement accounted for much of the daily spikes; intraday correlations rose sharply in 2010 and 2011. Faster incorporation of shared news can raise observed co-movement even at fixed economic exposures. Pair correlations cannot distinguish learning from transmission of a disturbance. [L2 pp. 174–177]

Human error halted Euronext cash markets at 16:42 CET on 13 October 2010. Resumption was announced at 17:20 without market data. Midpoint matches stopped; primary-pegged orders were suspended or canceled. Most large names traded elsewhere but some midcaps stopped; certain prices deviated about 2%. A dealer had to verify its own live orders as well as alternate hedge prices. Prompt consolidated reporting, including smaller eligible dark trades, could support price discovery during an outage without guaranteeing executable depth. [L2 pp. 183–186]

## 19.5 How did volume and depth interact on 6 May 2010?

On 6 May 2010 the S&P 500 was down about 1% by noon amid European debt concerns. The decline accelerated before 14:00; at 14:32 a large investor began selling E-mini futures under a volume mandate without a price floor. By 14:46 the index was about 7% below its level 50 minutes earlier, before recovering to 1,123.5. P&G fell \$61.50 to \$39.37 (36%) from 14:40 to 14:47. Volume had risen since 13:30 while one-minute volume-weighted spreads exceeded \$2 during the disruption. Turnover concealed worsening execution; a late-day recurrence would affect closing marks. [L2 pp. 177–180]

Bouchaud describes 75,000 E-minis, about 8% of typical daily volume, and attributes bid withdrawal to large displayed sell limits. Lehalle and Laruelle describe a parent with no price floor. The broker could send limit-priced children under that parent. The accounts do not establish the share of resting versus crossing children or the contribution of the display alone. [B10 p. 200; L2 pp. 177–180]

Futures and SPY led cash stocks slightly. Fast buyers of the futures could hedge in equities, whose buyers could hedge back in futures. Divergent prices also raised stale-leg risk, leading dealers to withdraw. Paused internalization returned retail orders to lit books. NYSE Liquidity Replenishment Points slowed local trading while aggressive orders could reroute to other venues. The sequence supports several mechanisms without measuring their individual contributions. [L2 pp. 179–183; LA pp. 261–263]

A volume tracker counts dealers passing the same risk among themselves as additional volume, permitting more selling despite no new long-term buyer. For book side $u\in\{b,a\}$, define incoming marketable flow $F_t^u$ and normal refill $\bar F^u$ in normalized lots/time, net $r_t^u=F_t^u-\bar F^u$ and accumulated excess $R_t^u$. Sales hit bid $b$, buys ask $a$. Impact per lot $I_t^u$ is reciprocal depth, with proportional volatility $\sigma_I$, Brownian shock $W^u$ and unit sensitivity to cumulative excess. [L2 p. 180; LA pp. 261–263]

$$
dR_t^u=r_t^u\,dt,\qquad
\frac{dI_t^u}{I_t^u}=\sigma_I\,dW_t^u+dR_t^u.\tag{19.3}
$$

The model reference price $S_t$ has a separate Brownian news term $\sigma_P\,dW_t^P$, with $\sigma_P$ in price units per square root of time. Excess buying pushes price up with impact measured at the ask. Excess selling pushes it down with impact measured at the bid. [LA pp. 262–264]

$$
dS_t=\sigma_P\,dW_t^P+I_t^a\,dR_t^a-I_t^b\,dR_t^b.\tag{19.4}
$$

To isolate recycling, let $r_0>0$ be the initial excess sell rate. The model represents the fraction of traders participating in the hedging loop by a constant $0\leq\rho_H<1$ and assumes that this same fraction of selling returns in each round. After $n$ rounds, including the initial sale, the approximate total rate is the sum of successive contributions. [LA pp. 263–265]

$$
r_n^b\simeq r_0(1+\rho_H+\cdots+\rho_H^{n-1})
=r_0\frac{1-\rho_H^n}{1-\rho_H}.\tag{19.5}
$$

With no recycling the rate stays at $r_0$. A persistent loop drives it toward $r_0/(1-\rho_H)$ while the original sale continues. Even when that rate levels off, depth can keep falling. In (19.3) the drift of log impact is the excess rate less half its variance rate. With the Brownian motion and cumulative excess measured from zero, its level is (19.6). [LA pp. 262–265]

$$
 I_t^b=I_0^b\exp\!\left(R_t^b-\tfrac12\sigma_I^2t+\sigma_I W_t^b\right).
 \tag{19.6}
$$

With constant excess selling and zero noise, cumulative excess grows linearly in time and (19.6) makes bid impact grow exponentially. If ask-side flow just balances its normal refill, its contribution to (19.4) is zero. The same excess sale rate then produces an increasingly steep price decline as the bid thins. The appendix’s squared-time exponent instead requires roughly linearly rising excess flow. Bounded recycling in (19.5) gives asymptotically linear cumulative excess. Either can accelerate the fall, but the additive price model can cross zero and the example estimates neither the actual crash trajectory nor recovery probability. Depth monitoring or replenishment requirements target changing impact before a price trigger fires. [LA pp. 263–266; L2 pp. 179–181]

Dow-based market-wide breakers did not fire. Subsequent US measures included five-minute single-stock pauses after qualifying five-minute moves (initially 10% for S&P 500 names), action against far-away nominal quotes, and broker controls on customer access. Reconstructing hours of trading took nearly five months; the SEC approved a consolidated audit trail in July 2012. Audit trails explain events afterward, while depth triggers, price bands and post-print pauses intervene at different times. [L2 pp. 181–183; LA pp. 265–266]

## 19.6 What does a circuit breaker preserve, and who bears the cost?

A halt stops matching; a price limit permits trades inside the band until nobody accepts its prices. Neither supplies a buyer. Both delay adjustment to permanent news. For forced sales, publicity can attract value buyers, allow margin payers to find funds and give clients time to reconsider stops. A reopening call lets all successful bidders pay its clearing price, reducing the risk of being picked off at the start of a sweep. [H28 pp. 572–575; B22 pp. 414–415; L2 pp. 187–189]

Anticipated closure can pull sales forward, pushing prices toward the threshold. Discretion makes exact triggers less predictable, but buyers awaiting an alert may monitor less. A rebound cannot identify the continuous-trading counterfactual. If a hedge market stays open, concentrated demand can exhaust it; if ETF components close, reference prices vanish. Closing every related contract also removes alternatives for transferring risk and discovering value. [H28 pp. 572–575; B22 p. 415; L2 pp. 187–189]

Static bands use a preopen reference; dynamic bands follow recent prices. Local and market-wide triggers affect different hedges. Identical percentage moves also mean different things at the open or on a volatile day. Lehalle and Laruelle propose conditioning on liquidity and intraday volatility. China withdrew its frequently triggered rules in January 2016. US ten-year Treasury yields fell 35 bp in minutes on 15 October 2014 in a different, less electronic dealer market whose orders were harder to reconstruct. Coordination for the same asset does not establish a universal threshold for unrelated or correlated assets. [L2 pp. 187–189; H28 pp. 574–575]

A futures long losing \$10,000 per point has \$100,000 margin and \$100,000 outside. After a sudden 25-point fall its \$250,000 loss exceeds all assets, weakening incentives to transfer outside funds. A five-point daily limit first costs \$50,000 in variation margin. A trader hoping to recover may replenish \$50,000 on each of two days. These transfers give the broker control of collateral that was previously outside the margin account. The identical ultimate fall can now leave it holding the outside \$100,000. Staging collateral collection protects clearing members without ensuring a tradable exit. [H28 pp. 573–575]

Margins constrain position size; taxes charge turnover. Both can deter destabilizing orders and the value buyers absorbing them. Driving out uninformed orders worsens selection and weakens research incentives. Historical NYSE Rule 80A required tick-sensitive orders for S&P 500 index arbitrage after roughly a 2% Dow move either way. Delaying cash–futures arbitrage can suppress measured cash volatility simply by delaying news. Harris judged the likely effect on temporary volatility small and adverse, with few independent events for testing. [H28 pp. 575–578; B22 pp. 415–417]

Officials blamed for inaction after 1987 had an incentive for visible, mild intervention. Under Rule 80B on 27 October 1997, a 350-point Dow fall (about 4.5%) halted trading for 30 minutes; a further 200 points ended the session. In 1998 thresholds changed to roughly 10/20/30%, the first two durations dependent on time of day. By contrast Rule 80A protected specialists against arbitrageurs taking stale quotes or competing to supply liquidity in either direction, giving them a private reason to support it. [H28 p. 573; H28 pp. 577–581]

In 1987 increasing processing capacity and small-order access addressed operational failure directly. Where an earlier overvaluation is now reversing, Harris instead favored cheaper independent research and easier shorting, including relaxing the uptick restriction and letting short sellers receive interest on proceeds. A pause during the fall cannot supply informed selling before the peak. [H28 pp. 577–578; H28 pp. 581–582]

## 19.7 Across the five books

**Overlap.** Harris’s promotion treats a rising price as the source of further orders. In Bouchaud’s valuation model shared copying persists while independent opinions average out. A dealer needs independent evidence; correcting even a known error requires borrow and capital through adverse moves. [H12 pp. 259–264; H28 pp. 555–559; B20 pp. 372–375; B22 pp. 406–412]

**Extension.** Portfolio insurance triggers sales on price declines. Volume mandates can trigger them at an unchanged price when intermediaries recycle risk. Lehalle and Laruelle’s E-mini account calls for linking the original mandate to inventory transfers and the depth actually replenished. [H28 pp. 559–563; B22 pp. 409–412; L2 pp. 177–183; LA pp. 261–266]

**Disagreement and gaps.** A pause can attract funded buyers or accelerate and displace sales. The reopening shows only the realized outcome. UK–Spain volatility differences similarly reflect unequal crisis exposure as well as fragmentation. Identifying a rule’s effect requires comparable markets or orders under the alternative. [H28 pp. 572–578; B22 pp. 413–416; L2 pp. 169–177; L2 pp. 183–189]

## 19.8 Summary for the market maker

- Reconstruct the news and the sequence of orders separately. Test an alleged round-trip profit on realized cash after the position is flat. (§19.1)
- For informed flow, distinguish the quote's expected loss from the evidence required to establish access to confidential information and discretion over the trade. (§19.2)
- Before buying a decline, estimate the compulsory sales left, the capital needed to wait and which of the apparent valuation signals depend on the price itself. (§19.3)
- Check which live reference feeds and hedge markets each venue requires. Split intraday and overnight risk before attributing co-movement to trading. (§19.4)
- Compare executed volume with net risk absorbed and the rate at which bid depth returns. A volume-driven seller can accelerate as inventories circulate among dealers. (§19.5)
- At a price boundary, identify every affected venue, the reopening rule, the alternatives for hedging and the collateral that can be called before trading resumes. (§19.6)
