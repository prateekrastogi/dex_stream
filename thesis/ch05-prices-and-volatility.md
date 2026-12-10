# Chapter 5: Prices and volatility

*Sources: H20, B2, B9, B20, C3, C4, L2, LA*

A dealer buys at its bid and sees the next trade at the ask. Marked to the last transaction, its inventory has appreciated although the price available to sell may be unchanged. An alternating trade sign, a change in executable quotes and a quiet stock catching up with its hedge create different exposures. Estimating the risk in §1.2 requires a price series, a clock and an unwind horizon. [H20 pp. 410–416; B2 pp. 24–28; C3 pp. 52–54; LA pp. 316–319]

## 5.1 What changed between the two prices?

After an unexpected frost, orange futures can reprice before anyone trades if every participant knows that supply has fallen. If only a few learn first, they can buy stale offers and reveal the news through their orders. Either a jump on little volume or heavy buying can accompany the same fundamental surprise. The innovation is the difference from what prices already anticipated. [H20 pp. 410–411; B2 pp. 33–34]

A shortage moves commodity value more when stocks are low, storage is expensive, replenishment slow and substitutes scarce. For equities, uncertainty about future products alters expected growth, while debt concentrates asset-value changes on the residual equity. A zero-coupon bond can predictably rise toward face value at an unchanged yield. An unexpected yield change contributes a separate source of volatility. [H20 pp. 411–413]

Alternating sides can reverse transaction prices without moving either quote. A sale that consumes depth or leaves a dealer long can instead depress both quotes until buyers arrive. A reversal can even be fundamental when different dates represent different goods: a shortage of perishable fish today can disappear with tomorrow’s catch. Following the same futures delivery avoids changing the claim being measured. [H20 pp. 413–416]

In Roll’s model trade $n$ occurs at $P_n=V_n+s\varepsilon_n/2$, with underlying value $V_n$, fixed full spread $s$ and independent, equally likely initiating sides $\varepsilon_n=\pm1$. Independent news $u_n=V_n-V_{n-1}$ has mean zero and variance $\sigma_V^2$ and is independent of signs. Thus $\Delta P_n=u_n+(s/2)(\varepsilon_n-\varepsilon_{n-1})$. Two independent unit-variance signs contribute $s^2/2$ to variance, giving $\operatorname{Var}(\Delta P_n)=\sigma_V^2+s^2/2$. [H20 pp. 414–416]

Adjacent changes share only the middle sign, with coefficients of opposite sign, so $\operatorname{Cov}(\Delta P_n,\Delta P_{n-1})=-s^2/4$. Twice the square root of a negative sample covariance’s magnitude estimates the full spread (§20.1). A positive sample covariance is incompatible with any real-valued spread in this model. More distant changes share no sign. A gradually unwound inventory concession violates this one-trade assumption and can escape the estimate. [H20 pp. 413–416]

## 5.2 Diffusion and the sampling interval

On a regular grid let $m_t$ be the midpoint and $r_t=(m_{t+1}-m_t)/\bar p$ its change divided by fixed price scale $\bar p$. For uncorrelated centered increments of constant variance $\sigma_r^2$, the mean squared change over $h$ steps is $\mathcal V(h)=h\bar p^2\sigma_r^2$. Ten times the holding period increases root-mean-square risk by $\sqrt{10}$. This uses second moments alone. A Gaussian random walk adds distributional assumptions. [B2 pp. 22–25; C3 pp. 52–54]

With stationary return correlation $C_r(u)=\operatorname{Cov}(r_t,r_{t+u})/\sigma_r^2$, squaring the sum produces two cross-products for each of the $h-u$ pairs separated by lag $u$. Dividing by horizon and price scale gives

$$
\frac{\mathcal V(h)}{h\bar p^2}
=\sigma_r^2\left[1+2\sum_{u=1}^{h-1}\left(1-\frac{u}{h}\right)C_r(u)\right].
$$

Plotting the square root of this normalized variance per step against the horizon gives a volatility signature. Positive correlations reinforce moves, negative ones offset them. For $C_r(u)=\rho^u$, $|\rho|<1$, summing the geometric series gives long-horizon variance rate $\sigma_r^2(1+\rho)/(1-\rho)$. Unlike prints affected by bounce, the S&P 500 E-mini midpoint’s volatility per square root of time fell only about 20% from one second to about twenty trading days. [H20 pp. 413–416; B2 pp. 24–28; LA pp. 316–318]

A second signature fixes the window $[0,T]$ and changes observation spacing $\Delta$. Realized variance sums squared interval log returns $r_{\Delta,j}^2$. For a diffusion with continuous paths and noiseless observations, refining the grid makes this sum converge in probability to integrated log-price variance $\int_0^T\sigma_t^2dt$. Jumps contribute separately when present. With noisy observed prices each return also includes a difference of endpoint errors. [LA pp. 316–318; L2 pp. 146–147; B2 pp. 26–28; H20 pp. 413–415]

Independent centered log-price errors of variance $v_e$, independent of true returns, add $2v_e$ per interval and $2v_eT/\Delta$ over the window. Thus finer sampling can make the estimate worse. Persistent errors change the short-lag shape, but endpoint error of bounded variance makes a vanishing contribution *per unit time* at long horizons. Rio Tinto’s January 1–June 19, 2012 realized variance rose sharply at the finest spacings. Comparing it with the E-mini example requires matching the price proxy and distinguishing full-window variance from volatility per square root of time. [LA pp. 316–318; B2 pp. 26–28]

## 5.3 Heavy tails, clustered volatility and the price-change clock

Minute-to-hour return densities can decay as $|r|^{-(1+\mu)}$, often with tail parameter $\mu$ near three. At equal variance a Student law with $\mu=3$ gives probability about $4\times10^{-4}$ of an absolute move above ten standard deviations, against about $10^{-23}$ for a Gaussian. Moves beyond four standard deviations supply about 30% of variance in the Student example. Normalized daily 2011–2013 US equity, credit-default-swap spread and option-implied-volatility changes also had heavy tails. Compare $\mu+1$ with a fitted *density* exponent (§5.5). [B2 pp. 28–30; B2 pp. 32–33; C3 pp. 52–54]

Write $r_t=\sigma_t\xi_t$ with positive local scale $\sigma_t$ and centered unit-variance shock $\xi_t$. If the next shock’s conditional mean is zero, scale can be predictable while sign remains unpredictable. Absolute returns cluster. In Bouchaud’s fit the mean squared difference of log volatilities grows roughly with log lag before leveling off over years. Aggregation mixes persistent quiet and volatile regimes, slowing convergence to Gaussian returns. Past equity declines can also raise future scale, the leverage effect. [B2 pp. 30–32; B9 pp. 179–181]

Let $N_t^m$ count midpoint changes and $\lambda_m(t)$ be their conditional intensity per unit of calendar time. Fixed-magnitude jumps $\vartheta$ with independent fair signs have variance $\vartheta^2$ per event. The chance of a jump over $dt$ is approximately $\lambda_m(t)dt$, so the variance rate is $\vartheta^2\lambda_m(t)$. E-mini half-hour change counts show a daily cycle and daily counts remained correlated at roughly a hundred days. A submission or fill need not change the midpoint. [B2 pp. 31–33; B9 pp. 179–181; C3 pp. 53–55]

A linear Hawkes clock lets each event raise the rate of later ones (§7.2). Slow decay produces persistent activity, yet the stationary linear model gives too few extreme bursts to explain the return tails. Multiple-tick moves help in sparse books but leave large-tick stocks with heavy five-minute returns unexplained. Event times alone also treat successive reversals like a string of moves in one direction. [B9 pp. 179–181; B2 pp. 32–33; C3 pp. 53–55]

A quadratic feedback model distinguishes the two paths. With baseline intensity $\lambda_0$, count kernel $\Phi$ and signed-return kernel $\Psi$, the next-event rate is

$$
\lambda_m(t)=\lambda_0+\int_0^{t-}\Phi(t-u)\,dN^m_u+
\left[\int_0^{t-}\Psi(t-u)\,dm_u\right]^2 .
$$

Each past jump contributes by age to the count term irrespective of sign. Alternating price increments partly cancel in the signed sum, while a run in either direction accumulates before squaring. In the stationary parameter range, even small feedback with exponential kernels can generate power-law intensity tails. The path can predict how much risk accrues before a hedge while leaving the next direction uncertain. A fit alone cannot distinguish feedback from a common driver. [B9 pp. 179–181; B9 pp. 183–184; B2 pp. 30–33]

## 5.4 What averaging across times and assets conceals

A quiet open can exceed an ordinary lunchtime’s volume. Compare each slot with its own history before interpreting today’s activity as a change in liquidity. Removing a seasonal profile leaves day-specific and irregular movements that still affect a live position. [LA pp. 298–302; B2 pp. 31–33; C4 pp. 67–69]

For a regular cycle, model the slot effect as additive or proportional to a local trend. Estimate trend with a centered full-cycle average. With an even cycle use half weight on each endpoint and full weights inside. The two halves represent one phase, and symmetry preserves a linear trend. For proportional seasonality the factors must average one and the trend vary slowly within the window. A centered estimate at the live endpoint would use future observations. [LA pp. 298–301]

For each slot average deviations from estimated trend in the additive case, then subtract the mean slot effect to fix their sum at zero. For a proportional model divide by positive trend, average the ratios and normalize to mean one. Without normalization the trend and seasonal levels are interchangeable. Medians reduce the influence of exceptional days, and scheduled expiries can have their own slot effects (§15.7). [LA pp. 300–302]

Mean Adidas volatility fell sharply from the open over April 27–July 27, 2012. On May 25 an afternoon spike exceeded that mean opening peak, interspersed with quiet intervals. AAPL had an unusual midday volume peak on July 30, 2013 in addition to the customary opening and closing activity. Averaging a slot over days smooths bursts occurring at different times. Inventory is exposed to one realized path. [LA pp. 318–320; C4 p. 69; B2 pp. 30–33]

### How much of today’s share volume was knowable at the open?

For shares traded on day $d$, $Q_d$, the response $\log(1+Q_d)$ includes zero-volume days. In four US stocks in 2013 yesterday’s log volume was positively significant in each fit. Controls included stock and SPY returns, the percentage change in VIX and Nasdaq signed flow. SPY tracks the S&P 500; VIX measures its expected short-term volatility. This is persistence in shares traded, distinct from persistence in midpoint-event counts. [C4 pp. 67–69; C3 p. 50; B2 pp. 32–33]

High minus low retained excursions that a round trip to the opening price erased. The daily range explained additional volume in all four stocks; squared open-to-close return added little once it was included. For Apple, adding these measures and squared SPY and VIX changes raised adjusted explained variation from 0.38 to 0.65. The lagged-volume coefficient fell from 0.67 to 0.38 but remained significant. Yesterday’s volume was available at the open. Today’s final range and flow became known only at the close. [C4 pp. 67–69]

### Measuring co-movement for a hedge

Realized covariance sums products of aligned log returns $r^{(1)}_jr^{(2)}_j$. Normalize by the square root of the two realized variances’ product for correlation. Suppose one common increase appears in stock 1 in one interval and in stock 2 in the next. Carrying the last trade forward gives a zero on one leg in each interval, hence two zero products. A longer interval containing both prints gives a positive product. [LA pp. 316–319]

This decline in measured correlation at finer resolution is the Epps effect. For Total and France Telecom on Euronext Paris during July 23–27, 2012, correlation rose steeply from the shortest intervals and varied less at longer ones. Asynchrony, genuine lead–lag and discrete prices can all contribute. A hedge needs a covariance at the horizon over which both legs can execute. [LA pp. 318–319]

## 5.5 What today’s order flow and the last quote change reveal

A Nasdaq execution against a resting sell order is an aggressive buy. Subtract aggressive sale volume from aggressive buy volume to measure signed flow on the venue. The four-stock 2013 sample ranged from 14 Nasdaq trades per day for ISNS to 24,582 for AAPL. These observations support very different precision in estimating the direction of demand. [C3 pp. 47–50]

A robust regression of 2013 daily open-to-close returns controlled for lagged return, current SPY and VIX changes, all-market log share volume and Nasdaq signed flow. More net buying accompanied higher returns for FARO, MENT and AAPL, significant at 5% in both specifications. The fit explained little for ISNS. Only AAPL showed significant own-return persistence, with coefficient −0.12. A simultaneous relation with the day’s completed flow is tradable only with a forecast of that flow. [C3 pp. 49–52]

For best bid and ask $b_t,a_t$ with sizes $V_t^b,V_t^a$, weight each quote by depth on the opposite side. With midpoint $m_t=(a_t+b_t)/2$ and spread $s_t=a_t-b_t$, the resulting depth-weighted midpoint is [C3 pp. 52–53]

$$
m_t^w=\frac{V_t^b a_t+V_t^a b_t}{V_t^b+V_t^a}
=m_t+\frac{s_t}{2}\frac{V_t^b-V_t^a}{V_t^b+V_t^a}.
$$

Substitute $a_t=m_t+s_t/2$ and $b_t=m_t-s_t/2$ to obtain the second equality. Equal queues give the midpoint, while a dominant bid queue pulls the measure toward the ask. A cancellation can change this estimate without either quote moving. Such a mark alone cannot fund an inventory sale. [C3 pp. 52–54; B2 pp. 26–27]

On July 30, 2013, one-third of AAPL’s one-second depth-weighted midpoint returns were zero. Lag-one correlation was significantly negative. Outside the upper and lower 5% cutoffs, each 1.94 basis points from zero, fitted density exponents were 3.35 on the right and 3.38 on the left. The event-clock evidence in §7.1 explains how several changes can cancel within a single sampling second. [C3 pp. 52–55; C3 pp. 58–59]

Following each AAPL quote until its next change, an ask rise reversed 57.0% of the time and a fall reversed 61.8%. Bid rises and falls reversed 63.5% and 55.3%. Spread-narrowing moves reversed more frequently on each side. Farther ahead the distinction weakened: the following two ask moves alternated 59.5% after an uptick and 59.1% after a downtick, near their unconditional 59.3%. [C3 pp. 58–60]

The last sign alone lost useful history. After two ask increases another increase followed 54.4% of the time; after a decrease then an increase it followed 34.4%. A first-order chain on the four last-sign pairs can represent this, carrying the newer sign forward when it shifts the pair. A maker still needs the joint outcome of its own fill and the next price (§7.7). [C3 pp. 58–60; C3 pp. 48–49]

## 5.6 What unpredictability says about information

Two mechanisms can give nearly flat variance per unit time. New valuations may arrive unpredictably and enter price rapidly, or competing liquidity suppliers may offset the predictable component of persistent orders. The first associates price *levels* with fundamentals. The second constrains the predictability of *changes*. [H20 pp. 410–411; B2 pp. 34–36; B20 pp. 369–371]

Bouchaud’s Apple illustration has roughly six transactions and one hundred book events per second, against company news on the scale of hours or days. One announcement can generate many trades and private news can precede publication. Yet frequent jumps without identifiable news, heavy turnover and trends over weeks to months still need explaining. In Kyle’s continuous-time model, the dealer sees the insider’s orders mixed with uninformed trades. When fundamental value becomes public at the model’s deadline, price converges to it and the uninformed trades have no lasting effect. [B2 pp. 33–35; B20 pp. 366–369; B20 p. 371]

An equity index has no comparable redemption date. Suppose fundamental pull becomes detectable only after a displacement of half the asset’s value. At 20% annual volatility the diffusive time scale is $(0.50/0.20)^2$, about six years. This thought experiment shows why even a flat signature over seconds or days gives a weak test of a long-lived valuation error. [B2 pp. 34–36; B20 pp. 369–371]

Impact can provoke new orders and amplify even an external shock. Bouchaud favors this explanation at short and intermediate horizons because impact is sizable and can decay slowly. Harris also explains how private fundamental news reaches prices through successive trades. Both can fit the same signed flow while implying different consequences for a change in market rules. [H20 pp. 411–414; B2 pp. 33–36; B20 pp. 368–371; B20 pp. 375–376]

## 5.7 Across the five books

**Overlap.** Harris’s transaction-price bounce and Lehalle and Laruelle’s sampling error both put observed short-horizon variance above underlying risk. Bouchaud’s midpoint signature avoids direct trade-side bounce, while Cartea’s depth-weighted price can move on a size revision alone. A desk comparing volatility estimates must establish which of these prices was sampled. [H20 pp. 414–416; B2 pp. 24–28; C3 pp. 52–54; LA pp. 316–318]

**Extension.** Bouchaud measures persistence in the frequency of price moves even when their signs are difficult to predict. Cartea distinguishes lagged-volume information from same-day explanatory power. Lehalle and Laruelle show how a common observation clock can conceal shared risk when a busy stock has a fresher price than its hedge. [B2 pp. 29–33; B9 pp. 179–181; C3 pp. 50–54; C4 pp. 67–69; LA pp. 298–302; LA pp. 316–320]

**Disagreement and gaps.** Roll’s simplest decomposition identifies a one-trade reversal from independent signs around an independently moving value. Bouchaud’s persistent order pressure can affect the maker’s entire holding horizon. Private valuation news and sustained trading demand can both move prices without a public announcement. Their different horizons and valuation assumptions prevent a stable empirical variance rate from deciding between them. [H20 pp. 411–416; B2 pp. 33–36; B20 pp. 366–371; B20 pp. 375–376; C3 pp. 50–54]

## 5.8 Summary for the market maker

- Compare changes in prices for the same claim and delivery date before treating a reversal as evidence of a liquidity concession. (§5.1)
- Estimate the risk of carrying inventory from a price series and sampling interval appropriate to its unwind. Inspect how the result varies with the interval. (§5.2)
- Allow for clusters of fast moves and for individual large jumps when sizing a position that could survive several news or trading events. (§5.3)
- Compare current activity with its usual level at this time of day. For a hedge, check how often both stocks supply fresh prices over the chosen interval. (§5.4)
- Record whether a proposed signal was observable when the desk sent its order, and distinguish a change in executable price from a change in queue size. (§5.5)
- Test a prediction of the next price separately from a valuation claim. A dealer can lose to someone who anticipates the next wave of trades. (§5.6)
