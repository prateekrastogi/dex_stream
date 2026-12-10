# Chapter 15: Optimal execution

*Sources: H2, H11, H15, H18, H21, H23, B10, B21, C6–C9, G1, G3–G7, GB (via G3), L1–L3, LA*

A block dealer buys stock immediately but may need hours to sell it. Each additional sale costs liquidity now and removes price risk until the next sale. The client’s benchmark determines which shares carry that risk. A schedule allocates them across time, while the tactics of chapter 13 govern each child order. [H2 pp. 15–19; H15 pp. 327–328; B21 pp. 385–386; G1 pp. 11–13]

## 15.1 Who sets urgency, and what can the street infer?

A fund wants 400,000 Exxon Mobil shares before a slowly closing valuation gap disappears. A confidential cross supplies 48,000 at \$39.84. Were the reported cross 100,000 shares and allocation proportional, the fund’s 12% fill would imply roughly 833,000 shares bid for. The actual allocation was more complex. A broker then calls a seller whose displayed indication had expired and obtains 200,000 more at \$39.87. Disclosing demand to one broker uncovered latent supply. [H2 pp. 15–18; H15 pp. 324–325]

A floor broker with discretion buys 80,000 in three trades, the last at \$39.95. When index futures outpace the cash index, arbitrageurs are likely to buy the basket. The broker takes the remaining 72,000 at \$40.00. The six executions average \$39.898 before commission. Urgency depends on the opportunity loss the next share avoids relative to its extra cost. The last fills reveal more about that cost than the parent average. [H2 pp. 17–19; H21 pp. 436–438]

A patient buyer can actively search and an urgent seller can wait for an inquiry. Two traders who both wait never meet. Displaying a bid invites sellers, but gives quote matchers a fallback and alerts other buyers and potential holdouts to future demand. Identity can reveal a valuation or a mandate. Informed buyers may welcome publicity *after* accumulating their positions. [H18 pp. 382–386; H11 pp. 247–248; H15 pp. 324–325; B10 pp. 200–202]

A trusted broker can approach likely holders sequentially and anonymously. Answering a nonbinding indication may reveal more about the inquirer than about the supposed seller. Conversely, a portfolio insurer publicly announcing its S&P 500 futures order can attract counterparties because the motive is mechanical. Disclosing size and time still invites trading ahead. [H11 pp. 247–248; H15 pp. 327–328; H18 pp. 386–387]

A concealed second buy hurts traders who sold the first block before prices rose. A client who lied about total size risks losing its broker’s future backing (§16.1). A false sell order can itself execute, doubling the quantity still to buy if its size equals the intended purchase. Genuine hidden orders and smaller disclosed slices limit exposure at the cost of potential matches. [H15 pp. 324–325; H18 pp. 386–390]

Capitalization weights adjust automatically with prices. Index changes and total-return dividend reinvestment force trades. At Russell 3000 reconstitutions in 1996–2001, additions beat deletions by 15% in June and lagged by 5% in July. That reversal is consistent with temporary pressure, though liquidity and persistent stock differences also matter. Waiting for subscriptions, redemptions or dividends to finance a rebalance reduces execution costs at the risk of tracking error. [H23 pp. 486–487; H21 pp. 436–438]

## 15.2 What must the parent benchmark and the execution desk agree on?

The principal taking the block owns its resale proceeds. An agency desk instead follows the client’s benchmark, size and horizon. For an arrival-price buy, cash shortfall on completed shares is their cost above initial midpoint plus commissions; the sale comparison reverses. Parent impact can dominate the spread even when the next child’s price change is unpredictable. The scheduler chooses when to trade and the execution desk chooses how. [B21 pp. 385–386; G1 pp. 11–13; G4 pp. 65–67; L3 pp. 197–199]

Each instruction identifies a different exposure.

| Instruction | What the customer fixes | What can go wrong while the desk waits |
|---|---|---|
| Arrival price | Initial reference and an order size | The outstanding shares may become dearer to buy or cheaper to sell. |
| Target close | A closing reference whose value will be known later | Trading early leaves the completed shares exposed relative to the close. Waiting until the auction can move that closing price. |
| Time-weighted or volume-weighted average price | The execution window and the time or volume weighting | A quiet or busy interval can matter very differently under the two rules. The desk's own trades may enter the benchmark. |
| Percentage of volume | A participation rate in market volume | If other traders withdraw, reaching the specified quantity takes longer. |

A client can match VWAP after its own buying has moved prices. If it accounts for nearly all turnover, its fills define the benchmark. A liquidity-seeking mandate instead permits waiting for brief depth or relative-price opportunities. Lehalle and Laruelle illustrate arrival orders up to 6% of average daily consolidated volume, average-price orders of 5–15% and participation orders above 10%. At 12% the client’s objective decides between matching the average and accelerating with volume. [G4 pp. 65–67; B10 pp. 200–202; B21 pp. 385–386; L3 pp. 227–231]

A target inventory $q^*(t)$ can allow deviations satisfying $|v^*(t,q)-v^*(t,q^*(t))|\leq c_{\rm env}V_t^{\rm mkt}$. Here $v^*(t,q)$ is optimal signed speed at current inventory $q$, $V_t^{\rm mkt}$ expected outside shares per time, and $c_{\rm env}$ the tolerated participation difference. Volatility, liquidity and volume forecasts rarely distinguish one exact path. The bounds let a trader exploit a temporary supply or pass on an expensive fill, then converge to the required endpoint. [G7 pp. 127–129; L3 pp. 197–199; L3 pp. 231–233]

Guéant illustrates slices of 1–5 minutes in liquid stocks and up to 10–15 in illiquid stocks. Equal clock times, predicted volumes or intended child quantities give different boundaries. Within each slice the router responds to actual queues; the next slice inherits the shares left after all fills. Building a minimum participation rate into the allowed range avoids an abrupt, detectable switch from a volume-weighted schedule. [LA pp. 273–275; G7 pp. 127–129; L3 pp. 231–233; B21 pp. 385–386]

In a basket, individually admissible slices can violate a common factor limit. Joint estimates of spread, depth, volatility, volume and deadlines identify the legs to coordinate. Comparing immediate liquidation proceeds with expected proceeds for the planned path then lets the desk change tactics after news while retaining the client’s benchmark. [L3 pp. 197–201; L3 pp. 227–233; G7 pp. 127–129]

## 15.3 What risk justifies paying for a faster unwind?

A block dealer selling gradually saves on immediate impact but owns each unsold share through the next price change. For a purchase mandate the price risk falls on shares *still to buy*. In either case arrival-price shortfall compares actual cash with complete execution at the starting midpoint $S_0$. [C6 pp. 132–136; G3 pp. 39–41; B21 pp. 386–387; B21 p. 390; LA pp. 274–275]

Liquidate signed inventory $q_0$ by $T$, with $q_t>0$ long, $v_t=\dot q_t>0$ for buying, outside volume rate $V_t^{\rm mkt}>0$ and participation $\rho_t=v_t/V_t^{\rm mkt}$. Reference price obeys $dS_t=\sigma\,dW_t+\eta_{\rm perm}v_t\,dt$, where $W$ is Brownian motion, $\sigma$ volatility and $\eta_{\rm perm}$ permanent impact per share. Cash $X_t$ changes by $-S_tv_t\,dt-V_t^{\rm mkt}L(\rho_t)\,dt$. The latter charge reflects actual tactics, which can include sweeping the book. [G3 pp. 40–44; C6 pp. 133–135; LA pp. 274–276]

In marked wealth $X_t+q_tS_t$, the cash paid for shares cancels their acquisition value. The remaining terms are $q_t\,dS_t$ and the execution charge. Integrating and using $\int_0^T q_t\,dq_t=-q_0^2/2$ gives

$$
X_0+q_0S_0-X_T
=\frac{\eta_{\rm perm}}{2}q_0^2
 +\int_0^T V_t^{\rm mkt}L(\rho_t)\,dt
 -\sigma\int_0^Tq_t\,dW_t .
\tag{15.1}
$$

The permanent-impact term is the area under a straight line: each share sold lowers the reference for those still held, so a completed sale incurs half the final displacement on average. Its value depends only on the endpoints under the linear impact law (§8.8). Timing still changes the shares exposed to each price innovation. Measuring purchase risk on shares already bought would put the greatest risk at completion. [G3 pp. 44–49; C6 pp. 138–141; C6 pp. 145–146; B21 pp. 389–391; LA pp. 277–279]

For deterministic $q$, the stochastic integral in (15.1) gives zero-mean Gaussian cost with variance $\sigma^2\int_0^Tq_t^2dt$. At absolute risk aversion $\gamma$, the certainty equivalent in §11.2 gives the same schedule as a running charge $\phi q_t^2$ if $\phi=\gamma\sigma^2/2$. Deducting the fixed permanent concession leaves the objective

$$
J(q)=\int_0^T\left[V_t^{\rm mkt}L\!\left(\frac{\dot q_t}{V_t^{\rm mkt}}\right)+\phi q_t^2\right]dt,
\qquad q(0)=q_0,\quad q(T)=0 .
\tag{15.2}
$$

The preceding Gaussian calculation used a schedule fixed at the start. If the dealer changes future sales after seeing price moves, the random integral need no longer be Gaussian. Guéant establishes the same optimum by a different argument. An adaptive seller cannot improve it under deterministic liquidity, Brownian news and constant absolute risk aversion. The exponential of $-\gamma\sigma\int q_t\,dW_t$ less half its quadratic variation has expectation one because inventory is bounded. Under that probability change each realized path incurs its own $J(q)$, at least the deterministic minimum. Trading the minimizing path attains the bound. Forecast drift, uncertain volume or wealth-dependent tolerance changes this conclusion. [G3 pp. 47–49; G3 pp. 55–58; C6 pp. 141–142; C6 pp. 146–148; B21 pp. 390–391]

Suppose $L(0)=0$, costs rise away from zero, and $L$ is strictly convex and superlinear. A minimizer exists; two distinct optima would have a cheaper feasible average. For a long position the running minimum of the path’s nonnegative part drops reversals and only reduces risk. The optimum therefore sells monotonically. A proportional spread charge $\psi_{\rm ex}|\rho|$ adds exactly $\psi_{\rm ex}|q_0|$, leaving timing unchanged even with the kink at zero. [G3 pp. 43–44; G3 pp. 49–52; B21 pp. 386–388]

At constant market rate $V$ with $L(\rho)=\eta_{\rm ex}\rho^2$, put $k_{\rm tmp}=\eta_{\rm ex}/V$. The time derivative of marginal speed cost $2k_{\rm tmp}\dot q$ equals marginal exposure $2\phi q$ at the optimum (§11.6). Thus $\ddot q=\omega_q^2q$, where $\omega_q=\sqrt{\phi/k_{\rm tmp}}$. A hyperbolic sine vanishes at the deadline and the initial position fixes its amplitude.

$$
v^*(t,q)=-\omega_q\coth\!\big(\omega_q(T-t)\big)q,
\qquad q_t^*=q_0\frac{\sinh\!\big(\omega_q(T-t)\big)}{\sinh(\omega_qT)} .
\tag{15.3}
$$

More volatility or risk aversion brings sales forward; stronger temporary impact slows them. At $\phi\to0$ the feedback becomes $-q/(T-t)$ and inventory declines linearly. With varying volume and time-independent cost per unit participation, risk neutrality instead equalizes participation across time. [C6 pp. 136–138; C6 pp. 141–146; G3 pp. 48–49; G3 pp. 51–55; B21 pp. 390–391; LA pp. 275–277]

A terminal block changes the boundary. For $y$ shares still to buy with $h=T-t$ left, suppose drift, permanent impact and urgency vanish. Reserve $r$ shares for an execution charge $\alpha r^2$ at expiry. Constant speed minimizes the remaining cost, giving $k_{\rm tmp}(y-r)^2/h+\alpha r^2$. Equating marginal costs gives $v^*=y/(h+k_{\rm tmp}/\alpha)$ and $r=yk_{\rm tmp}/(\alpha h+k_{\rm tmp})$. Starting empty, continuous purchases reach fraction $t/(T+k_{\rm tmp}/\alpha)$ of the target. Cheap closing liquidity attracts the entire order; as $\alpha$ grows the desk completes continuously. For a sale the residual earns the terminal mark less the charge, as specified in exercise E.6.2(b) and p. 141. The opening displays in E.6.1–E.6.3 contain sign and power errors. [C6 pp. 138–142; C6 pp. 151–153]

With permanent impact the pre-block sale costs $\eta_{\rm perm}(q_0^2-q_T^2)/2$, so the effective closing charge is $(\alpha-\eta_{\rm perm}/2)q_T^2$. The interior equation for (15.3) now ends at $k_{\rm tmp}\dot q_T=-(\alpha-\eta_{\rm perm}/2)q_T$ if the sale-only constraint permits. For surplus above marked wealth $h_2(t)q^2$, optimizing sale speed gives $u^*=-(h_2+\eta_{\rm perm}/2)q/k_{\rm tmp}$, where $h_2^\prime=\phi-(h_2+\eta_{\rm perm}/2)^2/k_{\rm tmp}$ and $h_2(T)=-\alpha$. Equal effective charges give the same path but can have different absolute costs. [C6 pp. 141–147; G3 pp. 47–49]

The displayed SMH bid on 1 October 2013 gave a curved concession around 11 a.m. and a steeper fitted slope near the open (§20.2). A per-share impact proportional to speed to power $a>0$ gives convex total rate cost $cu^{1+a}$ for sale speed $u\ge0$ and $c>0$. With $h$ surplus above marked wealth, maximize $-(\eta_{\rm perm}q+h_q)u-cu^{1+a}$ to obtain $u^*=[\max\{0,-\eta_{\rm perm}q-h_q\}/((1+a)c)]^{1/a}$. In Cartea’s example reducing $a$ from 1 to 0.6 accelerates early sales. For general $L$, a marginal price $p_t$ gives optimal participation $H'_{\rm ex}(p_t)$, where $H_{\rm ex}(p)=\sup_\rho\{p\rho-L(\rho)\}$ and $\dot p_t=2\phi q_t$ (§§11.6–11.7). [C6 pp. 134–135; C6 pp. 148–151; G3 pp. 49–53]

Divide a $Q$-share purchase into $z_n$ shares per slot with expected outside volume $U_n$ and price volatility $s_n^{\rm vol}$ over that slot. When its per-share concession is $c_{\rm imp}s_n^{\rm vol}(z_n/U_n)^a$, common scale $c_{\rm imp}>0$, equating marginal costs and imposing $\sum_nz_n=Q$ gives

$$
z_n=Q\,\frac{U_n/(s_n^{\rm vol})^{1/a}}{\sum_j U_j/(s_j^{\rm vol})^{1/a}} .
\tag{15.4}
$$

If a slot’s trade follows its price innovation, that innovation contributes the squared *starting* purchase requirement times $(s_n^{\rm vol})^2$ to variance. Variance alone favors buying everything first. With linear per-share impact, adjacent marginal costs must balance the intervening inventory risk. Guess the first trade, propagate this recurrence and adjust the guess until the final requirement vanishes. [LA pp. 275–281; G3 pp. 58–63]

With transient impact $G(u)$ per share after lag $u$, a driftless unaffected midpoint and zero risk charge, the marginal cost of buying at $t$ is $\int_0^T G(|t-u|)v_u\,du$. It includes earlier trades’ effect on this share and its effect on later ones. The optimum equalizes this cost across dates. For $G(u)=G(0)e^{-\omega_Iu}$, trade fraction $1/(2+\omega_IT)$ at each endpoint and the rest uniformly. Time reversal preserves cost. Power-law decay can instead give a symmetric U shape; inventory risk breaks symmetry. A fast one-sided sweep of a latent book has square-root displacement and leading cost proportional to $Q^{3/2}$ regardless of schedule; replenishment, cancellation and finite speed distinguish paths. [B21 pp. 386–391; B21 p. 393; G3 pp. 39–41]

## 15.4 Which schedules survive lot, volume and portfolio constraints?

On a time grid let $q_{n+1}-q_n=v_{n+1}\Delta t$ trade at the starting reference $S_n$ plus its execution concession. The next shock acts on *post-trade* holdings, giving shortfall variance $\sigma^2\Delta t\sum_n q_{n+1}^2$ for independent innovations. In (15.4) the trade followed the shock, putting the starting balance at risk instead. [G3 pp. 58–61; LA pp. 275–279; C6 pp. 134–136]

Starting-reference execution also alters permanent cost. Since $2q_{n+1}(q_{n+1}-q_n)=q_{n+1}^2-q_n^2+(q_{n+1}-q_n)^2$, discrete sale shortfall falls below the continuous endpoint charge by $\eta_{\rm perm}\sum_n(q_{n+1}-q_n)^2/2$. A single block at the starting price bears none of its own permanent displacement. At constant $V$, replace $\eta_{\rm ex}$ by $\eta_{\rm ex}-\eta_{\rm perm}V\Delta t/2$ in the quadratic solution, provided this remains positive. As the mesh shrinks, the unadjusted recurrence converges to (15.3). [G3 pp. 59–63]

A hard participation cap $\rho_{\max}$ can rule out a deadline before any calculation of risk or profitability. At time $t$, completing the unwind requires

$$
|q_t|\ \le\ \rho_{\max}\int_t^T V_u^{\rm mkt}\,du .
\tag{15.5}
$$

With divisible shares and deterministic volume, (15.5) is sufficient: constant participation can achieve the endpoint. At equality every slot runs at capacity. Inside the boundary a capped conjugate limits speed, but its marginal price must still meet the endpoint. Clipping the start of the unconstrained schedule can miss the deadline. [G5 pp. 94–97]

If each child is exactly $\Delta$ shares, slot $n$ can fit at most $\lfloor\rho_{\max}U_n/\Delta\rfloor$ children. Sum these integer capacities when volume is the sole constraint. Two slots with room for three quarters of a child apiece cannot execute even one. [B21 pp. 386–388; G5 pp. 94–96]

Permitting either no trade or participation above $\rho_{\min}>0$ makes the feasible set nonconvex. For a long restricted to convex decreasing paths, compare completion times, requiring the minimum sale rate until each chosen finish. Varying market volume makes the shape restriction consequential. [G5 pp. 97–98]

For a one-day sale of 200,000 shares at €45 against four million shares of daily volume, 5% average participation is enough. Nevertheless caps of 10%, 15% and 20% all bind initially at $\gamma=5\times10^{-6}$ per euro, daily volatility €0.60 and cost proportional to $|\rho|^{1.75}$ plus spread. An 11:30 volume peak accelerates sales locally. Varying $\gamma$ from $10^{-6}$ to $10^{-5}$ matters more here than flattening the intraday curve. [G6 pp. 110–113; G5 pp. 94–96]

Test (15.5) name by name. A jointly feasible set of single-stock optima can still be costly: for inventory column $q$ and price covariance rate $\Sigma$, portfolio risk costs $\gamma q^\top\Sigma q/2$ per unit time. With marginal-cost column $p$ and per-name capped conjugates $H_{\rm ex}^i$, the conditions are

$$
\dot p=\gamma\Sigma q,
\qquad \dot q^i=V_t^{i,\rm mkt}(H_{\rm ex}^i)'(p_i),
\qquad q(0)=q_0,\quad q(T)=0 .
\tag{15.6}
$$

Diagonal $\Sigma$ separates the schedules. With correlation, another inventory changes the marginal risk on this one. A liquid hedge can cross zero and return by expiry (§14.7). Monotonicity and single-stock shooting then fail; the dual program in §11.7 enforces all endpoints. [G5 pp. 98–105; G6 p. 113; G6 pp. 118–119]

For a fixed two-name path, changing correlation by $\Delta\rho$ changes the risk charge by $\gamma\Delta\rho\,\sigma_1\sigma_2\int_0^Tq_t^1q_t^2dt$, with $\sigma_i$ each name’s price volatility. Its sign depends on holdings carried together. If the desk must choose before learning the correlation, it can minimize worst cost over an interval of possible *whole-path* correlations. [G5 pp. 99–103; G6 pp. 118–119]

## 15.5 When should a price limit or order-flow signal change the schedule?

A buyer must acquire $D$ remaining shares by $T$, or immediately if midpoint $S$ first reaches $\bar S$. The trigger block costs $D(S+\alpha D)$, so average price exceeds the trigger. Before the hit the desk buys at nonnegative speed $v$, pays $S+k_{\rm tmp}v$ per share and incurs urgency $\phi D^2$ per time, where $k_{\rm tmp},\alpha>0$ and $\phi\ge0$. Buying stops at the first of the trigger, deadline or completion. [C7 pp. 154–156]

Let $H(t,S,D)$ be the least expected remaining cost. Buying $v\,dt$ reduces $D$ and, with permanent impact slope $\eta_{\rm perm}$, raises the midpoint drift by $\eta_{\rm perm}v$. The part of the Bellman equation affected by the choice is $k_{\rm tmp}v^2+(S+\eta_{\rm perm}H_S-H_D)v$. The interior minimum equates twice the temporary concession to the marginal saving $H_D-S-\eta_{\rm perm}H_S$, subject to the permitted speeds. When permanent impact vanishes, the expected cost separates as $H=DS+D^2h_{\rm cap}(t,S)$. Substitution gives the speed and the backward equation for its coefficient, with midpoint volatility $\sigma$. [C7 pp. 155–156]

$$
v^*=D h_{\rm cap}/k_{\rm tmp},\qquad
\partial_t h_{\rm cap}+\tfrac12\sigma^2\partial_{SS}h_{\rm cap}
- h_{\rm cap}^2/k_{\rm tmp}+\phi=0,\qquad
h_{\rm cap}(T,S)=h_{\rm cap}(t,\bar S)=\alpha .
\tag{15.7}
$$

Far below the trigger use the no-trigger boundary $\chi'=\chi^2/k_{\rm tmp}-\phi$, $\chi(T)=\alpha$. In the backward numerical solution the spatial diffusion term is averaged across consecutive time levels. The nonlinear squared-cost term uses the already computed level. If $\alpha\ge\sqrt{k_{\rm tmp}\phi}$, comparison gives $\chi(t)\le h_{\rm cap}(t,S)\le\alpha$, hence faster buying at equal time and balance, with equality throughout at the threshold. In 1,000 simulated days starting at 20, trigger 20.10 and daily standard deviation 0.10, speed initially exceeded the ordinary schedule and later fell below it because fewer shares remained. [C7 pp. 156–158; C7 pp. 160–162]

A forecast changes the expected return to carrying a share. For a long position $q$, deterministic price drift $\mu_t$ reduces the running cost of holding shares by $\mu_t q$. Completing the square in $\gamma\sigma_t^2q^2/2-\mu_tq$ gives a quadratic charge around the desired holding $q_{\rm aim}(t)=\mu_t/(\gamma\sigma_t^2)$, for risk aversion $\gamma>0$ and deterministic volatility $\sigma_t>0$. The shadow price of trading therefore evolves as $\dot p_t=\gamma\sigma_t^2(q_t-q_{\rm aim}(t))$. The initial inventory and endpoint $q_T=0$ still bind. With constant drift and volatility, subtracting the desired holding reduces the problem to a transition from $q_0-q_{\rm aim}$ to $-q_{\rm aim}$. A sufficiently valuable forecast can induce purchases during liquidation if the mandate permits them. [G5 pp. 91–94; C7 pp. 166–167]

For a risk-neutral seller with constant drift $\mu$, no permanent impact, quadratic speed cost $k_{\rm tmp}u^2$ and compulsory completion, the path minimizes $\int_0^T(k_{\rm tmp}\dot q_t^2-\mu q_t)dt$. Hence $2k_{\rm tmp}\ddot q_t=-\mu$. Matching both endpoints gives $q_t=(T-t)[q_0/T+\mu t/(4k_{\rm tmp})]$. If $\mu>4k_{\rm tmp}q_0/T^2$, the unconstrained trader buys initially despite starting long. This provides a direct test of whether an unrestricted schedule can serve a sale-only mandate. [C6 pp. 152–153]

For a buyer anticipating appreciation $a_{\rm sig}$ over $T_{\rm sig}$, expected appreciation by $t$ is approximately $d_{\rm sig}t$ when the horizon is short, with $d_{\rm sig}=a_{\rm sig}/T_{\rm sig}$. Minimize $\int(k_{\rm tmp}v^2+d_{\rm sig}tv)dt$ subject to buying $Q$. Equal marginal costs give $v(t)=Q/T+d_{\rm sig}(T/2-t)/(2k_{\rm tmp})$. If the last planned purchase had positive speed, extending the finish slightly would save more temporary cost by moving some final shares into that interval than it would add in waiting cost. At the earliest optimal free finish the speed reaches zero, $v(T)=0$, so $T^*=\sqrt{4k_{\rm tmp}Q/d_{\rm sig}}$. Bouchaud’s local marginal impact coefficient equals $2k_{\rm tmp}$. The book’s Eq. 21.12 implies this rate but its stated free horizon leaves positive terminal speed. Check $T^*\ll T_{\rm sig}$. Longer execution for larger orders produces square-root *final* displacement without specifying an intermediate impact path. [B21 pp. 391–393; G5 pp. 91–94]

For net external buying $y_t$ (§7.8) and own sale speed $u=-v$, the reference drifts at $\eta_{\rm perm}(y_t-u)$. Maximize final marked wealth less $\alpha q_T^2$ and running charges $\phi q_t^2$, absorbing a common half-spread on all sales into the per-share mark. Surplus $h=h_0+qh_1+q^2h_2$ gives $u^*=-(\eta_{\rm perm}q+h_q)/(2k_{\rm tmp})$. The quadratic coefficient obeys the no-signal equation. The linear coefficient accumulates expected $\eta_{\rm perm}y$, discounted at no-signal speed per remaining share, $-(\eta_{\rm perm}+2h_2)/(2k_{\rm tmp})$, and vanishes at expiry. At compulsory completion this gives [C7 pp. 163–166; C7 pp. 169–170; LA pp. 281–284]

$$
u_t^*=\omega_q\coth\!\big(\omega_q(T-t)\big)q_t
-\frac{\eta_{\rm perm}}{2k_{\rm tmp}}\int_t^T
\frac{\sinh(\omega_q(T-\tau))}{\sinh(\omega_q(T-t))}
\mathbb E[y_\tau\mid\mathcal F_t]\,d\tau .
\tag{15.8}
$$

Given information $\mathcal F_t$, the kernel weights each predicted drift by the fraction of a marginal share still held then. As $\phi\to0$, it becomes $(T-\tau)/(T-t)$ and baseline speed $q_t/(T-t)$. Positive net buying slows a seller. In the symmetric mean-reverting model expected flow is $y_te^{-k_y(\tau-t)}$ at decay rate $k_y$; independent marks of equal finite mean on both sides preserve it, though speed dispersion changes. For sale-only mandates impose $u\ge0$ inside the optimization and stop at zero, since an immediate sale removes a share that might have received a better price later. [C7 pp. 165–170; C7 p. 177; LA pp. 282–284]

Changing liquidity, volatility or preferences can justify rescheduling. In infinite-horizon liquidation, increasing absolute risk aversion makes a seller accelerate after a gain; decreasing absolute risk aversion reverses the effect. Transient impact requires past executions and recovery, the round-trip test (§8.8) and observed parent decay (§8.3). Dark matching permits slower lit sales initially but leaves more to sell late if no match arrives (§17.8). [G7 pp. 121–126; C7 pp. 154–155; C7 pp. 170–171; C7 pp. 175–176]

For dark posting $z\le q$, opposing size $U$ behind $K$ shares of better priority gives fill $F=\min(z,(U-K)^+)$. Independent opportunities of rate $\lambda_D$ add $\max_z\lambda_D\mathbb E[h(t,q-F)-h(t,q)]$. Post the balance if less inventory always helps; persistent priority makes $K$ a state. With full fills and constant drift $\mu$, waiting earns $\mu q$. For quadratic $h=h_0+h_1q+h_2q^2$, $h_2<0$, leave the maximizer over residual holdings in $[0,q]$, and sell lit at interior speed $-(h_1+2h_2q)/(2k_{\rm tmp})$. Zero drift gives $h_1=0$ and full posting. Positive drift can justify keeping shares. [C7 pp. 170–174; C7 pp. 176–177; G7 pp. 124–126]

## 15.6 When should the trader rest, route or cross to catch up?

Take one-share sales, full spread $s$ and ask distance $\delta^a$ with intensity $A^ae^{-\kappa\delta^a}$ ($A^a$ is the at-mid rate, $\kappa$ its depth sensitivity). Crossing gets $S-s/2$. At expiry selling remaining $q$ costs $\ell_{\rm end}(q)=qs/2+\alpha q^2$ against mid. Waiting costs $\phi q^2$ per unit time. These cash flows specialize the intervention rule of §13.7. [C8 pp. 189–192; G7 pp. 124–126]

Let $h_q(t)$ denote the surplus at integer holding $q$ in this section, and $d_q=h_q-h_{q-1}$ the value of retaining the marginal share. Crossing gives surplus $h_{q-1}-s/2$, hence $d_q\geq-s/2$, with equality at intervention. The best resting ask is $1/\kappa+d_q$, so its lower bound is $1/\kappa-s/2$ whenever the continuous-depth model applies. If the only additional charge on a terminal block is its impact, the model permits the desk to sell the remaining shares one at a time just before expiry. Those individual trades pay the half-spread and escape the block surcharge. Thus $h_q(T^-)=-qs/2$ even though $h_q(T)=-\ell_{\rm end}(q)$. This jump requires the ability to take successive units at the same bid without exhausting its depth. For a two-tick spread there is only one permissible quote strictly between the best bid and ask. In that setting, the relevant comparison in §13.7 uses the fill rate at each feasible tick and the actual cost of taking depth. [C8 pp. 190–193; G7 pp. 125–126]

Set $w_q=\exp(\kappa h_q)$, $b_s=\exp(-\kappa s/2)$ and $a_F=A^a/e$. For $q\geq1$ the two available actions give [C8 pp. 191–194]

$$
\max\left\{\dot w_q-\kappa\phi q^2 w_q+a_F w_{q-1},\quad b_s w_{q-1}-w_q\right\}=0,
\qquad w_0=1,\quad w_q(T^-)=b_s^q .
\tag{15.9}
$$

With one share and $\tau=T-t$, continuation gives $w_1=b_se^{-\kappa\phi\tau}+[a_F/(\kappa\phi)](1-e^{-\kappa\phi\tau})$. Post until filled or just before expiry if $\phi<a_F/(\kappa b_s)$; cross immediately if greater; either action attains the value at equality. At $\phi=0$, $w_1=b_s+a_F\tau$. For two shares passive flow becomes $a_Fw_1$, holding cost quadruples and the boundary is $b_sw_1$. Work backward for each inventory in turn. [C8 pp. 192–196]

With ten shares, one minute, $A^a=50$ per minute, $\kappa=100$ per dollar, half-spread half a cent and $\phi=10^{-4}$, sell four at once, then offer a share about $0.007$ above mid. Still holding six at 40 seconds triggers another sale. A fill permits a wider next quote. Increasing $\phi$ brings sales forward; proceeds per share approach minus the half-spread relative to arrival, with less dispersion. [C8 pp. 195–198]

To track prescribed $q^*(t)$, replace $\phi q^2$ by $\phi(q-q^*(t))^2$. Finishing early still costs $\phi\int_t^T q^*(u)^2du$; change the zero-inventory boundary accordingly. Being ahead permits a higher ask and falling behind encourages crossing. In 10,000 one-minute, ten-share simulations with a front-loaded target, 4.36 sales on average crossed, mostly in the first ten seconds. The tracking weight was $10^{-3}$ and the target’s own urgency $10^{-5}$. [C8 pp. 198–200]

The schedule fixes slice time and quantity; the limit determines eligible venues. A router can split an aggressive slice before exhausting one price level (§17.5), subject to observation, computation and transit delays. For resting orders compare quantity ahead and expected consumption (§13.8). Actual fills determine the next residual. [L1 pp. 62–65; G7 pp. 121–122; G7 pp. 125–126; C8 pp. 198–200]

## 15.7 Which volume curve applies to this trading day?

Investors seeking counterparties and informed traders seeking lower impact congregate at scheduled events. Which venue controls the reference matters: after MiFID, primary European exchanges retained important closing and derivatives settlements. In August 2012 fixing auctions took 22% of Euronext’s CAC 40 volume versus 11% of FTSE MIB volume on Borsa Italiana, each relative to primary-market turnover. [L2 pp. 117–119; L2 pp. 129–131]

Reliance Industries volume rose at the start of India’s final half-hour VWAP window. Hong Kong instead took the median of five prices fifteen seconds apart during the final minute. CNOOC volume spiked at the first four; waiting for the fifth risked missing the close. The study reports 17% of Hong Kong turnover in the last fifteen minutes, a quarter of it in the final minute. [L2 pp. 129–133]

In Total SA ten-minute euro turnover, January 2006–July 2011, the US opening and release peaks shifted an hour earlier in Paris when daylight-saving dates differed. On 36 US holidays even French morning volume fell. US participants, price discovery and arbitrage all contribute; employment releases produced larger initial peaks than manufacturing releases. Euro Stoxx 50 settlement at 11:50–12:00 and CAC 40 settlement at 15:40–16:00 concentrated cash-hedge unwinds on Euronext. Unfilled opening orders and restrictions on routing near fixings also favored the primary. [L2 pp. 133–139; L2 pp. 140–143]

Estimate an event-by-time effect added to the intraday profile, scaled by month, year and random volume. Normalize the aggregate random factor to unit expectation and monthly factors to sum to one; summing slots identifies annual volume and its monthly allocation. Total SA’s January 2007–June 2012 Friday noon peak came from certain expiries. Pooling all Fridays overestimates ordinary flow and understates expiry VWAP weights. [LA pp. 302–304; L2 pp. 137–139; G4 pp. 83–87]

## 15.8 What changes when the target is a rate or a cumulative quantity?

A dealer with $q_0>0$ shares may sell a fixed fraction of outside market activity until the shares are gone. Alternatively, the client can fix a deadline and ask the dealer to keep close to a participation target along the way. These mandates lead to different controls. Let $r>0$ be the *magnitude* of target participation and $u_t=-v_t$ the sale speed. If the denominator is outside flow, a sale at $r$ times that flow is the fraction $r/(1+r)$ of the combined flow. Total eligible volume weights VWAP. Outside sell-initiated volume measures other traders competing to hit bids. Buy-initiated volume minus sell-initiated volume can forecast a price change. A contract or model must specify which of these it uses. [C9 pp. 203–207; C9 pp. 224–225; G4 pp. 74–75; G4 pp. 79–80]

For a fixed participation and free completion time, take flat outside market rate $V>0$ and convex cost per unit of market volume $L(\rho)=\eta_{\rm ex}|\rho|^{1+\phi_L}$ with $\phi_L>0$. Completion takes $T=q_0/(rV)$. Integrating execution cost gives $TVL(-r)=\eta_{\rm ex}q_0r^{\phi_L}$. Remaining shares decline linearly, so their integrated square is $q_0^2T/3$. With absolute risk aversion $\gamma$ and price volatility $\sigma$, the rate-dependent certainty-equivalent loss and its unique minimum are

$$
J(r)=\eta_{\rm ex}q_0r^{\phi_L}+\frac{\gamma\sigma^2q_0^3}{6rV},
\qquad r^*=\left(\frac{\gamma\sigma^2q_0^2}{6\eta_{\rm ex}\phi_L V}\right)^{1/(1+\phi_L)}. \tag{15.10}
$$

The derivative balances the marginal cost of faster trading against the fall in inventory risk. More risk aversion, volatility or inventory raises the chosen fraction. More outside volume lowers that fraction while raising shares sold per unit time. A desk can invert (15.10) to infer the risk aversion implicit in a client's requested rate under these assumptions. Linear permanent impact costs the same for all completing schedules here. [G4 pp. 74–78]

The cost exponent matters when inferring a client's risk tolerance. Guéant's example uses 200,000 shares, four million shares of daily volume, daily volatility of €0.60 per share and $\eta_{\rm ex}=0.1$. At $\gamma=10^{-7}$ per euro, the stated quadratic cost ($\phi_L=1$) gives $r^*=\sqrt{0.0006}=2.45\%$. Table 4.1 reports 6.7%. That figure follows from a cubic cost ($\phi_L=2$), for which $r^*=\sqrt[3]{0.0003}=6.69\%$. The table and its stated calibration therefore imply different participation rates for the same client. [G4 pp. 76–78]

For a fixed deadline let $\mu^-_t$ be outside aggressive sale volume per time, observed and Markov, independent of the price Brownian motion. A market sale adds $(S_t-k_{\rm tmp}u_t)u_t\,dt$ to cash and depresses the midpoint by $\eta_{\rm perm}u_t\,dt$ before price noise. Maximize expected terminal cash plus $q_TS_T-\alpha q_T^2$, less the running charge $\varphi_R\int_0^T(u_s-r\mu^-_s)^2ds$. Write the value as cash plus marked inventory plus surplus $h$. Selling a little faster costs temporary impact, changes the marked value of the remaining shares and removes inventory worth $h_q$ per share. Differentiating the resulting quadratic gives $2(k_{\rm tmp}+\varphi_R)u=2\varphi_R r\mu^-_t-\eta_{\rm perm}q-h_q$. [C9 pp. 205–208]

The terminal surplus is quadratic in shares and the Bellman equation preserves that degree. Write $h=h_0+h_1q+h_2q^2$. On the branch $\alpha>\eta_{\rm perm}/2$, set $\tau=T-t$ and $\zeta_R=(k_{\rm tmp}+\varphi_R)/(\alpha-\eta_{\rm perm}/2)$. The quadratic coefficient satisfies $h_2+\eta_{\rm perm}/2=-(k_{\rm tmp}+\varphi_R)/(\tau+\zeta_R)$. The linear coefficient integrates the expected future sell rate. Inserting both in the first-order condition gives

$$
u_t^*=\frac{q_t}{\tau+\zeta_R}
+\frac{\varphi_R r}{k_{\rm tmp}+\varphi_R}
\left(\mu^-_t-\frac{\int_t^T\mathbb E_t[\mu^-_s]ds}{\tau+\zeta_R}\right). \tag{15.11}
$$

Here $\mathbb E_t$ uses information available at $t$. Under compulsory completion $\zeta_R\to0$. An unusually busy market accelerates sales to the extent that its current rate exceeds the forecast average over the remaining interval. Constant flow then gives uniform sales. Making tracking exact first, with finite terminal penalty, can instead leave a shortfall or produce excess sales. The two promises agree path by path only when realized target volume equals the order. [C9 pp. 207–214]

AAPL volume measured in ten- and thirty-second windows on January 5, 2011, from 10:00 to 10:30 showed short bursts. Suppose Poisson arrivals of intensity $\lambda_\mu$ raise the sale rate by independent positive amounts of mean $\bar j_\mu$ and it decays between arrivals at rate $\kappa_\mu>0$. Conditional mean flow moves exponentially from its observed value toward $\lambda_\mu\bar j_\mu/\kappa_\mu$. Thus (15.11) is affine in current rate and shares. In a simulation prioritizing full completion, with a target of 5% of expected horizon volume, the mean time-series correlation of own speed and outside rate over 10,000 paths was 0.88. Deviations grew near expiry as the dealer met its quantity obligation. The average per-share difference from VWAP was about $-0.00014$ with standard error $0.0003$ in the model's price units. Tracking a trading rate leaves both fill-price and benchmark risk on individual paths. [C9 pp. 210–216]

A cumulative mandate instead charges $\varphi_C\int_0^T(q_0-q_s-rV^-_s)^2ds$, where $V^-_s$ is cumulative outside sell volume. Missing a burst leaves a quantity deficit that persists even if subsequent instantaneous speeds match. The first-order condition now reads $2k_{\rm tmp}u=-(\eta_{\rm perm}q+h_q)$ because the running tracking error depends on holdings. Collecting the quadratic terms gives a Riccati equation with constant forcing $-\varphi_C$. Its hard-completion solution gives a liquidation speed proportional to inventory, with a correction obtained by integrating the *linear* coefficient's forcing, the projected target holdings. For $\xi_C=\sqrt{\varphi_C/k_{\rm tmp}}$,

$$
u_t^*=\xi_C\coth(\xi_C\tau)q_t-
\xi_C^2\int_t^T
\frac{\sinh(\xi_C(T-s))}{\sinh(\xi_C\tau)}
\left(q_0-r\mathbb E_t[V^-_s]\right)ds. \tag{15.12}
$$

A higher forecast cumulative volume lowers desired remaining inventory, raising current sale speed. If market orders add independent sizes directly to cumulative volume at Poisson times, current volume suffices to forecast future cumulative sales. If those arrivals instead raise a persistent rate and volume integrates that rate, two days with the same sales so far can demand different speeds. The current rate then also belongs in the state. [C9 pp. 216–224]

Allowing all aggressive orders to move price adds $\eta_{\rm perm}(\mu^+_t-\mu^-_t)q$ to the surplus equation, where $\mu^+$ is outside aggressive buying. Expected net buying makes retained shares more valuable and slows a seller. An early imbalance has greater weight because it affects more subsequent execution prices. The current participation incentive still uses gross outside sells. With exponential utility and deterministic target flow, weighting squared speed error by the magnitude of continuation utility preserves cash separability. The reduced surplus equation then adds the usual inventory-risk charge $\gamma\sigma^2q^2/2$. Risk aversion changes the inventory liquidation term and the weights on future participation. As $\gamma\to0$ the inventory charge vanishes and the risk-neutral control returns. [C9 pp. 224–231]

Four variants delimit what a dealer can reuse. An explicit running inventory charge adds its coefficient to the risk forcing even for a risk-neutral seller. On an acquisition order, cumulative shares bought are compared with a fraction of outside purchases and the residual purchase at expiry enters as a cost. If the rate denominator includes one's own sales, the tracking error becomes $(1-r)u-r\mu^-$, changing both the effective target and penalty. If both sides move price while the mandate tracks cumulative sales, the surplus equation has both the signed-flow value of retained inventory and the squared cumulative quantity gap. One cannot substitute the current outside sale rate for either state. [C9 pp. 232–233; C9 pp. 217–218; C9 pp. 224–225]

## 15.9 How does a close or VWAP benchmark change the risk?

Selling one share now removes its exposure to subsequent price changes for a dealer judged against arrival. For a dealer judged against the close, the same sale *creates* exposure. A higher close makes that completed sale look worse. Let $z_{\rm close}\le0$ denote a signed sale quantity committed in advance to the closing auction. Immediately before it, $q(T)=-z_{\rm close}$. The closing price in the model is the last continuous midpoint plus auction impact and independent Gaussian noise. The auction block executes at that very reference price, leaving the shares sold earlier exposed to the difference. Integration by parts gives a continuous price-noise term $-\sigma\int_0^T(q_0-q_t)dW_t$. Holding the auction commitment fixed, its auction-impact and noise contributions are independent of the intraday schedule. The schedule therefore minimizes

$$
\int_0^T\left[V_t^{\rm mkt}L\left(\frac{\dot q_t}{V_t^{\rm mkt}}\right)
+\frac{\gamma\sigma^2}{2}(q_0-q_t)^2\right]dt. \tag{15.13}
$$

Replace time by $T-t$, holdings by $q_0-q(T-t)$ and volume by $V^{\rm mkt}_{T-t}$. This gives the arrival-price liquidation of $q_0+z_{\rm close}$ shares down to zero. Reading that trade list backwards puts the aggressive part closer to the benchmark. For a sale of 250,000 shares with 50,000 reserved for auction, higher risk aversion postpones more of the 200,000 continuous shares. Choosing the block itself needs a forecast of auction liquidity and a view of how much the client can contribute to the fixing. Selling everything in the auction mechanically matches the print even when the client moves it substantially. [G4 pp. 67–73; L2 pp. 117–119]

VWAP gives each later price change a weight equal to the fraction of benchmark volume still to come. Let $M_t=\int_0^t V_s^{\rm mkt}ds$ denote cumulative outside market volume and $F_t=M_t/M_T$. With a known positive volume profile, model VWAP is $\int_0^T S_t\,dF_t$. Integration by parts makes the price-noise exposure of proceeds less $q_0$ times this benchmark equal to $\sigma[q_t-q_0(1-F_t)]$ per unit Brownian shock. Without permanent impact, holding $q_t=q_0(1-F_t)$ eliminates that exposure. Its signed participation is constant at $-q_0/M_T$. Jensen's inequality applied to trading cost with weights $dF_t$ gives a lower bound $M_T L(-q_0/M_T)$ for every completing path. Constant participation reaches it, so the cheapest path also has zero benchmark variance. When market volume is constant, this schedule trades uniformly in time. [C9 pp. 203–205; G4 pp. 79–82]

Permanent impact changes the reference itself. Earlier sales depress prices on more of the volume entering VWAP. Write $p_t$ for marginal execution cost and $H_{\rm ex}$ for the conjugate of $L$ from §15.3. In addition to ordinary temporary cost and squared benchmark exposure, the loss contains $-\eta_{\rm perm}q_0\int_0^T(q_0-q_t)dF_t$. Differentiating in holdings and speed yields the boundary-value system

$$
\dot p_t=\gamma\sigma^2[q_t-q_0(1-F_t)]+\eta_{\rm perm}q_0\dot F_t,
\qquad \dot q_t=V_t^{\rm mkt}H'_{\rm ex}(p_t),
\qquad q(0)=q_0,\quad q(T)=0. \tag{15.14}
$$

Greater early sales improve performance relative to the affected benchmark, at the expense of higher temporary cost and tracking risk. This calculation neglects the trader's own volume in benchmark weights. The source distinguishes including own trades in the *volume measure* from their effect on the *price* of other trades. [G4 pp. 80–83]

In a live VWAP mandate the denominator $M_T$ becomes known only after the window closes. The exact tracking schedule derived above therefore requires a volume forecast, even at a desk that observes every trade as it happens. For BNP Paribas on Euronext in June 2015, five-minute volumes excluding auctions and special days produced a mean curve with a midday lull. On June 19 a concentrated burst occurred between 11:50 and noon as index derivatives settled. Applying the ordinary curve to that day would underweight prices in the settlement window even if the forecast of total turnover were accurate. That explains why §15.7's event classification changes an execution benchmark as well as expected trading costs. [G4 pp. 83–87; L2 pp. 137–143]

Guéant's account of Konishi gives a different reason to depart from expected volume. Allow volume and price volatility $\sigma_t$ to be stochastic, set execution costs and impact to zero, and choose the entire schedule in advance. Under conditions permitting the variance to be written as $\int_0^T\mathbb E[\sigma_t^2(q_t-q_0(1-F_t))^2]dt$ (for example, external volume and volatility jointly independent of the driving price Brownian motion), differentiating the integrand in deterministic $q_t$ gives

$$
q_t^*=q_0\frac{\mathbb E[\sigma_t^2(1-F_t)]}{\mathbb E[\sigma_t^2]}
=q_0(1-\mathbb E[F_t])-q_0\frac{\operatorname{Cov}(\sigma_t^2,F_t)}{\mathbb E[\sigma_t^2]}. \tag{15.15}
$$

If high variance coincides with a larger fraction already traded, a seller should have fewer shares left at that time. The covariance involves the *fraction of final volume* and the current variance, so a correlation of raw volume with price changes alone cannot establish the adjustment. Dynamic extensions condition the target on what has been learned about final volume. A client bears the residual slippage in an agency execution. Guaranteeing the benchmark transfers that exposure to the dealer, which makes its price a separate question for chapter 16. [G4 pp. 87–90; C9 pp. 203–205]

## 15.10 Across the five books

**Overlap.** Harris’s broker buys sooner when anticipated index demand raises the cost of delay. With deterministic volume, Brownian news and linear temporary price impact, Bouchaud’s local-impact model, Cartea’s hard deadline and Guéant’s quadratic cost yield the same hyperbolic path after matching coefficients. A fixed half-spread adds the same total cost to every monotone path. Lehalle and Laruelle’s slot recurrence allows volume and volatility to vary across that path. [H2 pp. 17–19; H21 pp. 436–438; B21 pp. 387–391; C6 pp. 141–148; G3 pp. 47–55; LA pp. 274–280]

**Extension.** In Guéant’s deterministic-liquidity model, bounded positions permit a change of measure under which no adapted schedule can beat the deterministic optimum. Cartea’s price barrier, predictable order flow and uncertain passive fills give the desk new information about its deadline, future price or remaining inventory. These observations can change the optimal child even when the parent benchmark is fixed. [G3 pp. 55–58; G7 pp. 121–129; C7 pp. 154–170; C8 pp. 189–200; L3 pp. 197–201]

**Disagreement and gaps.** An arrival-price seller removes exposure by selling early; a close-benchmarked seller thereby exposes completed shares to the closing move. Waiting can itself move the auction, as index reconstitutions illustrate. Schedule sensitivity also depends on impact: a fast latent-book sweep costs chiefly according to cumulative size, while a decaying linear kernel prices the timing of each share even with no forecast or inventory penalty. [H23 pp. 486–487; B10 pp. 200–202; B21 pp. 387–393; G4 pp. 65–73; G4 pp. 79–83; L3 pp. 227–233]

## 15.11 Summary for the market maker

- Learn the reason for the trade and how long the opportunity can last. Expose enough size to potential counterparties to make search worthwhile, and price the information that exposure gives rivals. (§15.1)
- Agree on the reference price, finish condition and who bears execution risk before choosing a schedule. Use a range of admissible positions when several paths fit the underlying liquidity estimates. (§15.2)
- Value a faster sale by the remaining price risk it removes. Charge both execution impact and the cost of the inventory carried over time. (§15.3)
- Check whether the remaining market volume can accommodate the order at the permitted speed. Recalculate portfolio risk when selling one name changes the urgency of selling another. (§15.4)
- Change the parent schedule when the observation changes a future execution price, feasible time or risk. Price changes alone provide no such benefit in the constant-coefficient martingale model. (§15.5)
- Compare the proceeds of crossing now with the conditional value of resting and possibly missing. Apply the comparison to the actual remaining shares after every fill. (§15.6)
- Use the event calendar in §15.7 to forecast available volume. Distinguish a target share of current flow from a target share of volume accumulated by a deadline. (§15.8)
- For close or VWAP instructions, keep track of the benchmark exposure already acquired through completed fills. Include the trade's potential effect on the price against which it will be measured. (§15.9)
