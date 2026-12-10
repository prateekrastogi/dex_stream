# Chapter 17: Fragmentation, routing and dark liquidity

*Sources: H1, H2, H3, H5, H6, H24, H25, H26, C1, C3, C4, C7, G1, G2, L0, L1, L2, L3, LA*

A dealer who displays the best bid may see a rival buy at that price elsewhere. An exchange can establish the price, a dealer elsewhere can execute at that price, and a clearinghouse can take responsibility for settlement. To price a quote, the desk needs its chance of reaching the customer and the quantity available for a hedge if it fills. [H2 pp. 14–15; H26 pp. 533–537; L1 pp. 62–67; L1 pp. 102–105; C7 pp. 170–173]

## 17.1 Why does liquidity concentrate, and why do rival venues survive?

Trading where many sellers gather reduces a buyer’s search cost and gives every seller another buyer. This *order flow externality* favors the incumbent: even if all would prefer a rival book, the first arrival faces an empty queue. Entrants can coordinate migration or reach incumbent liquidity; early US electronic networks routed marketable orders to Nasdaq for a better price and displayed their own best limits there. Routed flow also helps a specialist learn its stock, attract more brokers and retain its assignment. [H1 pp. 6–8; H24 pp. 509–510; H26 pp. 524–528]

An outside dealer can match a visible bid for a small sale. It cannot copy the incumbent’s access to a buyer whose block interest remains hidden. Large traders may sacrifice price competition for confidentiality, informed traders value anonymity, identified uninformed customers can earn better quotes, and patient customers can wait. These differences sustain several venues for the same asset. [H3 pp. 48–54; H26 pp. 528–533; H26 pp. 538–540]

Cheap communications let brokers route to a distant incumbent or open rival services. A dealer can revise a local quote after a foreign move, a customer can route to the better price, or an arbitrageur can trade both sides when the discrepancy pays both legs’ costs. Each links prices. A customer has no corresponding reason to respect another venue’s time queue at an equal price. [H5 pp. 102–105; H26 pp. 524–526; H26 pp. 533–537; L0 pp. 4–7]

Posting the same lot on two venues exposes the dealer to both fills until cancellation is acknowledged. Waiting for confirmation before reusing the lot costs time and priority. Separate clearinghouses can leave two obligations even after offsetting trades (§17.4). Likewise, an electronic bond inquiry distributes prices without necessarily committing a dealer to honor a stale acceptance. [H3 pp. 51–59; H26 pp. 527–528; G2 p. 35; L0 pp. 9–12]

In FTSE 100 stocks, June 8–12, 2015, continuous lit trading took 41.60% of turnover and London 52.94% *of that category*. Auctions took another 7.42%, all in London; dark pools accounted for 4.88%. Over-the-counter trades and systematic internalizers, firms that regularly execute customer orders against their own accounts, accounted for the remaining 46.10%. Hidden orders executed in a lit book can count as lit turnover. These reports locate executions, not the ex-ante queue. [G2 pp. 19–22; G2 p. 35]

A consolidated US tape and Europe’s reliance on the primary produced different dependencies during outages (§19.4). A report can reconstruct prices without reserving past depth. Routers and arbitrageurs pay to link markets, while the resulting price alignment benefits even customers visiting a single venue. [G1 pp. 9–11; G2 pp. 19–22; H26 pp. 533–536; L0 pp. 4–7; L0 pp. 12–13]

Fixed computing costs and relaxed cross-border rules favor common ownership. A venue can charge for routing but struggles to charge rival users for surveillance or orderly prices, encouraging underprovision. Competition between venues can also divide orders that would otherwise compete directly. Instruments sharing a risk factor attract substitutable orders, giving related markets another reason to merge. [H26 pp. 524–525; H26 pp. 535–540]

## 17.2 When can a dealer internalize a trade at a price discovered elsewhere?

In Harris’s October 5, 2001 Microsoft example, the quote was 55.97/55.98. A broker could send a 100-share sale to a paying dealer, which could match 55.97 and keep the trade without setting the bid. The tape cannot reveal who first supplied that price. [H2 pp. 14–15; H5 pp. 102–105; H25 pp. 514–515]

A broker *internalizes* by taking the other side, *preferences* by routing to a chosen dealer or venue for payments or services, and *crosses* by matching two clients. A cross may protect confidential interest and save a search. Two commissions and repeat counterparties can also favor an in-house match over a better outside price, especially when the client cannot evaluate the alternative. [H25 pp. 514–516; H25 pp. 520–522]

Matching a public bid elsewhere leaves the first bidder fewer favorable fills for standing ready after bad news. That weakens the incentive to improve even with identical customers. Screening creates an additional loss: extracting small uninformed orders leaves larger or better-informed sales disproportionately in the public queue. [H25 pp. 519–520; H26 pp. 528–529; H26 pp. 536–538]

Marketable orders can be compared on price, size, speed and improvement. For resting orders the counterfactual includes time to fill. One historical dealer recorded shares ahead, then counted trading at the price; a trade below a buy limit could also trigger execution. A matching order sent to the primary offers a more direct test but risks duplicate fills. Contemporaneous exception reports support review without observing every foregone execution. [H25 pp. 515–516; H25 p. 519; H26 pp. 527–528]

Competitive commissions can return a wholesale payment to the retail client (§10.6), while the trader setting the bid loses executions. Coordinating time priority across venues would restrict traders who can already match the price elsewhere. A venue with few resting orders to protect may cut its tick first to attract queue jumpers; best-price routing pressures rivals to follow. [H25 pp. 519–523; H26 pp. 535–540]

## 17.3 How much liquidity actually moved to a new venue?

Specify instrument, session and window before comparing venues. For stock $k$, let print $j$ have price $P_j$, shares $z_j$ and venue $n_j$. Venue $n$’s fraction of traded value is [L1 pp. 33–37]

$$
m_n^k=\frac{\sum_j P_j z_j\,\mathbf 1_{\{n_j=n\}}}{\sum_j P_j z_j}.
\tag{17.1}
$$

Equal print weights give a random trade’s venue; share weights locate a random share. For one stable-price stock, shares and euros yield similar fractions. Across stocks, euro weights emphasize busy names, equal weights describe a typical constituent and portfolio weights describe the holdings being implemented. None measures queue position (§13.8). [L1 pp. 34–39]

NYSE reported \$10.489 trillion through its facilities in 2001. Nasdaq’s \$10.935 trillion included activity under its supervision, so a broker-dealer print could enter overlapping totals. Intermediation is different: transferring 100 shares directly prints 100, via one dealer 200 and with another dealer-to-dealer leg 300. All three prints in the last chain are real even though end-investor demand is unchanged. [H3 pp. 47–51; L1 pp. 33–35]

A fixing matches orders at a single auction price. With fraction $f$ of marketwide value traded in fixings, a venue’s all-session share equals $(1-f)m_{\rm cont}+fm_{\rm fix}$ using the conditional continuous and fixing shares. In June 2012 Deutsche Börse had 60% of DAX visible continuous value, 67% including visible fixings and 31% of all reported value. BATS Chi-X Europe’s first two shares were 32% and 27%. Even within visible continuous trading, Deutsche Börse had 65% by shares against 60% by euros. Changing the denominator creates apparent migration without any change in trading. [L1 pp. 34–38]

For a time series retain the share vector and its venue universe. Let $m_n$ be the value fraction on pool $n$ and $N>1$ the number of eligible pools. The fragmentation efficiency index compares the entropy of these shares with its maximum [L1 pp. 50–53; LA pp. 247–250]

$$
\mathfrak F=-\frac{\sum_{n=1}^N m_n\log m_n}{\log N},
\qquad 0\log 0=0.
\tag{17.2}
$$

Concavity gives score one for equal shares and zero for one active pool. A 70/20/10 split scores 0.730; adding an empty fourth book lowers it to 0.578, a factor $\log N/\log(N+1)$. The authors count a platform once its share reaches 1%, limiting the effect of nearly empty books on the denominator. Entropy identifies concentration but loses venue labels. Common ownership need not combine queues: BATS and Chi-X ran four lit/dark books on shared technology. [L1 pp. 51–56; L1 pp. 60–62; LA pp. 248–250]

## 17.4 Which entrants attract enough counterparties to survive?

The Options Clearing Corporation cleared all five US options exchanges in Harris’s comparison. A customer could open on one and close on another. The electronic ISE, launched in 2000, reached 65 million of about 722 million equity-option contracts in 2001, roughly 9%, excluding index options. Separate futures clearing instead forces a rival contract to attract its own participants. Match contract sizes and delivery months before comparing volumes. [H3 pp. 50–57]

Align national shares with entry: Chi-X opened German and Dutch stocks in March 2007, UK stocks in June and French stocks in September. Under MiFID I regulated markets and multilateral trading facilities ran books, internalizers traded bilaterally, and OTC trading continued. Brokers disclosed an execution policy; a better displayed price might lose after clearing costs. A US router built around protected quotations addresses only part of this problem. NASDAQ OMX Europe, September 2008–May 2010, seldom exceeded 1% overall despite larger index-specific shares. [L1 pp. 39–45; L1 pp. 47–50]

Large-in-scale hidden orders could meet the displayed book, while reference-price books crossed smaller orders at an imported midpoint. Identifying an institutional-only venue in a report may reveal unfinished parent flow; a dealer venue may signal a pending hedge. Combining reports obscures that inference. Some broker networks with proprietary flow adopted regulated dark facilities to reassure clients about who could see their orders. [L1 pp. 44–47; L1 pp. 54–56]

Turquoise’s founders initially committed to quote. Nearly flat turnover gave it an unusually high midday share; when the agreements ended in mid-March 2009 its share halved in a week after exceeding 10% in some indexes. Five-minute CAC 40 data for January–February 2009 and 2012 show another timing effect. Euronext inherited opening orders and routers avoided rivals near fixings. That interval shortened; by 2012 Euronext fell below 50% late in continuous trading. Chi-X’s rising intraday share lacked an established cause. Derivatives expiry separately attracts hedges to the settlement venue (§15.7). [L1 pp. 47–50; L2 pp. 139–143]

Across three capitalization groups of 200 European stocks, large names fragmented sooner and mid caps approached them by mid-2012. Liquid futures and plentiful stock borrow ease hedging. Within each group, however, higher daily 2011 turnover accompanied *lower* alternative-venue share. Investors may have sought primary liquidity or lacked advanced routing. These are group-day associations; compare like stocks at similar hours and volumes before changing a quote. [H3 pp. 45–46; L1 pp. 56–60; L2 pp. 139–143]

## 17.5 Which visible shares can a routed order reach?

A €10.50 buy limit takes 50 offered at €10 on one venue but rests on a venue offering 150 at €11. Preserve the venue behind each price in the consolidated book. The parent sets slice size (§15.6); the passive split depends on queues (§13.8), while an aggressive split needs offers still reachable on arrival. [L1 pp. 62–66; L3 pp. 233–235; L3 pp. 239–242; C1 pp. 23–26]

Under the US order-protection rules described by Cartea, a routable 250-share sale takes 200 locally at \$23.09, 25 elsewhere at the same price and the final 25 locally at \$23.08. Canceling excess at the best bid changes the result. European brokers document eligible venues, quotes, child orders, replies and prices against their disclosed policies. Monthly fee tiers and net clearing mean the marginal cost need not equal the published per-trade charge. [C1 pp. 23–26; C3 pp. 60–63; L1 pp. 65–69; L3 pp. 233–236]

Across Euronext, Chi-X and Turquoise, a 500-share buy takes 25 at €99, 125 at €100, 300 at €101 and the last 50 at €102 on any book: €100.75 on average. Without Turquoise only 75 at €100 and 200 at €101 remain, raising the mean to €101.15. Using just the best single venue, Chi-X, buys 25/100/200/175 at €100/101/102/103, or €102.05 per share, inconsistent with €102.50 in the text. Child size also differs from print size: one 150-share order hitting 100 and 50 prints an average of 75. [L3 pp. 234–236; L1 pp. 65–68]

For the same fill quantity, compare the cash price including fees. Suppose the first ask is $P$ with proportional fee rate $c$. The second ask is higher by a fraction $d$ of $P$ but its fee rate is lower by $b$. Buying there is cheaper if $(1+d)(1+c-b)<1+c$, equivalently $d<b/(1+c-b)$. At €100 a 0.1 bp saving is €0.001 per share, too small to justify a cent. Maker rebates require actual fills at the taker’s all-in price. [L3 pp. 236–238; L1 pp. 68–69; C1 pp. 23–25]

Suppose children reach Euronext, Chi-X and Turquoise after 1, 1.5 and 3 ms. The dealer mirroring 150 shares can cancel at Turquoise in 1 ms after learning of the earlier fills. The cancellations arrive at 2 and 2.5 ms, before the last child at 3 ms. The broker learns of the 150 missing shares only at 6 ms, after the return trip. Until then it cannot tell what quantity needs replacing. Count additional reachable shares at least as cheap as the primary-only alternative, not the sum displayed. [L3 pp. 238–239; L1 pp. 69–71]

For AAPL on 30 July 2013 Nasdaq displayed the US national best bid 67.8% and ask 61.3% of regular trading time. Of 2,073,946 shares executed there, 39.8% traded at the national best and a separate 57.5% inside the local spread away from that best. Several venues can share the best, and hidden liquidity can improve it. Quote time, executed volume and shares the router itself reached measure different things. [C3 pp. 60–63; C1 pp. 23–24; L1 pp. 69–71]

## 17.6 How does routing change the liquidity on each venue?

Two venues offer 60–120 and 20–25 shares (means 90 and 22.5). An 80-share order split 60/20 is certain to finish. Allocating in proportion to mean depth instead sends 64 to the first venue, leaving four at risk. Reliable depth in the small pool commands more flow than its mean share. [L1 pp. 71–73; LA pp. 253–256]

Let $D$ be a routed order’s size, $K$ the number of venues, $w_k$ the nonnegative fraction sent to venue $k$, and $A_k$ the shares actually accessible there at the agreed price. A router learns about the $A_k$ from successive requests. It needs a rule for allocating the *next* share. Since filling is capped at both requested and accessible quantity, its objective and the marginal return at a differentiable interior allocation are [LA pp. 254–256]

$$
F(w)=\mathbb E\!\left[\sum_{k=1}^{K}\min(w_kD,A_k)\right],\qquad
\sum_k w_k=1,\qquad
g_k=\partial_{w_k}F=\mathbb E[D\,\mathbf1_{\{w_kD<A_k\}}].
\tag{17.3}
$$

Moving a small fraction from venue $j$ to venue $k$ changes expected capture by that fraction times $g_k-g_j$. At an interior optimum the marginal gains must agree. A venue receiving zero weight can have a lower gain. For continuous depths the equality case has zero probability. Then a completely filled child gives an observable indicator that the venue could absorb a marginal increase, while a partial fill identifies exhausted depth. For requests indexed by $n$, let $I_{k,n}$ indicate full execution and let $\bar I_n$ be its average across destinations. An interior learning step for this objective, with positive step size $s_n$, is [LA pp. 255–257]

$$
w_{k,n+1}=w_{k,n}+s_nD_n(I_{k,n}-\bar I_n).
\tag{17.4}
$$

Centering preserves sum one; keep each weight nonnegative. Fixed $D$ can be absorbed into step size, while varying $D$ weights successive requests in shares. The source’s printed indicator difference reverses its verbal rule, reducing weight after above-average success. Learning needs representative orders and reasonably stable supply; an unused venue yields no fills to learn from. [LA pp. 255–257]

The market learns from the router too. Let $p_{k,n}$ be the prevailing share of venue $k$ and $a$ the fraction of participants equipped with the routing technology. In the authors’ model, the old flow distribution persists for the remainder, while the equipped fraction directs its orders according to $w_{k,n}$. To connect demand to supply, the expected fraction of accessible liquidity on venue $k$ equals its current share. Together these assumptions give [LA pp. 256–258]

$$
p_{k,n+1}=(1-a)p_{k,n}+a w_{k,n},\qquad
\mathbb E\!\left[\frac{A_k}{\sum_j A_j}\,\middle|\,p_n\right]=p_{k,n}.
\tag{17.5}
$$

At fixed weights and $0<a\le1$ the share gap shrinks by factor $1-a$ per update. At zero adoption it persists. An adaptive interior stationary point needs both $p_k=w_k$ and equal marginal capture, which do not fix universal shares. In one simulation the venues start with market shares of 95%, 3% and 2%, while the router starts with equal weights. Depths and order sizes are independent and lognormal, the average order is comparable to total depth, and the standard deviation of supply scales with mean supply. The market shares approach 50%, 25% and 25%. Reliable depth or initializing near actual shares preserves more incumbent flow. [LA pp. 257–260; L1 pp. 71–73]

Chi-X's FTSE 100 spread moved from wider than the primary in 2008 to tighter in 2012 as share rose 13.6% to 33.6%. Eight Turquoise agreements ended in 2009 when its share dropped. Five-minute Schneider Electric data, January–July 2012, likewise associated wider relative Chi-X spreads with smaller shares. In 15-minute Total observations, primary trade counts rose more steeply with volatility than Chi-X’s in 2008. By 2012 their slopes were similar and BATS and Turquoise less responsive. These findings describe conditional market shares, without identifying router learning parameters. [L2 pp. 153–158; LA pp. 257–260]

## 17.7 What does a hidden order disclose when it trades?

A hidden sell order inside the best visible ask can execute in the same book. In the European rules Guéant describes, displayed interest outranks hidden large-in-scale interest at equal prices. An iceberg refreshes its visible tranche; a sufficiently large buy can exhaust all display at that price and reach the reserve behind earlier hidden orders. Visible supply and the price needed for immediate execution can both be misleading. [G2 pp. 28–30; C4 pp. 97–98; L1 pp. 102–105]

In 2013 Nasdaq minute data, AAPL had medians of 2,220 shares and 44.9% executed against hidden orders, both zero for ISNS, FARO and MENT. The mean of AAPL's per-minute average hidden fill sizes was only 127 shares. Frequent small fills thus diverted substantial volume inside one venue. [C4 pp. 97–98]

POSIT crossed at an externally determined midpoint. Offers of 3,000 against bids of 5,000 and 10,000 yield one fifth of each bid, or 1,000 and 2,000 shares. Participant names and residual imbalance remained private. Historically less than a tenth of submitted volume matched across the networks Harris describes. Only matched shares earned the midpoint saving. [H6 pp. 132–135; C7 pp. 170–171; L1 pp. 103–105]

A *dark* order withholds pretrade information. It might face a client in a crossing network, a broker as principal, or a dealer entitled to reject. Aggregators can reallocate across pools after fills. A block indication may be declined, while a firm midpoint instruction can bind subject to limit, minimum size and immediate-or-cancel terms. Planned European instrument caps of 4% per venue and 8% across imported-price venues encouraged larger trades under the large-in-scale waiver and parallel lit completion. [L0 pp. 7–9; L0 pp. 10–11; L1 pp. 102–105; G2 pp. 28–30]

Which public conditions make those opportunities attractive? Lehalle and Laruelle studied Chi-X, BATS and Turquoise during the first three weeks of March 2010. They sorted one-minute observations into volatility deciles *within each stock*, then summed midpoint turnover. For CAC 40 and FTSE 100 stocks nearly a quarter of that turnover occurred in the most volatile tenth. But trading on all venues also rose when volatility was high. For each stock, divide dark turnover in a bin by **all turnover in that same bin**, then compare those shares across stocks. The strong volatility gradient largely disappears. Sorting on the volume-weighted average spread instead gives a median dark share around three times as high in the widest decile as in the narrowest. Among FTSE 250 stocks the median spread in the widest decile approached 77 basis points, so a midpoint fill saved about 38.5 basis points against an immediate trade at the touch, before fees or impact. FTSE 100 stocks also showed a high dark share in their least active minutes. Across UK stocks, dark share varied more widely at low turnover. Both findings fit a search for depth when little trades publicly, although neither identifies the impact a trader would have incurred by sending the same order to a lit book. [L1 pp. 105–106; L1 pp. 108–114]

Concealment also expires selectively. A tiny fill tells its recipient there was opposing interest, and an indication of interest can disclose direction before any shares change hands. A pool can require minimum fills, restrict participants and examine who consistently profits. The price itself can leak value across venues. New information after the close makes a cross at the old close attractive mainly to the side that benefits from the stale price. A midpoint taken at a predictable instant can reward someone who moves the lit quote. Historical POSIT instead sampled the midpoint at a random instant in the seven minutes after the call and reported fills after pricing. More generally, the lit book produces the price the cross imports, but routing flow away changes the sample from which that price is learned. Whether public price discovery improves depends partly on which traders remain. The US evidence reviewed by Lehalle and Laruelle associates dark activity with more favorable spreads and depth and also with short-term price overreaction. Those outcomes measure different properties of the remaining market. [H6 pp. 134–137; G2 pp. 29–30; L1 pp. 105–107; L1 pp. 114–115]

## 17.8 How much can the dealer entrust to an uncertain cross?

A dealer with $q>0$ shares sells by deadline $T$. Lit sale speed $u=-v\ge0$ earns the driftless midpoint $S$ less temporary cost $k_{\rm tmp}u$ per share. In the dark pool the dealer posts $0\le z\le q$ shares at the midpoint. Counterorders have independent sizes and arrive at Poisson rate $\lambda_D$. The dealer maximizes expected final marked wealth less a terminal charge $\alpha q_T^2$ and a running charge $\phi q_t^2$ per unit time, stopping at zero inventory or expiry. Let $h(t,q)$ be the value above cash plus inventory marked at $S$. With no dark fees, impact or selection, a fill of $F$ shares at the mark changes this surplus by $h(t,q-F)-h(t,q)$ (§15.5). [C7 pp. 170–173; H6 pp. 134–136]

Suppose the dealer is first in line and every counterorder can absorb the entire initial position. Then $F=z$. Every cost is quadratic in size and vanishes at zero, so write $h(t,q)=h_2(t)q^2$ with $h_2\leq0$. The best dark quantity is the whole current position because it takes the post-fill cost to zero. Until a match, the best lit speed maximizes $-k_{\rm tmp}u^2-2h_2qu$. The first-order condition sets incremental impact cost equal to the inventory cost avoided by selling one more share. Substituting the maximized term $h_2^2q^2/k_{\rm tmp}$ and the expected dark gain per unit time $-\lambda_Dh_2q^2$ into the backward equation gives

$$
h_2'=\phi+\lambda_Dh_2-h_2^2/k_{\rm tmp},\qquad
h_2(T)=-\alpha,\qquad
u_t^*=-h_2(t)q_t/k_{\rm tmp},\quad z_t^*=q_{t-}. \tag{17.6}
$$

The dark order follows the shares still held immediately before execution. Each lit sale therefore reduces the posted quantity, so that a later match cannot leave the dealer short. [C7 pp. 171–175]

For compulsory completion take $\alpha\to\infty$. Let $\bar q(t)$ denote inventory *conditional on no match yet*, starting from $q_0$. Between matches $\bar q'=h_2\bar q/k_{\rm tmp}$. Differentiate once and insert (17.6). The squared terms cancel, leaving $\bar q''=\lambda_D\bar q'+(\phi/k_{\rm tmp})\bar q$. Its two exponential rates are $\lambda_D/2\pm m_D$, with $m_D=\sqrt{\lambda_D^2/4+\phi/k_{\rm tmp}}$. Imposing $\bar q(0)=q_0$ and $\bar q(T)=0$ gives

$$
\bar q(t)=q_0 e^{\lambda_D t/2}
\frac{\sinh(m_D(T-t))}{\sinh(m_DT)},\qquad
q_t=\bar q(t)\mathbf1_{\{t<\tau_D\}}, \tag{17.7}
$$

where $\tau_D$ is the first match. The probability of still following the lit path at $t$ is $e^{-\lambda_Dt}$. At a match the remaining shares sell at once, and both the lit speed and the dark post drop to zero. Cartea's illustration puts the match at time 0.6 of a unit horizon. The sharp late increase in its no-match lit speed is a contingency that this realized order never needs. [C7 pp. 173–176]

Setting $\lambda_D=0$ recovers the lit-only inventory trajectory of §15.3. With no inventory charge either, the limiting ratio in (17.7) is $(T-t)/T$ and the dealer sells evenly. With $\phi=0$ and $\lambda_D>0$, the differential equation instead gives $u'=\lambda_Du$ on the no-match path. A dealer that waits for a cheap early cross sells progressively faster if it never arrives. With positive inventory risk the slope becomes $u'=\lambda_Du-\phi\bar q/k_{\rm tmp}$, and either sign is possible. An aggregate pool market share cannot supply this dealer's match rate. Eligibility, executable size, queue rank and the information carried by a fill determine how closely a particular posting resembles the full-fill benchmark. [C7 pp. 170–176; L1 pp. 103–105; L1 pp. 113–115]

## 17.9 Across the five books

**Overlap.** Harris’s retail sale, Guéant’s venue turnover and Cartea’s national-best measurements distinguish establishing a price from executing at it. Even with all displayed books, Lehalle and Laruelle’s dealer cancels a mirrored quote after its first fill. Reachable shares depend on the router’s arrival. [H2 pp. 14–15; H26 pp. 527–529; G2 pp. 19–22; C3 pp. 60–63; L3 pp. 233–239]

**Extension.** Lehalle and Laruelle’s router can overcome Harris’s incumbent advantage by allocating the marginal share to a more reliable entrant, then changing tomorrow’s supply through today’s flow. Wide spreads attract midpoint orders in the data. Cartea prices the lit fallback conditional on an individual order still waiting. [H26 pp. 526–531; LA pp. 253–260; L1 pp. 108–115; C7 pp. 170–176]

**Disagreement and gaps.** Venue competition can lower service charges while price matching weakens public limit traders’ incentive to improve. Neither turnover nor quoted width determines the net benefit. Cartea’s independent full-size match makes posting the whole residual attractive; conditional indications, short fills or information leakage require actual match and subsequent price distributions. [H25 pp. 519–522; H26 pp. 535–540; G2 pp. 28–30; L0 pp. 7–11; L1 pp. 105–115; C7 pp. 170–176]

## 17.10 Summary for the market maker

- Check whether prices, execution priority and clearing are linked separately. Include every live copy of a quote in the position the desk could acquire before a cancellation is acknowledged. (§17.1)
- Identify what reaching the best price earns the trader who first displayed it. Compare a resting order's time to execution with what the primary queue would have delivered. (§17.2)
- Choose the share measure for the decision. A fraction of continuous displayed turnover answers a different question from a fraction of all reported trades. (§17.3)
- Compare an entrant's activity across matched stocks and trading hours. Establish whether another firm was obliged to quote throughout the observation period. (§17.4)
- Price the whole child across the venues the router can access. Record where a response arrived too late and what price the displaced shares eventually cost. (§17.5)
- Use child fills to estimate what the next share sent to each venue is likely to capture. Track changes in supply as other routers start sending flow there. (§17.6)
- Before revealing a block, establish who sees the indication, who may decline, and which public quote will price the match. (§17.7)
- Maintain a lit schedule that can complete the residual if the dark match never arrives. Reduce the dark commitment after every lit sale. (§17.8)
