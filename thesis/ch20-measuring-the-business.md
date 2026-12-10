# Chapter 20: Measuring the business

*Sources: H3, H7, H20–H23, H25, B1, B12, B21, BA, C4, C6, G4, G7A, G11 (via GLF), L0, L1, L2, L3, LA*

A dealer can buy at the bid and lose on the customer’s order. The fill identifies one concession. Evaluating the instruction also needs the intended position, information available at decision time and the cost of shares left untraded. Dealer accounts (§10.1), execution benchmarks (§15.2) and evidence of investment skill answer different questions. [H21 pp. 420–426; H21 pp. 434–439; C6 pp. 132–136; G4 pp. 65–67]

## 20.1 Which losses belong to the order, including the shares it missed?

At decision midpoint $m_0$ the client wants $Q$ shares, with decision side $e=+1$ for a buy, $-1$ for a sale. Child $j$ fills $z_j$ at $P_j$, leaving $U=Q-\sum_j z_j$ at evaluation time $T$. Mark actual and fully executed paper portfolios at $m_T$. Completed shares contribute the execution concession, missing shares the gain forgone relative to immediate completion, and explicit charges $C_{\rm fee}$ add cash cost. Implementation shortfall is [H21 pp. 421–422; H21 pp. 425–426; H21 pp. 434–436]

$$
 C_{\rm IS}=e\sum_j z_j(P_j-m_0)
         +eU(m_T-m_0)+C_{\rm fee}. \tag{20.1}
$$

For a completed sale ($U=0$), the price component equals initial marked value less gross sale proceeds. Adding explicit fees gives the difference between that mark and net cash (§15.3). Replacing decision with broker-arrival midpoint drops intervening delay. Close or VWAP instructions change the promised price; a perfect execution on that mandate can still implement a losing investment. [C6 pp. 132–136; G4 pp. 65–67; H21 pp. 424–427; H21 p. 437]

Buy 4,000 when midpoint is \$30.05. Two equal fills at \$30.10 and \$30.20 each pay five cents over the then midpoint, for \$200 locally. Against the decision they cost \$100 and \$300, or \$400. If these are the only trades, the \$30.15 average exactly matches VWAP. At a \$30.20 close the shares show a \$200 gain; selling equal lots at \$30.10 and \$30.00 gives a \$400 round-trip loss. Counterparties’ implicit costs cancel only against a common benchmark. Fees, taxes and operating costs remain. [H21 pp. 421–425; H21 pp. 428–429]

For an individual trade, multiply twice the difference between its price and the pretrade midpoint by the aggressor’s sign to obtain the full effective spread. Keeping that sign and substituting the midpoint at a specified later horizon gives the full realized spread. A resting buy order can fill against a seller, so its client has decision side $e=+1$ while its aggressor has sign $-1$. A child can improve on the quote while the next midpoint rises. For near-constant execution on a square-root path the average impact contribution is two thirds of peak displacement (§8.2). Add spread, delay and fees separately. [H21 pp. 424–426; B12 p. 241; B21 pp. 402–403]

Without quotes, Roll’s independent balanced signs, constant spread and unrelated random-walk news imply twice the square root of negative adjacent price-change covariance (§5.1). Zero gives zero spread; positive covariance cannot give a real-valued estimate. One-lag estimation misses longer inventory reversals and cannot value unfilled shares. [H20 pp. 415–416; H21 pp. 432–434]

Of a 100,000-share sale, 70,000 unfilled from \$1 to \$0.82 cost \$12,600 against the paper sale; recovery to \$1 a week later removes that loss. Claiming a purchase at the bottom needs a separate decision. Four million shares in an 80,000-share daily market represent 50 days’ volume: immediate midpoint execution is an accounting convention. Conversely a replay granting new fills against an unchanged subsequent tape ignores the response to a sufficiently large order. [H21 pp. 434–437; B21 pp. 402–403]

Timestamp decision, desk arrival, broker release and fills. The desk controls delay between releases but may inherit impact from its preceding child. Harris reports 12 bp commission, 20 impact, 53 timing and 16 missed opportunity (30 trading days from decision). A midpoint score computed only on fills can reward a desk for posting limits that leave much of the instruction unfilled; the open penalizes momentum buyers and the close can reward correct selection. Averaging leaves systematic bias. Compare marginal execution cost with missed opportunity (§15.1); exchange the signal’s life and price limit for a feasible size/cost forecast. Joint rewards align cooperation when separate contributions cannot be identified. [H21 pp. 427–433; H21 pp. 436–440]

## 20.2 Which observed costs can the desk predict before trading?

A visible bid ladder bounds immediate sale proceeds from below only while the quotes survive. Hidden buyers can improve the price. For SMH on 1 October 2013, Cartea walked one-second books for a minute around 11 a.m.; size increased concession, the slope varied within the minute, and fitted slopes were higher near the open. Forecast by size, price placement, spread, depth, time, volume and volatility. A sweep prices current depth, not the replenishment following a sequence of children. [H21 pp. 438–439; C6 pp. 133–135; G7A pp. 138–139; B21 p. 402]

With trade records, the Glosten–Harris regression attempts to distinguish the part of price movement carried into future trades from the temporary concession at a fill. Use trade index $i$, price $P_i$, aggressor sign $\varepsilon_i$, positive quantity $z_i$ and signed shares $y_i=\varepsilon_i z_i$. Write $V_i$ for model value. Suppose it increases by $\lambda_y y_i+\xi_i$ on the trade, where $\xi_i$ is news unrelated to the signed-flow regressors. The transient concession in the observed print is $a_s\varepsilon_i+b_s y_i$, comprising fixed and per-share effects. Taking the difference from the previous print yields [H21 pp. 433–435]

$$
 \Delta P_i=\lambda_y y_i+a_s\Delta\varepsilon_i+
                         b_s\Delta y_i+\xi_i.\tag{20.2}
$$

Consecutive identical buys keep increasing model value but leave the temporary concession unchanged. Reversing side unwinds the old concession and adds a new one. Identifying permanent *level* and temporary *difference* effects requires correctly signed trades and news unrelated to the regressors; least-squares residual orthogonality alone cannot establish independence. Use synchronized quotes to classify buys near ask and sales near bid; for midpoint trades the last nonzero price-change direction is a proxy. Neither identifies the parent. [H21 pp. 422–423; H21 pp. 434–435; G7A pp. 138–139]

For constant sale participation $r=Q/(V^{\rm mkt}T)$ over $T$ in constant outside volume rate $V^{\rm mkt}$, symmetric cost $L$ per market volume gives temporary cost $L(r)/r$ per share. Under linear permanent impact and constant speed, average execution midpoint falls by half the terminal displacement. Actual proceeds per share minus the mean of start and end midpoints therefore estimates *negative* temporary cost, with price noise. Front-loading changes the average exposure. The Citigroup study had about 700,000 identified parents, so its fitted curve includes that desk’s execution tactics. [G7A pp. 141–144; B12 pp. 238–239]

Stronger signals can increase size and urgency; multiple clients can trade the same news. Abandoning a buy after price rises selects favorable paths among completions. Allow for earlier children’s longer decay, impact inherited from earlier parents, abandoned instructions and market-wide moves. Scale price by spread or volatility and quantity by relevant volume. Anonymous signed imbalance can proxy for parent demand but mixes decisions. [B12 pp. 238–239; G7A pp. 138–139; G7A pp. 141–144; H21 pp. 438–440]

## 20.3 What market and order history does a fair comparison require?

Count the decision being evaluated. A 150-share buy matching two orders of 100 and 50 prints a mean of 75. Passing 100 shares through two dealers prints 300, all genuine; reporting an execution in two systems double-counts it (§17.3). For derivatives, also normalize by contract size and underlying deliverable before comparing volumes. [H3 pp. 48–53; H3 pp. 54–57; L1 pp. 66–69; C4 pp. 83–86]

LOBSTER records for 120 liquid Nasdaq stocks in 2015 pair each message with *post*-event depth; use the previous state as the pretrade quote. Sum same-timestamp fills against several resting orders to reconstruct a market order on that venue, check depth changes and require positive continuous spread. Bouchaud drops inconsistent observations and excludes hidden-only fills with unknown aggressor from signed-flow estimates. A midpoint peg can execute on half cents despite penny quotes. Full 09:30–16:00 data determine daily totals and profiles; other estimates omit first and last hours. [BA pp. 422–425; C4 pp. 76–78; L3 pp. 193–196]

Sequence each venue before consolidation. Keep originating quotes, own submissions, amendments, cancellations, private acknowledgments, rejects and partial fills; private responses can precede public updates. Record parent, policy, alternative routes, algorithm indicators, halts and news. Volume tiers and clearing netting can change marginal fees. During Nasdaq’s three-hour halt on 22 August 2013, timestamped cancellations generated extreme and negative apparent spreads. A halt flag prevents mistaking those for executable prices. [L3 pp. 193–197; L1 pp. 66–69; H7 p. 163; C4 pp. 77–78]

Let full width $s_i=a_i-b_i$ prevail for time $d_i$ inside the window, clipping intervals at the endpoints. For $z_n$ shares at $P_n$ use pretrade midpoint $m_n$ and aggressor sign $\varepsilon_n=+1$ for buying, $-1$ for selling. Weight quotes by exposure time and signed full execution costs by filled shares: [C4 pp. 75–79; L2 pp. 146–147]

$$
 \bar s_{\rm time}=\frac{\sum_i d_i s_i}{\sum_i d_i},
 \qquad
 \bar s_{\rm exec}=\frac{2\sum_n z_n\varepsilon_n(P_n-m_n)}{\sum_n z_n}.
 \tag{20.3}
$$

A touch fill pays half the quoted spread against mid; deeper fills cost more, hidden improvement less. A quiet minute has time exposure but no execution observation. In the 2013 Nasdaq data AAPL’s median minute had 13.8-cent time-weighted quoted width; among minutes with trades its median share-weighted full effective width was 8.83 cents. Relative to respective mean midpoints, median quotes were about 2.9 bp for AAPL and 419 for ISNS. Both improvement and taker timing affect the gap; one venue’s fills omit the rest of a sweep. [C4 pp. 75–79; C4 pp. 85–89; L1 pp. 66–69]

For UK Royal Dutch Shell, Lehalle and Laruelle sample spread and depth immediately before trades, aggregate volume in five-minute bins and estimate volatility from open, high, low and close. Range estimates reduce bid–ask bounce; isolating diffusion also requires removing jumps. Fit historical concession as volatility times a scale and a power of participation, checking recent stock/sector orders. For INTC in 2013 Cartea’s daily ratio of five-minute price–signed-flow slope to one-second book-walk slope averaged 2.55. The first estimates association, the second visible concession; neither identifies unaided counterfactual prices (§8.1). [L2 pp. 146–147; L3 pp. 195–197; C4 pp. 79–85; C4 pp. 89–93]

Guéant’s own market-making chapter is unreadable. The replacement paper’s France Telecom replay (15 March 2012) rounded quotes to ticks and held them to fill or timeout (§12.6). It credited a whole ask fill at any historical print at or above the quote. A print cannot prove queue clearance. Spread-independent intensity and risk aversion chosen to keep that day’s inventory within ten average trade sizes are assumptions to test against private fills, exposure times and submission spreads (§13.3). [GLF p. 20; L3 pp. 194–197; C4 pp. 85–86]

## 20.4 How should a customer or dealer judge its execution desk?

Preserve the investor’s instruction before splitting across brokers: size, urgency, benchmark and eligible venues. Jones and Lipson’s institutional records covered 13% of US trading volume and linked children across brokers. Urgent high-participation orders suffered especially after eighths became sixteenths. Later decimalization studies included more patient orders with smaller children and longer completion (§18.4). Per-fill comparisons can conceal the change in parent effort and risk. [L1 pp. 97–100; L0 pp. 17–21; L3 pp. 197–200; H7 pp. 159–161]

For a marketable order check executable national best, available size, speed and improvement. For a resting limit ask when and whether it would have filled elsewhere. One historical procedure credited a buy after traded volume exceeded shares initially ahead at the NYSE bid; actually routing a comparable order tests that approximation (§17.2). A principal buying the client’s stock benefits from paying less. A broker selling alongside the client wants the earlier fill. Purchased order flow earns the dealer a margin, while a visible commission reduction may obscure missed improvement (§10.6). [H25 pp. 515–519; H7 pp. 159–163; L0 pp. 17–19]

Research bought directly raises reported fund expenses; commissions embedded in trade prices reduce investment returns. The research and other services acquired this way are called soft-dollar benefits. US brokers in 1998 offered on average \$1 in soft-dollar services per \$1.70 in commissions. The historical US safe harbor required a good-faith judgment that charges were reasonable for services received. Identify what commissions bought and compare US monthly execution-quality and quarterly routing disclosures with client confirmations. [H7 pp. 153–154; H7 pp. 159–163; H25 pp. 517–519]

Before release, forecast cost, depth and completion. While live, compare crossing the residual now with continuing, using the indicators the algorithm actually sees. Afterward attribute slippage to schedule, unexpected market move, tactics and estimated impact. The latter requires a model even when immediately accessible depth is known. Across periods match urgency, spread, tick, depth, turnover, news and volatility. A centralized desk can pool fixed costs, flag cheaper equivalent exposures and record route alternatives for audit. [L3 pp. 198–203; L3 pp. 244–246; L0 pp. 17–21; H7 pp. 159–163]

## 20.5 How uncertain is a comparison of market shares or distributions?

A venue can publish its exact share of yesterday's tape. A dealer using that number to forecast tomorrow's executions is estimating a probability. Specify the observation first. For $n$ independent eligible trades, let $B_j$ equal one when trade $j$ occurs on the venue and zero otherwise. If every trade has the same venue probability $p$, the count share $\hat p=n^{-1}\sum_j B_j$ is unbiased. Independence makes the variance of the sum equal the sum of the individual variances. The resulting variance and approximate 95% interval are [LA pp. 284–286]

$$
\operatorname{Var}(\hat p)=\frac{p(1-p)}{n},\qquad
\hat p\ \pm\ 1.96\sqrt{\frac{\hat p(1-\hat p)}{n}}.\tag{20.4}
$$

Thirty hits in 100 independent trades yield 30% with standard error 4.58 percentage points, or roughly 21–39%. At 120/400 the same estimate has half the standard error. Over repeated samples drawn under those assumptions, approximately 95% of intervals constructed this way contain the underlying venue probability. The normal approximation calls for $np>5$ and $n(1-p)>5$; zero observed hits do not establish zero probability despite the plug-in zero error. Fills from one routing decision are correlated and need their covariance. [LA pp. 284–286]

Trade-value weights $\omega_j$ give $\sum_j\omega_jB_j$ with variance $p(1-p)\sum_j\omega_j^2$ even for fixed weights and independent equal-probability indicators. One large trade can dominate. For stock $k$ write $\hat m_i^k$ for venue $i$’s value share and $w_k$ for fixed nonnegative basket weights summing to one. The appendix’s 50.01% for SETS uses a particular five-venue FTSE 100 universe; constituent turnover and index composition weight different targets. [LA pp. 285–287]

Suppose a desk asks whether the venue is unusually active in one constituent relative to that basket. The stock is present on both sides of the comparison. Let $\hat m_i=\sum_k w_k\hat m_i^k$, and $v_k=\operatorname{Var}(\hat m_i^k)$ for the chosen venue. Under independent stock estimates, $\operatorname{Var}(\hat m_i)=\sum_k w_k^2v_k$ and $\operatorname{Cov}(\hat m_i^k,\hat m_i)=w_kv_k$. Subtracting twice this covariance gives [LA pp. 286–288]

$$
\operatorname{Var}(\hat m_i^k-\hat m_i)=(1-2w_k)v_k+\sum_j w_j^2v_j.\tag{20.5}
$$

With a single stock of weight one, the estimated difference is identically zero. A computation that treats the two estimates as independent would still attach an error to it. For a real basket, (20.5) gives the adjustment for overlapping membership. If venue outages or routing changes affect several stocks together, the cross-stock covariances also belong in the calculation. [LA pp. 286–288]

Let $F_n(x)$ be the fraction of $n$ independent observations at or below $x$. The one-sample Kolmogorov–Smirnov test scales $\sup_x|F_n(x)-F(x)|$ by $\sqrt n$ against specified continuous $F$. For independent samples of sizes $n,m$ with empirical distributions $F_n,G_m$, scale their maximum distance by $\sqrt{nm/(n+m)}$ for the same asymptotic null law. In SBF 120 coverage of Chi-X and Euronext Paris the unscaled distance fell from 0.6637 (2008) to 0.0833 (2012), $p=0.7816$ in 2012. Similar distributions need not imply equal liquidity in a given name (§10.7); shared constituents also challenge independence. [LA pp. 289–292]

## 20.6 When does a pooled regression answer the wrong trading question?

Suppose the dealer wants to forecast the full spread in one stock over a 15-minute interval, given its volatility. Index observations by $j$, write volatility as $x_j$, and spread as $y_j$. The model $y_j=a_0+a_1x_j+e_j$ makes the conditional mean linear in volatility when the error $e_j$ has conditional mean zero. Ordinary least squares chooses the intercept and slope minimizing the sum of squared residuals. Differentiating with respect to the intercept makes the residuals sum to zero. Differentiating with respect to the slope then gives, for sample means $\bar x,\bar y$ and nonconstant $x_j$, [LA pp. 292–294]

$$
\hat a_1=\frac{\sum_j(x_j-\bar x)(y_j-\bar y)}{\sum_j(x_j-\bar x)^2},
\qquad \hat a_0=\bar y-\hat a_1\bar x.\tag{20.6}
$$

For predictor values observed without error and uncorrelated common-variance residuals, estimate $v_e$ by $\hat v_e=\sum_j(y_j-\hat y_j)^2/(n-2)$ with $\hat y_j=\hat a_0+\hat a_1x_j$. The slope standard error is $\sqrt{\hat v_e/\sum_j(x_j-\bar x)^2}$, large for a narrow predictor range. Independent Gaussian errors give a Student $n-2$ law for the centered studentized slope. With intercept and one predictor $R^2=1-\sum_j(y_j-\hat y_j)^2/\sum_j(y_j-\bar y)^2$ equals squared correlation. Even a precisely known line leaves new-observation variance $v_e$; explained variation is no forecast success probability. [LA pp. 293–295]

Rio Tinto 15-minute data beginning January 2012 give intercept 2.4894, slope 0.0485 and $R^2=0.2404$ in the authors’ units. For positive full spread $s$ and volatility $\sigma$, the log fit has intercept 0.5609, elasticity 0.2252 and $R^2=0.1553$ on log spread. Exponentiation yields the conditional median under centered Gaussian log error. To forecast the mean cost add the variance correction for log-error variance $v_{\log}$, intercept $b_0$ and elasticity $b_1$: [LA pp. 295–298]

$$
\mathbb E[s\mid\sigma]=e^{b_0}\sigma^{b_1} e^{v_{\log}/2}.\tag{20.7}
$$

A log-error standard deviation of 0.2509 implies a mean about 3.2% above the median at the same volatility. Using the exponentiated fitted line alone would systematically underbudget expected spread cost under the stated error model. Symmetric logged inputs need not give Gaussian conditional residuals. Back in levels the appendix reports a fitted-to-observed variability ratio of 0.1097; the exponentiated fit never minimized squared errors in levels, so the usual decomposition does not apply there. [LA pp. 295–298]

Crossing a fixed positive-weight basket costs the weighted sum of constituent spreads, whereas basket volatility also depends on covariance. From 27 April to 27 July 2012 the DAX basket regression gave intercept 0.0283 and slope 2.6641; averaged constituent fits gave 0.0277 and 2.4734. Use leg volatilities to budget separate trades, basket volatility for a relationship fitted to that index. [LA pp. 319–321]

## 20.7 Which returns can be attributed to a decision?

Sizzler fell 35% after a July 2000 food-poisoning outbreak. A sound turnaround forecast could allow for contamination risk without predicting this event. Conversely a poor stock choice can profit in a rising market. Separate the account return, the feasible alternative and information available when choosing. [H22 pp. 442–445; B1 pp. 11–12]

Start with the account. Value its assets and liabilities at both ends of the period. Include dividends, interest and stock-loan income, dividends owed on shorts, funding, variation margin, commissions and fees, counting each once. A transfer from the owner increases capital without earning anything. A distribution to the owner reduces capital without losing anything. Where little trades, a recent price for a comparable asset may give a better mark than the position’s own last trade. Delayed marks can make a run of reported returns look unusually steady even though the underlying position has already changed in value. [H22 pp. 445–448]

An investor who supplied most of the capital just before a loss earned a different rate from someone who put in a dollar at the start. The internal rate of return is the constant compounded rate that reproduces the opening and closing balances with the actual dated contributions and withdrawals. To measure the experience of the opening dollar, divide the record at external cash flows and compound each subperiod’s total return, including reinvested distributions. A dollar that doubles and then halves is a dollar again. Averaging its two annual returns gives 25% per year and misstates the investor’s change in wealth. [H22 pp. 445–448]

For an equity mandate, let $R$ denote the portfolio’s total return, $M$ the appropriate market index’s total return over the same interval, and $\beta$ the portfolio’s contemporaneous sensitivity to the market. Adding and subtracting the return on that exposure gives [H22 pp. 447–450]

$$
R=(R-\beta M)+(\beta-1)M+M. \tag{20.8}
$$

The last term is market exposure. The middle term rewards deviations from benchmark exposure, but timing skill requires discretion and evidence these deviations anticipated returns. Portfolio beta is the value-weighted average of constituent betas; the market beta is one. The residual mixes selection, omitted risks and noise. Match a sector mandate with its sector benchmark and use the contemporaneous beta: factor adjustment can remove genuine timing decisions. [H22 pp. 447–452; H22 pp. 465–466]

The hypothetical portfolio must also respect when the decision was made. Holding the opening positions unchanged measures the value of trading during the evaluation period. But a purchase in December can earn its gain in January, when the shares already belong to the new year’s opening benchmark. One alternative compares the actual portfolio to the portfolio generated by delaying each trade a year. This gives every decision a full year to affect the difference. For the owner deciding between active and passive management, an investible index fund supplies a different alternative. Investors jointly hold the market and earn its value-weighted return before costs. Commissions and management fees then reduce their collective return. An index fund bears some replication costs, and a manager who trades more must earn enough to cover the additional drag. [H22 pp. 450–452; H23 pp. 487–489]

To allocate another dollar, the owner must establish that a past return reflected a repeatable decision, that the opportunity still exists and that the team retains the people or resources needed to exploit it. The best-performing funds in one year seldom stay at the top in the next. High turnover and fees can persist, however, keeping some of the most expensive funds near the bottom. [H22 pp. 450–452]

## 20.8 How much evidence would justify allocating capital to skill?

An informative trade has positive *expected* profit at the specified horizon after impact and fees. A realized gain is one draw. For example, if annual return volatility is 15% and the putative annual advantage is 5%, even one standard error of separation from zero requires about nine years of independent returns. Sampling the same period more often can improve the volatility estimate while adding little evidence that the mean persists. [B1 pp. 11–13; H22 pp. 450–454; H22 pp. 465–466]

Consider one manager selected in advance. Let $A_j=R_j-M_j$ be month $j$’s active return, $\bar A$ the mean over $n$ months, and $s_A$ the sample standard deviation. Test a zero mean against a positive mean. For independent, identically distributed normal observations, the statistic $\bar A/(s_A/\sqrt n)$ under the null has a Student distribution with $n-1$ degrees of freedom. A one-sided cutoff near 1.64 for a large sample selects about 5% of unskilled managers under the null. To interpret a selection as evidence of skill one also needs to know how common skill is and how often the test selects a genuinely skilled manager. The latter probability is the test’s power. [H22 pp. 453–457]

Portfolio and benchmark co-move. For annual portfolio and market standard deviations $\sigma_R,\sigma_M$ and correlation $\rho_{RM}$, the annual standard deviation $\sigma_A$ of their difference follows from subtracting their covariance twice. With independent annual increments, the standard error of an average over $Y$ years falls as follows. [H22 pp. 454–456; B1 pp. 12–13]

$$
\sigma_A^2=\sigma_R^2+\sigma_M^2-2\rho_{RM}\sigma_R\sigma_M,
\qquad
\operatorname{SE}(\text{mean annual active return})=\frac{\sigma_A}{\sqrt Y}. \tag{20.9}
$$

Annual volatilities of 16% and 14.5% at a correlation of 0.9 give about 7% active volatility. In the monthly-return model, a genuine two-percentage-point annual advantage passes the one-sided 5% test only 15% of the time after five years and 23% after ten. Allowing a quarter of unskilled managers to pass raises power to 48% and 59% respectively. A desk can improve discrimination by explaining residual risk or specifying beforehand the market conditions in which a strategy works. Conditioning on a bull market after noticing a successful run changes the selection process. [H22 pp. 453–457; H22 pp. 465–466; H22 pp. 470–475]

What cutoff pays? In a separate example, a third of managers earn two percentage points above the market before costs and the rest earn one point below. The weighted gross advantage is zero. Active fees and commissions cost one point for either group, and the passive fund trails the market by 0.15 points. A skilled hire therefore adds 1.15 points relative to indexing. An unskilled hire costs 1.85 points. Let $p$ be the fraction skilled, $u$ the probability of hiring a skilled candidate conditional on skill, and $v$ the probability of hiring an unskilled candidate conditional on lack of skill. Investing passively whenever the candidate fails gives expected annual advantage [H22 pp. 458–460]

$$
p\,u\,(1.15\%)-(1-p)\,v\,(1.85\%). \tag{20.10}
$$

The optimum in the ten-year example passes about 42% of skilled managers and 6% of unskilled managers. At a one-third prevalence of skill, the 42% true-positive rate contributes about 14 hires per hundred candidates and the 6% false-positive rate about four. The owner hires an active manager in approximately 18% of trials and earns an expected 8.6 basis points a year above indexing, using the unrounded hiring probabilities. This example has a three-point separation between types, distinct from the two-point separation in the preceding power calculation. Even a perfect test could earn only a third of 1.15 points above indexing, since the appropriate decision for the other two-thirds was available without a test. [H22 pp. 456–460]

A manager discovered at the top of a league table has already won a contest. Take $K$ independent managers with independent normal annual active returns of mean zero and standard deviation $\sigma_A$. For the best $Y$-year average to lie below $x$, every manager’s average must lie below it. If $\Phi$ denotes the standard normal distribution function and $\bar A_i^{(Y)}$ manager $i$’s mean annual active return, independence gives [H22 pp. 460–464]

$$
\Pr\!\left(\max_{1\le i\le K}\bar A_i^{(Y)}\le x\right)
=\left[\Phi\!\left(\frac{x\sqrt Y}{\sigma_A}\right)\right]^K. \tag{20.11}
$$

At 7% annual volatility, among 10,000 unskilled managers the median best ten-year record beats the market by 8.4% per year. Its 95th percentile is 9.8%. Concentrated portfolios can make the extremes larger. Shared strategies reduce the effective number of independent contestants. Advertising only winners and merging away unsuccessful funds conceal how many could have come to attention. US commodity pools offered between July 1979 and June 1985 illustrate the size of the selection effect. Their managers averaged 4.1% per month in the 36 months before offering, then 0.23% per month in the first public year. Following the chosen manager prospectively removes the original selection on those later outcomes. [H22 pp. 460–465; H22 pp. 470–475]

Finally, inspect what generated the returns. A dealer selling out-of-the-money options can collect premiums through every month observed while retaining a loss large enough to wipe out those gains. A slowly revised mark depresses measured volatility, introduces serial correlation and inflates apparent statistical significance. Payouts funded by fresh subscriptions can pass a return test. Reconcile positions, liabilities, independently valued assets and actual investment income. Then ask which customer benefits from trading with this desk, what competing desks can offer, and whether the same opportunity will bear more capital. Access to information, disciplined execution and risk controls matter inasmuch as the desk can use them more effectively than its competitors at the proposed scale. [H22 pp. 455–456; H22 pp. 466–471; H22 pp. 475–480]

## 20.9 Across the five books

**Overlap.** Harris’s shortfall and the execution models assign cost to the parent’s intended quantity, timing and benchmark. A good passive fill can leave a costly residual. Record who carried it: an agency client bears benchmark risk transferred to the dealer under a guarantee. [H21 pp. 424–429; B21 pp. 402–403; C6 pp. 132–136; G4 pp. 65–67; L3 pp. 198–203]

**Extension.** Cartea prices visible sweeps. Guéant’s endpoint-midpoint comparison uses actual parents and their tactics; Bouchaud explains how abandoning orders selects price paths. Lehalle and Laruelle connect forecasts to live choices: compare crossing the residual with continuing, then store the predicted costs, action and fills. [C6 pp. 133–135; G7A pp. 138–139; G7A pp. 141–144; B12 pp. 238–239; L3 pp. 198–203]

**Disagreement and gaps.** Tracking VWAP serves a benchmark mandate but can reward delay when the broker was hired to act on a short-lived signal. Simulated orders also lack observed responses from other traders. Greater statistical precision cannot repair a wrong denominator, benchmark or comparison between a selected winner and an unselected manager. [H21 pp. 427–433; H22 pp. 460–464; G4 pp. 65–67; B21 p. 402; GLF p. 20; LA pp. 284–288; LA pp. 319–321]

## 20.10 Summary for the market maker

- Mark the entire intended position at a fixed decision price and evaluation time. Attribute losses on fills and missed shares before comparing urgency choices. (§20.1)
- Estimate the cost of the next trade at its intended size and speed. Preserve unfinished parents and distinguish displayed depth from the market's response to an actual order. (§20.2)
- Reconcile private order events with the venue feed. State which time, trade and quantity weights determine the published spread and fill statistics. (§20.3)
- Compare desks on comparable mandates, services and market conditions. Use the cost of finishing a live order to decide whether it still makes sense to wait. (§20.4)
- Match the uncertainty calculation to the way shares are weighted, and account for the observations shared by the two samples. (§20.5)
- Establish whether a fitted relation describes a stock, a basket or an average of stocks, and whether its predictions are in levels or logarithms. (§20.6)
- Separate investment performance from external cash flows and compare the resulting return with an exposure the mandate could actually have held. (§20.7)
- Before assigning capital to the best observed desk, account for the number of desks considered, the cost of a false selection and the advantage that could persist after selection. (§20.8)
