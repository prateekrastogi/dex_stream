# Chapter 12: Inventory risk and optimal quotes

*Sources: H13, B17, C10, G11 (via GLF and GOM)*

A customer sells the dealer a share. How much less should it offer for the next share, and how much less should it ask to sell one? Inventory changes what the desk can earn after each fill, even when it forecasts no price movement. [H13 pp. 283–286; C10 pp. 235–238; GLF pp. 4–7]

Section 10.2 values a specified size policy at the touch. The continuation value from §11.4 lets the dealer choose its policy by pricing the inventory change. On a fixed price grid the choice may be participation or size. GLF and GOM supply the models for Guéant’s unreadable market-making chapter. [B17 pp. 323–326; C10 pp. 237–246; GLF pp. 4–7; GOM pp. 5–8]

## 12.1 Which position is the dealer trying to restore?

A desk supplying immediacy without an investment view may target zero inventory under symmetric financing terms. Expensive stock borrow or an expected influx of buyers can justify a positive buffer. A short position hedged in a related instrument can carry little exposure to their common price factor. A corporate bond dealer may quote a stated size on request against a composite reference. The symmetric single-asset controls below take that reference as given and target zero. [H13 pp. 283–285; C10 pp. 235–236; GLF pp. 4–5; GOM pp. 2–4]

A desk above target can lower both quotes, discouraging further purchases while attracting buyers. It can instead show less size on the bid and more on the ask. Selling immediately to another dealer sacrifices the concession for certain inventory reduction. Hedging in a related instrument leaves the original shares and their instrument-specific risk to be sold. A short desk reverses these trades. [H13 pp. 283–287; B17 pp. 323–324]

Inventory dispersion and adverse selection have different costs. A long position accumulated from independent, uninformed sales bears price risk while it waits for a buyer. If those sellers learned bad news, the same inventory can also have a negative conditional mean return. Passing it on before the news reaches prices can spare the dealer that loss. [H13 pp. 285–287; B17 pp. 325–327]

In §10.2 the dealer adjusts *quantity* at the touch. With near-certain fills, a larger ask and smaller bid when long make the influence of past trades decay geometrically. The control coefficient has units of inverse shares. In the price policy below, fill size stays fixed. Price changes which customers execute, with a sensitivity measured in inverse price. Either policy can reduce inventory dispersion while losing money to adverse selection. [B17 pp. 323–327; C10 pp. 235–239; H13 pp. 284–286]

## 12.2 What is one more share worth on each side of the book?

Suppose a dealer can change the distance of each quote from the reference price $S$. A market buy can lift its ask at $S+\delta^a$ and a market sell can hit its bid at $S-\delta^b$. Each fill transfers one share, so the numerical values of inventory $q$ in shares and in lots coincide here. Section 12.4 restores the distinction for larger fills. Let $A^a,A^b$ be the baseline arrival rates of buyers and sellers and $\kappa^a,\kappa^b>0$ the sensitivities to price distance. The assumed fill rate on side $i$ is $A^i e^{-\kappa^i\delta^i}$, for $i=a,b$. At nonnegative distances the exponential is the fraction of arriving orders reaching that quote. The maker chooses its distances from information available before the arrival. A fill gives no news about the reference price here. Between decisions that price follows $dS_t=\sigma\,dW_t$, with Brownian motion $W$ and volatility $\sigma$. [C10 pp. 234–235; GLF pp. 4–5]

Let $x$ denote current cash, $X_T$ cash accumulated by the deadline $T$ and $Q_{\max}$ the maximum absolute position, a positive integer. The dealer can liquidate the signed remainder $q_T$ at average price $S_T-\alpha q_T$. A long position sells below the reference, and a short position buys above it. The combined cost is $\alpha q_T^2$ for $\alpha\ge0$. Each earlier instant spent at position $q_s$ incurs a running charge $\phi q_s^2$ per unit time, for $\phi\ge0$. At time $t$, condition the expectation on $(x,q,S)$ and optimize both quotes as future fills arrive. The resulting value $H$ is

$$
H(t,x,q,S)=\sup_{\delta^a,\delta^b}\mathbb E_{t,x,q,S}
\left[X_T+q_TS_T-\alpha q_T^2-\int_t^T\phi q_s^2\,ds\right]. \tag{12.1}
$$

The terminal deduction values an actual unwind in the model. The running charge expresses the desk’s cost of holding inventory before the unwind. Two paths ending flat can have quite different running charges. Nor does an arbitrarily cheap terminal unwind remove the hard position limit during the day. [C10 pp. 234–236]

Apply the generator from §11.5. The time and price terms in the Bellman equation are $H_t+\tfrac12\sigma^2 H_{SS}$, and the holding term is $-\phi q^2$. An ask fill moves cash and inventory to $(x+S+\delta^a,q-1)$, a bid fill to $(x-S+\delta^b,q+1)$. Add to the equation each feasible side's fill rate times the change from $H(t,x,q,S)$ to the value at its new state, maximized over that side's distance. At $q=Q_{\max}$ a bid would violate the cap, so only an ask may be posted. At $q=-Q_{\max}$ only a bid may be posted. The terminal data from (12.1) suggest $H=x+qS+h(t,q)$ with $h(T,q)=-\alpha q^2$. The term $h$ is the surplus from future quoting and liquidation after crediting current cash and marked shares. Substitution cancels $H_{SS}$ because this value is linear in $S$. Under the expected-cash objective, holding $\phi$ fixed leaves the optimal quotes unchanged when only $\sigma$ varies. Exponential utility instead charges $\gamma\sigma^2q^2/2$ per unit time for price risk at absolute risk aversion $\gamma$, as derived in §12.3. [C10 pp. 235–236; C10 pp. 246–248; GLF pp. 4–6]

For one feasible side write $q'$ for the position after its fill and $p=h(t,q)-h(t,q')$ for the opportunity cost of that change. Each fill earns its posted distance on the marked account, so its total change in value is $\delta-p$. The side contributes $\sup_\delta A^i e^{-\kappa^i\delta}(\delta-p)$ to $0=h_t-\phi q^2+\text{optimized fill contributions}$. Differentiation leaves the factor $1-\kappa^i(\delta-p)$. It changes from positive to negative at the interior optimum. The resulting feedback is

$$
\begin{aligned}
\delta^{a*}(t,q)&=(\kappa^a)^{-1}+h(t,q)-h(t,q-1),&&q>-Q_{\max},\\
\delta^{b*}(t,q)&=(\kappa^b)^{-1}+h(t,q)-h(t,q+1),&&q<Q_{\max}.
\end{aligned} \tag{12.2}
$$

When selling restores a more valuable inventory position, $p$ on the ask is negative. The dealer can accept a smaller immediate gain per sale because the next state is better. With balanced flow and terminal and holding costs symmetric about zero, a long dealer typically lowers both quoted prices, bringing the ask closer to the reference and moving the bid farther away. At zero inventory a symmetric model gives equal depths, although each fill imposes the cost of leaving zero. If permissible distances have a floor above the interior optimizer, the current action takes that floor and the continuation problem must use the constrained maximization. If an arrival stream of rate $A^i$ is thinned to obtain fills, a negative formal depth gives $e^{-\kappa^i\delta}>1$ and is infeasible. A model specifying the execution intensity directly can instead allow a rate above $A^i$, which then means the fill rate at the reference. [C10 pp. 234–239; GLF pp. 4–7]

A common sensitivity $\kappa^a=\kappa^b=\kappa$ makes the interior solution computable at every inventory together. At its maximizing distance a side contributes $(A^i/(e\kappa))\exp[\kappa(h(t,q')-h(t,q))]$, where $e$ is the base of natural logarithms. Set $w_q(t)=\exp[\kappa h(t,q)]$ and multiply the reduced equation by $\kappa w_q$. The exponential differences become the neighboring $w$ values. In the vector $w$ with one entry per admissible position the result is

$$
\begin{aligned}
\partial_t w+K w&=0, & w_q(T)&=e^{-\kappa\alpha q^2},\\
(Kw)_q&=-\kappa\phi q^2 w_q
       +\tfrac{A^a}{e}w_{q-1}+\tfrac{A^b}{e}w_{q+1},
& w(t)&=e^{K(T-t)}w(T).
\end{aligned} \tag{12.3}
$$

In each boundary row omit the neighbor outside the grid. Thus the two off-diagonals need not be equal. The coefficient on the smaller inventory is the arrival rate of market *buys* divided by $e$ because the dealer sells to that flow. Take the log of each component and divide by $\kappa$ to recover the surplus used in (12.2). The matrix exponential in (12.3) is evaluated once for the whole inventory vector at a given time. Substituting its component ratios in (12.2) gives both prices at the current position. If both penalties vanish *and* inventory is unbounded, every position offers the same future opportunities. Each side then quotes at $1/\kappa^i$, fills at rate $A^i/e$, and earns expected spread revenue per unit time $A^i/(e\kappa^i)$. A still-binding cap removes one of those earning opportunities at its boundary. [C10 pp. 236–241]

Figure 10.1 in Cartea and co-authors lets a dealer trace the policy for a given position through a thirty-second session. Its symmetric example sets both baseline rates to one per second, $\kappa=100$ in inverse price units, $Q_{\max}=3$, $\alpha=0.0001$, $S_0=100$ and $\sigma=0.01$. Consider $q=2$. In the low-charge panel ($\phi=10^{-5}$), evaluating (12.3) at the start gives ask and bid distances of about $0.00724$ and $0.01624$. The higher-charge panel ($\phi=2\times10^{-4}$) gives $0.00582$ and $0.01805$. Since buying adds one and selling removes one, the conditional inventory drift is the bid fill rate less the ask fill rate. At this position the respective drifts are about $-0.288$ and $-0.394$ units per second. The second panel therefore predicts faster expected reduction of a long position through executions. Each curve in the figure holds the inventory argument fixed. A dealer experiencing a fill switches to a different curve. [C10 pp. 237–239]

The curves draw close together near the deadline because little time remains to incur the holding charge. Their limiting values just before $T$ still incorporate the marginal cost of the terminal trade. Setting $h(T,q)=-\alpha q^2$ in (12.2) gives ask depth $1/\kappa^a-\alpha(2q-1)$ and bid depth $1/\kappa^b+\alpha(2q+1)$ on active sides. From $q=2$ in the figure these approach $0.0097$ and $0.0105$ in both panels. Placing a passive order milliseconds before closing offers a chance to change the eventual liquidation bill. At the deadline itself the remaining position is liquidated. Under a fixed menu of quotes at the public touch, the dealer expresses this same difference in inventory value by choosing whether to post, as in §12.5. [C10 pp. 235–238; C10 pp. 241–243]

Separate the *center* of the dealer's two prices from their *width*. At an interior inventory with common sensitivity, the center is $S+[h(t,q+1)-h(t,q-1)]/2$. The full spread is $2/\kappa+2h(t,q)-h(t,q-1)-h(t,q+1)$. A slope in inventory value tilts the dealer’s prices in the same direction. Curvature determines how much an inventory change costs on average across the two possible fills. Just before expiry the quadratic terminal condition gives center $S-2\alpha q$ and width $2/\kappa+2\alpha$ wherever both interior quote distances apply. In the example the dealer long two shares lowers its quote center by $0.0004$ price units. A trader watching the quoted width alone would miss this inventory adjustment even with complete knowledge of the terminal cost. [C10 pp. 235–238; GLF pp. 5–7]

## 12.3 What is one more fill worth before the deadline?

Keep the inventory grid from §12.2. The closing convention now matters for every quote. GLF marks residual shares at the reference, while Cartea also considers a terminal inventory charge. [GLF pp. 4–7; C10 pp. 246–248]

Let cash be $x$, inventory $q$ in one-share lots and reference price $S$ in currency per lot. Take symmetric per-side rates $Ae^{-\kappa\delta}$ with $A,\kappa>0$ and the same driftless price with volatility $\sigma$ as in §12.2. A bid fill at $S-\delta^b$ adds one share, an ask fill at $S+\delta^a$ removes one, and each adds its distance to marked wealth. Neither moves $S$. [GLF pp. 4–6]

Let $U(t,x,q,S)$ maximize expected $-\exp[-\gamma(X_T+q_TS_T)]$ over predictable quote policies with distances bounded below, where $\gamma>0$ measures absolute risk aversion in inverse currency. Residual shares are liquidatable at $S_T$. At $+Q_{\max}$ only the ask is feasible, at $-Q_{\max}$ only the bid. Fills on the remaining side can move the dealer away from either limit. [GLF pp. 4–6; GLF p. 28]

Write the value as $U=-\exp[-\gamma(x+qS+h(t,q))]$. The surplus $h(t,q)$ is the certainty equivalent in excess of current marked wealth, with $h(T,q)=0$ at *every* inventory. In the Bellman equation a fill contributes its rate times the difference between the value after the fill and the value before it. Let $r$ denote the resulting inventory and $p=h(t,q)-h(t,r)$ the continuation value surrendered. Including the immediate cash-and-shares gain, the fill changes the certainty equivalent by $\delta-p$. Dividing the Bellman equation by the positive factor $-\gamma U$ removes its dependence on $x$ and $S$. With $\mathcal N(q)$ the set of adjacent inventories still inside the limits, the remaining equation is [GLF pp. 5–7; GLF pp. 25–26; C10 p. 247]

$$
0=\partial_t h(t,q)-\frac{\gamma\sigma^2q^2}{2}
  +\sum_{r\in\mathcal N(q)}\sup_{\delta\in\mathbb R}
    \frac{A e^{-\kappa\delta}}{\gamma}
    \left[1-e^{-\gamma(\delta+h(t,r)-h(t,q))}\right].
\tag{12.4}
$$

The variance charge follows from the price derivative $U_{SS}=\gamma^2q^2 U$. Dividing the diffusion term $\sigma^2 U_{SS}/2$ by $-\gamma U$ gives the negative sign in (12.4). Its magnitude grows as the square of the *whole current position*. The gain inside the brackets arises only when the quote executes. Differentiating one side’s expression with respect to its distance gives a positive factor times $(\kappa+\gamma)e^{-\gamma(\delta-p)}-\kappa$. This last expression decreases through zero once, so the optimum is global. It gives $\delta^*=c_\gamma+p$, where $c_\gamma=\gamma^{-1}\log(1+\gamma/\kappa)$. A one-lot sale that improves the continuation value has $p<0$ and the dealer will accept a smaller immediate concession. A buy that reduces the continuation value must earn more than $c_\gamma$. Moving either quote farther away reduces the rate at which the dealer can collect its concession. [GLF pp. 6–7; GLF pp. 25–26; C10 p. 247]

For the cash objective in §12.2 the corresponding static concession was $1/\kappa^i$. Here it becomes $\log(1+\gamma/\kappa^i)/\gamma$ on side $i$, smaller for positive $\gamma$ at the same depth sensitivity. Use the same terminal liquidation charge and position bounds. A flat dealer can still quote both sides before the deadline. The zero surplus at flat inventory printed after Cartea’s equation 10.18 holds at maturity; imposing it earlier would suppress both continuation opportunities in the displayed equation. For a utility-model baseline $A^i$, solve the cash problem with $\phi=\gamma\sigma^2/2$ and baseline $eA^i(1+\gamma/\kappa^i)^{-(1+\kappa^i/\gamma)}$ on each side. Those substitutions equate the holding and optimized fill coefficients in the two surplus equations. The resulting neighboring-surplus differences coincide, while each quoted distance retains its own static term. Simply inserting the risk-aversion coefficient into a cash optimizer calibrated to the original arrival rates would miss both the rate rescaling and the static shift. [C10 pp. 246–248; GLF pp. 5–7]

At the optimum the bracket in (12.4) is $\gamma/(\kappa+\gamma)$. All remaining dependence on the next inventory in that side’s term is through $e^{-\kappa p}$. Defining $w_q(t)=e^{\kappa h(t,q)}$ turns this term into a constant times $w_r/w_q$, so multiplying the whole equation by $\kappa w_q$ produces a linear system. Define the coefficients $a_{\rm risk}=\kappa\gamma\sigma^2/2$ and $b_{\rm fill}=A(1+\gamma/\kappa)^{-(1+\kappa/\gamma)}$. In the one-lot convention $a_{\rm risk}q^2$ and $b_{\rm fill}$ both have units of inverse time. The latter includes the optimized concession and its execution rate. It is smaller than the raw rate $A$. [GLF pp. 6–7; GLF pp. 25–27]

$$
\frac{d w_q(t)}{dt}=a_{\rm risk}q^2w_q(t)-b_{\rm fill}\sum_{r\in\mathcal N(q)}w_r(t),
\qquad w_q(T)=1.
\tag{12.5}
$$

Order the states from $-Q_{\max}$ to $+Q_{\max}$. Let $M$ have entries $a_{\rm risk}q^2$ on the diagonal and $-b_{\rm fill}$ on the two adjacent diagonals, with every other entry zero. The first row has only the neighbor $-Q_{\max}+1$. The last row has only $Q_{\max}-1$. With $\mathbf 1$ the vector of ones, (12.5) gives [GLF pp. 6–7; GLF pp. 27–28]

$$
w(t)=\exp[-(T-t)M]\mathbf 1.
\tag{12.6}
$$

The minus sign comes from evolving from the final time back to the quoting time. Every entry of $w$ is positive. To see this directly, add $a_{\rm risk} Q_{\max}^2$ times the identity to $-M$. The resulting matrix has nonnegative entries. Its exponential over the remaining time has a nonnegative power series with an identity term, so applying it to $\mathbf 1$ gives strictly positive entries. Undoing the shift multiplies them by a positive scalar. Logarithms of their ratios therefore exist even at the inventory limits. On the finite state space over a finite horizon, these continuous ratios are bounded. The maximizers are admissible feedback quotes and the verification argument of §11.4 identifies their value with the optimum. [GLF p. 7; GLF pp. 27–31]

$$
\begin{aligned}
\delta^{b*}(t,q)&=c_\gamma+\frac1\kappa\log\frac{w_q(t)}{w_{q+1}(t)},&&q<Q_{\max},\\
\delta^{a*}(t,q)&=c_\gamma+\frac1\kappa\log\frac{w_q(t)}{w_{q-1}(t)},&&q>-Q_{\max}.
\end{aligned}
\tag{12.7}
$$

At zero inventory symmetry gives $w_1=w_{-1}$ and equal depths. The two-sided spread is $2c_\gamma+\kappa^{-1}\log[w_q^2/(w_{q+1}w_{q-1})]$, governed by curvature across neighboring values. As $t$ approaches $T$ all ratios tend to one and each quote tends to $c_\gamma$. As $\gamma$ tends to zero, $c_\gamma\to1/\kappa$ and $b_{\rm fill}\to A/e$. Even a risk-neutral dealer values the quoting opportunity lost on reaching a cap. [GLF pp. 6–8; C10 pp. 246–248]

One more check distinguishes inventory exposure from the lost opportunity to post. Put $\tau=T-t$ and let $d_q$ be the number of active sides at inventory $q$. Equation (12.6) gives $w_q(T-\tau)=1+(d_qb_{\rm fill}-a_{\rm risk}q^2)\tau+O(\tau^2)$. If $q$ and its next state both have two active sides, a bid therefore adds $\gamma\sigma^2(2q+1)\tau/2$ to $c_\gamma$ at first order, while an ask adds $\gamma\sigma^2(1-2q)\tau/2$. At one lot long, for example, another purchase increases squared exposure from one to four, whereas a sale removes it. If a fill would take the dealer from an interior state to a cap, its depth has a further positive first-order term $b_{\rm fill}\tau/\kappa$. That fill removes one future quoting opportunity. The two-sided short-horizon expansion on its own misses this effect and cannot supply the quotes for arbitrary time remaining. [GLF pp. 6–8]


### Checking the solution with room for a single lot

A three-state desk exposes a boundary effect even with no reference-price volatility. Set $Q_{\max}=1$, $\sigma=0$, and retain the terminal midpoint mark. In remaining time $\tau=T-t$, write $u(\tau)=w_0(t)$ and $v(\tau)=w_1(t)=w_{-1}(t)$. Both start at one. The middle state has two neighbors and either outer state has only one. Equation (12.5) therefore gives $u'=2b_{\rm fill}v$ and $v'=b_{\rm fill}u$. At very short horizons, $u/v=1+b_{\rm fill}\tau+O(\tau^2)$. A flat dealer charges extra on *both* sides even though a share held to the close cannot lose value. Executing either order places it at a cap and costs the opportunity to collect the next same-side order. At the cap the only active quote has the inverse ratio and offers an inducement to restore that opportunity. [GLF pp. 5–8]

The size of the effect depends on time remaining compared with the time between fills. Substituting the second equation into the first gives $u''=2b_{\rm fill}^2u$. With $u(0)=1$ and $u'(0)=2b_{\rm fill}$, its solution is $u=\cosh(y)+\sqrt 2\sinh(y)$, where $y=\sqrt 2 b_{\rm fill}\tau$. From $u'=2b_{\rm fill}v$ obtain $v=\cosh(y)+\sinh(y)/\sqrt 2$. At long horizons the ratio tends to $\sqrt 2$. The increment in the flat dealer’s bid and ask distances above the static term thus tends to $\log(2)/(2\kappa)$. This has the units of a quote distance. Removing price risk and removing an inventory constraint have different consequences whenever future transactions themselves are valuable. [GLF pp. 6–10; C10 pp. 239–241]

## 12.4 How much should an extra share move both quotes?

With a long time to trade, the terminal inventory mark has little influence on current quotes. The decay rate of that influence depends on the fill rates, position limits and cost of bearing inventory. [C10 pp. 237–239; GLF pp. 7–10]

For symmetric exponential fills with one-share lots, take the matrix $M$ from (12.6). Its real eigenvalues can be ordered from smallest to largest. Write $\lambda_{\min}$ for the smallest and $f^0$ for an associated vector normalized by $\sum_q(f^0_q)^2=1$. A direct way to find the vector is to minimize the following expression over vectors $y$ satisfying $\sum_q y_q^2=1$. The first sum ranges over every permissible position, the second over pairs of adjacent positions. [GLF p. 10; GLF pp. 31–33]

$$
\sum_{q=-Q_{\max}}^{Q_{\max}} a_{\rm risk}q^2 y_q^2
+ b_{\rm fill}\sum_{q=-Q_{\max}}^{Q_{\max}-1}(y_{q+1}-y_q)^2
+ b_{\rm fill}\big(y_{-Q_{\max}}^2+y_{Q_{\max}}^2\big).
\tag{12.8}
$$

Expanding the squares gives $y^\top M y+2b_{\rm fill}$, so the minimum selects exactly the smallest eigenvalue of $M$, shifted by the constant. The separate end terms arise because each end position appears in just one adjacent pair. Replacing a vector by its coordinatewise absolute value can only reduce the squared differences. A nonnegative minimizer is strictly positive. If one entry were zero, its eigenvalue equation would force its neighbors to vanish, then every entry would vanish. Every minimizer must therefore have a single sign, since opposite signs at neighbors would make taking absolute values a strict improvement. Two independent eigenvectors for the minimum could be chosen orthogonal, which is impossible if both have a single sign. These facts give one positive normalized $f^0$. [GLF pp. 31–33]

Let $z=w(T)$ denote the positive terminal vector. With time remaining $\tau$, each eigenvector contributes to $e^{-M\tau}z$ its projection of $z$ multiplied by the exponential of minus its eigenvalue times $\tau$. The coefficient of $f^0$ is strictly positive because $f^0$ and $z$ are positive. Relative to that term every other component decays at a rate at least as large as the gap from the smallest to the next eigenvalue. Consequently $w_q(t)/w_r(t)$ tends to $f^0_q/f^0_r$ at each pair of adjacent positions. The exact stationary quote for either active side is thus $c_\gamma+\kappa^{-1}\log(f^0_q/f^0_r)$, with $r=q+1$ on the bid and $r=q-1$ on the ask. The time-dependent multiple of $f^0$ and the terminal vector's projection both cancel. A finite terminal inventory charge changes the transient quotes even though it yields the same ratios in this limit. [GLF pp. 6–10; GLF pp. 32–33; C10 p. 237]

To see how much one additional share moves the center, approximate (12.8) on a wide inventory grid. Suppose the vector varies smoothly over one share and its tails are already small near the caps. Interpolate it by a function $F(x)$ of real inventory $x$, drop the end terms and replace a one-step difference by $F'(x)$. The expression to minimize becomes the integral of $a_{\rm risk}x^2 F^2+b_{\rm fill}(F')^2$ over the real line, with $\int F^2\,dx=1$. Put $d_{\rm inv}=\sqrt{a_{\rm risk}/b_{\rm fill}}$. For a decaying smooth trial function, integration by parts gives $2\int xFF'\,dx=-\int F^2\,dx$. Completing the square therefore writes the integral as $b_{\rm fill}\int (F'+d_{\rm inv}xF)^2\,dx+b_{\rm fill}d_{\rm inv}$. The positive Gaussian proportional to $\exp(-d_{\rm inv}x^2/2)$ makes the square zero. This is a calculation on the continuous inventory line. The exact problem still has one equation at each integer and only one permissible side at either cap. [GLF pp. 10–12; GLF pp. 33–36; GOM pp. 19–21]

Taking the logarithm of the Gaussian ratio at $q$ and $q+1$ gives $d_{\rm inv}(q+1/2)$. Using $q-1$ gives $-d_{\rm inv}(q-1/2)$. Divide by $\kappa$ to convert to price units and define the one-share slope $B_{\rm inv}=d_{\rm inv}/\kappa$. For the two active sides this gives [GLF pp. 10–12; GOM pp. 21–22]

$$
\begin{aligned}
B_{\rm inv}
 &=\sigma\sqrt{\frac{\gamma}{2\kappa A}
              \left(1+\frac{\gamma}{\kappa}\right)^{1+\kappa/\gamma}},\\
\delta^b &\simeq c_\gamma+B_{\rm inv}(q+1/2),\qquad
\delta^a \simeq c_\gamma-B_{\rm inv}(q-1/2).
\end{aligned}
\tag{12.9}
$$

The approximate quote center is $S-B_{\rm inv}q$ and full width $2c_\gamma+B_{\rm inv}$. At flat, either fill creates exposure. Adding one share lowers both dealer prices by $B_{\rm inv}$, encouraging a sale and discouraging another purchase. The constant width follows from the Gaussian’s constant log curvature. Near a cap even a small absolute error in the eigenvector can produce a large error in its ratios. [C10 pp. 238–239; GLF pp. 10–12; GOM pp. 21–23]

Holding other inputs fixed, doubling price volatility doubles the inventory slope in (12.9). Quadrupling the reference fill rate halves it because the dealer can expect another opportunity to undo a fill sooner. A larger depth sensitivity $\kappa$ narrows the approximate spread. Increasing $\gamma$ has competing effects. The static concession $c_\gamma$ falls as the dealer values a more certain execution. The inventory term rises as the dealer puts more weight on an adverse move while it is waiting to unwind. Consequently greater absolute risk aversion increases the absolute center adjustment at nonzero inventory but can widen or narrow the full spread. In a running-penalty model, increasing the charge on $q^2$ alone leaves the static concession unchanged. These sensitivities describe the approximation. For a deadline or inventory close enough to a boundary to affect the quotes, the finite-grid ratios in (12.7) give the comparison at those same parameters. [GLF pp. 16–18; C10 pp. 246–248; GOM pp. 22–23]

Trade size affects both the inventory acquired and the value of the entire execution. Let $\Delta$ be the number of shares per fill, keeping $A$ in fills per unit time, $q$ in shares and distances in price per share. Write $\xi=\gamma$ for exponential utility or $\xi=0$ for expected marked profit with a running charge $\gamma\sigma^2q^2/2$. Under symmetric exponential intensities, the continuum calculation for either objective gives approximate distances $c_{\xi,\Delta}+B_{\xi,\Delta}(q+\Delta/2)$ on the bid and $c_{\xi,\Delta}-B_{\xi,\Delta}(q-\Delta/2)$ on the ask. The coefficients are [GOM pp. 5–8; GOM pp. 19–23; C10 pp. 246–248]

$$
c_{\xi,\Delta}=\frac{\log(1+\xi\Delta/\kappa)}{\xi\Delta},
\qquad
B_{\xi,\Delta}=\sigma\sqrt{\frac{\gamma}{2A\Delta\kappa}
   \left(1+\frac{\xi\Delta}{\kappa}\right)^{1+\kappa/(\xi\Delta)}}.
\tag{12.10}
$$

For $\xi=0$, use the continuous limits $1/\kappa$ for the concession and $e$ for the powered factor under the radical. The running inventory charge can remain positive at that limit. In (12.10) the new approximate width is $2c_{\xi,\Delta}+\Delta B_{\xi,\Delta}$, and the center is $S-B_{\xi,\Delta}q$. Measuring prices per share while multiplying a one-share concession by the number of shares would miss both effects of changing lot size. With other smooth decreasing fill curves, a finite-state value equation still yields optimal distances under the paper’s regularity conditions. A symmetric-curve expansion with positive curvature of the optimized fill reward can approximate them, but the map from a continuation-value difference to a quote then depends on the shape of that curve. The dealer must carry that shape into its placement decision. [GOM pp. 8–12; GOM pp. 15–16; GOM pp. 19–23]

A dealer can check the error in *money per full lot*. For the stand-alone North American investment-grade credit index, Guéant estimated the intensity parameters from BNP Paribas quotes and trades over the first half of 2016. The reference is the upfront payment per dollar of notional, the order is 50 million dollars of notional, and the two-hour calculation allows four orders either side of flat. Figure 4 compares the numerical sum of bid and ask distances with the constant width given by the approximation. At zero inventory the numerical width is about 0.00024 dollars per dollar of notional against about 0.00020 for the approximation. Applied to the specified lot, the difference is roughly 2,000 dollars in full quoted width. At three lots long the numerical width is only about 0.000135 and the approximation now *overstates* it by about 3,250 dollars per lot. These differences compare the prices for the two sides at the same starting position. Only one of those quotes can be the next fill, and the second fill would be priced at a different inventory. [GOM pp. 30–34]

## 12.5 When the price is fixed, should the desk post at all?

In a book where few market orders walk past the best price, moving an offer a little farther away can remove almost all of its executions. Suppose the public spread is fixed at $s$, a market buy fills a posted unit ask at $S+s/2$, and a market sell fills a posted unit bid at $S-s/2$. An empty side cannot fill. A desk that joins the best is assumed to execute when an order arrives on that side. Section 10.3 shows why this assumption is particularly strong for someone joining the back of a queue. Here it isolates the inventory decision. The feasible actions are to quote both sides, either side, or neither. [C10 pp. 241–243; B17 pp. 327–329]

Let $h(t,q)$ denote the surplus above marked cash and inventory for this particular menu of actions. Over a short interval a posted ask earns half the spread and takes the desk from $q$ to $q-1$. If absent it earns nothing and retains $q$. The analogous comparison for a posted bid uses $q+1$. As market-order rates are positive and the dealer chooses each side separately, the sign of the gain on a possible fill determines whether to join. The feasible ask joins if $s/2+h(t,q-1)-h(t,q)>0$ and the feasible bid if $s/2+h(t,q+1)-h(t,q)>0$. At equality the two actions give the same instantaneous objective. The inventory cost of a fill can now exceed the entire concession the market lets the dealer earn. At the upper bound it must withdraw the bid regardless of the gain, and at the lower bound it must withdraw the ask. [C10 pp. 241–243]

The deadline matters because the desk must cross the book with any remainder. A long position is sold at the bid and a short is covered at the ask. Each costs half the spread per share relative to the midpoint before any impact or taking fee. For a symmetric terminal quadratic charge with coefficient $\alpha$, the resulting terminal surplus is $-s|q|/2-\alpha q^2$. The displayed terminal condition on Cartea p. 242 uses a signed linear spread term even for a short. Using absolute inventory here implements the bid-for-sales and ask-for-purchases rule described on that page. The distinction changes an actual decision. From flat, posting a unit just before the close captures a half-spread on entry, then pays it back on an immediate market exit. An additional positive terminal charge makes the marginal round trip unattractive. From one share long, an ask that sells the last share saves the prospective cost of crossing as well as earning the posting concession. [C10 pp. 241–243]

In the book’s binary-posting illustration the session lasts 300 seconds, the spread is 0.01 and the permissible position ranges from minus to plus twenty units. The figure plots a two-sided region around flat inventory. Outside it the desk leaves open the side that reduces its imbalance. Increasing the charge on time spent with a position pulls the thresholds inward. There can be a substantial gap between the maximum position authorized by a risk limit and the largest one a desk will voluntarily seek. Posting only to sell once long prevents a further passive purchase. It does not guarantee that a buyer will arrive before the deadline. [C10 pp. 242–243; H13 pp. 284–285]

Now allow integer size $z$ and write $P_{\rm full}(z)$ for the probability that a market order on that side fills the entire posting. Take $z=0$ to mean abstention with zero gain. For $z>0$ the ask compares the following expected gains across sizes that keep $q-z$ feasible, with $q+z$ replacing $q-z$ at the bid. [C10 pp. 244–245]

$$
P_{\rm full}(z)\big[z s/2+h(t,q-z)-h(t,q)\big].
$$

A larger ask earns more spread when it trades. Its probability of filling can be lower, and its last units can overshoot the desired inventory even when the first units help. In the numerical policy on Cartea p. 246, a dealer ten units long offers seven and posts no bid. A full fill leaves it three long. At that same initial time, the policy for a dealer already three long offers five and bids for three. Those fills would take it through zero or up to six, respectively. The actual quotes following a later fill also depend on the time remaining. An optimal action can leave the position on either side of its target because the desk is pricing a *future opportunity to deal* as well as the immediate inventory change. A rule to offer exactly the excess inventory makes a different choice. Applying the calculation to partial fills would require the probability of each executed quantity and the value of the resulting state. A full-fill probability alone leaves that calculation underdetermined. [C10 pp. 244–246; H13 pp. 283–285; B17 pp. 323–325]

## 12.6 What does a replay establish about inventory control?

In a 600-second GLF example, volatility is 0.3 ticks per square root of a second, the per-side reference fill rate 0.9 per second, sensitivity 0.3 per tick and risk aversion 0.01 per tick in one-lot units. Across roughly 30 lots short to 30 long, full width stays near 6.6 ticks although each distance moves by several ticks. The model adjusts the center far more than the width. [GLF pp. 7–9]

On the France Telecom replay of §10.3, inventory stayed within roughly seven average trade sizes of flat. The researchers chose the risk parameter to keep it inside ten on that very day. Testing on another day requires its own fills and queue priority. An order ahead of the simulated dealer could receive the trade that was supposed to reverse its position. [GLF pp. 20–23; B17 pp. 327–329]

Section 10.2 tests a different policy, varying displayed quantities at the touch. Even its faster rebalancing lost about one tenth of the mean spread per market trade per base unit in the small-tick examples before rebates. In the competitive benchmark, adverse moves offset spread income at every unwind horizon. A replay must measure both time to inventory reversal and price after a fill. [B17 pp. 323–327; GLF pp. 20–22]

## 12.7 Across the five books

**Overlap.** Harris’s long dealer lowers both prices. In Cartea and the Guéant papers a sale improves the continuation state and lowers the margin required on the ask. Bouchaud’s size policy expresses the same preference at a fixed price by offering more stock. [H13 pp. 283–285; B17 pp. 323–325; C10 pp. 235–239; GLF pp. 6–7; GOM pp. 2–4]

**Extension.** A hard cap removes future spread income on one side. A closing penalty charges directly for the shares left. The finite-grid solution prices both. Its long-horizon approximation links the adjustment per share to volatility and the rate of finding another customer. With fixed quotes, Cartea translates that marginal value into a size or withdrawal decision. [C10 pp. 236–246; GLF pp. 6–12; GLF pp. 16–19]

**Disagreement and gaps.** A running inventory charge prices exposure by assumption. Exponential utility also prices random fills. Under exponential fill rates the two can produce matching inventory adjustments after the parameter changes in §12.3. In a public queue, a trade at the quote can fill someone else, and a sale reaching the dealer can signal bad news. Neither effect is identified by raising the holding charge. [H13 pp. 285–287; B17 pp. 325–329; C10 pp. 244–248; GLF pp. 20–22; GOM pp. 2–4]

## 12.8 Summary for the market maker

- Measure the excess position relative to the desk’s target and its hedge. Identify whether the next price move is likely to have an adverse conditional mean on the flow that produced it. (§12.1)
- Set each adjustable price from its own neighboring inventory. A bid costs the continuation value lost on buying a share and an ask the value lost on selling one. Apply the position limit before evaluating that side. (§12.2)
- Specify what the desk can realize on the closing position. Marking it at the reference and crossing a costly book can produce different quotes immediately before the same deadline. (§12.2)
- In the utility model use the current-to-neighbor ratio for each active side. Keep the one-sided boundary equations when a single fill can remove the chance to quote on both sides. (§12.3)
- Use the finite grid to check a stationary skew near a cap, at short time to expiry or where a continuum approximation gives appreciably different quotes. (§12.4)
- At a fixed spread compare the immediate spread earned with the value lost over the entire proposed size. A desk can gain by posting only to reduce inventory well before reaching its hard limit. (§12.5)
- Before attributing a replay profit to inventory control, inspect how trades were assigned to the simulated quotes and how remaining shares were valued. (§12.6)
