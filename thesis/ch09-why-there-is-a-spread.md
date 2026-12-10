# Chapter 9: Why there is a spread

*Sources: H1, H4, H13, H14, H16, H29, B1, B15, B16, C2, G3, L2, LA*

After selling to a buyer, the dealer must infer what those shares are worth, carry the position until it can replace them, and quote a price other customers will pay. A wide spread can cover temporary inventory concessions, lasting information or the expense of maintaining a competitive quote. Each predicts a different mark after the fill (§8.1). [H14 pp. 297–303; B16 pp. 298–301; C2 pp. 30–39; L2 pp. 150–153]

## 9.1 What the two sides of a quote must pay for

Let $V$ be terminal value per share and $\varepsilon$ the arriving order’s sign, positive for a buy. A dealer able to hold to terminal value expects $a-\mathbb E[V\mid\varepsilon=+1]$ on an ask fill and $\mathbb E[V\mid\varepsilon=-1]-b$ on a bid fill, using its pretrade information and the indicated sign. Competition equates each to $c_{\rm op}$, the common noninformation charge per share, including the normal return on capital and labor. Combining the two conditional prices gives the full spread $s=a-b$ [H14 pp. 298–302; B16 pp. 299–301; C2 pp. 42–44]

$$
s=\mathbb E[V\mid\varepsilon=+1]-\mathbb E[V\mid\varepsilon=-1]+2c_{\rm op}. \tag{9.1}
$$

The difference in conditional valuations can be positive for a risk-neutral dealer with no inventory cost. The operating charge is paid on each leg. One displayed width cannot identify both. Learning that a buyer traded can raise the unconditional value estimate and both quotes. With known constant value, an ask trade followed by a bid trade reverses the transaction price with no learning. Distinguishing bounce from revision needs trade signs and later prices on a specified clock. [H14 pp. 299–303; B16 pp. 305–311; C2 pp. 37–38]

A patient limit buyer may acquire shares just before informed sellers anticipate a fall, yet miss a purchase before informed buyers take the offers. Crossing avoids missed-trade risk but pays a price that compensates makers for sales to those informed buyers. Even an uninformed trader without directional bias can fund the information transfer. Once accounted for in conditional value, the same expected loss cannot also enter as an inventory charge. Bearing residual price risk is a distinct cost. [H14 pp. 299–304; H13 pp. 285–287; H29 pp. 591–592; B16 pp. 298–301; C2 pp. 42–45]

In §1.4’s jump example, a fraction $p_J$ of trades anticipate a signed jump $J>0$. At break-even half-spread $p_JJ$, the dealer earns $p_JJ$ on an uninformed fill and loses $(1-p_J)J$ on informed fills. Weighting squared and cubed outcomes gives variance $p_J(1-p_J)J^2$ and standardized skewness $(2p_J-1)/\sqrt{p_J(1-p_J)}$, asymptotically $-1/\sqrt{p_J}$ for rare informed flow. Many consecutive gains are compatible with zero expected profit. Displayed size governs loss at the jump. [B1 pp. 16–17; B16 pp. 299–300; H13 pp. 285–287]

Competition acts through turnover as well as price. Systems, clearing and capital have to be paid from the fills actually won. Restricted entry or inelastic clients can sustain a wider spread, while a designated dealer can still face a public book or off-venue competition. Free entry prices labor and capital at their normal return. Exit after persistent losses can widen remaining quotes (§10.7). [H14 pp. 297–300; B16 pp. 298–300; L2 pp. 150–151]

## 9.2 What price makes it worth carrying the inventory?

Suppose a seller arrives one period before a buyer wanting the same number of shares. Even with no private information and a known matching date, the price then is uncertain. The seller can retain this risk or pay dealers to bear it until the buyer arrives. [H1 p. 5; H13 pp. 285–286; C2 pp. 30–32]

Consider the Grossman–Miller example with three dates. Initially the seller has $z_0>0$ shares. A second customer has a short position of $z_0$ shares but can first trade at date 2. Each of $n_D$ competing dealers starts flat. All take the clearing price as given, have the same public information and assign utility $-e^{-\gamma W}$ to terminal wealth $W$ in currency, with common absolute risk aversion $\gamma>0$ in inverse currency. Cash earns no interest in these budget equations. For now trading is free. Let $V_1$ be the expected cash payment per share at date 3 as assessed at date 1. Independent normal public news increments $u_2,u_3$ each have mean zero and variance $\sigma^2$ in squared price units per period of this three-date experiment. News $u_2$ arrives before date 2 trading, so $V_2=V_1+u_2$. At date 3 the asset pays $V_3=V_2+u_3$. The two customers’ opposite endowments give zero net supply when both participate. [C2 pp. 31–33]

At date 2 price $P_2$, an investor entering with marked wealth $W_{2,\mathrm{in}}$ and leaving with $q$ shares has terminal wealth $W_{2,\mathrm{in}}+q(V_3-P_2)$. The certainty equivalent is the guaranteed wealth giving the same expected utility. For normal wealth the exponential moment gives $\mathbb E W-\gamma\operatorname{Var}(W)/2$. The investor maximizes [C2 pp. 31–33]

$$
W_{2,\mathrm{in}}+q(V_2-P_2)-\tfrac12\gamma q^2\sigma^2.
$$

The marginal gain $V_2-P_2$ equals marginal risk cost $\gamma q\sigma^2$, giving unique demand $(V_2-P_2)/(\gamma\sigma^2)$. Incoming wealth is additive, so everyone chooses the same ending position. Zero net supply forces $P_2=V_2$. The late customer then covers, dealers and seller dispose of their stock, and none bears $u_3$. [C2 pp. 32–34]

At date 1 the resale price thus has mean $V_1$ and variance $\sigma^2$. Each participant present wants $(V_1-P_1)/(\gamma\sigma^2)$ shares at first clearing price $P_1$. Equating the total across the seller and $n_D$ dealers to $z_0$ gives [C2 pp. 33–34]

$$
P_1=V_1-\frac{\gamma\sigma^2 z_0}{n_D+1},\qquad
q_{1,D}=q_{1,S}=\frac{z_0}{n_D+1},\qquad
z=\frac{n_D z_0}{n_D+1}.
$$

Each dealer and the seller finish date 1 holding $q_{1,D},q_{1,S}$ respectively. $z$ is shares actually sold. Counting the seller as a risk bearer explains the denominator $n_D+1$. In terms of executed shares, $V_1-P_1=cz$ where $c=\gamma\sigma^2/n_D$. Symmetric buyers pay the corresponding premium, giving a two-sided width $2cz$ at common size. $P_1$ is a quantity-specific clearing price and can correspond to average fills across multiple book levels. [C2 pp. 33–34; C2 pp. 36–37]

A dealer earns $q_{1,D}(P_2-P_1)$, whose mean is $q_{1,D}(V_1-P_1)$ against variance $q_{1,D}^2\sigma^2$. The dealer’s total risk charge is quadratic in its position. Its marginal charge therefore exceeds the average charge per share. Doubling initial imbalance doubles both concession and holdings. Greater aversion or variance raises the concession. As $n_D$ grows, nearly all shares transfer at nearly expected value. Independent news alone commands no risk premium from a risk-neutral intermediary. [C2 pp. 31–35; H13 pp. 285–286]

A fixed cost of being ready to trade changes how many dealers enter before the seller arrives. More costly participation reduces $n_D$ and increases the concession. A per-share fee $f>0$ has a different incidence even at fixed $n_D$. Assume each side pays $f$ per share each time it trades and any position still held at date 3 must then be liquidated. At date 2 a long investor must pay to sell either now or at liquidation, and a short investor must pay to buy either now or then. For these sides the fee cancels from the timing decision at date 2, which still clears at $P_2=V_2$. The early seller likewise pays to sell now or later. A dealer starting flat incurs a purchase fee today *and* a sale fee tomorrow if it intermediates. The seller's desired residual is $(V_1-P_1)/(\gamma\sigma^2)$, while each dealer’s desired purchase is $(V_1-P_1-2f)/(\gamma\sigma^2)$ when positive. Summing holdings gives [C2 pp. 34–36; H14 pp. 297–299]

$$
V_1-P_1=\frac{\gamma\sigma^2 z_0+2n_D f}{n_D+1},\qquad
q_{1,D}=\frac{z_0-2f/(\gamma\sigma^2)}{n_D+1}.
$$

At fixed endowment, the seller’s additional concession is $2f n_D/(n_D+1)$ per executed share, besides its own fee, and it transfers less risk. Positive dealer purchases require $z_0>2f/(\gamma\sigma^2)$. Below that threshold the seller can wait. Holding *executed* size $z=n_Dq_{1,D}$ fixed gives the different incidence $V_1-P_1=2f+cz$, since each share must now cover both dealer fees without reducing transferred size. [C2 pp. 35–36]

This concession reverses at the known matching date (§8.8). Information can shift expected unwind value. Informed buying leaves the dealer short before rises, informed selling long before falls. Early rebalancing limits losses but can cost a spread. A risk-neutral maker facing depth-dependent fill chances can also choose a positive quote distance even with free midpoint liquidation (§13.6). Risk-sharing above prices a different service, taking a known imbalance into inventory until its match arrives. [C2 pp. 36–39; H13 pp. 285–287; H14 pp. 299–302]

## 9.3 Who will take the other side when the dealers are full?

A value buyer can take inventory from a dealer after customer sales depress its ask. A concession caused by cash needs may reverse. Informed sales can reveal deterioration the buyer missed. The value trader’s private buy and sell thresholds form its *outside spread*. Displaying them discloses researched information and grants others timing discretion. A predictable outside bid lets the dealer commit more immediately. [H16 pp. 340–341; H16 pp. 344–346; C2 pp. 33–35]

A standing ask grants eligible takers the choice to buy at its limit, like a call. A bid grants the choice to sell, like a put. No separate option premium is paid. Cancellation and rival takers limit exercise, but volatility and longer exposure make favorable moves more valuable. Displaying only necessary size also reduces information available to traders moving ahead. [H1 pp. 5–7; H4 pp. 75–77; H16 p. 340]

In Harris’s GM example a 500-share buyer posts at 48.05 rather than paying the 48.11 ask. The market rises to 48.15/48.20 and it cancels and pays 48.20. A fill would have saved six cents. The missed fill costs nine cents relative to immediate execution, or 45 dollars. A fall through the bid would instead fill it when less attractive. Evaluating only executed limits omits the first outcome. [H4 pp. 75–77; H14 p. 303]

A separate cost of taking the other side arises even if nobody has private news. Several bidders estimate an asset's common future cash flow. Their estimates vary. The buyer who outbids *everyone* learns that all rival bids were lower. A valuation estimate can be unbiased over all attempts and systematically optimistic over the subset that wins. Paying that estimate on each win transfers the cost of the estimation error to the bidder. A buyer can shade its bid to allow for what winning reveals, and a seller facing the symmetric selection can raise its offer. With noisier estimates or more competing estimates to exceed, the extreme observation is more suspect. With few bidders, the ability to bid less aggressively through market power is a separate effect that can point the other way. In a two-sided uniform-price call, a very optimistic buyer usually pays a clearing price nearer the middle of participants’ valuations, which reduces the cost of its extreme estimate. In continuous trading an aggressive decision can itself move the paid price away from value. [H16 pp. 340–343]

Outside thresholds pay for adverse selection, valuation error and research, including work on securities never traded. Between its own thresholds it is rational for the investor to do neither side. A dealer can learn from changes in incoming flow, whereas a value investor usually enters already one-sided selling, making further sales a weaker diagnostic. [H16 pp. 340–345; H13 pp. 285–287]

An inside dealer can turn over rapidly and earn the full width. A value buyer entering at its lower threshold and exiting at central value earns only half a symmetric outside spread. It often finances larger stock until uncertain convergence, faces news and informed counterparties during that wait, and spreads fixed research cost over infrequent trades. These investors can supply depth beyond ordinary inside quotes despite requiring a larger concession than §9.2’s known-date match. [H16 pp. 343–346; C2 pp. 31–34; H14 pp. 297–299]

## 9.4 How much should an auction price move per share?

An auction dealer observes total signed demand, which mixes independent portfolio needs with an informed trader’s chosen quantity. The insider knows terminal value before submitting but cannot see contemporaneous noise. Kyle’s equilibrium prices all shares at one clearing price. §9.5 instead prices the side of an order before it arrives. [B15 pp. 290–292; C2 pp. 39–42; LA pp. 260–261]

Let normal terminal value $V$ have mean $\mu_V$, standard deviation $\sigma_F$. One risk-neutral insider observes it and chooses signed shares $x$. Independent uninformed price-insensitive demand $u$ is Gaussian with mean zero and standard deviation $\sigma_U$. The dealer knows the model and sees only $U=x+u$. Unlimited positions can be realized at $V$. Dealer gain is $U[P(U)-V]$, so risk-neutral competition sets $P(U)=\mathbb E[V\mid U]$ at each observed imbalance. [B15 pp. 290–292; C2 pp. 40–41; LA pp. 260–261]

Suppose the dealer uses a linear rule $P(U)=\mu_V+\lambda_K U$, with $\lambda_K>0$ in price units per share of net demand. The insider takes this rule as given. Her expected gain conditional on $V$ is $x(V-\mu_V)-\lambda_K x^2$ because independent noise has zero mean. Increasing a buy by one share raises its expected clearing price on *every* share she buys. The marginal cost of increasing size is therefore twice the impact charge per share at the current size. Maximization gives $x=b_K(V-\mu_V)$ with $b_K=1/(2\lambda_K)$, in shares per price unit. A favorable value calls for a larger buy, yet the optimum is finite even without a position limit. The second derivative is $-2\lambda_K$. [B15 pp. 291–293; C2 pp. 40–42; LA pp. 260–261]

Now $\operatorname{Var}(U)=b_K^2\sigma_F^2+\sigma_U^2$ and $\operatorname{Cov}(V,U)=b_K\sigma_F^2$. Joint normality makes conditional mean linear. Orthogonality of $V-P(U)$ to $U$ determines the dealer’s slope. Equilibrium therefore requires [B15 pp. 292–293; C2 pp. 40–42; LA pp. 260–261]

$$
\lambda_K=\frac{b_K\sigma_F^2}{b_K^2\sigma_F^2+\sigma_U^2},
\qquad 2\lambda_K b_K=1.
$$

Substitution gives $b_K^2\sigma_F^2=\sigma_U^2$. Taking the positive root, $b_K=\sigma_U/\sigma_F$ and $\lambda_K=\sigma_F/(2\sigma_U)$. Cartea and co-authors print the reciprocal slope on p. 42. Their insider response on p. 41 and the conditional-mean regression above give $\sigma_F/(2\sigma_U)$, with units of price per share of flow. The insider’s demand has the same standard deviation as the camouflage provided by all uninformed orders. Either component can make a substantial contribution to the realized net order. A greater dispersion of fundamental values steepens the pricing schedule. More variable uninformed demand lets an insider trade a given advantage in larger size, while the dealer attributes less price movement to each observed share. In the limit of vanishing noise the insider’s equilibrium size and profit tend to zero. Exactly zero noise removes the concealment on which the positive-volume solution rests. [B15 pp. 292–295; C2 pp. 40–42; LA pp. 260–261]

With zero realized noise the optimal informed buy moves price halfway from prior mean to payoff. A noise sale exactly canceling it leaves price at the prior. Averaging over noise gives insider profit $(V-\mu_V)^2/(4\lambda_K)$, and over signals $\sigma_F\sigma_U/2$. More noise both flattens the price charged per share and lets the insider earn more in total. [B15 pp. 291–294; C2 pp. 40–42; LA pp. 260–261]

Residual error $V-P(U)=(V-\mu_V)/2-\lambda_Ku$ has variance $\sigma_F^2/4+\lambda_K^2\sigma_U^2=\sigma_F^2/2$, so one auction reveals half the prior variance. Overweighting flow under a mistaken information model moves quotes excessively. Others may then adopt the revised quote as a reference, making persistent price movement an unreliable measure of actual private information. [B15 pp. 293–294; B16 pp. 305–306; LA pp. 260–261]

In repeated auctions before revelation at $T$, informed trading rate is proportional to $(V-S_t)/(T-t)$ for public value $S_t$. For a given mispricing urgency grows near revelation. Price is a martingale to public observers and converges to payoff, conditional on treating the insider’s signal as true value. A quadratic position cost reduces informed size and selection. Beyond exact Gaussian laws, small-order linearity can survive with finite value variance and a noise-demand density having a quadratic maximum near zero. [B15 pp. 294–296; C2 pp. 39–41]

Permanent linear auction impact and unpredictable public returns rule out predictable aggregate flow in this setting. Observed signs persist, aggregate impact slopes fall roughly as horizon to $-0.25$, and identified parent impact is concave (§8.4). Applying the clearing slope to every child misses duration dependence. Unlimited realization at $V$ also abstracts from the dealer’s unwind. [B15 pp. 294–297; B16 pp. 306–308]

## 9.5 What does the side of a fill reveal?

A one-share dealer must post before seeing the next arrival. Let a customer buy only if its valuation $\widehat V>a$, sell only if $\widehat V<b$. Risk-neutral competition without operating costs requires $a=\mathbb E[V\mid\widehat V>a]$ and $b=\mathbb E[V\mid\widehat V<b]$, conditional also on public information. Each price changes who accepts it. An uninformed customer’s need for immediacy pays part of the resulting conditional difference. [B16 pp. 298–301; H14 pp. 298–304; C2 pp. 42–44]

Terminal value is $V_H$ with prior probability $0<p_H<1$, otherwise $V_L<V_H$. Its mean is $\mu_V=p_HV_H+(1-p_H)V_L$. Independently of value, fraction $p_I$ of arrivals know the state and, at interior quotes, buy one share if high or sell if low. Others buy and sell equiprobably. The dealer observes only the sign. The informed fraction before arrival can differ from the informed fraction conditional on each side. [C2 pp. 42–44; H14 pp. 320–321; B16 pp. 299–301]

An informed buy occurs with probability $p_Ip_H$ and delivers a share worth $V_H$. An uninformed buy has probability $(1-p_I)/2$ and conditional mean $\mu_V$. To obtain the conditional weights, divide each buy probability by their sum. Repeating at the bid gives [C2 pp. 42–45; H14 pp. 320–321; B16 pp. 299–301]

$$
a-\mu_V=\frac{p_Ip_H}{p_Ip_H+(1-p_I)/2}(V_H-\mu_V),
\qquad
\mu_V-b=\frac{p_I(1-p_H)}{p_I(1-p_H)+(1-p_I)/2}(\mu_V-V_L).
$$

Each premium equals its side’s posterior informed probability times the associated valuation error, so the midpoint can differ from the prior. Both rise with $p_I$. At zero information advantage quotes meet. As $p_I\to1$ they approach terminal values and informed rent disappears. At the endpoint, participation at an exactly fair price depends on indifference. [C2 pp. 42–45; H14 pp. 320–321; B16 pp. 299–301]

At $p_H=1/2$ let $D_V=(V_H-V_L)/2$. A buy raises value by $p_I D_V$, a sell lowers it equally. The dealer earns $s/2-p_I D_V$ per execution at tentative width $s$. Break-even gives $s=2p_I D_V$. Charging this update once suffices. Marking stock at the old prior would record a spurious positive margin. [H14 pp. 299–302; H14 pp. 320–321; C2 pp. 42–45; B16 pp. 298–301]

The dealer can update after each trade without seeing an insider’s signal. Let $\mathcal F_n$ contain the public signs through trade $n$. With independently sampled trader types, a buy has likelihood $(1+p_I)/2$ when value is high and $(1-p_I)/2$ when it is low. Bayes’ rule therefore multiplies the prior odds $p_H/(1-p_H)$ by $(1+p_I)/(1-p_I)$ after a buy and by its reciprocal after a sell. These are updates to beliefs about *one common terminal value*. A buy after a long run at the offer need not move the estimate by the same amount as the first buy. The dealer feeds the updated probability back into both quotes. Because the transaction price $P_n$ equals $\mathbb E[V\mid\mathcal F_n]$, averaging the two possible next transaction prices using their public probabilities gives $\mathbb E[P_{n+1}\mid\mathcal F_n]=P_n$. This martingale statement applies to executions under the model’s cost and funding assumptions. [C2 pp. 43–45; B16 pp. 305–306; H14 pp. 300–302]

For example, take $V_H=102$, $V_L=98$, initially equiprobable, and $p_I=1/4$. Initial quotes are 99.50 and 100.50. After a buy the high-state odds rise from one to $5/3$ and the public expected value becomes 100.50, the execution price just paid. A subsequent sell would return the odds to one and execute at 100. A second buy would instead raise the odds to $25/9$ and execute at approximately 100.94. The dealer therefore now quotes 100 bid and about 100.94 offered. The next buy probability is $17/32$. Weighting the exact quotes by buy and sell probabilities recovers 100.50, although the midpoint of those quotes is about 100.47. The calculation separates a competitive quote conditioned on one side, the value estimate conditioned on the trades already observed, and the arithmetic midpoint displayed before the next trade. [C2 pp. 42–45; B16 pp. 299–301; B16 pp. 305–306]

Repeated signs progressively reveal a fixed value. Spread decay after overnight news can explain a wider opening, but simple exponential decay misses the observed intraday shape. New information also changes targets, and children of one parent reuse an old signal. For inference conditional on an identified parent’s survival see §8.4. [B16 pp. 305–308; C2 pp. 44–45]

If liquidity buyers’ immediacy benefits have cumulative distribution $F_c$, then only fraction $1-F_c(h_a)$ will pay premium $h_a=a-\mu_V$. Replace the uninformed term in the ask denominator by $(1-p_I)[1-F_c(h_a)]/2$. Widening can drive away uninformed orders, increasing informed share and the break-even premium again. With little urgent business only $a=V_H,b=V_L$ may survive, leaving no informed rent. [C2 pp. 45–46; B16 pp. 301–305; H14 pp. 303–304]

A continuous-value example shows how two distinct competitive break-even candidates can arise. Center terminal value and uninformed traders’ private valuations on the same prior mean, using symmetric double-exponential distributions with price scales $\ell_F$ and $w$ respectively. An informed trader knows $V$. At symmetric quotes with half-spread $h>0$, the fraction of uninformed valuations above the ask is $e^{-h/w}/2$ and an uninformed fill earns $h$ on average. The fraction of informed valuations above the ask is $e^{-h/\ell_F}/2$. Conditional on crossing, the expected excess of terminal value over the ask is $\ell_F$, from the exponential tail. Equating gain and loss per potential arrival gives [B16 pp. 300–304; C2 pp. 45–46]

$$
(1-p_I)h e^{-h/w}=p_I\ell_F e^{-h/\ell_F}.
$$

For $w\ge\ell_F$, the function $h\exp[h(1/\ell_F-1/w)]$ increases from zero without bound, giving one positive solution. The tail probabilities use the distance from the prior mean to one quote, $h=s/2$. Bouchaud’s equation 16.5 on p. 301 prints the full spread in those exponents, although the quote definitions and densities just above it give the half-spread used here. For small $p_I$, its full spread $2h$ is approximately $2p_I\ell_F$. For $w<\ell_F$, that same function rises and then falls back toward zero. Depending on where $p_I\ell_F/(1-p_I)$ lies relative to its maximum, the equation has two, one tangent, or no finite solutions. Competing dealers favor the narrower of the two candidates when both exist. Here traders see the posted quote *before* deciding to act. In the auction of §9.4 noise demand arrives independently of the clearing price, so withdrawing that demand steepens the pricing rule through a different mechanism. [B16 pp. 301–305; C2 pp. 39–41; C2 pp. 45–46]

As terminal dispersion grows like the square root of forecast horizon at fixed spread, the orderly-market solution requires less informed flow or weaker information at longer horizons. Rare favorable future midpoints skew aggressive buyers’ signed payoffs positively. Bouchaud measures mean–median asymmetry relative to the root mean square. Small-tick TSLA showed small positive short-lag skew falling roughly as inverse square root of trade count, with the plotted long-lag estimate just below zero. Large-tick INTC turned negative within ten trades. Its one-tick floor constrains repricing. Breakdown can also occur when many imperfectly informed takers become collectively too precise for a competitive quote. [B16 pp. 301–305]

## 9.6 Quoting against the unexpected part of a trade

The Madhavan–Richardson–Roomans (MRR) model values the next execution without a date when unlimited shares can liquidate at fundamental value. It takes the sign forecast of §7.4 as given and derives the bid, ask and midpoint that price sign surprise. This width covers adverse selection. The operating charge in (9.1) covers other costs. [B16 pp. 298–300; B16 pp. 308–310; H14 pp. 311–313]

Immediately before trade $n$, let $S_n$ denote public reference value and $\widehat\varepsilon_n$ the conditional mean of sign $\varepsilon_n$. A buy is $+1$, a sell $-1$, each possible. Execution updates value by $g_{\rm M}(\varepsilon_n-\widehat\varepsilon_n)$ for positive price sensitivity $g_{\rm M}$. Transaction price $P_n$ is that revised value. Independent centered public news $e_n$ then gives $S_{n+1}=P_n+e_n$. Conditioning the execution on either side yields [B16 pp. 309–310]

$$
a_n=S_n+g_{\rm M}(1-\widehat\varepsilon_n),\qquad
b_n=S_n-g_{\rm M}(1+\widehat\varepsilon_n).
$$

The expected sign surprise vanishes, so transaction prices are a martingale. Subtraction gives $s=2g_{\rm M}$. Averaging gives $m_n=S_n-g_{\rm M}\widehat\varepsilon_n$. A forecast buy lowers both quotes relative to a zero forecast because the likely buy reveals little while a sell implies a larger downward revision. The public value weights the two prices by execution probabilities. Midpoint weights them equally. A common processing cost adds twice its value to full width. [B16 pp. 309–310; H14 pp. 312–313]

The distance between the transaction price and the next midpoint makes this mechanism testable. Since $P_n=m_n+g_{\rm M}\varepsilon_n$, the update is $m_{n+1}-m_n=g_{\rm M}(\varepsilon_n-\widehat\varepsilon_{n+1})+e_n$. A buy that forecasts another buy leaves the new midpoint below the just-paid ask by the expected contribution of the next sign, apart from news. For balanced stationary signs define $C_\varepsilon(j)=\mathbb E[\varepsilon_n\varepsilon_{n+j}]$ and the observed response $\mathcal R(j)=\mathbb E[\varepsilon_n(m_{n+j}-m_n)]$, for a lag $j$ in trades. To compute the response, sum the midpoint updates and multiply by the initial sign. For each future trade, that initial sign is already in the forecaster's information set. Its expected product with any future forecast therefore equals its expected product with the corresponding realized sign. All interior terms cancel, news contributes zero and the first squared sign is one. Thus [B16 pp. 309–311]

$$
\mathcal R(j)=g_{\rm M}[1-C_\varepsilon(j)]=\frac{s}{2}[1-C_\varepsilon(j)].
$$

If sign memory disappears, long-run response absorbs the entire half-spread. Independent signs realize it by the next midpoint. A favorable earlier mark can therefore precede break-even at the holding horizon. §8.4 applies surprise directly to the midpoint and gets flat response. MRR applies it to transaction value, letting the next forecast move midpoint relative to that value. An intermediate forecast adjustment gives weaker lag dependence. [B1 pp. 16–17; B16 pp. 309–312; B16 pp. 315–316]

The relation yields two different tests. First, given the one-trade response, compare its growth over one to twenty trades with the measured loss of sign correlation. Across 120 liquid Nasdaq stocks, the normalized response roughly followed the predicted unit-slope relation. In the short-lag fit the reported slopes were 0.956 for small ticks and 1.01 for large ticks. At longer lags the response curves bend differently in the two groups. Second, test the *level* by comparing the observed spread with $2\mathcal R(1)/[1-C_\varepsilon(1)]$. The 2015 stock averages tracked this benchmark over a broad range, from large-tick names near one cent to much larger dollar spreads. Separate one-hour observations of Tesla told a different story. An extra dollar per share of model-implied spread corresponded to 47 cents in the fitted observed spread, with an intercept of three cents per share. Spreads responded too little in hours of high measured impact and were relatively generous in quiet hours. A dealer could break even over that mix while losing on the fills it actually receives during a busy hour. [B16 pp. 312–315]

## 9.7 Volatility on the dealer’s clock

The same price update predicts a variance. The squared sign surprise has mean $1-\mathbb E[\widehat\varepsilon_n^2]$. To see why, expand the square and condition its cross-product on the pretrade information. The expected product of a forecast and its realization is the expected square of that forecast. Sign surprises at different trades are uncorrelated by the same reasoning. With independent news variance $\sigma_e^2$ per trade, transaction-price variance accumulates at $g_{\rm M}^2(1-\mathbb E[\widehat\varepsilon_n^2])+\sigma_e^2$ per trade. Midpoint and execution price differ by at most one half-spread here, so their price changes have the same limiting variance per trade. For the symmetric first-order Markov sign model let $r_s=C_\varepsilon(1)$, with $0\le r_s<1$. The next sign forecast is $r_s\varepsilon_{n-1}$. If $\widetilde\sigma^2(j)=\operatorname{Var}(m_{n+j}-m_n)/j$, the long-horizon limit becomes [B16 pp. 309–311]

$$
\widetilde\sigma_\infty^2=\frac{s^2}{4}(1-r_s^2)+\sigma_e^2.
$$

More sign history can increase mean squared forecast, shrinking trade-induced variance at fixed spread. Independent signs contribute the full squared half-spread. Independent news remains even when signs are nearly certain. Under the Markov forecast, one-trade midpoint variance is $g_{\rm M}^2(1-r_s)^2+\sigma_e^2$, below the long-run value for $r_s>0$. The data used twenty trades to approximate the long horizon. [B16 pp. 310–314]

For the 120 Nasdaq stocks in 2015, average squared volatility per trade lay close to a quarter of squared spread times $1-C_\varepsilon(1)^2$. Each point pooled one stock's observations. The absence of an obvious common intercept is compatible with the news variance itself varying across stocks with squared spread. For Tesla the horizon was again twenty trades, but each observation measured an hour. The fitted relation had slope 0.087 against the hour's mean *squared* spread and an intercept of 0.0011 in squared price units per trade, with price measured in dollars per share. The sign correlation of 0.69 gives a model slope of about 0.13. At the reported mean squared spread of 0.025, the fitted intercept accounts for about one third of the fitted variance. Most hours clustered near the zero-news relation. A smaller group of unusually volatile observations accounted for much of the intercept. Assigning that intercept to exogenous news is an interpretation of the fit. The data alone cannot distinguish how much wider quotes pay for risk from how much recent transaction prices influence the market's valuation. [B16 pp. 313–317]

At stable trade rate $\lambda_{\rm tr}$, calendar variance rate is $\lambda_{\rm tr}\widetilde\sigma_\infty^2$. Dividing daily volatility by square-root daily count gives a per-trade price scale. For small-tick instruments within an asset class, Lehalle and Laruelle fit spread to an intercept plus this scale times a coefficient. Use consistent currency or relative units. Activity can also shorten inventory holding periods and distribute fixed costs over more executions. [B16 pp. 311–315; L2 pp. 144–145; H14 pp. 312–313]

On a coarse grid, the spread can reach one tick even as risk continues to fall. For a daily volatility in price units, the adjusted fit is an intercept plus $(b_1 \sigma_{\rm day}+b_2\eta_{\rm bounce}\Delta_{\rm tick})/\sqrt{N_{\rm day}}$. Here $N_{\rm day}$ is the average daily number of trades, $\Delta_{\rm tick}$ is the price increment, and $b_1,b_2$ are empirical coefficients. Count successive nonzero transaction-price changes that continue in the same direction and those that alternate. The bounce measure $\eta_{\rm bounce}$ is the number of continuations divided by twice the number of alternations. Equal counts give one half, while repeated crossings of a stable spread produce reversals and a smaller ratio. This adjustment distinguishes variation in *printed* prices from the variation a dealer could experience while carrying stock. [L2 pp. 144–145; B16 pp. 311–313]

From January 2008 to July 2012, BNP Paribas and BP daily primary-market spreads tracked volatility, with BP’s grid especially visible. Wider financial-stock quotes during the August 2011 short-selling ban were attributed partly to impaired dealing. Overnight news and incomplete router connections distort opening comparisons, while close-out incentives tighten some quotes near the close. Comparing the same instrument across venues in middle-session five-minute windows reduces these effects. [L2 pp. 150–154; H14 pp. 312–313; B16 pp. 312–316]

## 9.8 Who posts when everyone can choose

Suppose identical traders can post or take one small quantity, observe every value revision together, update freely and instantly and bear no waiting, news or differentiated commission costs. Crossing pays half-spread and posting receives it. Wide spreads draw competing limit improvements. Narrow spreads draw takers and leave remaining suppliers more pricing power. The marginal trader must be indifferent, which under these symmetric zero-cost assumptions gives zero spread. [H14 pp. 303–306; B16 pp. 298–300]

Give a passive participant a fee $f_M$ and an aggressive participant a fee $f_T$, both per executed share. Suppose maintaining the standing order also costs $c_{\rm manage}$ per share on average. While it stands, a faster counterparty can wait for a favorable move before deciding to execute. Write $O$ for that counterparty’s expected timing gain in the symmetric comparison, in price per share. The respective costs for posting and taking become $-s/2+f_M+c_{\rm manage}+O$ and $s/2+f_T-O$. The trader at the margin of switching roles equates them, giving $s=f_M-f_T+c_{\rm manage}+2O$. The factor of two comes from exercising the same option on one side and granting it on the other. Holding everything else fixed, shifting the fee differential by one cent changes the required quoted width by one cent wherever the price grid permits. A venue can display a tighter spread by shifting a fee toward takers. The fee-inclusive comparison changes by a different amount. [H14 pp. 305–311; H4 pp. 75–77]

A constant per-share crossing expense adds the same total to any schedule completing a given one-sided order. A per-share tax or venue fee behaves identically in the customer’s cash account. Nonlinear urgency costs depend on slicing. The proportional cost alone cannot identify what the maker retained. [G3 pp. 40–44; H14 pp. 305–307]

A five-minute example isolates who bears the option. A seller posts at 20. A buyer insensitive to news takes the offer with probability one half. Independently, the asset can remain at 20, rise by 12 cents, or fall by 12 cents, each with probability one third. A second buyer acts only after a rise if the offer has survived. That buyer earns 12 cents with probability one sixth, worth two cents before the price move. Without the second buyer, the seller’s fallback is a dealer who always bids six cents below current value. The seller then averages 19.97, half the time receiving 20 and otherwise expecting 19.94. The fast buyer replaces one of the fallback sales at 20.06 by a sale at 20. This lowers the seller’s unconditional expected price by one cent. The dealer also loses one cent in expectation, its six-cent concession on the one sale in six that it no longer gets. The fast buyer’s gain is thus borne partly by the exposed order and partly by the supplier displaced from that trade. [H14 pp. 307–309; H4 pp. 75–77]

Costly revisions leave a band of discrepancies too small to update. Volatility and cancellation delay increase the option granted, while competition among takers limits how long each can wait. Indexed quotes can shorten exposure to an observable reference move. Traders differ in urgency and monitoring costs. A small taker can secure visible size now, whereas a large market order can reach prices that change in transit. [H14 pp. 306–311; H1 pp. 5–7; H4 pp. 75–77]

Public sellers already committed to trade can improve the ask to avoid missing it even when the margin cannot finance a dealing business. Dealers may retain an information or monitoring advantage. Exploiting stale public orders can also induce some investors to stop posting, changing the supply with which dealers compete. [H14 pp. 310–311; B16 pp. 298–300]

### Why two instruments support different spreads

Expressing the spread as a fraction of price puts different stocks on comparable terms. Ten cents at one dollar is 10%, while one dollar at a hundred dollars is 1%. Information raises losses conditional on fills, volatility raises timing-option and inventory costs, and noninformational volume dilutes informed flow while shortening waits and spreading fixed costs. Activity can also increase passive fill odds. Counts proxy interest only when the mix of traders is comparable. [H14 pp. 311–314; B16 pp. 301–304; L2 pp. 144–145; L2 pp. 150–153]

Spreads may widen both before earnings, when some know the news early, and after, when interpretation speeds differ. Audited disclosure, public commodity reports and analyst coverage reduce exclusive information, and diversification reduces constituent-specific exposure. Young firms are hard to value yet may draw substantial activity. Volatile commodities attract hedgers. Government issues may lose turnover when investors hold to maturity and trading moves to a newer issue. Comparisons must control for these competing effects. [H14 pp. 312–317; L2 pp. 150–154]

If widening drives uninformed investors away (§9.5), a small firm may lose its public market. A bank inspecting cash flows or private investors with monitoring rights can still finance it. A single well-funded insider can trade slowly. Competing insiders may reveal news with little size and lower total profit. Persistent unfavorable terms reduce outside participation and can raise the issuer’s capital cost. [H14 pp. 315–318; H29 pp. 591–593; B15 pp. 293–295; B16 pp. 301–305; C2 pp. 45–46]

## 9.9 Across the five books

**Overlap.** Harris’s inference from a buyer’s choice is the conditional break-even quote in Cartea and Bouchaud. The Kyle auction analyzed by Cartea, Bouchaud, and Lehalle and Laruelle also prices information. There the insider chooses quantity and moves the clearing price on every share. Conditioning on net shares at clearing and committing to a bid or ask before side is known give different prices. [H14 pp. 299–303; H14 pp. 320–321; B15 pp. 290–294; B16 pp. 299–301; C2 pp. 39–45; LA pp. 260–261]

**Extension.** Guéant’s proportional execution charge can represent spread, tax or fee in customer cash. Only a quoted concession can accrue to the dealer, subject to subsequent valuation and unwind. In Cartea’s risk-sharing model an early seller partly pays the dealers’ round-trip fee through the lower first clearing price as well as its own explicit fee. [G3 pp. 40–44; C2 pp. 31–36; H14 pp. 297–303; H14 pp. 305–307]

**Disagreement and gaps.** In risk sharing, news variance raises the concession for carrying stock. In MRR, revisions proportional to spread generate variance even without exogenous news. The 120-stock spread relationship fits the second mechanism, yet Tesla’s hourly fit has a positive intercept concentrated in volatile hours. European openings and close-outs supply further time-of-day effects. Cross-sectional association alone leaves the dealer’s next-hour cost unresolved. [C2 pp. 31–38; B16 pp. 309–317; L2 pp. 144–145; L2 pp. 150–154; H14 pp. 311–314]

## 9.10 Summary for the market maker

- Estimate the value conditional on selling and on buying, then add the costs of keeping each quote available. Track losses on the rarest fills when choosing how much to display. (§9.1)
- Price the inventory that must actually be carried until the offsetting customer arrives. Keep the customer’s initial endowment distinct from the quantity it transfers. (§9.2)
- Estimate the size and price at which an outside investor would take the position, including its cost of research and the time it may need to exit. (§9.3)
- When clearing an auction, infer value from net demand with allowance for how the informed trader changes its order size in response to the price rule. (§9.4)
- When posting a price before the next order, update the odds on value from the executed side and check whether the new price still attracts uninformed customers. (§9.5)
- Mark each fill against the sign forecast available when the order arrived. Compare one-trade and longer-horizon responses to see how much of the apparent edge survives. (§9.6)
- Compare volatility and spread on a common clock. Match instrument, tick regime and time of day before applying a cross-sectional fit to a trading hour. (§9.7)
- Work out whether the marginal customer would post or cross at the proposed spread, taking its fee, queue risk, and ability to cancel a stale order into account. (§9.8)
