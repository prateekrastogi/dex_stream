# Chapter 14: Adverse selection, signals and several assets

*Sources: H8, H10, H13, H17, H23, B14, B17, C3, C10–C12, G5, G6, G11 (via GOM)*

A dealer just sold stock at its ask. If the buyer anticipated news, replenishing the stock may cost more than the concession earned. If buying pressure is temporary, the dealer may repurchase more cheaply later. A hedge can offset common price movements while the desk waits. The choice depends on what the order predicts, which inventory it leaves and whether the hedge can actually be traded. [H13 pp. 287–292; H17 pp. 347–350; C10 pp. 248–250; GOM pp. 24–25]

## 14.1 How much does an informative fill cost?

The dealer bids $S-\delta^b$ and offers $S+\delta^a$ for one share, with quote distances in price units as in §12.2. Every market buy raises reference price $S$ by a random jump with mean $j^+$ and every sell lowers it by a jump with mean $j^-$. Rates are $A^a,A^b$ per time. The dealer observes every arrival. A buy executes its ask with probability $e^{-\kappa^a\delta^a}$ and a sell executes its bid with probability $e^{-\kappa^b\delta^b}$, where $\kappa^a,\kappa^b>0$ are inverse-price sensitivities. Conditional on side, fills and misses have the same mean jump. This can fail in a queue, where orders that penetrate farther have larger measured responses (§10.3). Independent Brownian innovations contribute zero mean to a linear mark. [C10 pp. 248–250; B17 pp. 327–329]

Write value as cash $X$ plus marked inventory $qS$ plus surplus $h(t,q)$. A buy moving the reference by $j$ earns $qj$ on a miss. A fill exchanges one share now worth $S+j$ for $S+\delta^a$, leaving $q-1$ shares. Relative to a miss, value changes by $\delta^a-j+h(t,q-1)-h(t,q)$. A bid fill similarly acquires a share immediately marked down. The adverse move on a filled share can cost money even when buys and sells give zero mean market drift. [C10 pp. 249–250; H13 pp. 287–289]

On each permissible side maximize the fill probability times this gain over a miss. For the ask, the expected gain inside the fill term is $\delta^a-j^++h(t,q-1)-h(t,q)$. Raising $\delta^a$ adds a price unit per unit increase on each remaining fill and reduces its probability at relative rate $\kappa^a$. An interior optimum therefore leaves expected gain $1/\kappa^a$ per ask fill after the markout and inventory adjustment. Solving for the two depths gives

$$
\begin{aligned}
\delta^{a*}&=1/\kappa^a+j^+ + h(t,q)-h(t,q-1),\\
\delta^{b*}&=1/\kappa^b+j^- + h(t,q)-h(t,q+1).
\end{aligned} \tag{14.1}
$$

Withdraw whichever side would breach the inventory limit. The spread contains a direct allowance for both adverse jumps. In addition, their rates determine the reference drift $\mu=A^a j^+-A^b j^-$. Holding $q$ shares earns $q\mu$ per time in expectation, and incurs the running charge $\phi q^2$ per time, where $\phi\ge0$ prices inventory exposure. This changes the function $h$ that appears on both sides of (14.1). Adding two historical average markouts to quotes computed under the old inventory policy would miss that second effect. [C10 pp. 249–252]

For common $\kappa$, use the matrix transformation $w_q=e^{\kappa h(t,q)}$ of §12.2. The $q-1$ and $q+1$ coefficients become $A^a e^{-1-\kappa j^+}$ and $A^b e^{-1-\kappa j^-}$. The diagonal is $\kappa(q\mu-\phi q^2)$. An adverse jump raises the required concession and reduces transitions on that side. A closing charge of $\alpha q^2$ at deadline $T$, with $\alpha\ge0$, gives $w_q(T)=e^{-\kappa\alpha q^2}$, consistent with the objective on Cartea p. 249 and the vector on p. 251. [C10 pp. 249–251]

If the depth sensitivities, rates and jump distributions match across sides and the bounds are symmetric, changing $q$ to $-q$ interchanges bids and asks. Set both jumps to zero and the original quoting problem returns. With unequal rates, a drift toward a *positive* position can be desirable. In Cartea and co-authors' numerical example incoming buys occur twice as often as sells and each direction has the same mean jump. A long position participates in the resulting appreciation. For a running charge of 0.05 the book reports a zero net fill rate around five shares, and for a charge of 0.2 near one. The zero is where rates of buying and selling by the desk balance. At unequal customer arrival rates this need not occur at equal quote distances. There is a numerical inconsistency worth catching before using those targets. With the listed positive and negative order rates of 2 and 1, jump 0.005, depth sensitivity 100 and running charge 0.05, the dominant eigenvector of the tridiagonal matrix above gives net inventory drift about +0.004 shares per second at zero shares and −4.53 at one share. Its stable crossing is between zero and one. The reported five-share target cannot be recovered from those inputs. The figure also shows fill rates beyond the incoming market-order rates at extreme inventories. Such rates are possible in an unconstrained exponential-intensity calculation. They cannot result from thinning the indicated market-order stream with a probability. If depth is floored at zero to preserve that interpretation, the interior matrix calculation ceases to apply at a binding floor and the constrained control problem must be solved again. [C10 pp. 249–253]

### When the dealer can choose its counterparty

A buy suggesting good news can justify raising the ask against further informed purchases and raising the bid to replenish sooner. Paying another dealer’s ask removes delay. If the customer was uninformed, that same response can buy back too dearly, attracting value sellers or paying a spread unnecessarily. A larger or more urgent purchase can therefore warrant a stronger revision when it raises the inferred probability or size of the informational advantage. [H13 pp. 287–292; C10 pp. 248–250]

Small displayed size prompts customers seeking more to reveal urgency or identity, unless a broker conceals it. Harris describes a US dealer offering patient institutions sliced execution alongside its retail flow. A dealer free to choose counterparties can quote more generously to flow it judges less informed. Patient clients obtained size while the dealer replenished. Customers needing to exploit imminent news found the service less attractive. A publicly accessible firm quote allows less screening. [H13 pp. 288–291]

A small trade from a known informed client can protect the dealer’s larger position by revealing a stale price. Check the inference against news and other quotes. A trader anticipating a mechanical response could buy a little, wait for the dealer to raise its bid, then sell more through an anonymous broker. [H13 pp. 289–292]

## 14.2 Should a signal change the price, the side or the time to sell?

An order may change expected *drift* without moving the midpoint at once. Let $a$ be the centered drift signal, in price per time. It decays toward zero at rate $k_a$, receives Brownian innovations, rises by $u^+$ on buys and falls by $u^-$ on sells. Price accrues that drift plus Brownian news. Holding $q$ shares earns $qa$ per time against charge $\phi q^2$. The desk chooses whether to post at each side of fixed spread $s$ within inventory limits. [C10 pp. 253–255]

Compare posting an ask with staying off that side for one buy arrival. Both actions see the signal jump to $a+u^+$. The expectations below average over the jump size given the incoming side and current state. Posting earns half the spread and changes inventory from $q$ to $q-1$. Staying off earns nothing and keeps $q$. If $h(t,a,q)$ is the surplus above marked wealth, the gains from posting either side, conditional on its corresponding arrival, are

$$
\begin{aligned}
g_a&=s/2+\mathbb E[h(t,a+u^+,q-1)-h(t,a+u^+,q)],\\
g_b&=s/2+\mathbb E[h(t,a-u^-,q+1)-h(t,a-u^-,q)].
\end{aligned} \tag{14.2}
$$

Post a feasible side if its gain is positive. Equality means indifference. Using the old signal in either continuation value would compare two futures neither of which follows the event. When eligible orders fill with an independent probability below one, the incremental reward per arrival is multiplied by that probability. The signal still jumps on a miss. Recompute future value with the new effective fill rate, since the time needed to turn the position has also changed. [C10 pp. 253–255; C10 p. 257]

With symmetric flow and little inventory or drift, both sides can pay. In the 60-second example a flat desk’s positive signal decays and it posts both sides. A buy fills the ask, leaves the desk short, and raises its forecast. Both changes favor a covering bid. Subsequent buys can reinforce that choice even if the desk has withdrawn its ask. Near the deadline little drift can accrue, so the closing charge gives inventory more influence. [C10 pp. 254–257]

### Working out a residual sale from displayed imbalance

Now suppose the dealer holds a positive position and may only sell. It stops at time $T$ or on selling its last share, whichever comes first. It chooses ask distance $\delta\geq0$ from $S$ and receives $S+\delta$ for each filled share. The state $z$ describes the imbalance of the displayed queues. In §7.7 we estimated its switching rates $G_{zj}$ and its state-specific market buy and sell rates $\lambda_z^+,\lambda_z^-$. Orders can move the midpoint even when they miss the ask, and new postings and cancellations can move it between trades. The signed mean change per unit time, $\mu_z$, sums each of these event rates times its signed mean price change in state $z$. Two regimes can give the same immediate expected price drift while giving very different chances of a passive sale. [C12 pp. 289–292]

After subtracting cash and marked inventory write the remaining value as $h(t,z,q)$. It is zero at $q=0$ and equals $-\alpha q^2$ at $T$. Define $d_q=h(t,z,q)-h(t,z,q-1)$, the continuation surplus sacrificed in selling one share, and $\bar j_z^+$ as the mean upward change in the reference on a market buy. In the trade-by-trade cash accounting on p. 291 the share is sold at the *pre-jump* reference plus the dealer's depth. This is just the ask-fill comparison in §14.1. Independent thinning of buys with probability $e^{-\kappa\delta}$ gives

$$
0=\partial_t h+q\mu_z-\phi q^2+
\sum_j G_{zj}\{h(t,j,q)-h(t,z,q)\}
+\lambda_z^+\sup_{\delta\geq0} e^{-\kappa\delta}(\delta-d_q-\bar j_z^+). \tag{14.3}
$$

The first three terms value elapsed time and the position being carried. Switching regimes changes the value of every future fill opportunity. The last term values the share sold given a buy now. It charges one share of the buy-induced markout because the dealer has already credited the buy-induced jump to all $q$ shares through $q\mu_z$. [C12 pp. 289–292; C10 pp. 249–250]

There are two distinct discrepancies on the original pages. First, the reduced equation on p. 292 omits $\bar j_z^+$ from the fill term although the full equation on p. 291 sells at the pre-jump quote. Second, even using the reduced equation as printed, the proposed feedback reverses the sign of $d_q$. For any fixed cash sacrifice $d$, differentiating $e^{-\kappa\delta}(\delta-d)$ gives $e^{-\kappa\delta}[1-\kappa(\delta-d)]$. It changes from positive to negative at $1/\kappa+d$. With the passive depth constrained to be nonnegative, the interior solution or zero gives

$$
\delta^*=\max\{0,1/\kappa+d_q+\bar j_z^+\}. \tag{14.4}
$$

For the printed reduced equation alone set $\bar j_z^+=0$ in this expression, retaining the plus sign on $d_q$. The notes identify the second discrepancy. The first matters if the same fill both changes the reference and transfers the share. A terminal check fixes the direction independently. Liquidating one share releases more of a quadratic terminal charge when the position is large, which makes $d_q$ more negative and draws the ask closer. At the floor, the order remains passive under the assumed matching rule. Executing a market order immediately requires an additional action with its own cost and timing. [C12 pp. 291–293; C10 pp. 249–250]

The reported simulation has four shares, 300 seconds, five regimes and no between-trade price changes. The invariant buy rate of 0.0727 per second implies 21.8 expected opportunities, requiring about one fill in five. Favorable drift lets a seller ask more. In a sell-heavy state the seller quotes closer to avoid a declining price, though sells cannot fill its ask. A fill reduces inventory pressure and lets the next ask move outward. Across 10,000 paths the mean and quantiles describe completion risk. The discrepancies above prevent verifying those simulations from the printed feedback. [C12 pp. 292–294]

At a fixed ask the seller can wait or withdraw. Permitting immediate execution adds the bid-price alternative of §13.7. Permitting both sides adds the inventory cost of a purchase as in (14.2). The same imbalance forecast can therefore produce different actions under different mandates. [C12 pp. 292–295; C10 pp. 253–255]

## 14.3 What would make two prices converge?

To hedge one unit of asset $A$, sell $w_H$ units of $B$ chosen to offset the common risk factor. For prices in one currency the package’s marked basis is $\mathcal B_t=S_t^A-w_H S_t^B$. With fixed weights the gross gain from $t$ to $u$ is $\mathcal B_u-\mathcal B_t$, even if both prices fall. Financing, income and terms of exit determine fair basis. Its difference from the tradable basis is the arbitrage spread. [H10 pp. 232–235; H17 pp. 347–350]

**Delivery or conversion.** Buying, financing and storing wheat against a short future locks in a gain if proceeds exceed every cost of delivering the required grade and location. The reverse trade needs cash wheat to sell or borrow. Freight similarly bounds prices across locations for a trader able to ship. Entering inside that bound requires unwinding profitably before paying for transport. [H8 p. 185; H10 p. 232; H17 pp. 350–354]

A processor can crush soybeans into meal and oil when selling the outputs covers beans, processing and carry. Cheap meal and oil cannot be turned back into beans, so the reverse adjustment takes time. Stock-index futures instead converge by cash settlement. Before expiry a hedged basket earns dividends and needs financing. Holding a representative subset cuts transaction costs but introduces tracking risk. [H17 pp. 352–356]

**Convergence contingent on an event.** On February 8, 2000, Ortel closed at \$161.50 and Lucent at \$54.1875. The announced merger offered 3.135 Lucent shares per Ortel share. At these marks the stock promised for one Ortel share was worth about \$169.88. A trader buying one Ortel share and shorting 3.135 Lucent shares would receive exactly the shares needed to close the short *if the deal completed on those terms*. The quoted difference of about \$8.38 per target share was the gross opportunity at the closing marks. The deal actually closed on April 28. A later close would have changed the holding period, the return on short proceeds and any dividends owed on the short. Failure would have left the dealer long the standalone target and short the acquirer after the exchange right disappeared. [H17 pp. 360–365]

A fixed share ratio determines the conditional hedge. A fixed cash or constant-value stock offer resembles a dated cash claim. Mixed offers combine them, and a collar can make the share ratio depend on the acquirer’s average price. Repricing the chance, terms and date of completion requires the contract as well as the prices. [H17 pp. 362–366]

**Statistical convergence.** Two stocks can respond to the same news without either giving a right to receive the other. A dealer who uses a historical return toward the mean to price both legs must decide whether new information has changed that mean. Harris’s failed Ford–GM trade illustrates the danger. The trader bought GM and sold Ford after Ford appreciated. News of stronger sales for a Ford model at the expense of a competing GM model gave the divergence a business explanation. Holding both legs removed some common industry exposure while preserving precisely the firm-specific exposure that had moved. A maturity spread likewise retains news concerning the interval between maturities, and a credit spread retains differences in default risk. A multistock factor portfolio can spread specific risk across names while remaining exposed to a change in the estimated factor relationships. [C3 pp. 63–65; H10 pp. 233–235; H17 pp. 356–362]

A slow quote exposed to news already reflected in the hedge invites immediate arbitrage. Temporary customer pressure can instead justify posting on the cheap leg against a hedge. If issuer-specific news has changed the relation, or one leg has corrected an earlier error, a round trip can consume four execution costs with no gain. Identify the leg that moved, the available news and the flow before pricing convergence. [H10 pp. 233–235; H17 pp. 358–362; H17 pp. 373–375]

Buying the underlying and selling futures transfers liquidity to investors wanting long futures exposure and can create a contract. An options dealer can similarly write a contract and hedge the stock sensitivity of its whole book. Trading a small matched package through a temporary imbalance needs less capital than holding a large position to delivery. The spread must cover trading, carrying and adjusting the hedge. [H17 pp. 349–350; H17 pp. 353–355; H17 pp. 375–376]

## 14.4 Can both legs be traded and carried?

A basis seen at two midpoints gives the dealer a proposed trade. To price immediate execution, let $a_t^i,b_t^i$ denote the ask and bid of asset $i$ for the required quantity, assuming both prices can be obtained. At entry the dealer buys one $A$ and sells $w_H$ units of $B$. At exit it sells the first leg and buys back the second. Let $K_{t,u}$ denote fees and net carrying costs per unit of $A$ over the interval. Subtract dividends and other income actually retained when computing these net costs. With a fixed hedge ratio the round-trip cash gain is

$$
\Pi_{t,u}
=(b_u^A-w_Ha_u^B)-(a_t^A-w_Hb_t^B)-K_{t,u}. \tag{14.5}
$$

Buying costs the package ask in the second parentheses. Selling yields the package bid in the first. When the markets return only to their initial quotes, an immediate round trip gives up the full spread on each leg, weighted by the quantities traded. The projected change in reference basis must cover this price concession and carry. A midpoint series sampled at regular intervals can estimate a reversal while giving no assurance that both entry prices or both exit prices were available for the intended size. [H17 pp. 349–350; H17 pp. 363–368; C3 pp. 63–65]

Separate market orders expose each leg to prices changing before execution, particularly as competing arbitrageurs act. Separate limits cap the two execution prices but permit a single leg to fill. Until the hedge fills or the dealer unwinds, it bears outright stock volatility and possibly another spread. The same risk recurs on exit. [H17 pp. 364–368]

Use nearly simultaneous marketable orders in liquid books. If one leg is illiquid, working it first retains the option to abandon before it fills, while leaving a more liquid hedge afterward. When both are illiquid, match slices. Harris’s proposed purchase of 75 contracts against a sale of 60 starts with 25 against 20. After an isolated 25-lot purchase, finish the 20-lot sale before buying again. Working several slices at once increases potential imbalance. [H17 pp. 365–368]

After the hedge is assembled, compare three ways the position can lose. First, the market basis may widen temporarily even though the original fair-value calculation survives. Gross exposure scales the loss in proportion to size. Second, the calculation itself may be wrong. A holding company’s stake in a listed subsidiary can appear more valuable than the whole parent. Debt and prospective tax on the sale of appreciated shares reduce the residual value available to its shareholders. An unadjusted short of the subsidiary can therefore be too large. Third, the basis can ultimately converge as expected while a long delay raises net carry above the projected gain. Borrow fees, replacement dividends on shorts, storage, insurance and the cost of funding longs can change independently. A recalled loan can require the short to be covered immediately if no replacement stock can be borrowed. [H17 pp. 367–374]

Consider Harris’s Mechanical Technology and Plug Power example. Buying 1,000 parent shares at \$23.50 and selling 640 subsidiary shares at \$36.25 left a \$300 marked difference. The trader still had to finance the \$23,500 long purchase under the example’s assumption that short-sale proceeds earned no interest. By March 10, 2000, the long was worth \$90,000 and buying back the short would cost \$95,840. The net marked loss since entry was \$6,140 before carrying costs. The short alone had lost \$72,640, which the trader had to deliver to its broker even though most of that loss was offset by a gain on the long. The residual recovered to \$12.60 per parent share four days later. A trader forced out at the margin call could never collect that recovery. [H17 pp. 370–374]

A hedge can reduce net price risk while demanding cash for margin on the gross short. Before increasing a losing package, check whether the wider basis reflects temporary flow or a change in the contract, issuer or carry. Size the trade for the cash needed to hold it to an executable exit. [H10 pp. 233–235; H17 pp. 367–375]

## 14.5 When does a price discrepancy justify a position in several assets?

An increase in the price of one stock relative to another can reward a dealer for buying the cheaper leg, provided the discrepancy is temporary and both legs can be traded on acceptable terms. A semiconductor stock and a sector fund give this proposition an economic basis. On November 1, 2013, Intel accounted for about 20% of the holdings of the semiconductor ETF SMH. Intel news could therefore affect the fund mechanically, while industry news could move both prices. Firm-specific news could also change their fair relation. Even if that relation holds, the first leg of a pair leaves the dealer exposed until the second trades. A model that buys the entire basket for a fixed cost is assuming away that interval. [C3 pp. 63–65; C11 pp. 258–259; H17 pp. 362–368]

### From two price histories to a trading signal

Suppose the vector of midpoints $S$ has drift $K(\theta-S)$, with a constant matrix $K$, long-run levels $\theta$ and Brownian price shocks. For a row vector $b_U^\top$ such that $b_U^\top K=k b_U^\top$, the basket $U=b_U^\top S$ has drift $k(b_U^\top\theta-U)$. A positive $k$ measures how quickly a discrepancy in **this basket** tends to close. Correlation of the two price changes alone supplies neither the basket nor its reversion speed. In the five-second Intel/SMH observations, the reported portfolio’s returns had a first-lag regression coefficient of −0.195 and a second-lag coefficient of −0.079. Both were significant at the reported 1% level. The first-lag coefficient for SMH alone was −0.057, and Intel's −0.011 was insignificant. These are in-sample comparisons for one trading day. [C3 pp. 63–65; C11 pp. 258–259]

The empirical account leaves the exact reconstruction unresolved. It prints an autoregression of *price changes* on lagged changes, then recovers a reversion matrix as one would from an autoregression of *levels*. With $I$ the identity matrix, a first-order step of length $\Delta t$ in the stated level model puts $(I-K\Delta t)S_t$ in the prediction of $S_{t+\Delta t}$. The same regression on increments would instead forecast the next *change* from the preceding change. Recovering the stated level from that equation would require another specification. The printed first transformed portfolio has two positive price weights, whereas the figure identified as that portfolio has a negative level. The trading example separately describes buying approximately 0.95 Intel shares and selling 0.63 SMH shares per unit of the basket. Its plotted centre is about −2.85. A trader can subtract the fitted centre to express deviations about zero. The regression coefficients document a reversal in the reported series, but the incompatible specifications prevent reproducing its exact weights from the published tables alone. [C3 pp. 64–65; C11 pp. 258–260]

Enter one basket below a lower threshold or short one above an upper threshold, exiting closer to the mean. Before costs, completed excursions earn the distance traversed, while an open position can lose at the close. On 10,000 fitted paths, widening entry from one to two standard deviations lowered mean profit divided by its standard deviation from 6.24 to 2.29. The wider rule traded less often, and the distribution showed distinct peaks by number of completed round trips. [C11 pp. 259–261; H17 pp. 364–367]

### Price the exit before paying for the entry

For a single round trip with no fixed deadline, let the basket follow $dU=k(\bar U-U)dt+\sigma_U dW$ with speed $k>0$, long-run level $\bar U=b_U^\top\theta$ in the price-vector model above, volatility $\sigma_U>0$ and scalar Brownian motion $W$. Pay $c$ for each whole-basket entry or exit and discount future cash at rate $r_U>0$. Conditional on $U_0=u$, let $H_+(u)$ be the largest expected discounted cash receipt from selling a basket already owned. A sale at stopping time $\tau$ pays $e^{-r_U\tau}(U_\tau-c)$. Its acquisition price is sunk. Applying the continuation-versus-exercise test of §11.5 gives [C11 pp. 261–263]

$$
\max\{(\mathscr L_U-r_U)H_+(u),\ u-c-H_+(u)\}=0,
\qquad \mathscr L_U f=k(\bar U-u)f'(u)+\tfrac12\sigma_U^2 f''(u).
\tag{14.7}
$$

Waiting discounts the continuing value and lets the basket drift back toward its mean. Selling realizes the current basket value less the exit cost. On a region where the long waits, the first term of (14.7) vanishes. Write $F_+$ and $F_-$ for the increasing and decreasing positive solutions of that homogeneous equation. One normalization suitable for numerical evaluation is $F_\pm(u)=\int_0^\infty y^{r_U/k-1}\exp[\pm\sqrt{2k}(u-\bar U)y/\sigma_U-y^2/2]dy$. The sign selects a solution, and both are convex. Far below the long's selling level the expected discounted receipt tends to zero, which rules out the growing-at-minus-infinity solution $F_-$. Thus $H_+$ is proportional to $F_+$ below the sale trigger $u_H$ and equals $u-c$ above it. Continuity and equality of slopes to the unit slope of sale proceeds determine the proportionality constant and the trigger. [C11 pp. 262–264]

$$
 (u_H-c)F'_+(u_H)=F_+(u_H),\qquad
 H_+(u)=(u_H-c)\frac{F_+(u)}{F_+(u_H)}\quad(u<u_H).
\tag{14.8}
$$

Since $F_+$ and $F'_+$ are positive, (14.8) gives $u_H>c$. The long retains the option to wait rather than accept negative net sale proceeds. The opening decision must also account for acquisition cost. [C11 pp. 262–264]

The flat trader who can only open long has a second stopping problem. Buying at $u$ pays out $u+c$ and acquires the already valued exit opportunity. Define its immediate net reward $g_L(u)=H_+(u)-u-c$. From high basket prices the discounted value of waiting to buy eventually tends to zero, so above the purchase trigger $u_L$ the entry value is proportional to $F_-$. Below $u_L$ the dealer takes $g_L$. Equating their values and slopes at $u_L$ gives $g_L(u_L)F'_-(u_L)=g_L'(u_L)F_-(u_L)$. This equation must be evaluated using (14.8). Equal costs on entry and exit do not put these two one-sided triggers at equal distances from the mean. The purchase must precede the sale, and late cash flows receive less weight. At mean zero, volatility 0.5, cost 0.01 and discount rate 0.01, a reversion speed of 0.5 gives entry near −0.975 and exit near 1.113. Raising the speed to 4 moves them to about −0.471 and 0.511. [C11 pp. 262–265]

If the flat trader may short, it also owns the option to wait for a high selling price. Let $H_-(u)$ be the value of optimally covering an existing short. Its immediate cash flow is $-u-c$, since cover requires a purchase. Its continuation value is proportional to $F_-$ above its cover trigger $u_C$ and vanishes as $u$ tends to positive infinity. Value matching and slope −1 therefore give $(u_C+c)F'_-(u_C)=F_-(u_C)$. The flat trader's reward for opening short is now $g_S(u)=H_-(u)+u-c$. It chooses among waiting, $g_L$ and $g_S$. Between the two entry barriers its value is a linear combination of $F_+$ and $F_-$. In general one matches that combination and its first derivative to $g_L$ at the lower barrier and to $g_S$ at the upper one. [C11 pp. 265–268]

Here the sum $H_++H_-$ gives a direct check on both boundaries. Each term dominates its immediate liquidation cash flow, hence the sum dominates both entry rewards. Below $u_C$ the short leg of the sum equals $-u-c$, so the sum equals the reward for opening long. Above $u_H$ the long part equals $u-c$ and the sum equals the reward for opening short. Both parts solve the continuation equation between those barriers, and each has its smooth join at its own exercise point. This explains why the buy-to-open threshold equals the buy-to-cover threshold, and similarly on the sell side, when the same cost applies each way. The levels themselves can be asymmetric. With mean 1, speed 1, volatility 0.5, discount 0.01 and cost 0.01, the table reports lower and upper thresholds of −0.1815 and 1.7460. A desk holding an unfinished long has already used its entry option. Its decision at an intermediate price is to wait for the sale level. [C11 pp. 265–268]

### Size the exposure when the spread predicts returns

A mean-reverting dollar basket provides a price at which to enter a fixed position. A mean-reverting combination of log prices can instead forecast *returns*, and a dealer can choose how many dollars of each asset to hold. Write $S^i>0$ for asset $i$'s price and $z=b_0+b^\top\log S$ for the signal, with fixed intercept $b_0$ and weight vector $b$. Let $d_i$ be the sensitivity of asset $i$'s expected return to $z$ and $D_R$ an invertible square matrix of loadings on independent Brownian shocks $\boldsymbol W$. The proportional return of asset $i$ is $d_i z\,dt+(D_R d\boldsymbol W)_i$. The instantaneous return covariance is $\Omega=D_R D_R^\top$. Different vectors $b$ and $d$ allow a security to help predict another's returns without itself receiving any predictable drift. Itô's adjustment to each log price is minus half its return variance. Consequently, with $m_z=-\sum_i b_i\Omega_{ii}/2$, [C11 pp. 268–270]

$$
 dz=(m_z+b^\top d\,z)dt+b^\top D_R d\boldsymbol W,\qquad
 k_z=-b^\top d>0,\quad v_z=b^\top\Omega b .
\tag{14.9}
$$

Thus the signal reverts to $m_z/k_z$ and has innovation variance $v_z$ per time. In the vector of log prices the restoring part of the drift has rank one. A single stationary combination can coexist with common wandering price components. In Cartea's three-asset example $b=(-1,0,1)^\top$ and $d=(1,1,0)^\top$. The first and third assets form the signal, while the expected returns of the first and second respond. With intercept zero and initial prices 11.10, 12.00 and 11.00, the initial signal is $\log(11/11.10)\simeq-0.00905$. The second asset thus has a negative instantaneous expected return despite having zero weight in the signal. Taking the covariance matrix as printed gives $k_z=1$, $m_z=0.015$ and $v_z=0.04$ per model time unit. A negative current signal and a positive long-run signal level can coexist. [C11 pp. 268–270; C11 pp. 276–277]

Assume frictionless self-financing trades, zero interest, no impact and adapted square-integrable dollar holdings $\pi$. Bank holdings absorb the difference between wealth $w$ and total risky investment. The wealth change is $dw=z(\pi^\top d)\,dt+\pi^\top D_R d\boldsymbol W$. Instantaneous wealth variance is $\pi^\top\Omega\pi$, and covariance of wealth and the signal is $\pi^\top\Omega b$. Maximize expected utility $-e^{-\gamma w_T}$ at fixed $T$ with absolute risk aversion $\gamma>0$. Write its optimized value as $-e^{-\gamma(w+h(t,z))}$, so $h(T,z)=0$ and $h_z$ is the change in future opportunity value per unit of signal. Together wealth and opportunity value have shock exposure $(\pi+b h_z)^\top D_R$. The portfolio decision in the certainty-equivalent equation therefore maximizes the following concave quadratic, whose first-order condition gives the holdings on the right. [C11 pp. 270–274]

$$
 z(\pi^\top d)-\frac{\gamma}{2}
 (\pi+b h_z)^\top\Omega(\pi+b h_z),
 \qquad
 \pi^*(t,z)=\frac{z}{\gamma}\Omega^{-1}d-b h_z(t,z).
\tag{14.10}
$$

In the optimal holdings on the right of (14.10), $z\Omega^{-1}d/\gamma$ is the allocation a desk would select from current expected returns and variance alone. The second term, $-b h_z$, offsets the Brownian exposure of future opportunity value along the signal weights $b$. Asset two can earn forecast return with zero signal weight, and asset three can hedge with zero drift loading. Completing the square cancels the terms quadratic in $h_z$ and proportional to $z h_z$, leaving $J_z=d^\top\Omega^{-1}d$. Cartea’s expansion on p. 273 gives the inverse covariance; printed equations 11.10 and 11.14 omit the inverse. Its equation 11.16 also changes the coefficient on $z(T-t)$ in the hedge. Differentiating (14.12) gives the coefficient directly. [C11 pp. 271–277]

$$
 h_t+m_z h_z+\tfrac12 v_z h_{zz}
       +\frac{J_z}{2\gamma} z^2=0,\qquad h(T,z)=0 .
\tag{14.11}
$$

Under the martingale measure used to value future opportunities, traded assets have zero drift and the signal retains just its log-price drift $m_z$ and variance rate $v_z$. Conditional on today's $z$, its squared value $u$ time units later therefore has expectation $(z+m_z u)^2+v_z u$. Accumulating this from now to expiry gives the solution of (14.11) and its derivative, where $\tau=T-t$. This calculation uses the pricing distribution for the opportunity value. A forecast of the signal's actual path uses the restoring drift in (14.9). [C11 pp. 273–276]

$$
 h(t,z)=\frac{J_z}{2\gamma}\int_0^\tau[(z+m_z u)^2+v_z u]du,
 \qquad h_z(t,z)=\frac{J_z}{\gamma}\left(z\tau+\frac{m_z\tau^2}{2}\right).
 \tag{14.12}
$$

The hedge vanishes at expiry and both holdings scale inversely with risk aversion. The three-asset example reports simulated mean profit divided by its standard deviation of 3.45 under frictionless rebalancing. If positions can instead change only through quote executions, the dealer must price neighboring inventories and uncertain completion of the second leg (§14.4, §14.6). [C11 pp. 270–277; GOM pp. 24–25; H17 pp. 364–368]

## 14.6 How should a fill in one asset change the quote in another?

A dealer with no shares of a stock can already be long its common risk factors. Buying more can concentrate exposure, while selling can hedge it. Covariance quantifies the new risk. Side-specific customer arrival rates govern how long the desk must bear it. GOM combines both in place of Guéant’s unreadable quoting chapter. [GOM pp. 23–27; G5 pp. 98–103; H23 pp. 484–485]

Let $q$ be a column vector of physical holdings, positive for long positions, and $S$ the column of reference prices in currency per unit. To first order over $dt$ the marked gain from existing holdings is $q^\top dS$. Assume driftless Brownian reference prices with nonsingular covariance rate $\Sigma$. Its entry $\Sigma_{ij}=\rho_{ij}\sigma_i\sigma_j$ uses the price volatilities per square root of time of names $i$ and $j$ and their price-increment correlation $\rho_{ij}$. The conditional variance of marked gain per unit time is $q^\top\Sigma q$. Asset $i$ trades in lots of $\Delta_i$ units and $e_i$ denotes the unit column in its coordinate. At a bid fill, the change in variance rate is [GOM pp. 24–26; G5 pp. 99–101]

$$
(q+\Delta_i e_i)^\top\Sigma(q+\Delta_i e_i)-q^\top\Sigma q
   =2\Delta_i(\Sigma q)_i+\Delta_i^2\Sigma_{ii}.
\tag{14.13}
$$

For a sale only the linear term changes sign. A first purchase of asset $i$ can lower variance when a correlated short makes $2(\Sigma q)_i<-\Delta_i\Sigma_{ii}$. At an entirely flat portfolio either fill raises variance. Its cost to the desk also depends on how long it takes to reverse the fill. [GOM pp. 23–28; G5 pp. 101–103]

In the finite-horizon model each instrument has a separate bid curve and ask curve for the arrival of complete lots. Each curve depends on that instrument’s quote distance and its side. The model treats price innovations as exogenous and imposes a hard inventory limit in each coordinate. Cash plus marked inventory is $X+q^\top S$. Write $h(t,q)$ for the monetary surplus over this amount, in certainty-equivalent units for exponential utility and expected-currency units when the desk pays a running variance charge. For a permissible bid fill set $p_i^b=[h(t,q)-h(t,q+\Delta_i e_i)]/\Delta_i$. The analogous ask cost uses $q-\Delta_i e_i$. Both are amounts per unit of asset $i$. For side $u\in\{a,b\}$ of asset $i$, $H^{i,u}_\xi(p)$ is the optimized fill reward per unit time at continuation cost $p$ per share, as in §13.6. Take $\xi=\gamma$ for exponential utility with absolute risk aversion $\gamma>0$, or $\xi=0$ when the desk charges $\gamma/2$ times the inventory variance rate directly. The remaining backward equation is [GOM pp. 24–29]

$$
0=\partial_t h(t,q)-\frac{\gamma}{2}q^\top\Sigma q
    +\sum_{(i,u)\,{\rm permitted}}H^{i,u}_\xi(p_i^u),
\qquad h(T,q)=-\ell_{\rm port}(q).
\tag{14.14}
$$

Here $\ell_{\rm port}$ is the cost assigned to the entire closing portfolio. Under exponential utility the covariance term follows from differentiating the marked position in the utility function twice with respect to prices. Under the running-penalty criterion the desk charges that term explicitly. The fill rewards differ between these two choices, as in (13.10). Solving backward gives a value at each grid point, and the optimal quotes are the side-specific maximizers at the two *neighboring portfolios*. Independent single-asset equations suffice if the covariance is diagonal, the terminal cost adds across names, the caps are coordinatewise and the fill curves depend only on the quoted name and side. Otherwise changing only one inventory coordinate can change quotes in several names. Even with constant coefficients, the number of states is the product of the numbers of permissible positions. [GOM pp. 24–29; G5 pp. 99–102]

There is a useful long-horizon approximation when bid and ask curves are symmetric within each name and the corresponding optimized rewards have positive curvature at zero. With a quadratic terminal penalty, the continuous-inventory equation admits a quadratic solution at finite horizons. In its long-horizon limit far from binding caps, take the inventory-dependent part of $h$ to be $-q^\top B_{\rm port}q/2$. Let $D_H$ be diagonal with entry $(H^{i,a}_\xi)''(0)=(H^{i,b}_\xi)''(0)$, the common curvature with respect to continuation cost for the two sides of name $i$. Expanding the neighboring fill rewards to second order and matching the terms quadratic in $q$ gives $B_{\rm port}D_HB_{\rm port}=\gamma\Sigma/2$. To solve, multiply on both sides by $D_H^{1/2}$. The square of $D_H^{1/2}B_{\rm port}D_H^{1/2}$ is now known. Taking the symmetric positive matrix square root yields [GOM pp. 29–30]

$$
B_{\rm port}=\sqrt{\gamma/2}\ D_H^{-1/2}
     (D_H^{1/2}\Sigma D_H^{1/2})^{1/2}D_H^{-1/2}.
\tag{14.15}
$$

For one asset, (14.15) reduces to the positive slope $\sigma\sqrt{\gamma/(2D_H)}$. In the cash model with rate $Ae^{-\kappa\delta}$ and lot size $\Delta$, substitution of the optimal distance $\delta=p+1/\kappa$ in (13.10) gives $H^{\rm fill}_0(p)=A\Delta e^{-\kappa p}/(e\kappa)$, where $e$ is the base of natural logarithms. Its curvature at zero is $D_H=A\Delta\kappa/e$, which reproduces the $\xi=0$ slope in (12.10). [GOM pp. 21–22; GOM pp. 29–30]

The quadratic surplus gives $p_i^b\simeq(B_{\rm port}q)_i+\Delta_i B_{{\rm port},ii}/2$ and $p_i^a\simeq-(B_{\rm port}q)_i+\Delta_i B_{{\rm port},ii}/2$. Here $\Sigma$ prices common risk while $D_H$ describes opportunities to rebalance. For symmetric exponential rates, adding the static concession moves the center by $-(B_{\rm port}q)_i$ even at $q_i=0$. For other curves apply (13.11) to the two costs. Near caps or the deadline use the finite-grid values. [GOM pp. 21–23; GOM pp. 27–30]

The joint credit-index calculation gives this distinction a scale. BNP Paribas quotes and transactions from the first half of 2016 supplied exponential fill curves for the North American investment-grade and high-yield credit indices. Guéant represents buying as purchasing protection on either index and models spread risk. He estimates a correlation of 0.9 from upfront-rate midpoint changes. The example uses lots of 50 million dollars notional for investment grade and 10 million for high yield, caps of four lots and a two-hour horizon. At zero high-yield position, the computed high-yield bid distance still increases as the investment-grade position grows. The paper repeats the computation at correlations of 0, 0.3, 0.6 and 0.9. The cross-position effect disappears at zero and is strongest at 0.9. These are quote surfaces computed using estimated inputs. They quantify how the desk *would* shade the bid under these assumptions. [GOM pp. 30–32; GOM pp. 36–41]

Correlation also admits a different trading interpretation. The previous model permits correlated reference-price innovations while assuming a fill leaves every reference price unchanged. Bouchaud and co-authors allow a trade in one name to precede a move in another. On a common calendar grid let $m_{i,t}$ be the midpoint of asset $i$, and $E_{j,u}$ the signed market-order flow of asset $j$ in bin $u$, counting orders with unit weight. The return kernel $K^{\rm cross}_{ij}(t-u)$ measures the modeled price increment in $i$ associated with earlier flow in $j$. With $e_{i,t}^{\rm res}$ the remaining increment, their linear representation takes the form [B14 pp. 282–285]

$$
m_{i,t+1}-m_{i,t}
 =\sum_j\sum_{u\le t}K^{\rm cross}_{ij}(t-u) E_{j,u}+e_{i,t}^{\rm res}.
\tag{14.16}
$$

The common clock aligns orders across assets. Own- and cross-asset *price-level* propagators in the studies summarized by Bouchaud decay as powers of lag with exponent below one. Trade terms account for much observed return covariance, although residuals can covary. The book gives no universal exponent or sample period. Tagging own and external executions yields similar reaction kernels within errors despite different correlations with later flow. Tagging the venue permits venue-specific responses for one stock. Such flow responses differ from the unconditional covariance in (14.14). The linear event model also misses square-root parent impact. [B14 pp. 282–286; G5 p. 99; GOM pp. 24–26]

## 14.7 How much should the desk hedge while it trades out?

A desk choosing an index hedge must first specify which price risk it intends to remove. A broad equity index lets a trader hedge general stock-market exposure while retaining a view about one company. The example in §3.2 leaves 8,000 dollars of estimated market exposure after rounding the required hedge to two contracts. At a one-percent common move that is about 80 dollars of residual gain or loss, conditional on the assumed beta of one. The company-specific risk remains. An index future gives a linear offset to the common move on either side. Buying puts on the stock instead buys a floor in exchange for the premium and leaves much of the upside available once the stock trades well above the strike. These two trades remove different risks from the same long holding. [H8 pp. 185–187; H23 pp. 484–485]

The definition of the index determines the exposure obtained. A price-weighted index divides the sum of its component prices by a divisor, so holding equal share counts in each name replicates changes in its value between index adjustments. A capitalization-weighted index instead divides the sum of component market values by a divisor. Its replicating portfolio holds the same fraction of each issue’s outstanding shares. A split halves the price in a two-for-one split but doubles the share count. It therefore requires a divisor adjustment under price weighting, while in a capitalization-weighted index the firm’s market value survives the split. Replacing a constituent can require adjusting either divisor to preserve index continuity. Equal-dollar weighting and averaging logarithmic returns are further possibilities. To replicate a total-return benchmark the investor must reinvest dividends as they are paid. A liquid index product can incorporate common news before every constituent trades, so a stale last mark on a component can also make an intraday hedge appear to move first. [H23 pp. 484–486]

For an inventory that will be sold down over time, the minimum-variance hedge changes whenever the remaining position changes. Let $q$ be the number of stock units held, $q_h$ units of the hedge, $\sigma$ and $\sigma_h$ their price volatilities per square root of the same clock, and $\rho_{sh}$ their price-increment correlation. Values of a contract and its volatility must include its monetary multiplier when $q_h$ counts contracts. For a hedge that can be adjusted instantly and without cost, minimize at each instant the variance rate [G5 pp. 102–104; H8 pp. 185–186]

$$
\begin{aligned}
\sigma^2q^2+2\rho_{sh}\sigma\sigma_hqq_h+\sigma_h^2q_h^2
  &=\sigma_h^2(q_h+\rho_{sh}\sigma q/\sigma_h)^2
       +\sigma^2(1-\rho_{sh}^2)q^2,\\
q_h^*&=-\rho_{sh}(\sigma/\sigma_h)q .
\end{aligned}
\tag{14.17}
$$

The residual stock variance rate is $\sigma^2(1-\rho_{sh}^2)q^2$, giving effective volatility $\sigma\sqrt{1-\rho_{sh}^2}$ for liquidation. Zero correlation offers no hedge. Perfect correlation removes the modeled price risk under continuous costless adjustment. In the one-day, 200,000-share example, both volatilities are 0.6 euros per share per square root of a day. At correlations 0.4 and 0.8 the initial shorts are 80,000 and 160,000 shares, shrinking as the stock sells. Better hedging allows a more even sale schedule. [G5 pp. 102–105]

A hedge with execution costs presents another choice. Opening it and later closing it consumes liquidity twice. A desk can accept more stock risk to avoid those costs or carry a partial hedge and execute the less liquid stock more slowly. In the model with separable, strictly convex execution costs, trading rate $v^i$ in asset $i$ incurs cost $V^{i,\rm mkt}L^i(v^i/V^{i,\rm mkt})$ per time, where $V^{i,\rm mkt}$ is its market volume rate. The portfolio risk rate is still $\gamma q^\top\Sigma q/2$. With both endpoints fixed and only asset-specific linear permanent impact, the latter impact cost depends on the initial positions and has no effect on the choice between feasible paths. The rate caps, the liquidity of the hedge, correlation and the time remaining all affect the optimum. Section 11.7 gives the numerical method for satisfying the joint endpoints. [G5 pp. 98–103; G6 pp. 116–118]

An apparently counterintuitive trade can then be optimal even if the original position consists entirely of long stock. In a one-day calculation the desk starts with 200,000 shares of a 100-euro stock and 100,000 shares of a more liquid 45-euro stock. The first has market volume of three million shares a day and a 25% participation cap. The second trades four million shares a day and has no participation cap. The daily price volatilities per share are 1.2 and 0.6 euros respectively, correlation is 0.8, and absolute risk aversion is $5\times10^{-6}$ per euro. The seller quickly sells the second stock through zero, carries a short of roughly 50,000 shares, then buys it back. Selling the last liquid share is advantageous because a remaining long in the less liquid stock still exposes the desk to common moves. In another calculation the initial second holding is 300,000 shares and the correlation is $-0.2$. Now the two long positions partly offset one another and the desk can sell the first stock more slowly than if it held that stock alone. Both the initial state and correlation change between the examples. [G6 pp. 116–118; G5 pp. 101–103]

An improved offer on a correlated name can hedge the original long inventory, but the customer controls the execution time. Equation (14.14) prices that option through future fill rates. Equation (14.17) gives the costless, immediate hedge against which to measure the delay and trading cost. [GOM pp. 24–30; G5 pp. 102–105; G6 pp. 116–118; H8 pp. 185–187]

## 14.8 Across the five books

**Overlap.** Raising a stale ask can deter further informed buying, while an unnecessarily high bid pays too much to replenish. Harris describes that trade-off in dealer terms. Cartea prices the ask fill against a miss after the same buy signal, charging for the surrendered share’s markout and the change in continuation inventory. [H13 pp. 287–292; C10 pp. 248–255]

**Extension.** Cartea’s pairs model gives entry and exit rules for a specified spread process. Harris adds the risk of an unmatched leg or margin call before convergence. Guéant’s portfolio model prices correlated positions under separate opportunities to execute each hedge. With costly liquidation the dealer may even sell a liquid holding through zero to shelter another long. [C3 pp. 63–65; C11 pp. 261–268; H17 pp. 364–374; GOM pp. 24–30; G6 pp. 116–118]

**Disagreement and gaps.** A reference-price jump charges the dealer on the share just sold. A drift jump affects the shares held afterward. Unconditional price covariance identifies neither. Bouchaud’s cross-response can also reflect trading in one name forecasting trades in another, whose own impact moves that second price. The portfolio quote results use the replacement paper’s pages because the relevant book chapter is unreadable. [C10 pp. 249–250; C10 pp. 253–256; B14 pp. 282–285; GOM pp. 24–31]

## 14.9 Summary for the market maker

- On each side, compare the value after a fill with the value after the same market order misses. Price the adverse move on the traded share and the expected drift of the inventory carried afterward. (§14.1)
- Adjust the size offered and the urgency of replacing it to the weight of the evidence. A large quote update after an uninformed trade can make the replenishing trade expensive. (§14.1)
- For a trade-driven forecast, value both posting choices at the signal that will prevail after the incoming order. Keep observing orders during periods when the desk has withdrawn. (§14.2)
- Identify the operation, contractual event or statistical relation that supports a proposed basis trade, and estimate its carry for the expected holding period. (§14.3)
- Cost both directions at tradable sizes, give the difficult leg priority, and reserve cash for marking the gross short while the long remains unrealized. (§14.4)
- Price the right to wait before opening a pair and the right to choose the exit after it opens. A terminal deadline, recurring costs or a changed spread law alters both decisions. (§14.5)
- Revalue the whole portfolio after each possible lot. A purchase in an asset with a flat starting position can reduce the risk of a short elsewhere. (§14.6)
- Convert the common exposure into the units of the available hedge. Check how much risk remains after rounding and how acquiring and closing the hedge changes the liquidation schedule. (§14.7)
