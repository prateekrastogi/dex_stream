# Chapter 11: Mathematical tools

*Sources: H13, B5, B9, BA, C2, C5, CA, G3, G5, G6, G8, G10 (via GPR), G11 (via GLF), GA (via WUT and WAR), GB (via BV, SUB, ROC, GEX and GLP), L3*

A dealer can sell unwanted inventory at the bid or improve its ask and wait. To choose, it needs a price for bearing risk, a law for the next fill and the value of the choices that fill will leave open. Chapter 10 measured the outcome of a specified policy. Here the desk chooses among policies. [H13 pp. 283–286; C5 pp. 102–107; C5 pp. 113–116; G3 pp. 47–49]

## 11.1 How much certain cash is an inventory gamble worth?

Two policies with the same expected proceeds can expose a dealer to different losses. For a finite set of final wealth levels $x_i$ with probabilities $p_i$, expected utility ranks policies by $\sum_i p_i u(x_i)$, where $u$ values certain wealth. Guéant’s appendix A is unreadable. Wolitzky’s lectures supply the preference theory, and the surviving book chapters apply it to liquidation and block prices. [WUT pp. 12–16; WAR pp. 5–6; G3 pp. 47–49]

This representation requires complete, transitive, continuous preferences over lotteries and *independence*. Mixing two lotteries with the same third lottery, using the same positive weight below one on the originals, preserves their ordering in both directions. Their common utility contribution cancels. A trader who strictly prefers a fifty-fifty lottery to either certain endpoint violates the rule, because a weighted mean lies between its endpoints. This preference axiom permits statistically dependent fills and news. The resulting utility scale is unique up to adding a constant and multiplying by a positive factor. [WUT pp. 12–21]

For increasing $u$, the certainty equivalent of random terminal wealth $W$ solves $u(\mathrm{CE}_u(W))=\mathbb E[u(W)]$. Concavity and Jensen’s inequality make the premium for eliminating risk, $\mathbb E W-\mathrm{CE}_u(W)$, nonnegative. Add a small centered bounded risk $Y$ to wealth $x$. Taylor expansion gives an expected utility change $u''(x)\operatorname{Var}(Y)/2$ to second order. A small certain premium costs its amount times $u'(x)>0$. Equating the two gives the local premium $A_u(x)\operatorname{Var}(Y)/2$, where $A_u(x)=-u''(x)/u'(x)$ is the Arrow–Pratt coefficient of absolute risk aversion. A weakly larger coefficient at *every* wealth gives a weakly lower certainty equivalent for every admissible lottery. [WAR pp. 5–8]

Absolute risk aversion concerns a fixed cash exposure. At positive wealth $x$, relative risk aversion $R_u(x)=xA_u(x)$ concerns a proportional exposure. With decreasing relative risk aversion, a multiplicative gamble accepted at one wealth is also accepted at any higher wealth. For exponential utility $u(x)=-e^{-\gamma x}$, $A_u=\gamma>0$ is constant. Adding the same cash to every outcome multiplies expected utility by the same positive factor for every strategy. Policy rankings survive a cash shift provided financing or other constraints leave the admissible trades unchanged. [WAR pp. 7–8; WAR p. 11; C2 pp. 32–34; G3 pp. 47–49; H13 pp. 283–284]

For exponential utility the exact cash equivalent is $-\log\mathbb E[\exp(-\gamma W)]/\gamma$ whenever the expectation is finite and positive. Suppose $W$ is normal with mean $\mu_W$ and variance $v_W>0$. Multiplying its density by $\exp(-\gamma W)$ completes a square. For a realization $x$, the exponent becomes $-(x-\mu_W+\gamma v_W)^2/(2v_W)-\gamma\mu_W+\gamma^2v_W/2$. Integrating the shifted normal density leaves only the last two constant terms in the log expectation. Consequently $\mathrm{CE}_u(W)=\mu_W-\gamma v_W/2$. The same expression holds for deterministic wealth with $v_W=0$. Without normality the logarithmic expression still applies, but the mean and variance alone need not determine it. This distinction matters as soon as the terminal position depends on which orders happened to fill. [G3 pp. 47–49; C2 pp. 32–34; WAR pp. 5–8]

In §9.2 one inventory faces one normal shock. Under gradual liquidation every remaining share faces another shock before the next sale. Slowing the sales can save execution cost while increasing the risk premium (§11.2). This also gives the maximum total bid for a block. If declining leaves sure cash $X_0$ and liquidation would yield terminal cash $X_T$ before payment, the bid equals the best admissible certainty equivalent of $X_T-X_0$. Paying that price subtracts exactly that amount from every policy’s cash equivalent (§16.3). [C2 pp. 32–34; G3 pp. 47–49; G8 pp. 149–151]

## 11.2 When can a mean and a variance describe the risk?

How long will a bid queue last, and how much price risk will a purchased share bear? Both can be studied with transforms. The queue’s lifetime is random. The liquidation calculation below fixes the inventory schedule before prices move. [B5 pp. 84–86; BA pp. 423–426; G3 pp. 47–49]

Start with $k$ lots at one price. Independent Poisson clocks add one lot at rate $\lambda$ and remove one at total rate $\omega$, including executions and cancellations. Both rates are constant while the queue is positive. Let $\tau_k$ be its first emptying time, and let $F_k(z)=\mathbb E[e^{-z\tau_k}]$ at inverse-time argument $z>0$. Each possible first event contributes its rate times the probability of no earlier event. An arrival at time $u$ therefore contributes $\lambda e^{-(\lambda+\omega)u}du$. Discount that time by $e^{-zu}$ and restart the clock from $k+1$. Integrating over $u$ gives the multiplier $\lambda/(z+\lambda+\omega)$. The same argument for a departure gives the other term in the recursion [B5 p. 84; BA pp. 423–426]

$$
(z+\lambda+\omega)F_k(z)=\lambda F_{k+1}(z)+\omega F_{k-1}(z),
\qquad F_0(z)=1.
$$

With net outflow $g=\omega-\lambda>0$, the queue empties almost surely. To empty from $k$, the queue must first hit $k-1$, then $k-2$, and so on to zero. At each first hit, the memoryless event clocks restart with the same rates. Until the next lower level is reached, translating the starting level by one gives the same passage law. This makes the successive durations independent and identically distributed, including the time spent on upward excursions. Thus $F_k(z)=A(z)^k$, where $A=F_1$. At zero, $F_k^{(j)}(0)=(-1)^j\mathbb E[\tau_k^j]$ for finite moments. Differentiating $\log F_k=k\log A$ instead gives cumulants. In particular, mean and variance both grow linearly with starting depth, as found in §6.4. [B5 pp. 84–86; BA pp. 426–427]

What grows smaller is the dispersion *relative to the mean*. Write $c_j=(-1)^j(d^j/dz^j)\log A(z)|_{z=0^+}$ for the $j$th one-level cumulant. The minus sign at odd orders comes from discounting time by a negative exponent. Subtract the mean $kc_1$ and divide the waiting time by $\sqrt{k}$. Centering removes the first cumulant. Dividing by $\sqrt{k}$ multiplies the $j$th cumulant by $k^{-j/2}$, leaving $k^{1-j/2}c_j$ for $j\geq2$. The variance stays at $c_2$. Every higher term in this model vanishes as $k$ grows. This is the central limit theorem for the sum of the independent passage times. It gives a Gaussian approximation to fluctuations of order $\sqrt{k}$ about the mean. Its argument relies on the passage law at a fixed excess departure rate. [B5 pp. 85–86; BA pp. 426–427]

The same clocks with equal arrival and departure rates give a different answer. The queue still empties almost surely, but its upward excursions have no downward drift to shorten them. Its waiting-time density falls as time to the power $-3/2$, and its mean is infinite. A transform detects this problem before a spurious expected waiting time enters a quoting rule. For a density with tail $a_\tau u^{-1-\beta_\tau}$, positive amplitude $a_\tau$ and $0<\beta_\tau<1$, subtract one from the transform and change variable to $v=zu$ in the tail integral. The leading term is $a_\tau\Gamma(-\beta_\tau)z^{\beta_\tau}$, where $\Gamma$ is the gamma function. Its slope diverges at zero. A noninteger tail exponent between two successive integers gives ordinary moment terms through the lower integer order, followed by a fractional power whose next integer derivative diverges. Integer exponents can produce a logarithm. The balanced queue supplies the concrete case $\beta_\tau=1/2$. [B5 p. 86; BA pp. 427–428]

For a predetermined liquidation reaching zero inventory at time $T$, with deterministic market volume and finite total execution cost, Guéant obtains an *exact* Gaussian law for terminal cash $X_T$. Once the path of shares $q_t$ is fixed, the random part of cash is $\sigma\int_0^Tq_t\,dW_t$, with Brownian price news $W_t$ and constant volatility $\sigma$. Its variance is $\sigma^2\int_0^Tq_t^2dt$. The Gaussian log transform ends at the quadratic term even for a short schedule. This supplies the variance needed for the exact certainty equivalent in §11.1. An inventory path chosen by future fills requires a fresh argument before applying this calculation. [G3 pp. 47–49; BA pp. 426–427]

The Laplace transform discounts elapsed time at a fixed starting depth. Its expectation refers to the model distribution. A sample mean estimates it from observed queue lifetimes. A generating function over $k$ sums over starting depths instead. The book’s glossary also uses one symbol for both ask-first depletion and the next buy trade. Estimating either probability requires specifying which event the feed records. [BA p. 426; BA pp. 434–440]

For state-dependent removal rates the next downward passage still permits first-event conditioning, but its law differs by starting depth. Lehalle and Laruelle find that own-depth rates improve the second queue’s distribution, and conditioning on neighboring queues helps at the first and third levels (§6.7). A single-queue state can then omit information needed at a restart, and the power $A^k$ can fail. [L3 pp. 220–224; BA pp. 423–427; B5 pp. 84–86]

## 11.3 What can change between one decision and the next?

The dealer holds its pre-event inventory through each price shock. Its information $\mathcal F_t$ grows with observations. A predictable exposure uses information available immediately before the event on which it pays. A stopping time is a decision time whose occurrence by a given date is knowable from the information then available. [CA pp. 296–300; C5 pp. 104–106; GLF pp. 4–5]

Consider continuous news first. Standard Brownian motion $W_t$ starts at zero, has continuous paths, and its increment over an interval of length $h$ is independent of the past and normal with mean zero and variance $h$. For a piecewise constant exposure $g$, gains are the sum of each position at the start of its interval times the subsequent increment of $W$. Each product has conditional mean zero. In the square of the sum the cross terms also have zero expectation, by conditioning at the start of the later interval. Each squared term contributes expected squared exposure times interval length. Taking the mean-square limit defines the cumulative gain $M_t^g$ for a predictable exposure $g_s$. The equality of its expected square to the accumulated expected squared exposure is the Itô isometry. [CA pp. 296–299]

$$
M_t^g=\int_0^t g_s\,dW_s,\qquad
\mathbb E[(M_t^g)^2]=\mathbb E\!\int_0^t g_s^2\,ds .
$$

For a predictable exposure with finite right-hand side this gain is a martingale, meaning its present value is its conditional expected future value. In the reference-price model $dS_t=\sigma\,dW_t$, holding $q_{t-}$ shares through the next shock gives exposure $g_t=q_{t-}\sigma$, where $\sigma$ is price volatility per square root of time. The variance identity still holds for an inventory that changes with past fills. Normality of the resulting terminal gain needs a separate argument. [CA pp. 296–299; GLF pp. 4–5; GLF pp. 29–31]

To value a nonlinear function $f(t,y)$ of a state $Y_t=y$, suppose the state has drift vector $b$ and loading matrix $D$ on a vector of independent Brownian motions. Over $dt$ the conditional mean state change is $b\,dt$ and its covariance to first order is $DD^\top dt$. A second-order Taylor expansion therefore retains the covariance term even after division by $dt$. The gradient $\nabla f$ collects marginal values for the state variables. The Hessian $\nabla^2 f$ collects their second derivatives, including the cross derivatives. For a function once continuously differentiable in time and twice in the diffusing coordinates, Itô’s formula gives the conditional drift of its value as $\partial_t f+\mathscr L f$, with the *generator*

$$
\mathscr L f=b^\top\nabla f+
\tfrac12\operatorname{Tr}\!\left(DD^\top\nabla^2 f\right).
$$

The trace sums covariance times curvature over every coordinate pair. The random increment left over is $\nabla f^\top D\,dW_t$. For a single reference price with zero drift, a locally convex payoff can rise in expectation purely through price dispersion. A linear mark on a fixed inventory has zero curvature and earns no such drift. [CA pp. 298–299; C5 pp. 108–110; GLF pp. 4–6]

A fill needs a different increment. Let $N_t$ be a unit-event count, $t_i$ its arrival times, and $\lambda(t)$ its predictable intensity in events per unit time. Its compensator $\Lambda(t)=\int_0^t\lambda(s)\,ds$ accumulates the expected number of arrivals one short interval at a time. Under the integrability assumed here, the innovation $\widetilde N_t=N_t-\Lambda(t)$ is a martingale. An exposure $g_{t-}$ to an arrival therefore has compensated gain $\sum_{t_i\le t}g_{t_i-}-\int_0^t g_{s-}\lambda(s)\,ds$. Evaluating the position after seeing the fill would allow the gain credited to that event to depend on news it has just revealed. For a raw count, an event displaces a scalar state $y$ by $j$, so its contribution to the generator on $f$ is $\lambda[f(t,y+j)-f(t,y)]$. A finite displacement requires the full difference in value. If the state is instead driven by $j\,d\widetilde N$, it also has between-event drift $-j\lambda$. Its generator contribution becomes $\lambda[f(t,y+j)-f(t,y)-j\,\partial_y f(t,y)]$. For independent random lot sizes, average the whole expression over the lot-size distribution, assuming the expectations exist. [CA pp. 299–304; C5 pp. 113–117]

An external random clock gives a Cox process. Given its path and the starting history, arrivals over $[t,t+h]$ have Poisson mean $A_h=\Lambda(t+h)-\Lambda(t)$. Before the path is known, survival is $\mathbb E[e^{-A_h}\mid\mathcal F_t]$ and count variance is the mean of $A_h$ plus its variance, both conditional on current information. For a rate decaying between shocks at $d\lambda/dt=-k\lambda$, $k>0$, independent shocks at rate $r_J$ with mean jump $j$ give $d\mathbb E[\lambda]/dt=r_Jj-k\mathbb E[\lambda]$. Its long-run mean is $r_Jj/k$, added to any constant restoring level. In a Hawkes clock (§7.2) arrivals change their own future rate. Its future path can disclose the very events being counted. The predictable compensator still applies. [CA pp. 302–305; B9 pp. 165–167; C5 pp. 113–116]

These rules run backward as well as forward. Let $G(y)$ be an integrable payoff at deadline $T$. Under a fixed Brownian state starting at $y$, its conditional expected value at $t$ is $f(t,y)=\mathbb E[G(y+\sqrt{T-t}\,Z)]$, with $Z$ standard normal. Conditioning again at an intermediate date leaves the original expectation unchanged. Consequently the drift of $f(t,Y_t)$ is zero. For a smooth $f$ this gives the backward heat equation $\partial_t f+\tfrac12\partial_{yy}f=0$, with terminal data $f(T,y)=G(y)$. For a diffusion with generator $\mathscr L$, running payment $F(t,y)$ per unit time, and discount rate $r(t,y)$, write $D_{t,s}^{\rm disc}=\exp[-\int_t^s r(v,Y_v)\,dv]$. The discounted payments through an intermediate date plus the discounted remaining value form the martingale. The product rule gives

$$
f(t,y)=\mathbb E_{t,y}\!\left[\int_t^T D_{t,s}^{\rm disc} F(s,Y_s)\,ds+D_{t,T}^{\rm disc}G(Y_T)\right],
\qquad
\partial_t f+\mathscr L f+F-r f=0 .
$$

Here $\mathbb E_{t,y}$ denotes expectation starting from the stated time and state. This Feynman–Kac relation assumes integrability of the discounted payments and enough regularity for the classical equation. A fixed payment of one currency unit per year contributes one currency unit per year to the equation irrespective of the current value. Cartea’s (A.20) multiplies the running payment by the value, which would give the wrong units. Its discounted payment formula on the same page gives the additive term above. [CA pp. 305–307]

## 11.4 Which local decision maximizes the whole policy?

An unwind supplies a concrete controlled state. Its coordinates are cash $X_t$, position $q_t$ and reference price $S_t$. Use signed active rate $v_t\le0$ for a sale. If $g_{\rm sell}(-v_t)$ is the downward price drift from that sale rate and $h_{\rm sell}(-v_t)$ its temporary price concession, the seller’s state follows

$$
dq_t=v_t\,dt,\qquad
dS_t=-g_{\rm sell}(-v_t)\,dt+\sigma\,dW_t,\qquad
dX_t=(-v_t)[S_t-h_{\rm sell}(-v_t)]\,dt .
$$

Maximize expected $X_T+q_TS_T-\alpha q_T^2$ less the running charge $\int_t^T\phi q_s^2ds$. The nonnegative coefficients $\alpha$ and $\phi$ charge for squared inventory at expiry and per unit of holding time respectively. The terminal penalty prices unfinished sales. In Guéant’s formulation $q_T=0$ is mandatory. Changing the sale speed affects execution price, the reference inherited by subsequent trades and remaining price exposure. [C5 pp. 101–104; G3 pp. 41–43]

For a controlled Markov state $Y^c$, let $H(t,y)$ be the supremum over feasible policies $c$ of expected running reward $F$ plus terminal reward $G$. Actions use currently available information and must produce a well-defined state. Regular coefficients and bounded rewards suffice for the following expectations under the model’s assumptions. A state must retain everything needed to determine future opportunities, including a running average or a signal if it affects payments or fills. [C5 pp. 101–105; CA pp. 298–299; GPR pp. 3–6]

At an intermediate stopping time $\tau$ between the current time $t$ and expiry $T$, split any policy’s payoff into accumulated and remaining rewards. Substituting the best continuation at the reached state bounds the latter from above. Conversely, join the initial policy to a measurable continuation within $\epsilon$ of the optimum at every reached state. This admissible policy comes within $\epsilon$ of the restart value. Taking the supremum and letting $\epsilon$ tend to zero gives the dynamic programming principle [C5 pp. 104–107; C5 pp. 113–115]

$$
H(t,y)=\sup_c\mathbb E_{t,y}\!\left[\int_t^\tau F(s,Y_s^c,c_s)\,ds+H(\tau,Y_\tau^c)\right].
$$

Hold an action fixed until a short interval ends or the state leaves a neighborhood of $y$. Localization bounds the stochastic integrands, so martingale increments average to zero. By Itô’s formula, expected running reward plus continuation gain equals the integral of its drift. The restart bound makes that gain nonpositive. Dividing by elapsed time and taking the limit gives $\partial_tH+\mathscr L^cH+F\le0$ for each action. An attaining policy gives equality. For a smooth value the Hamilton–Jacobi–Bellman equation is [C5 pp. 107–110]

$$
\partial_tH(t,y)+\sup_c\big\{\mathscr L^cH(t,y)+F(t,y,c)\big\}=0,
\qquad H(T,y)=G(y).
$$

For verification, a candidate $h$ that dominates the terminal payoff and makes the drift of value plus accumulated reward nonpositive bounds every admissible policy’s value from above. Equality requires the right terminal value, a measurable maximizing feedback, a well-posed state under that feedback and integrable stochastic gains. Cartea’s diffusion theorem covers Markov controls, with extra hypotheses for all predictable policies. In the replacement for Guéant’s unreadable quoting chapter, the authors first stop at large price or fill-count excursions. Inventory caps bound price exposure, lower quote bounds limit fill rates, and a uniform second-moment estimate allows the stopping limits to be removed. [C5 pp. 112–113; GLF pp. 28–31]

A portfolio allocation shows what the maximization extracts from curvature. At wealth $w$, allocate $\pi$ currency units to a risky asset of expected return $\mu_R$ and return volatility $\sigma_R>0$. The balance earns the risk-free rate $r$. Over $dt$ the expected wealth increase is $[rw+(\mu_R-r)\pi]dt$ and its variance is $\sigma_R^2\pi^2dt$. The relevant part of the Hamiltonian is $(\mu_R-r)\pi H_w+\tfrac12\sigma_R^2\pi^2H_{ww}$. With strict concavity and unrestricted risky dollars, differentiation gives $\pi^*=-(\mu_R-r)H_w/(\sigma_R^2H_{ww})$. An extra safe dollar today produces $e^{r(T-t)}$ dollars at the deadline. Under terminal utility $u(w)=-e^{-\gamma w}$ this cash translation gives $-H_w/H_{ww}=e^{-r(T-t)}/\gamma$. The risky dollar allocation therefore scales with the excess return and inversely with variance and absolute risk aversion. It is independent of wealth under these financing and utility assumptions. The decision's units matter here. A fixed dollar allocation represents a different fraction of a small and a large account. [C5 pp. 101–102; C5 pp. 110–112]

One can check the allocation by substituting it back. Write $\theta_R=(\mu_R-r)/\sigma_R$ for the excess return per unit of return volatility. Completing the square in risky dollars leaves the equation $H_t+rwH_w-\tfrac12\theta_R^2 H_w^2/H_{ww}=0$. Try $H(t,w)=-a_R(t)\exp[-\gamma c_R(t) w]$ with both time factors equal to one at maturity. Equating the coefficient of $w$ and the constant gives $c_R'+r c_R=0$ and $a_R'/a_R=\theta_R^2/2$. Thus $c_R=e^{r(T-t)}$ as the cash-translation argument predicted and $a_R=\exp[-\theta_R^2(T-t)/2]$. If the risk premium vanishes, wealth simply compounds at the bank rate. A nonzero premium raises expected utility at the optimum because the positive multiplier on the magnitude of the negative utility falls. This computation uses a small investor whose risky-dollar choice leaves asset dynamics unchanged. The seller in the opening example can alter the price at which its remaining shares will trade. [C5 pp. 101–103; C5 pp. 110–112]

## 11.5 What if the dealer can change a fill rate or end the trade?

If a control chooses only the intensity $\lambda(t,n,c)$ of a unit jump from count $n$, its first-order value per unit time is $\lambda(t,n,c)[H(t,n+1)-H(t,n)]$. With no running payoff, choose the highest feasible rate for a positive difference, the lowest for a negative difference and any rate at indifference. Moving an ask also changes the cash it earns upon execution, so both factors depend on its price. [C5 pp. 113–119]

For event type $j$ with raw intensity $\lambda_j$ and displacement $d_j$ of a state vector $y$, add $\sum_j\lambda_j[H(t,y+d_j)-H(t,y)]$ to the diffusion generator. An ask fill raises cash by $S+\delta^a$ and reduces inventory by one, where $S$ is reference price and $\delta^a$ is ask distance. A bid fill spends $S-\delta^b$ and adds one. Each difference must include both changes. Disable the side that would violate an inventory cap. Chapter 12 uses this generator to set the quote. [C5 pp. 117–121; GLF pp. 4–7]

A stopping decision compares immediate, irrevocable exercise with the best admissible continuation. An American put, for example, permits delivery of one share for strike $K$ by time $T$, worth $(K-S_t)_+=\max(K-S_t,0)$ on exercise at $t$. Positive exercise proceeds alone cannot settle the choice because the right to wait also has value. Let $G(y)$ be the immediate reward in a state containing the needed discount factor and accumulated running rewards. Over stopping times, $H(t,y)=\sup_\tau\mathbb E_{t,y}[G(Y_\tau)]$. At any intermediate observation, a strategy that has already stopped earns its exercise reward, while one still alive inherits the value at the observed state. Immediate exercise is feasible, so $H\ge G$. Waiting through a short interval is also feasible, so $\partial_tH+\mathscr L H\le0$ wherever the classical derivatives exist. Where $H>G$, it pays to continue and the drift vanishes. Were both inequalities strict in a neighborhood, every early exercise there would sacrifice value and every continuation would also lose value, contradicting the restart principle. For a continuous reward and a sufficiently smooth value the local test is therefore

$$
\max\{\partial_tH+\mathscr L H,\ G-H\}=0\quad(t<T),\qquad H(T,y)=G(y).
$$

Both the value and its contact set with $G$ are unknown. Under the conditions for an attaining rule, stop at first entry to that set. Value along the uncontrolled state is a supermartingale. Stopping it at optimal exercise gives a martingale under the required integrability. On p. 127 the book reverses the continuation inequality and calls the unstopped process a martingale. Its obstacle equation on p. 124 gives the continuation region and stopped-process interpretation above. [C5 pp. 121–127]

If trading before exercise is also a choice, the continuation term becomes $\partial_tH+\sup_c\mathscr L^cH$. In a fixed-share accelerated repurchase the bank chooses today’s purchases and, on eligible dates, whether to settle against the benchmark average. Exercise value depends on the shares left to buy. On each eligible date choose the larger of exercise utility and optimized continuation. Otherwise continue, with mandatory settlement at maturity. Sections 16.7 and 16.8 develop the contract using Guéant, Pu and Royer in place of the damaged book pages. [C5 pp. 127–129; GPR pp. 3–6]

## 11.6 What is another share worth at the margin?

A spread creates distinct marginal costs of buying and selling. A participation cap can forbid the desired rate altogether. Convex analysis treats both cases. Guéant’s appendix B is unreadable. Boyd and coauthors supply the convexity definitions, Rockafellar the endpoint conditions, and Guéant’s readable chapters and papers the liquidation model. The definition in the missing subsection on generalized convex functions remains unknown. [BV pp. 67–68; SUB p. 1; ROC p. 208; G3 p. 51; G5 pp. 95–96]

Convexity requires a convex feasible set and $f(\theta x+(1-\theta)y)\le\theta f(x)+(1-\theta)f(y)$ for $0\le\theta\le1$. Strict convexity makes the inequality strict for distinct choices and an interior weight. Two distinct minima would then have a cheaper feasible midpoint. Guéant proves existence separately for fixed-endpoint liquidation. Uniqueness follows because the execution cost of averaging two schedules cannot exceed their average cost, while the quadratic inventory charge falls wherever the schedules differ. [BV pp. 67–68; G3 pp. 49–50]

A subgradient $g$ at $x$ is a supporting slope. Its defining inequality $f(z)\geq f(x)+g^\top(z-x)$ must hold for every feasible $z$. The subdifferential $\partial f(x)$ contains all such slopes. A zero in this set certifies a minimum. For the absolute value the slopes at zero range from $-1$ to $1$. Thus a per-share charge proportional to absolute participation admits an interval of marginal valuations at which staying idle is optimal. A differentiable strictly convex component with zero derivative at zero leaves that interval in place and assigns a unique participation when trading does begin. [SUB p. 1; G3 p. 51; G6 pp. 108–110]

Turn the question around and specify a marginal valuation $y$. The convex conjugate $f^*(y)=\sup_x\{y^\top x-f(x)\}$ is the greatest benefit net of cost available at that valuation. For fixed $x$ the expression being maximized is affine in $y$, so the supremum is convex in $y$. Its definition immediately gives $f(x)+f^*(y)\geq y^\top x$. Equality holds precisely when $x$ attains that supremum. Rearranging the condition for $x$ to do so gives the supporting-slope inequality above with $g=y$. Thus a choice of valuation identifies an action wherever the maximizing action is unique. Conversely, taking the conjugate twice recovers a proper closed convex cost. A proper cost is finite at some feasible point and never equals negative infinity. Closed means that the set of points on or above its graph contains its limits. [BV pp. 91–94; SUB p. 1]

For inventory $q_t$ let $v_t=\dot q_t$ be shares bought per unit time, negative for a sale. With $V_t^{\rm mkt}>0$ the known market volume rate, $\rho=v_t/V_t^{\rm mkt}$ is signed participation. The cost rate is $V_t^{\rm mkt}L(\rho)$ for a per-share cost function $L$ in currency per share of market volume. A hard participation cap $\rho_{\max}$ gives $L$ its ordinary value on $[-\rho_{\max},\rho_{\max}]$ and assigns infinite cost elsewhere. Write $H_{\rm ex}$ for the conjugate of the applicable cost. With the cap it equals $\sup_{|\rho|\leq\rho_{\max}}\{\rho p-L(\rho)\}$ at a shadow price $p$ in currency per share. Strict convexity of the finite cost gives a unique maximizing rate, $H_{\rm ex}'(p)$. The same conclusion holds for the uncapped, strictly convex, superlinear cost in Guéant’s model. A rate at the cap stays feasible however large the incentive to trade. Completion itself requires $|q_0|\leq\rho_{\max}\int_0^T V_t^{\rm mkt}\,dt$ by deadline $T$, since even trading at the limit throughout can remove only that many shares. [BV p. 68; G5 pp. 95–96; GEX p. 7; G6 p. 108]

For $L(\rho)=\eta_{\rm ex}\rho^2+\psi_{\rm ex}|\rho|$, with $\eta_{\rm ex}>0$, $\psi_{\rm ex}\ge0$, the supporting slopes at zero are $[-\psi_{\rm ex},\psi_{\rm ex}]$. A shadow price inside that interval leaves the dealer idle. Outside it, $p=2\eta_{\rm ex}\rho+\psi_{\rm ex}\operatorname{sign}(\rho)$ determines the rate until the cap binds. Hence the optimal response is continuous but its derivative changes at entry and saturation, which matters for the numerical method below. [G3 pp. 51–52; G3 p. 62; G5 p. 96; G6 pp. 114–116; SUB p. 1]

A Bolza problem chooses an absolutely continuous path $x_t$ to minimize an endpoint cost $\ell(x_0,x_T)$ plus the integral of a running cost $\mathcal L_{\rm run}(t,x_t,\dot x_t)$. Giving $\ell$ infinite value outside the allowed endpoints imposes hard delivery conditions. Let $p_t$ be an absolutely continuous shadow-price path. For convex costs, Rockafellar’s extremal conditions read

$$
(\dot p_t,p_t)\in\partial_{x,\dot x}\mathcal L_{\rm run}(t,x_t,\dot x_t)
\quad\text{almost everywhere},\qquad
(p_0,-p_T)\in\partial\ell(x_0,x_T). \tag{11.16}
$$

Here $\partial_{x,\dot x}$ takes supporting slopes jointly in the path and its velocity, and $\partial\ell$ does so jointly in its two endpoints. To see the signs, compare the proposed path with one displaced by a feasible perturbation $h_t$. The running-cost difference is at least the integral of $\dot p_t^\top h_t+p_t^\top\dot h_t$, which equals $p_T^\top h_T-p_0^\top h_0$. The endpoint condition bounds the endpoint-cost difference below by the opposite amount. Together the inequalities certify that the proposed path minimizes total cost. Smooth costs give the familiar Euler–Lagrange equation by substituting $p_t=\partial_{\dot x}\mathcal L_{\rm run}$ into $\dot p_t=\partial_x\mathcal L_{\rm run}$. Fixed initial and terminal inventories make the endpoint perturbations vanish. A freely chosen terminal position with zero terminal charge instead requires $p_T=0$. [ROC p. 174; ROC p. 208; G3 pp. 49–51]

For one risky stock, absolute risk aversion $\gamma$ and price volatility $\sigma$, the running cost is $V_t^{\rm mkt}L(\dot q_t/V_t^{\rm mkt})+\gamma\sigma^2 q_t^2/2$. In (11.16) the derivative with respect to inventory gives $\dot p_t=\gamma\sigma^2q_t$, while the velocity condition gives $p_t\in\partial L(\dot q_t/V_t^{\rm mkt})$. Equality in the conjugate inequality turns that inclusion into $\dot q_t=V_t^{\rm mkt}H_{\rm ex}'(p_t)$. The two prescribed values are $q(0)=q_0$ and $q(T)=0$. They leave the initial marginal price to be determined as part of the solution. With a positive stock position being sold, $p_t$ can be negative while $\dot p_t$ is positive. The marginal incentive to sell becomes less negative as the remaining exposure is reduced. The paper uses a positive *sale* speed, equal to $-\dot q_t$ here. Its equations for the inventory path have the signs just derived. [G3 pp. 49–51; GEX p. 7; G5 p. 96]

## 11.7 Computing a path that reaches its endpoint

Divide the interval into $N$ time slices of length $\Delta t=T/N$, with inventories $q_0,\ldots,q_N$ and one costate $p_n$ for each trade from $q_n$ to $q_{n+1}$. For several assets these are column vectors. Write $\Sigma$ for the covariance matrix of price changes per unit time, $V_{n+1}^{i,\rm mkt}$ for the market volume rate of asset $i$ in that slice, and $H_{\rm ex}^i$ for the conjugate of its cost, incorporating its cap if one applies. The new inventory is exposed to the price change over the slice. The discrete running risk charge is therefore $\gamma\Delta t\,q_{n+1}^\top\Sigma q_{n+1}/2$. Assigning the price shock to the old holdings would change the first-order conditions. [G3 p. 62; G6 pp. 107–108; GLP pp. 21–22]

Consider shifting an interior holding $q_{n+1}$ while keeping its two neighbors fixed. The first trade acquires the extra shares and the second gives them back, so the execution terms contribute the marginal costs $p_n$ and $-p_{n+1}$. The derivative of the risk charge contributes $\gamma\Delta t\,\Sigma q_{n+1}$. Their sum must vanish. Inverting the marginal trading costs with the conjugates gives the entire system

$$
\begin{aligned}
q_{n+1}^{i}&=q_n^{i}+\Delta t\,V_{n+1}^{i,\rm mkt}(H_{\rm ex}^{i})'(p_n^i),
&&0\le n<N,\\
p_{n+1}&=p_n+\Delta t\,\gamma\Sigma q_{n+1},
&&0\le n<N-1.
\end{aligned} \tag{11.17}
$$

The initial holdings are prescribed and $q_N=0$. There are $N$ trades and $N-1$ free interior holdings. That is why the costate has an update only through $p_{N-1}$, whereas the inventory update includes the last trade. With a kink, marginal costs in the perturbation argument are supporting slopes and (11.17) selects compatible ones. [G3 p. 62; GLP pp. 21–22; G6 pp. 108–109]

For one stock, replace $\Sigma$ by $\sigma^2$. Guess $p_0$, keep $q_0$ fixed, and apply the inventory line first at each step. Now terminal inventory is a function of the guess. Increasing $p_0$ weakly increases the first inventory because $H_{\rm ex}'$ is nondecreasing. The next costate also increases, since the multiplier on the new inventory is positive. Induction through the slices proves that the terminal holding is nondecreasing in $p_0$. It is also continuous because each inventory update uses the continuous optimal participation $H_{\rm ex}^\prime$ from §11.6 and each costate update is linear. Bracket zero with two guesses and try their midpoint. A positive terminal remainder calls for a smaller initial costate, hence more selling. A negative remainder calls for a larger one. Bisect until the terminal error in shares is acceptably small. Caps can flatten the response, so several guesses can generate the same optimal path. The remaining shares are the economically meaningful stopping criterion. [G6 pp. 107–109; G5 pp. 95–96]

The cap acts in each slice. In Guéant’s one-day example a sale of 200,000 shares amounts to only 5 percent of the four-million-share daily market. At absolute risk aversion of five millionths per euro even a 20 percent participation limit binds early, when inventory risk is greatest. At 15 or 10 percent still more shares must wait. A feasible daily total thus leaves room for very different intraday exposures. In the same example, changing risk aversion from one to ten millionths per euro moves the inventory path more than replacing the intraday volume curve by a flat curve with the same daily total. This comparison makes the cost of guessing the desk’s risk preference visible. [G6 pp. 110–113]

For several stocks the risk increment $\Sigma q_{n+1}$ depends on inventory in other names. Separate one-dimensional searches work with diagonal covariance and separable execution costs. With general covariance the componentwise ordering used by bisection is lost. One option is to solve (11.17) and the endpoints as a single system by Newton iteration. Starting from trial paths, compute each equation’s residual, linearize it in corrections to holdings and costates, solve the resulting linear system, and add the corrections. The inventory line’s derivative uses $(H_{\rm ex}^{i})''$. A solution with quadratic execution costs supplies an initial guess that already respects the linear risk equations and the endpoints. Convergence depends on a sufficiently close starting point and appropriate smoothness. A cap or a spread can remove the required second derivative. [G6 pp. 113–115; GLP p. 22]

Guéant’s alternative eliminates the inventory variables. For positive definite $\Sigma$ define $\Delta p_n=p_n-p_{n-1}$. The dual minimization over the $N$ price vectors has objective

$$
J_{\rm dual}(p)=
\sum_{n=0}^{N-1}\sum_i \Delta t\,V_{n+1}^{i,\rm mkt}\,H_{\rm ex}^i(p_n^i)
+\frac{1}{2\gamma\Delta t}\sum_{n=1}^{N-1}
(\Delta p_n)^\top\Sigma^{-1}\Delta p_n+p_0^\top q_0. \tag{11.18}
$$

The terms can be traced back to the two original costs. Replace each execution cost by the supremum of price times traded shares less the conjugate cost. Sum the terms $p_n^\top(q_{n+1}-q_n)$ across slices. The interior coefficient of $q_n$ is $-\Delta p_n$, and the initial endpoint contributes $-p_0^\top q_0$. Minimizing the resulting quadratic in each interior $q_n$ gives $q_n=\Sigma^{-1}\Delta p_n/(\gamma\Delta t)$. Substitution makes the quadratic contribution negative in the resulting dual lower bound. Maximizing that bound is equivalent to minimizing its negative, yielding the signs in (11.18). Thus a computed costate path also yields all the interior inventory positions. The two prescribed endpoints complete it. [BV p. 92; G6 pp. 115–116; GLP pp. 21–22]

The dual objective needs only first derivatives for descent. Under strict convexity of each execution cost those derivatives exist even when a participation limit is active. Guéant reports convergence of the modified gradient method when each conjugate derivative is Lipschitz, meaning that a bounded change in marginal price produces at most a constant times that change in chosen participation. A numerical solution can meet the inventory endpoints and still owe much of its shape to a poorly known covariance. Harris describes selling a correlated instrument while waiting to dispose of an unwanted long position. In the two-stock calculation the marginal benefit of doing so enters through the covariance with the remaining inventory. Changing the intraday correlation can change that hedge. Revaluing a computed schedule at alternative correlations separates that input risk from numerical error in solving the endpoint problem. [H13 pp. 283–285; G6 pp. 115–119; GLP p. 22]

## 11.8 Across the five books

**Overlap.** Harris’s dealer can pay for an immediate sale or offer inventory to a customer and bear price risk while it waits. The risk-sharing auction and the liquidation model both express this exposure as a monetary deduction from the value of the shares. In the auction several dealers take inventory at one price. Under liquidation one desk transfers it over time. [H13 pp. 283–286; C2 pp. 32–34; G3 pp. 47–49; WAR pp. 5–8]

**Extension.** Bouchaud conditions on the next event to price a queue’s remaining lifetime. A controlled count lets the dealer first alter the rate at which it reaches the next inventory state. Lehalle and Laruelle’s queue measurements show why fitting mean activity alone can leave the distribution of displayed shares wrong, even when the quoting policy exactly solves the fitted model. [BA pp. 423–427; C5 pp. 113–121; L3 pp. 220–225]

**Disagreement and gaps.** Exponential utility and normal cash imply a monetary charge for carrying a specified inventory path. Cartea can instead prescribe a running charge and a terminal penalty for the shares left. Guéant’s fixed endpoint excludes every unfinished schedule, and even an arbitrarily severe penalty cannot supply missing volume when participation is capped. The preference and convexity arguments here use the identified replacement sources for Guéant’s two unreadable appendices. [C5 pp. 102–104; G3 pp. 47–49; G5 pp. 94–96; G6 pp. 107–109; WUT pp. 12–21; BV pp. 67–68; ROC p. 208]

## 11.9 Summary for the market maker

- Compare an inventory gamble with certain cash under an explicit utility and identify the cash outcome if the trade is declined. (§11.1)
- Check the depletion-time law before using its mean. Balanced arrival and departure rates can give certain eventual depletion and an infinite expected wait. (§11.2)
- Specify whether the next risk is a continuous price move, a discrete fill, or a change in its arrival rate. Use the information available immediately before it occurs. (§11.3)
- Test a proposed feedback rule against the terminal condition and verify that its actions are admissible and attain the value bound. (§11.4)
- If the dealer can stop as well as trade, compare immediate exit to the best continuation at each eligible decision time. (§11.5)
- Put the participation cap into the feasible set before pricing the marginal share, and make any required ending inventory an endpoint condition. (§11.6)
- Check feasibility and the terminal residual when computing a liquidation schedule. With correlated positions, solve the endpoint conditions jointly. (§11.7)
