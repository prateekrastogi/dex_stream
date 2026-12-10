# Ch A: Quantitative Appendix

*Printed pp. 247–321 · PDF pp. 274–348*

## A.1 From Entropy to FEI (Fragmentation Efficiency Index)

- **Normalize venue entropy:** For $N>1$ accessible venues with value shares $q_n$ summing to one, entropy is $H=-\sum_nq_n\log q_n$, taking $0\log0=0$. The fragmentation efficiency index $\mathfrak F=H/\log N$ runs from zero at concentration to one at equal shares. With comparable access costs, a low index gives reason to avoid uniform splitting. (pp. 247–249)
- **Fix the universe:** Adding an unused venue leaves entropy unchanged but multiplies the index by $\log N/\log(N+1)$. With three incumbents the score falls by about one fifth despite identical flow. The authors wait for an entrant to reach 1% share before including it in the denominator. (pp. 249–250)

## A.2 Information Seeking and Price Discovery

- **Divide trading surplus:** An investor values an asset $\Gamma$ above its current price. With liquidity premium $s$ ticks, tick size $\Delta$ and maker/taker fees $c_M,c_T$, the maker earns $s\Delta-c_M$, the taker $\Gamma-s\Delta-c_T$, and the venue $\bar c=c_M+c_T$. Changing the fee split changes the returns to searching faster on each side. (pp. 250–252)
- **Two speed races:** Makers compete to post and takers compete to find information. The model waits for both Poisson arrivals, giving trade rate $\mathcal R=\bar\mu\bar\tau/(\bar\mu+\bar\tau)$ for aggregate maker and taker rates $\bar\mu,\bar\tau$. An individual captures its fraction of its side’s opportunities, paying a quadratic cost for speed. (pp. 251–252)
- **Subsidize scarce arrivals:** With $M$ makers and $N$ takers paying quadratic speed-cost coefficients $\beta,\gamma$, the efficient maker fee is $c_M^*=s\Delta-(\Gamma-\bar c)/(1+(M\gamma/(N\beta))^{1/3})$. A scarce maker side can warrant a rebate. If fast makers are plentiful or taker technology expensive, subsidizing takers can instead increase matching. (pp. 252–254)

## A.3 A Simple Model Explaining the Natural Fragmentation of Market Microstructure

- **Learn executable depth:** A router splits order size $V$ in fractions $r_k$ summing to one across $K$ venues with random available quantities $D_k$. Total capture is $\sum_{k=1}^K\min(r_kV,D_k)$. Observed fills let it learn an allocation that increases expected capture and equalizes marginal returns. The described objective is maximization despite the opposite label in (A.5). (pp. 254–256)
- **Routing changes supply:** If adoption is $a$, venue share $p_k$ moves toward routed share $r_k$ according to $dp_k/dt=a(r_k-p_k)$. Available depth fluctuates around a level tied to share. Consequently a router’s allocation changes future liquidity, even as it learns from historical fills. (pp. 256–258)
- **Noise preserves initial weights:** At equilibrium routed fractions equal venue shares. Noisy depths delay learning, allowing initially uniform orders to draw flow away from an incumbent before its depth advantage is recognized. Starting at 95/3/2, one simulation settles near 50/25/25. Accurate initial weights or more reliable depth favor the incumbent. (pp. 258–260)

## A.4 Kyle’s Model For Market Making

- **Trade against inference:** An insider knows Gaussian terminal value $p_\omega$, with prior mean $P^*$ and standard deviation $\sigma_p$. Independent centered noise order $n_\omega$ has standard deviation $\sigma_n$. Facing quote $\widetilde P+\lambda(Q+n_\omega)$ for own size $Q$ and price-impact slope $\lambda$, the insider maximizes expected profit at $Q=(p_\omega-\widetilde P)/(2\lambda)$. (pp. 260–261)
- **Infer fair value:** The dealer observes combined flow without seeing which shares came from the insider. Pricing at conditional expected value and imposing the insider’s best response jointly give $\widetilde P=P^*$ and $\lambda=\sigma_p/(2\sigma_n)$. Greater fundamental uncertainty raises impact per share, while noise trading conceals information and lowers it. (pp. 260–261)

## A.5 A Toy Model of the Flash Crash

- **Flow consumes depth:** Excess market-order rate $r_t=F_t-\bar F$ compares incoming flow $F_t$ with refill rate $\bar F$. It accumulates as $dR_t=r_tdt$. Inverse depth $I_t$ evolves by $dI_t/I_t=\sigma_I dW_t+r_tdt$, with Brownian motion $W$ and volatility $\sigma_I$. The same excess order moves price more when the book has already thinned. (pp. 261–263)
- **Volume recycles pressure:** An initial selling rate $r_0$ generates hedge trades across cash and futures. A participation algorithm reacts to those trades as fresh volume. If fraction $\rho$ recirculates each round, the geometric sum gives $r_t\approx r_0(1-\rho^t)/(1-\rho)$. Sales accelerate while less depth remains to absorb them. (pp. 263–265)
- **Depth as trigger:** Under one-sided flow the model produces an accelerating decline as bid depth collapses. Its additive price dynamics can even yield negative prices. Monitoring loss of depth or requiring liquidity replenishment would intervene directly in this feedback, potentially before a large price move activates a conventional breaker. (pp. 263–266)

## A.6 Harris Model: Underlying Continuous Spread Discretized by Tick

- **Recover latent spread:** The same nominal tick imposes a larger relative spread floor on a cheaper stock. The model turns continuous latent width $\widetilde\Psi$ in ticks into observed width $\Psi=\Phi(\widetilde\Psi)$ by rounding to the nearest integer with a one-tick minimum. All latent widths below 1.5 ticks thus enter a single observed bin. (pp. 266–269)
- **Estimate rounding costs:** Model mean latent width as $\alpha T_j^\beta\sigma_{j,d}^\gamma P_{j,d}/\mathrm{tick}_{j,d}$ for stock $j$, day $d$, turnover $T_j$, volatility $\sigma_{j,d}$, mean price $P_{j,d}$ and tick size $\mathrm{tick}_{j,d}$. Fit coefficients $\alpha,\beta,\gamma$ and density shape by maximizing the likelihood of observed bin counts. Compare predicted discrete and latent means to measure the tick penalty. (pp. 268–271)
- **Re-bin after a cut:** A gamma density fitted to 60 liquid FTSE stocks gives lower latent spreads at higher turnover and higher spreads at higher volatility. To simulate a tick reduced by factor $\delta$, redistribute the fitted probability over finer bins, weighting bin $k$ by $k/\delta$ old ticks. Stocks clustered at one old tick benefit most. (pp. 270–273)

## A.7 Optimal Trade Scheduling

- **Two execution clocks:** Split a parent order into time intervals, ordinarily about ten minutes but ranging from one to thirty across instruments. The schedule sets permissible trading rates in each interval. A faster layer chooses how to fill them as local liquidity and price opportunities arrive. (pp. 273–274)
- **Model trading cost:** Allocate quantities $v_n$ totaling $v^*$ across $N$ slices. Fair price $S_n$ takes independent centered Gaussian increments of standard deviation $\sigma_n$. Buying quantity $v$ in slice $n$ costs $\widetilde S_n(v)=S_n+\kappa\sigma_n(v/V_n)^\gamma$ per share, with expected volume $V_n$, scale $\kappa$ and impact power $\gamma$. (pp. 274–276)
- **Equalize marginal impact:** Minimizing expected execution cost allocates $v_n^{\rm exp}=v^*(V_n/\sigma_n^{1/\gamma})/\sum_{\ell=1}^N(V_\ell/\sigma_\ell^{1/\gamma})$. High volume absorbs larger trades while volatility increases their impact cost. Constant volume and volatility give the familiar equal-slice schedule $v_n=v^*/N$. (pp. 276–277)
- **Price inventory exposure:** Remaining shares $x_n$ determine the variance of execution cost $W$, $\operatorname{Var}(W)=\sum_n\sigma_n^2x_n^2$. Buying immediately minimizes this risk but pays impact. Minimize $\mathbb E[W]+\lambda\operatorname{Var}(W)$ with risk aversion $\lambda$. For linear impact, the first-order conditions form a second-order inventory recurrence. Choose the first trade to reach zero remaining inventory at the deadline. (pp. 277–280)
- **Anticipate outside flow:** A seller trades at rate $\nu_t$, so inventory $Q_t$ satisfies $dQ_t=-\nu_tdt$. Outside signed flow $\mu_t$ and own sales drive midprice $dS_t=b(\mu_t-\nu_t)dt+\sigma dW_t$, with permanent slope $b$, Brownian motion $W$ and volatility $\sigma$. The seller receives $S_t-\psi/2-\kappa\nu_t$ per share after spread $\psi$ and temporary impact. (pp. 281–282)
- **Feedback trading rate:** Maximize expected cash plus marked remaining shares, penalizing squared inventory during execution and at expiry. Remove cash and marked inventory from value to obtain residual $h(t,\mu,q)$ at time $t$, outside flow $\mu$ and inventory $q$. Then $\nu^*=-(bq+\partial_q h)/(2\kappa)$. A quadratic inventory solution separates liquidation urgency from the forecast of future signed flow. (pp. 282–284)

## A.8 Estimation of Proportion and its Confidence Intervals

- **Estimate a proportion:** For $n$ independent binary outcomes $X_k$ with common probability $p$, $\hat p=\sum_kX_k/n$ has variance $p(1-p)/n$. An approximate 95% interval is $\hat p\pm1.96\sqrt{\hat p(1-\hat p)/n}$. It requires enough expected successes and failures, conventionally both above five. Observing none makes the plug-in interval collapse. (pp. 284–286)
- **Account for overlap:** Stock $k$ contributes its venue-$i$ share $\hat p_k^i$ at weight $w_k$ to the index share $\hat p^i=\sum_kw_k\hat p_k^i$. With independent stock estimates, $\operatorname{Var}(\hat p_k^i-\hat p^i)=\operatorname{Var}(\hat p^i)+(1-2w_k)\operatorname{Var}(\hat p_k^i)$. Comparing a stock with its own index requires that covariance adjustment. (pp. 286–288)

## A.9 Gini Coefficient and Kolmogorov–Smirnov Test

- **Measure turnover concentration:** Sort stocks by increasing turnover and plot cumulative turnover share against cumulative fraction of stocks. If $B$ is the area beneath this Lorenz curve, the Gini coefficient $G=1-2B$ is zero at equal shares and increases toward one as more turnover concentrates in fewer names. (pp. 288–289)
- **Test entire distributions:** For empirical cumulative distribution $F_n$ from $n$ observations and specified continuous distribution $F$, the Kolmogorov–Smirnov distance is $D_n=\sup_x|F_n(x)-F(x)|$. Compare $\sqrt nD_n$ with the critical value. For independent samples of sizes $n,m$, compare their empirical distributions and scale by $\sqrt{nm/(n+m)}$. (pp. 289–291)
- **Compare venue coverage:** For SBF 120 stocks, Chi-X’s Gini fell from 0.82 in 2008 to 0.66 in 2012. Euronext Paris measured 0.64 in both years. Two-sample tests rejected equal turnover distributions at 5% in 2008 and 2009, while the 2012 comparison gave a $p$-value of 0.7816. (pp. 291–292)

## A.10 Simple Linear Regression Model

- **Fit the line:** Regress response $y_i$ on predictor $x_i$ as $y_i=a_0+a_1x_i+\epsilon_i$, with exogenous, uncorrelated, centered errors of constant variance. Least squares gives $\hat a_1=\sum_i(x_i-\bar x)(y_i-\bar y)/\sum_i(x_i-\bar x)^2$ and $\hat a_0=\bar y-\hat a_1\bar x$, with bars denoting sample means. (pp. 292–294)
- **Quantify uncertainty:** With Gaussian errors, a coefficient estimate minus its true value, divided by its estimated standard error, has a Student $t$ distribution on $n-2$ degrees of freedom. For the single-predictor model with intercept, the explained fraction is $R^2=1-\mathrm{RV}/\mathrm{TV}=r^2$, using residual and total sums of squares and sample correlation $r$. (pp. 294–295)
- **Choose the scale:** For Rio Tinto’s 15-minute observations, the fit $\hat\psi=2.4894+0.0485\sigma$ explains 24.04% of variation in spread $\psi$ using volatility $\sigma$. Logging both skewed variables implies multiplicative errors. A Gaussian log residual with variance $\sigma_\epsilon^2$ requires multiplying the exponentiated fit by $e^{\sigma_\epsilon^2/2}$ to predict the original-scale mean. (pp. 295–298)

## A.11 Time Series and Seasonalities

- **Estimate the trend:** For observations $X_t$, trend $C_t$, seasonal factor $S_t$ and irregular component $\varepsilon_t$, use $X_t=C_t+S_t+\varepsilon_t$ or $X_t=C_tS_t+\varepsilon_t$. A centered average spanning one full cycle smooths periodic effects while retaining a linear trend. Even-length windows assign half weight to each endpoint. (pp. 298–300)
- **Recover seasonal factors:** For each position in the cycle, average the observations’ deviations from their local trend in the additive model and center the resulting factors to mean zero. For the multiplicative model, average observation-to-trend ratios and normalize to mean one. This separates repeatable time-of-day effects from changes in overall activity. (pp. 300–302)
- **Calendar-specific volume:** Model volume in slot $n$ on day $d$ as an ordinary slot profile $f(n)$ plus an event effect $g(d,n)$, multiplied by monthly, yearly and random activity factors. Total SA’s Friday noon bump coincides with derivative expiry. Predicting an ordinary Friday from an unconditional average imports some of that exceptional volume. (pp. 302–304)

## A.12 Clusters of Liquidity

- **Event-time intensity:** Ordered transaction times define a count and interarrival durations. Conditional intensity measures the instantaneous arrival rate given observed history. Constant intensity gives independent exponential waiting times. Measuring elapsed time by accumulated conditional intensity instead of clock time turns a correctly specified process into a unit-rate Poisson process under the time-change conditions. (pp. 304–308)
- **Self-exciting flow:** With past trade times $\tau_i$, constant background rate $\lambda_0$, jump $\alpha$ and decay $\beta$, Hawkes intensity is $\lambda(t)=\lambda_0+\sum_{\tau_i<t}\alpha e^{-\beta(t-\tau_i)}$. Each trade raises the near-term chance of another. Stationarity requires $\alpha/\beta<1$, yielding mean intensity $\lambda_0/(1-\alpha/\beta)$. A sum of decays can represent multiple horizons. (pp. 308–311)
- **Recover transient impact:** In trade time, each signed trade contributes through a decaying price-impact kernel plus independent fair-price noise. Correlating price changes with past trade signs produces linear equations linking kernel changes to observed sign correlations. Estimating them jointly separates direct impact from subsequent same-side orders. Smooth power or exponential fits stabilize estimates across lags. (pp. 311–313)
- **Test across participants:** Order splitting and herding make signs persistent. Fit a kernel on one period and test whether it predicts responses under another period’s sign correlations. To distinguish changing trader composition from changed impact, model buy and sell intensities by participant class, allowing past trades from each class to excite others in physical time. (pp. 313–316)

## A.13 Signature Plot and Epps Effect

- **Variance signature plot:** At grid spacing $\Delta$, realized variance $\widehat V_R(\Delta)=\sum_j r_\Delta(j)^2$ sums squared log returns. For a continuous efficient price it approaches integrated variance as sampling gets finer. In observed quotes or trades, differencing microstructure noise contributes at every step and can drive the estimate sharply upward instead. (pp. 316–318)
- **Asynchronous covariance:** For two assets, realized covariance sums products $r_\Delta^1(j)r_\Delta^2(j)$ of returns over matching intervals. At short horizons their trades rarely coincide, so common moves can land in different bins. Asynchrony, lead–lag and tick effects can make measured correlation decline as sampling intervals shrink. (pp. 318–319)

## A.14 Averaging Effect

- **Mean versus path:** Averaging intraday volatility across days suppresses the spikes and quiet intervals facing a trader on any single day. The Adidas path on May 25, 2012 differs sharply from its three-month mean. A mean curve describes expected conditions at each time while leaving substantial uncertainty about the realized sequence. (pp. 318–320)
- **Aggregation changes regression:** A basket’s spread is a weighted sum in the example, but its volatility also depends on constituent covariances. Regressing DAX spread on index volatility therefore gives a slope of 2.6641 versus 2.4734 for the weighted mean of single-stock slopes. Match the calibration unit to the instrument being traded. (pp. 319–321)
