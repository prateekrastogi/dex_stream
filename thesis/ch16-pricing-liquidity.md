# Chapter 16: Pricing liquidity

*Sources: H2, H15, H17, H21, H23, B21, C2, G1, G4, G6, G8, G9 (in part via GPU), G10 (in part via GPR and GASR), GA (via G8), L3*

A client wants to sell ten days of trading volume now. A firm bid must cover the inventory left after natural buyers have been found. The execution costs in chapter 15 also price what remains after settling an option, guaranteeing an average price or exercising a repurchase contract. The contract determines which shares the dealer will have to buy or sell. [H2 pp. 19–20; H15 pp. 328–329; G8 pp. 147–151; G9 pp. 175–177; GASR pp. 6–9]

## 16.1 Who bears the risk while a block finds its other side?

Nasdaq showed USLM at \$4.85 bid, \$4.90 offered, with 500 shares across several displayed bid prices. A customer selling 10,000 shares, about ten days’ usual trading, requested both sides while a dealer checked for news. The dealer quoted \$4.70/\$5.05 for the block, the same \$4.875 midpoint at greater width. The negotiated \$4.75 sale realized \$1,250 below midpoint. Earning that much would require reselling the entire block there without cost. [H2 pp. 19–20; G8 pp. 147–150; B21 pp. 385–386]

The historical NYSE block threshold of 10,000 shares says little about capacity. A smaller high-priced order can exhaust willing buyers; a liquid low-priced name can pass the threshold routinely. In §9.2 several dealers share marginal inventory cost. To guarantee a whole block one dealer must forecast its own resale proceeds before learning what it can place. [H15 pp. 322–324; H15 pp. 328–329; C2 pp. 36–38; G8 pp. 148–151]

An estate inherited 1.6 million shares and needed to sell 900,000 for taxes in a stock averaging 60,000 shares a day. The broker found potential buyers from filings and past interest. Documentation supported the tax motive but also revealed 700,000 remaining shares. Another uninformed sale could hurt today’s buyers; discretion over the stock and date can conceal information even with a genuine cash need. [H2 pp. 20–22; H15 pp. 325–332; G8 pp. 148–149]

Ten calls in fifteen minutes placed 850,000 shares at \$80. Standing bids took 20,000, a floor broker 10,000 and the specialist 5,000. Those commitments covered 885,000 shares. The arranging broker bought the remaining 15,000 as principal and bore their resale risk. A broker earns for arranging the match before publication. A dealer guaranteeing the block first risks revealing its need to unwind when the trade is reported. [H2 pp. 21–22; H15 pp. 328–331; H15 pp. 333–334; G8 pp. 147–149]

Large trades can repay fixed research costs. A broker vouching for motives and total size can check subsequent holdings, withhold access or stake its own capital. An anonymous customer has less reputation at stake, and a later decline only imperfectly reveals its information. About 80% of large US equity blocks in Harris’s evidence were classified as seller-initiated by proximity to bid or ask. Sales can reach any buyer; purchases often require a holder. With no shorting, reported holdings bound future sales. Forced liquidation can also explain the choice of stock more readily than a windfall explains a concentrated purchase. [H15 pp. 324–326; H15 pp. 329–333]

In an exchange for physicals, a farmer long wheat and short futures sells the crop for cash plus a long future that cancels the short. The operator receives wheat and the corresponding short hedge. Separate executions expose both to changing basis. Historical futures rules limited negotiated blocks to eligible traders at reasonable prices to protect customers routed to favored counterparties. [H15 pp. 334–335]

## 16.2 Which risks can the dealer transfer to an index market?

An index hedge transfers the common part of a stock’s risk (§14.7). One trade replaces many settlements, pools opposing orders and is less exposed to private news about a single issuer. The index can incorporate news before illiquid components print. Hedge capacity depends on executable size and co-movement over the unwind. [H23 p. 484; H23 pp. 489–492; G8 pp. 149–151; L3 pp. 199–200]

A package dealer can quote from stock counts, quantities, exposures, volumes, volatilities and listing markets, including opportunities to cross components. Harris illustrates a bid 15 cents per share below closing value and an offer 20 cents above it. Disclosing names only after the close limits benchmark manipulation. The concession is fixed; the final cash payment and covariance of residual holdings still matter. [H23 pp. 489–491; G8 pp. 149–151; L3 pp. 199–200]

Open-end index funds settle subscriptions and redemptions at closing net asset value and trade to meet net flows. ETF units trade intraday, with creation/redemption against the basket for large participants. Futures require less initial cash. To carry the hedge beyond expiry, the dealer must close the expiring contract and open a later one. Index options transfer contingent exposure. [H23 pp. 491–493; H17 pp. 354–355; G9 pp. 175–177]

Five banks made markets in the NYSE’s roughly \$6 million S&P 500 stock portfolio introduced in October 1989. Only 269 trades, fewer than five agency, occurred in 25 months. Futures traders learned index news first, leaving the banks’ firm basket quotes exposed. Adding constituent spreads would miss both size and adverse selection. [H23 pp. 489–491; H15 pp. 328–330]

## 16.3 What bid leaves the dealer indifferent to taking the block?

Start with cash $X_0$ and no inventory. Let $X_T$ be initial cash plus the proceeds from liquidating the acquired shares, before deducting the amount paid to the client. The largest bid $P_T$ solves $\sup_v\mathbb E[u(X_T-P_T)]=u(X_0)$ with $u(x)=-e^{-\gamma x}$, $\gamma>0$. Cash translates the certainty equivalent one for one, so the bid is the optimized certainty equivalent of $X_T-X_0$. It prices inventory actually acquired (§16.1). Guéant’s Appendix A is unreadable here, but chapter 8 applies the indifference condition explicitly. [H15 pp. 328–330; G8 pp. 147–150]

For inventory vector $q_t$, initial prices $S_0$, positive-definite price covariance rate $\Sigma$ and signed speeds $\dot q_t^i$ positive on purchases, denote outside volumes per time by $V_t^{i,\rm mkt}$, participation costs by $L^i$ and permanent slopes by $\eta^i_{\rm perm}$. Under deterministic costs and volumes, linear impact and driftless Brownian news, §15.3 gives an optimal deterministic unwind. For a deterministic schedule, terminal cash is Gaussian. The dealer subtracts a risk charge from expected proceeds equal to half $\gamma$ times cash variance $\int_0^T q_t^\top\Sigma q_t\,dt$. Thus [G8 pp. 149–151]

$$
\begin{aligned}
P_T(q_0)&=q_0^\top S_0-\frac12\sum_i\eta^i_{\rm perm}(q_0^i)^2
-\min_{q(0)=q_0,\ q(T)=0}J_T(q),\\
J_T(q)&=\int_0^T\left\{\sum_i V_t^{i,\rm mkt}L^i\!\left(\frac{\dot q_t^i}{V_t^{i,\rm mkt}}\right)
+\frac{\gamma}{2}q_t^\top\Sigma q_t\right\}dt .
\end{aligned}
\tag{16.1}
$$

Integrating $q^i\,dq^i$ fixes the permanent cost by the endpoints. Positive correlation increases the risk of two longs, but can offset a short. Quoting each name separately misses this interaction. A client’s private news or future selling alters expected resale proceeds, violating zero external drift; screening addresses this. Agency revenue or a client relationship can also subsidize a principal bid. [H15 pp. 328–331; G8 pp. 148–151]

A completed path can be extended at zero cost by holding zero, so minimum nonnegative $J_T$ decreases toward a limit and the free-horizon bid $P_\infty$ bounds every deadline bid from above. In several assets lengthen the numerical horizon until the bid stabilizes. Overnight closure permits zero trades while price risk continues, unlike a compulsory close. [G8 pp. 151–153]

For one stock at constant volume $V>0$ and volatility $\sigma$, let $\theta_\infty(q)$ be free-horizon cost excluding permanent impact. Mixing feasible paths proves convexity. Scaling down a long reduces both costs, so cost rises with positive inventory. A signed trading speed $v$ changes remaining inventory cost at rate $\theta_\infty'(q)v$. Minimizing this change plus current execution and risk costs yields $VH_{\rm ex}(-\theta_\infty'(q))=\gamma\sigma^2q^2/2$, with $H_{\rm ex}(p)=\sup_\rho\{p\rho-L(\rho)\}$. Locally uniform convergence gives the stationary viscosity equation (comparison with smooth touching functions). The convex limit is differentiable almost everywhere, enough to integrate from zero. [G8 pp. 153–157]

For even $L$ with strictly increasing positive branch of $H_{\rm ex}$, use that branch’s inverse $H_{{\rm ex},+}^{-1}$. For a long position the marginal cost is positive, and selling down the position gives a negative signed trading rate $v=\dot q$. Symmetry gives the same cost for covering an equally large short. Writing $\ell_{\rm block}$ for the full discount in currency gives [G8 pp. 156–159; G8 p. 161]

$$
\ell_{\rm block}(q)=qS_0-P_\infty(q)
=\frac{\eta_{\rm perm}}{2}q^2+
\int_0^{|q|}H_{{\rm ex},+}^{-1}\!\left(\frac{\gamma\sigma^2x^2}{2V}\right)dx .
\tag{16.2}
$$

With asymmetric costs a long uses the negative branch in the stationary equation and a short uses the positive one. A cap $|\rho|\leq\rho_{\max}$ restricts the maximization defining the conjugate. Fewer feasible schedules can only increase the required discount. For the even power cost $L(\rho)=\eta_{\rm ex}|\rho|^{1+\phi_L}+\psi_{\rm ex}|\rho|$, $\eta_{\rm ex},\phi_L>0$, the linear term adds $\psi_{\rm ex}|q|$ on a monotone liquidation. Removing it first avoids trying to invert a conjugate which is flat near zero. For the power term alone the maximizing positive participation solves $p=\eta_{\rm ex}(1+\phi_L)\rho^{\phi_L}$, giving $H_{\rm ex}(p)=\phi_L\eta_{\rm ex}\rho^{1+\phi_L}$. Substituting into (16.2), the marginal risk-and-cost charge grows as $x^{2\phi_L/(1+\phi_L)}$. Its integral grows as $|q|^{(1+3\phi_L)/(1+\phi_L)}$. Higher volatility or risk aversion increases that charge, higher market volume reduces it, and with negligible risk aversion only permanent impact and proportional cost survive in this free-horizon model. [G8 pp. 157–161]

The Total SA calibration uses €45 per share, daily volatility €0.60, four million shares daily, permanent slope $2\times10^{-7}$, $\eta_{\rm ex}=0.1$, $\psi_{\rm ex}=0.004$ and $\phi_L=0.75$. Page 160 prints 0.75 as the cost power, but 1.75 reproduces 5.12 basis points for temporary cost and risk on 200,000 shares at the lowest aversion. At $\gamma=10^{-6}$ per euro the total discount rises from 9.5 bp for 200,000 shares (4.4 permanent, 5.1 other) to 17.4 bp for 400,000. Bids across sizes can identify implied aversion given impact and volume, subject to possible cross-subsidies. [G6 p. 110; G8 pp. 148–149; G8 pp. 159–161]

## 16.4 How do a fixed participation rate and a guaranteed benchmark change the price?

At fixed sale participation $r>0$, flat outside volume $V$ and $q_0>0$, add the endpoint impact and per-share spread charge to the variable cost $J(r)$ in (15.10): [G8 pp. 162–163]

$$
\ell_{\rm POV}(q_0;r)=\frac{\eta_{\rm perm}}{2}q_0^2+\psi_{\rm ex}q_0+J(r).
\tag{16.3}
$$

Optimizing $r$ makes risk cost $\phi_L$ times temporary cost by (15.10). Write $z=\phi_L/(1+\phi_L)$. Integrating $x^{2z}$ from zero to the initial position gives $q_0^{1+2z}/(1+2z)$. The two strategies have the same power of $q_0$. Comparing $2V$ in (16.2) with $6V$ in (15.10) gives the ratio of unrestricted to fixed-rate variable cost, $3^z/(1+2z)$. Its logarithmic derivative $\log3-2/(1+2z)$ vanishes at $1+2z=2/\log3$. There the ratio reaches its minimum, $e\log(3)/(2\sqrt3)\simeq0.862$. Common nonnegative endpoint and spread charges shrink the proportional saving. Thus unrestricted timing saves at most 13.8% versus an *optimized* constant rate under this power law and flat volume. [G8 pp. 162–164]

For a sale guaranteed at a volume-weighted average price (VWAP), the desk promises $q_0(\mathrm{VWAP}_T-\pi_T)$, with $\pi_T$ a price concession per share. The client retains benchmark-level risk; the dealer bears execution slippage. Let $F_t=M_t/M_T$ be the known fraction of cumulative outside volume. Prices in $\int S_t\,dF_t$ include own impact. With excess inventory $e_t=q_t-q_0(1-F_t)$, the cash-indifference condition applied to §15.9 gives [G4 pp. 80–82; G8 pp. 164–166]

$$
q_0\pi_T=\min_{q(0)=q_0,\ q(T)=0}
\left\{\int_0^T\left[V_t^{\rm mkt}L\!\left(\frac{\dot q_t}{V_t^{\rm mkt}}\right)
+\frac{\gamma\sigma^2}{2}e_t^2\right]dt
+\eta_{\rm perm}q_0\int_0^T e_t\,dF_t\right\}.
\tag{16.4}
$$

Since $\int(1-F_t)dF_t=1/2$, endpoint impact and the move in the benchmark combine into the last integral. At zero permanent impact $e_t=0$ minimizes convex cost at constant participation $-q_0/M_T$, charging $M_TL(-q_0/M_T)/q_0$ per share. Early selling makes $e_t<0$: a smaller promised payment can outweigh additional execution cost and risk, giving negative $\pi_T$. A payment above realized VWAP can coexist with a lower benchmark caused by the dealer. [H21 pp. 428–429; G4 pp. 80–83; G8 pp. 165–167]

## 16.5 What becomes of replication when hedging takes time?

A call gives its buyer the right to purchase at the strike. In a one-step tree the stock can end at $S_u$ or $S_d$, with claim payoffs $C_u$ or $C_d$. Holding $q=(C_u-C_d)/(S_u-S_d)$ shares matches the difference in payoffs. The same cash balance at expiry then completes the hedge in either branch. Thus a different price for the replicated cash flows permits arbitrage regardless of branch probabilities. Bachelier modeled random prices in 1900 and early warrant valuations needed expected stock returns. Merton’s replication argument explains how Black–Scholes pricing substitutes the traded hedge and cash rate. [G1 pp. 3–5; G1 pp. 7–9; H17 pp. 354–355]

With a smooth value, shares per covered share equal delta, the claim’s spot sensitivity. The short-call writer holds too little stock after a rise and too much after a fall; buying high and selling low makes forecast volatility matter to the premium. Offsetting options can reduce hedging needs, unlike a large standalone corporate claim. A calibrated surface cannot ensure executable hedges. Likewise fitted credit dependence can coexist with residual default risk and counterparty contagion. [H17 pp. 354–355; G1 pp. 6–9; G9 pp. 169–171]

On 19 July 2012 Coca-Cola and Apple repeatedly reached lows near the hour and highs near the half-hour. Guéant suggests a portfolio whose desired hedge *falls* on a rally: purchases raise spot, induce sales at recalculation, then falling prices induce purchases. A written call alone has the opposite adjustment. The timing is observable; verifying the suggested position requires order data. [G9 pp. 171–173; H17 pp. 354–355]

For a European call on $Q$ shares, strike $K$ and expiry $T$, choose signed hedge speed $v_t$ with $|v_t|\le\rho_{\max}V_t^{\rm mkt}$ for deterministic volume. Overnight at zero volume the dealer can carry but cannot trade stock. With zero interest and outside drift, $dS_t=\sigma\,dW_t+\eta_{\rm perm}v_tdt$, where $W_t$ is standard Brownian motion. The cash outflow over $dt$ is $S_t v_tdt$ for the shares plus $V_t^{\rm mkt}L(v_t/V_t^{\rm mkt})dt$ for execution. Both are zero during closure. Arithmetic Brownian prices can become negative at long horizons. [G9 pp. 174–175]

Write $D_T(q,S)$ for the liability deducted from marked terminal wealth $X_T+qS$, and $\ell$ for the risk and execution premium on a residual block. With $(x)_+=\max(x,0)$, the two contracts have terminal liabilities [G9 pp. 175–177]

$$
D_T(q,S)=Q(S-K)_+ +
\begin{cases}
\ell(q), & \text{cash settlement},\\
\ell(Q-q), & \text{physical settlement and }S>K,\\
\ell(q), & \text{physical settlement and }S\le K.
\end{cases} \tag{16.5}
$$

Cash settlement requires paying intrinsic value and selling the hedge. Physical exercise brings in $QK$ and uses shares already held, with the shortfall bought at a concession. If the call lapses, unwind all stock. Around the strike a small final move changes intrinsic value continuously but can switch the required trade by $Q$ shares. [G9 pp. 175–177; G9 pp. 189–190]

If the issuer sells the dealer $q_0$ shares at $S_0$ initially, marked wealth after receiving premium $P$ is original cash plus $P$. Writing certainty equivalent as $x+qS-\theta(t,q,S)$ makes the indifference premium $P=\theta(0,q_0,S_0)$. The book’s numerical section ends prematurely. In Guéant and Pu’s experiment a 50% participation cap versus a practically nonbinding cap raises the physical-call price from €2.182 to €2.653 starting empty, but only €2.060 to €2.100 starting half hedged. The empty desk needs days to catch up. [G9 pp. 176–179; GPU pp. 15–16; GPU pp. 19–20]

With zero permanent impact, marked stock earns $q\,dS$ and the liability changes by $\theta_S\,dS$ plus time and curvature. Net price risk costs $\gamma\sigma^2(q-\theta_S)^2/2$ per time. An extra share changes the liability by $\theta_q$; optimize its acquisition via $H_{\rm ex}(p)=\sup_{|\rho|\le\rho_{\max}}(p\rho-L(\rho))$. Where differentiable, the backward equation and control are [G9 pp. 178–181]

$$
-\theta_t-\tfrac12\sigma^2\theta_{SS}
-\tfrac12\gamma\sigma^2(\theta_S-q)^2
+V_t^{\rm mkt}H_{\rm ex}(-\theta_q)=0,
\qquad \theta(T,q,S)=D_T(q,S),\quad
v^*=V_t^{\rm mkt}H_{\rm ex}'(-\theta_q).
\tag{16.6}
$$

The spot derivative measures exposure in shares. The inventory derivative determines what the writer will pay per share to remove part of it now. Linear permanent impact can be reinstated by using the unaffected spot $\widehat S=S-\eta_{\rm perm}(q-q_0)$, which removes the dealer’s own trades from the price innovation. Adding $\eta_{\rm perm}(q_0^2-q^2)/2$ to the liability at the corresponding impacted spot gives a transformed liability that obeys (16.6) with its terminal value adjusted. The additive adjustment vanishes at inception, when quoted and unaffected spot coincide. Measuring both inventory and liability per covered share changes effective risk aversion to $\gamma Q$ and available market volume to $V_t^{\rm mkt}/Q$. A quote for twice the shares thus needs its own hedge calculation. Outside price drift can now influence the quote through exercise probabilities and the return on the inventory held against the claim. [G9 pp. 180–183; GPU pp. 22–23]

## 16.6 What premium does an option dealer need for physical delivery?

Partition time into slots $\Delta t$ of volume $U_{n+1}=V^{\rm mkt}_{n+1}\Delta t$. At node $(q,S)$ choose $q'$ within $\rho_{\max}U_{n+1}$ shares of $q$. The trade pays opening spot plus execution cost and earns $q'\Delta S$ on the subsequent move, neglecting within-slot execution-price uncertainty. The minimum certainty-equivalent cost is [G9 pp. 182–186]

$$
\theta_n(q,S)=\min_{q'}
\left\{U_{n+1}L\!\left(\frac{q'-q}{U_{n+1}}\right)
+\frac{1}{\gamma}\log\mathbb E_n
\exp\!\left(\gamma[\theta_{n+1}(q',S+\Delta S)-q'\Delta S]\right)\right\}.
\tag{16.7}
$$

One feasible grid holding must serve all branches because it is chosen before $\Delta S$. A zero move with probability $p$ and symmetric moves of magnitude $\sigma\sqrt{\Delta t/(1-p)}$ otherwise match the variance; $p=2/3$ also matches the normal fourth moment. Assign (16.5) at expiry and work backwards. Holdings as well as spot determine the next trade. [G9 pp. 183–186]

Consider an at-the-money call with strike and spot both €45, volatility €0.60 per share per square root of a trading day, and 63 days remaining. The contract covers 20 million shares in a stock trading four million a day. The dealer initially has ten million shares. In the frictionless arithmetic model the hedge is $Q\Phi((S-K)/(\sigma\sqrt{T-t}))$, where $\Phi$ is the standard normal distribution function. On Guéant's two illustrated paths, the stock finishes far enough from the strike that the actual hedge ends at the full delivery quantity in one case and zero in the other. En route the trader smooths adjustments to avoid expensive reversals. The running capacity limit is loose in this experiment, while a 30% liquidation rate determines the cost of a residual block at expiry. At risk aversion $10^{-7}$ per euro, the unit quote in the book rises from the €1.90 frictionless benchmark to €2.03 at execution-cost coefficient 0.1 and €2.08 at 0.2. Relative to frictionless pricing, the €0.18 per share at coefficient 0.2 adds €3.6 million on the whole deal. [G9 pp. 186–190]

On the book’s printed p. 191 only figure captions survive. In Guéant and Pu’s supplementary experiment, increasing aversion at first brings the hedge closer to frictionless delta. At high aversion it stays nearer half the block while exercise is uncertain, balancing the largest eventual purchase or sale under symmetric costs. Unit prices rise from €1.955 at $\gamma=10^{-8}$ to €2.060 at $2\times10^{-7}$ (the paper’s calibration) and €2.521 at $5\times10^{-6}$ per euro. [G9 pp. 189–191; GPU pp. 15–16; GPU pp. 20–22]

A late rally leaves the physical writer holding stocks for delivery. The cash writer sells early to fund exercise and avoid a terminal block. With the 50% cap and initial half hedge, physical delivery cost €2.100 per share versus €2.401 cash. In 10,000 simulated physical-delivery paths, optimized hedging had mean cost near that of 40 delta rebalances and lower variance than any tested frequency; frequent trading makes execution costs themselves uncertain. [GPU pp. 23–28; G9 pp. 175–177]

## 16.7 Who owns the timing option in a share repurchase?

Unlike an announced open-market program, a prepaid accelerated share repurchase (ASR) commits cash now and delivers borrowed shares immediately. The bank buys them back over weeks or months and may exercise only on eligible dates, often after a lockout. Its settlement uses $A_n=(S_1+\cdots+S_n)/n$, the equally weighted daily closes or daily VWAPs through day $n$ irrespective of daily volume. The original chapter’s contract terms are missing; the two cited papers provide them. [GASR pp. 1–5; GPR pp. 2–3]

For fixed shares $Q$, the bank delivers borrowed shares for $QS_0$ and receives signed adjustment $Q(A_\tau-S_0)$ at exercise date $\tau$. Total cash is $QA_\tau$, and the bank replaces the shares. The fixed-share paper settles delivery and payment at exercise, equivalent here absent financing and interest. For fixed cash $F$, the issuer prepays $F$, receives an initial block and later a share adjustment bringing total delivery to $F/A_\tau$. A higher average raises the first contract’s cash receipt and reduces the second contract’s shares due. [GASR p. 2; GPR pp. 2–5]

Let $q_n$ count net shares bought from an initial zero balance, and $X_n$ cash from those trades (negative for net outlay). For fixed cash, $d_n=F/A_n-q_n$ is the signed residual purchase. Its cash cost is $d_nS_n+\ell(d_n)$ with risk and execution premium $\ell$ from §16.3 or §16.4. The residual can be negative if the bank must sell surplus shares. Before a separate fee, exercise pays

$$
W_n^{\rm ex}=F+X_n-d_nS_n-\ell(d_n)
=X_n+q_n S_n-\big[F(S_n/A_n-1)+\ell(d_n)\big]. \tag{16.8}
$$

Low spot relative to the average favors exercise, but a large residual purchase can erase the gain. The initial share loan cancels because the bank must buy the total promised quantity regardless of delivery dates. [GASR pp. 2–3; GASR pp. 6–8]

Relative to $X_n+q_nS_n$, let $\theta_n(q_n,S_n,A_n)$ be the certainty-equivalent cost at aversion $\gamma>0$. Immediate exercise costs $E_n=F(S_n/A_n-1)+\ell(d_n)$. During interval $\Delta$, choose rate $v$, giving $q'=q_n+v\Delta$, at next reference $S'=S_n+\Delta S$ plus cost $K(v)=V\Delta L(v/V)$ for known outside rate $V$. Independent centered increments have variance $\sigma^2\Delta$, and $A'=(nA_n+S')/(n+1)$. New shares are marked where acquired, leaving wealth change $q_n\Delta S-K(v)$. Thus continuation costs

$$
C_n=\inf_{v\in[\underline\rho V,\overline\rho V]}
\frac{1}{\gamma}\log\mathbb E_n\!
\left[\exp\!\left(\gamma\left[K(v)-q_n\Delta S+\theta_{n+1}(q',S',A')\right]\right)\right]. \tag{16.9}
$$

The bounds $\underline\rho,\overline\rho$ are signed permissible participation rates and $\mathbb E_n$ uses information available before the order. The schedule and exercise boundary must be solved together because today's chosen shares change tomorrow's cost of stopping. [GASR pp. 4–8]

At final day $N$, set $\theta_N=E_N$. Work backward using $\min(E_n,C_n)$ on exercise dates, $C_n$ otherwise (§11.5). Its minimizing trade applies if continuing. At inception $\theta_0(0,S_0)$ is the signed fee payable to the bank; a negative fee prices a rebate for its exercise right. A discount on the average instead changes delivery and requires repricing. [GASR pp. 6–9; GPR pp. 4–5]

For fixed shares, a shift in the absolute level of both $S$ and $A$ cancels after marking the claim and the shares to be bought. The remaining state is the date, residual shares and normalized gap $(S-A)/(\sigma\sqrt{\Delta})$. In the fixed-notional contract the same gap at different price levels gives different $F/A$ and hence different residuals. The numerical method branches the spot five ways each day and keeps a grid of purchased shares and average prices at each spot node. At each feasible next quantity it computes continuation cost using interpolation for the updated average. Comparing the best continuation with immediate exercise produces both a quantity policy and a stopping rule. [GPR pp. 7–9; GASR pp. 8–13]

## 16.8 When does the dealer trade, reverse or exercise?

For a fixed-share contract with a known settlement day $k$, buying $Q/k$ shares each day at that day's reference gives aggregate price $QA_k$, exactly the amount due from the issuer before execution costs. Equivalently, after day $j$ the remaining position $Q(1-j/k)$ cancels the exposure of the unpaid average to the next reference-price move. With discretion over $k$, today's price relative to the average changes the prospect of early exercise and hence the hedge required today. For fixed cash there is a second uncertainty. The ultimate share target itself moves. Buying more expensively when prices rise is partly offset by a smaller $F/A_\tau$. Once the bank stops, that offset disappears. In the decomposition of fixed-notional risk, net shares acquired at date $j$ are compared with $(j/\tau)F/A_\tau$. The future date and average are unavailable when the order must be submitted, so even a straight-line purchase program leaves price risk. [GPR pp. 7–10; GASR pp. 9–10; G10 p. 210]

On a persistent decline, exercising locks in an average above spot before another low reference reduces cash due for fixed shares or raises shares due for fixed cash. Both surviving book examples (20 million shares and €900 million) stop near day 22 with about 16 million shares bought. The final dot records the exercise decision, not total delivery. [G10 pp. 210–211; GASR pp. 6–8]

On the oscillating path a favorable day-20 exercise fell in the lockout. The day-22 rebound led the bank to continue and sell accumulated shares as its expected horizon lengthened. It bought again on weakness and exercised soon after day 50 despite a modest price gap because little remained. Sales during a buyback can therefore hedge changing settlement. Printed p. 212 retains only captions; the sequence follows the surrounding prose. [G10 pp. 210–212; GASR pp. 10–15]

Higher risk aversion drew the fixed-share strategies toward straight-line purchases in the fixed-share paper's simulations. For fixed cash it gives two competing reasons to act. Stopping fixes the share count, while continuing preserves the partial price hedge during acquisition. The relative importance of those risks changes with the average, purchases to date and scope for later trading. In the separate €900-million fixed-notional calculation, permitting sales as well as purchases gave an indifference fee of about $-1.185\%$ of notional. Imposing buy-only trading moved it to $-1.148\%$, reducing what the dealer could rebate. Those are simulated values for that paper's contract and limits. A restriction on future hedging is already part of what the dealer must price today. [GPR pp. 24–25; GASR pp. 13–18]

## 16.9 Across the five books

**Overlap.** The USLM block exceeded displayed size. Cartea prices its inventory-sharing concession, Bouchaud explains why resale impact can exceed spread, and Lehalle and Laruelle identify venue volume, depth and portfolio exposures. These are inputs to Guéant’s reservation bid even for an uninformed client. [H2 pp. 19–20; H15 pp. 328–330; C2 pp. 36–38; B21 pp. 385–386; L3 pp. 199–200; G8 pp. 147–151]

**Extension.** Guéant prices the finite-speed residual that Harris’s delta hedge leaves on either side of the strike. A bank can also choose when to fix its residual in a repurchase. For fixed shares the price gap, time and residual inventory suffice. Fixed cash requires the price level as well, since the average determines the number of shares due. The linked papers supply the derivations missing from the book. [H17 pp. 354–355; G8 pp. 164–167; G9 pp. 175–177; G10 pp. 210–212; GPR pp. 8–9; GASR pp. 6–9]

**Disagreement and gaps.** A midpoint block can reflect a matched buyer or an agency subsidy; treating it as a flat dealer’s unsubsidized unwind understates risk aversion. A negative VWAP charge can reflect how early sales depress the benchmark. Frictionless replication and indifference prices also describe different initial holdings, delivery and capacity. Missing Guéant figures prevent direct numerical comparison with all of the papers’ experiments. [H15 pp. 328–332; H23 pp. 489–491; G8 pp. 147–151; G8 pp. 164–167; G9 pp. 175–180; GPU pp. 19–22; G10 pp. 210–212; GASR p. 18]

## 16.10 Summary for the market maker

- Establish the customer’s total size and motive, the shares already placed and the residual your firm must actually carry. Value the last quantity at its own unwind cost. (§16.1)
- Price a basket using its common exposures, constituent liquidity and executable hedges. A quote relative to the close leaves the value of the transfer open until the fixing. (§16.2)
- Set the maximum block bid by comparing the optimized liquidation proceeds, adjusted for risk, with the cash the desk keeps by declining. Check whether a deadline or an overnight closure binds. (§16.3)
- Specify whether a benchmark concession is cash for the whole trade or a price per share. Allow for the dealer’s own effect on the reference it has guaranteed. (§16.4)
- For an option, record the initial stock holding and the speeds at which it can be changed. Those conditions determine how well the desk can follow a moving hedge. (§16.5)
- Price what each possible settlement leaves to buy or sell. At a physical strike, even a small price change can switch the required delivery by the entire contract size. (§16.6)
- Establish which of cash and shares is fixed, how the average is calculated and which dates allow exercise before accepting a repurchase contract. (§16.7)
- At each eligible date compare locking in the average and buying the residual with continuing to trade under the contract. A profitable price gap can disappear while the desk waits. (§16.8)
