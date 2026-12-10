# Chapter 13: Fill probability and quote placement

*Sources: H4, H5, H11, H18, B4, B17, B21, BA, C2, C4, C5, C8, C10, G7, G11 (via GLF and GOM), L0, L3*

A buyer that rests a bid must value a fill *and* a miss. The sellers that reach it can carry information. A miss can leave the buyer chasing a higher offer, and a public print at its price can belong to someone ahead. [H18 pp. 380–382; B21 pp. 394–398; G7 pp. 129–131; C4 pp. 93–97]

Section 12.3 priced the inventory change from each execution. Choosing where to post also requires its rate, quantity and subsequent price, measured for the customer or queue the quote actually faces. [GLF pp. 4–5; GOM pp. 6–8; C8 pp. 178–182; B17 pp. 327–329; L3 pp. 239–244]

## 13.1 What happens if the bid never fills?

For 500 GM shares, joining the NYSE bid at \$48.05 could save \$30 against the \$48.11 offer. In Harris’s example the bid misses and the buyer pays \$48.20, costing \$45 more than immediate execution. A dealer free to abandon the order could keep its existing inventory. A buyer required to finish must value the later offer. [H4 pp. 76–77; H18 pp. 380–382; B21 pp. 394–395]

A buy limit at or above the ask takes available offers up to its ceiling. Inside the spread it improves the bid, at the best bid it queues, and below it waits behind better prices. A market-not-held order gives the broker timing and price discretion (§2.2). A resting bid gives sellers a put, and an ask gives buyers a call, without a premium or exclusive claim. The opportunity ends on cancellation, expiry or someone else’s execution. Greater volatility or longer exposure raises its value to a fast counterparty. [H4 pp. 73–77; H18 pp. 380–382]

Displaying interest helps counterparties find it and rivals step ahead. A broker can hold a limit privately, or enter an undisplayed order that the venue can already match. Harris describes dealers holding limits free to attract market orders and learn clients’ terms. Improving a 40 bid and 50 offer to 48 and 50 lets a seller valuing the asset at 45 gain three. The immediate buyer still pays five above value, and a lower bid must wait behind 48. [H5 pp. 109–110; H18 pp. 380–382]

The 2015 Nasdaq measurements in §6.2 show why equal distance can attract different sellers. Takers selected relatively narrow spreads. They favored deeper opposite queues in small-tick Tesla and Priceline but thinner ones in large-tick Intel and Cisco, where waiting could lose the current price. [BA p. 422; B4 pp. 58–59; B4 pp. 63–68; H18 p. 382]

Now post a small, non-impacting bid at $S_0-\delta^b$, with initial reference $S_0$ and distance $\delta^b>0$. First touch before deadline $T$ fills at the bid irrespective of rank. Let $F$ denote that event and $p_F$ its probability. A missed order buys at $S_T$ with no additional crossing charge. Write $\Delta_{\rm buy}$ for execution price less $S_0$. Its expectation is [B21 pp. 394–396]

$$
\mathbb E[\Delta_{\rm buy}]
=-p_F\delta^b+(1-p_F)\mathbb E[S_T-S_0\mid F^c]. \tag{13.1}
$$

On a touch let $\tau\le T$ be its time and assume that the reference reaches the bid exactly. For a martingale on this bounded horizon, $\mathbb E[S_T\mid\mathcal F_\tau]=S_\tau$, where $\mathcal F_\tau$ is the information at touch. Every filled path has $S_\tau=S_0-\delta^b$, so the conditional mean terminal reference on $F$ is also that price. The unconditional expected change is zero. Thus for $0<p_F<1$ the missed path costs $p_F\delta^b/(1-p_F)$ on average, exactly offsetting the probability-weighted discount in (13.1). This is optional stopping at the earlier of first touch and the deadline. An exit at the ask, a queue that survives touch, or freedom to abandon the order changes the comparison. [B21 pp. 394–397; H4 pp. 76–78; H18 pp. 381–382]

A conditional forecast changes the result even when the unconditional mean terminal change at submission is still zero. Suppose that after touching the bid the expected terminal price is $S_0-\delta^b(1+r_{\rm cont})$. The dimensionless $r_{\rm cont}$ measures continuation of the fall beyond the fill. Averaging over the two paths again makes the probability-weighted cost of misses $p_F\delta^b(1+r_{\rm cont})$. Subtract the fill saving in (13.1) to obtain $\mathbb E[\Delta_{\rm buy}]=p_F\delta^b r_{\rm cont}$. Continuation makes the bid costly and reversal makes it favorable. A second departure arises when the order itself changes other traders’ behavior. If its submission raises the initial expectation of $S_T-S_0$ by $I_{\rm post}$ and prices remain martingales *after a fill*, the same decomposition gives expected shortfall $I_{\rm post}$. A bid can change the subsequent book even when no one sells to it. Replaying a large hypothetical posting against unchanged historical flow omits this response. [B21 pp. 395–397; B21 p. 402]

## 13.2 What is a place in the bid queue worth?

Harris’s price-priority example starts with a standing bid of 20 pesos. A buyer stepping to 20.01 gets the next sale. Its loss on an immediate resale is one centavo per share only while the original bid survives with enough size. The seller receives the increment that bought priority. At an unchanged price, canceling and reposting can likewise sacrifice a valuable place. [H11 pp. 248–250; B21 pp. 397–398]

For Intel and Cisco, the signed midpoint response one and twenty market orders after a fill increased with the fraction of best depth consumed (§10.3). Back-of-queue orders receive fewer sales, drawn from a population associated with larger subsequent price declines. Multiplying a front order’s payoff by a back order’s fill probability misses both effects acting together. [B17 pp. 327–329; B21 pp. 397–399]

Consider a one-lot bid at a one-tick spread $s=\Delta_{\rm tick}$. Of $k$ lots on the bid, $h_Q$ precede the dealer. A sale of $z$ lots fills it if $z\ge h_Q+1$. Until execution it stays put. If the offer depletes first, it cancels and bids one tick higher. The model’s opportunity cost $C_Q$ is one tick less the expected gain from joining the front of that new bid. [B21 pp. 397–401]

Let $G_Q(h_Q,k)$ be the expected gain per posted lot in price units under this policy. Measure events on a clock that counts changes relevant to the order, giving each possible next event its conditional probability. A new buy limit joins behind and changes the state to $(h_Q,k+1)$. A one-lot cancellation ahead gives $(h_Q-1,k-1)$, one behind gives $(h_Q,k-1)$, and the tracked lot stays. A market sale of $z\le h_Q$ advances the lot to $(h_Q-z,k-z)$. A larger sale pays $\Delta_{\rm tick}/2-f_M$ less the adverse long-horizon signed response conditional on the incoming size and depth, where $f_M$ is the signed maker fee per share. Opposite depletion pays $-C_Q$. The value is the weighted sum of these continuation values and terminal payoffs. In the full recursion, arrival probabilities can depend on $k$ and cancellation probabilities also on rank. Suppressing the opposite depth already discards information about the chance of an upward move. [B21 pp. 397–399; B17 pp. 328–329]

An explicit approximation sets the event probabilities constant, locates cancellations at the tail and gives each incoming sale only two possible sizes. Let $p_{\rm MO}$ be the probability of a sell market order per modeled event, $p_{\rm sw}$ the conditional fraction of such sales sweeping the entire bid, and $p_{\rm opp}$ the event probability of opposite depletion. Ordinary sales remove one lot from the front. Write $\mathcal R_\infty^0$ and $\mathcal R_\infty^1$ for the adverse signed responses to an ordinary sale and a sweep, respectively, and $A_i=\Delta_{\rm tick}/2-f_M-\mathcal R_\infty^i$ for the fill gains of type $i=0,1$. At an interior position only an ordinary sale moves the order one step forward. A sweep ends the wait at $A_1$, and an opposite depletion ends it at $-C_Q$. The front boundary $G_0$ is taken from the book’s continuum model. It assigns the mixed fill payoff $(1-p_{\rm sw})A_0+p_{\rm sw}A_1$ weight $1-p_{\rm opp}$ and the missed-quote payoff $-C_Q$ weight $p_{\rm opp}$. [B21 pp. 398–400]

In this approximation the front boundary and the terminal gains are independent of $k$. Since joins and tail cancellations then leave the value at a given interior rank unchanged, the solution depends only on $h_Q$. For positive interior $h_Q$, move the unchanged-value terms in the recursion to the left. The ordinary-sale term becomes $p_{\rm MO}(1-p_{\rm sw})[G_Q(h_Q-1)-G_Q(h_Q)]$. Replacing the bracketed one-lot difference by $-G_Q'(h_Q)$ gives the continuum equation. Its constants are the characteristic queue depth $h_*$, the far-back payoff $G_\infty$ and the sweep weight $w_{\rm sw}$. [B21 pp. 399–401]

$$
h_*G_Q'(h_Q)+G_Q(h_Q)=G_\infty,\qquad
h_*=\frac{p_{\rm MO}(1-p_{\rm sw})}{p_{\rm MO}p_{\rm sw}+p_{\rm opp}},\qquad
G_\infty=w_{\rm sw}A_1-(1-w_{\rm sw})C_Q,\quad
w_{\rm sw}=\frac{p_{\rm MO}p_{\rm sw}}{p_{\rm MO}p_{\rm sw}+p_{\rm opp}}. \tag{13.2}
$$

Here $h_*$ measures lots advanced by ordinary sales per sweep or opposite depletion, in expectation. Far from the front the two terminal events compete before ordinary sales can clear the volume ahead. Their normalized probabilities explain the weights in $G_\infty$. Integrating (13.2) from the front gives the queue premium and, when $G_0>0>G_\infty$, its break-even depth $h_c$, the rank where expected gain is zero. [B21 pp. 399–401]

$$
G_Q(h_Q)=G_\infty+(G_0-G_\infty)e^{-h_Q/h_*},\qquad
h_c=h_*\log\!\left(1+\frac{G_0}{-G_\infty}\right). \tag{13.3}
$$

One $h_*$ farther back leaves $e^{-1}$ of the premium over the rear payoff. At fixed sale and opposite-depletion rates, more sweeps shorten that distance. Larger losses on sweeps reduce $G_\infty$. A sign change needs opposite endpoint signs. Since the approximation smooths one-lot steps, a threshold below one lot distinguishes the front from the rest more reliably than it locates a discrete cutoff. [B21 pp. 399–401]

Bouchaud and co-authors illustrate the scale with ordinary and sweep impacts near 0.5 and 0.8 tick, a rebate near 0.25 tick, a sweep fraction near one quarter, an opposite-depletion probability below one percent and $w_{\rm sw}$ near one half. Ordinary fills then earn about 0.25 tick, sweeps lose about 0.05 tick, and the front mix before the small depletion correction earns about 0.175 tick. Taking the authors’ rounded $G_0\simeq0.175\Delta_{\rm tick}$ gives $C_Q\simeq0.825\Delta_{\rm tick}$. Equation (13.2) gives $h_*\simeq1.5$ lots and $G_\infty\simeq-0.4375\Delta_{\rm tick}$. Equation (13.3) then puts break-even near half a lot ahead. The restricted policy can give a negative value to a bid deep in a long queue. Deciding whether to withdraw it requires valuing the actual alternative, including priority lost on reentry, signals from the offer, and the opportunity to cancel before the next price move. [B21 pp. 399–402; H11 pp. 249–250]

## 13.3 What does an observed fill percentage measure?

Group postings by their distance from the midpoint at entry. Executions divided by all submissions in the group estimate fill probability under the observed cancellation policy. Nasdaq’s 2013 median daily message-to-trade ratios were 22.3 for AAPL and 80.7 for ISNS. Cancellations were 43.3% and 46.4% of all messages, respectively. These percentages include insertion and execution messages in the denominator and do not give the fraction of orders canceled. [C4 pp. 93–95]

On July 30, 2013, 905 AAPL orders entered less than two cents from the midpoint and 78.6% executed. At exactly two cents 64.7% of 3,053 posts executed. Beyond ten cents the probability fell to 2.3%, yet that group supplied 21% of all executions because it contained 195,415 postings. At exit, only 3.8% of executions occurred beyond ten cents from the then prevailing midpoint. An order initially far away can spend its final moments near the touch. The distinction matters to a desk choosing how often to reprice. Holding a price fixed until it becomes competitive gives a different exposure from maintaining a fixed *distance* to a moving reference. [C4 pp. 94–96; C8 pp. 178–180]

The tail of placement distances *among fills* and the fraction filled *among postings at one distance* condition on different populations. In the opening half-hour unusually many quotes posted six cents away traded as the mean spread fell from 15.2 cents toward 12. The authors suggest quotes adjusted slowly to declining uncertainty. These eventual-fill frequencies still leave open which order at a given price receives the next execution. [C4 pp. 95–97; B17 pp. 327–329]

A model can specify this last probability directly. Suppose there is a continuous block of standing supply with density $D_{\rm book}$ shares per price unit above the midpoint $S$, up to the end of the block. A small offer at $S+\delta$, for nonnegative depth $\delta$ within the block, has $D_{\rm book}\delta$ shares in front of it in this approximation. An incoming buy with exponentially distributed size and mean $\bar z_{\rm MO}$ clears that volume with probability $\exp(-D_{\rm book}\delta/\bar z_{\rm MO})$. Thus a steady rate $A^a$ of independent buy arrivals yields this active offer's unit-fill intensity [C8 pp. 178–180; GLF pp. 4–5]

$$
A^a e^{-\kappa\delta},\qquad \kappa=D_{\rm book}/\bar z_{\rm MO}. \tag{13.4}
$$

Denser depth raises $\kappa$ and larger buys lower it. The calculation neglects the maker’s size and within-level rank. For NFLX, the exponential fit used five minutes from 12:55 p.m. on June 21, 2011, and 500-millisecond resting times. GLF specifies an exponential execution *rate* directly. For independent Poisson arrivals at a constant fill rate, the chance of at least one fill during a fixed resting interval is one minus the exponential of minus the rate times the interval. The separate probability of filling *on an arriving buy* is the fill rate divided by the buy arrival rate in the thinning model. [C8 pp. 178–180; GLF pp. 4–5; C4 pp. 95–97]

A risk-neutral dealer liquidating at the midpoint earns $\delta$ per filled share. With matching-order probability $p$, its expected gain $p\delta e^{-\kappa\delta}$ peaks at $1/\kappa$, where a fraction $1/e$ of matching orders fills. If each completed round trip first buys at the ask, the gain per share is $\delta-s/2$ for full spread $s$. Multiplying by (13.4) and differentiating moves the optimum to $s/2+1/\kappa$. Increasing arrivals scales both objectives uniformly, leaving their maximizing distances unchanged. [C2 pp. 38–39; C5 pp. 113–119]

## 13.4 How much should an unfinished sale concede?

A seller with $q>0$ shares can post only unit asks before deadline $T$. A fill adds $S+\delta$ to cash and removes a share. The reference $S$ is driftless Brownian with volatility $\sigma$. At zero inventory the desk stops. At expiry remaining shares sell for $q(S-\alpha q)$, with terminal impact coefficient $\alpha\ge0$. Maximizing expected cash gives value $x+qS+h(t,q)$ because predictable Brownian gains have zero mean. Thus $h(t,0)=0$ and $h(T,q)=-\alpha q^2$. A flat two-sided dealer in §12.3 instead retains future quoting income. [C8 pp. 179–182; C10 pp. 241–243; GLF pp. 4–5]

A unit sale changes surplus plus marked wealth by $\delta+h(t,q-1)-h(t,q)$. The time until the next chance to sell is uncertain, so this whole gain enters the jump generator with rate (13.4). The depth decision and its maximizing value for unrestricted depth satisfy [C5 pp. 116–119; C8 pp. 180–182]

$$
\partial_t h+\sup_{\delta} A^a e^{-\kappa\delta}
 \big[\delta+h(t,q-1)-h(t,q)\big]=0,\qquad
\delta^*(t,q)=\kappa^{-1}+h(t,q)-h(t,q-1). \tag{13.5}
$$

The reservation ask is $S+h(t,q)-h(t,q-1)$. The optimum adds $1/\kappa$, as in §12.2. Here arrival rates affect that reservation price. Frequent opportunities to sell later let the desk demand more now. Unfilled shares near the deadline face the terminal block concession. [C8 pp. 180–184; GOM pp. 6–8]

Set $w_q=e^{\kappa h(t,q)}$, $\tau=T-t$. Multiplying the optimized equation by $\kappa w_q$ gives $\partial_t w_q=-(A^a/e)w_{q-1}$. From $w_0=1$, integration gives $w_1=e^{-\kappa\alpha}+(A^a/e)\tau$. Each integration adds a time power with its factorial divisor. After $n$ sales the terminal weight prices $q-n$ shares. The quote on Cartea p. 183 repeats the numerator’s terminal inventory in the denominator. Equation 8.7 on p. 182 starts the denominator one share lower, giving [C8 pp. 181–184; C8 p. 201]

$$
w_q(t)=\sum_{n=0}^{q}\frac{(A^a\tau/e)^n}{n!}e^{-\kappa\alpha(q-n)^2},
\qquad
\delta^*(t,q)=\frac{1+\log(w_q/w_{q-1})}{\kappa}. \tag{13.6}
$$

With 50 buy opportunities per minute, $\kappa=100$ per dollar, $\alpha=0.001$ dollar per share and one minute available, (13.6) gives an initial offer about 2.36 cents above the midpoint for five remaining shares. At one remaining share it gives 3.96 cents. If all five remain after thirty seconds the offer is only 1.72 cents above the midpoint. A fill moves the desk to a curve where it can ask for more, while a wait without a fill draws its offer inward. Across 10,000 simulated five-share programs under these settings the most common outcome was to finish passively. Some runs needed a terminal market sale and some earned less per share than the time-average midpoint. An average improvement over that benchmark does not assure completion or a saving on an individual path. [C8 pp. 183–186]

Two limits expose the role of the deadline. At expiry the prescribed distance approaches $1/\kappa-\alpha(2q-1)$, because a sale avoids precisely that marginal terminal cost. A negative answer exceeds the domain of the thinning probability in (13.4). One can impose a lower bound in the original maximization and solve the resulting control problem, or explicitly price an immediate market sale at the bid. Simply treating an infeasible passive quote as a market order assigns it the wrong proceeds and timing. For fixed positive $q$ and a distant deadline, the leading polynomial terms give $w_q/w_{q-1}\sim A^a\tau/(eq)$. The required premium grows logarithmically with available time. This increase depends on charging for remaining inventory only at the end. [C8 pp. 182–185; C8 p. 189]

## 13.5 Which risks and fill terms change the posting decision?

Charging $\phi q^2$ per unit time changes the recursion to $\partial_\tau w_q=(A^a/e)w_{q-1}-\kappa\phi q^2 w_q$. From $w_0=1$, each successive state has a constant limiting input and a positive decay rate for $\phi>0$. Hence $w_q/w_{q-1}\to A^a/(e\kappa\phi q^2)$ and the unrestricted long-horizon ask distance tends to $\kappa^{-1}\log[A^a/(\kappa\phi q^2)]$. Waiting now incurs a continuing charge. A fill model derived by thinning an arrival probability still requires a feasible nonnegative distance. [C8 pp. 184–189; C8 pp. 201–202]

For a bounded increasing terminal cost $\ell_{\rm end}(q)$ with $\ell_{\rm end}(0)=0$, replace each terminal weight in (13.6) by $e^{-\kappa\ell_{\rm end}(q-n)}$. A posting fee $f_M$ instead reduces the concession on each executed share to $\delta-f_M$. Holding continuation fixed moves the ask out by $f_M$, or inward for a rebate. Continuation must also be recomputed with fees on the future shares actually filled. [C8 pp. 201–202; B17 pp. 327–329]

For exponential utility $-e^{-\gamma W}$ on proceeds $W$, interpret $h$ as the excess certainty equivalent above $x+qS$. The single active ask in (12.4) has monetary fill gain $g=\delta+h(t,q-1)-h(t,q)$, Brownian risk charge $\gamma\sigma^2q^2/2$, and optimality condition $(\gamma+\kappa)e^{-\gamma g}=\kappa$. The ask distance therefore equals $c_\gamma+h(t,q)-h(t,q-1)$, where $c_\gamma=\log(1+\gamma/\kappa)/\gamma\to1/\kappa$ as $\gamma\to0$. For a multi-share lot the utility applies to the entire fill gain (§13.6). [C8 pp. 186–189; GOM pp. 6–8]

The parameter change of §12.3 also works for this one-sided sale. Set $\phi=\gamma\sigma^2/2$ and the cash baseline to $eA^a(1+\gamma/\kappa)^{-(1+\kappa/\gamma)}$. Matching the optimized fill coefficient and the terminal and flat conditions gives the same inventory adjustment. The utility seller’s static concession remains $c_\gamma$. [C8 pp. 186–189; GOM pp. 6–8]

At the fixed spread in §12.5, an independent full-fill probability multiplies the gain on a possible execution. For a given continuation value it preserves the sign of that gain, but fewer fills also change continuation. At the ask, a feasible $z$-share posting with conditional full-fill probability $P_{\rm full}(z)$ earns $P_{\rm full}(z)[zs/2+h(t,q-z)-h(t,q)]$ per matching arrival. The bid uses $q+z$. Maximizing over sizes including zero lets a long desk offer more or withdraw its bid (§12.5). Changing fill probability therefore changes the cost of reversing the first trade as well as the expected gain on entry. [C10 pp. 241–246; C10 p. 257]

If every market buy changes the price forecast, a buy hitting someone ahead still updates the dealer’s signal. Compare execution and nonexecution *after the same information arrives*. Only their inventory-changing difference receives the fill probability. The signal update retains the full buy rate. On the large-tick evidence in §10.3, future price changes also depend on penetration, requiring a separate conditional payoff on fills. [C10 pp. 253–257; B17 pp. 327–329]

### How much time does the desk need to risk opening one lot?

The touch exercise can be solved explicitly for a desk permitted to hold at most one lot long or short. Let a market order on either side arrive at rate $A$, let its independent probability of filling a posted unit be $p_f$, and put $a_f=A p_f$. The desk can join either touch, the spread is $s$, and the terminal liquidation costs $s/2+\alpha$ for the single lot, as derived in §12.5. There is a running charge $\phi$ per unit of time spent long or short. Write $x(\tau)$ for the surplus when flat less the surplus when long, with $\tau$ the time remaining. Symmetry makes the short surplus equal the long one. At the deadline $x(0)=s/2+\alpha$. From flat an execution earns $s/2-x$. From long a sale earns $s/2+x$ and releases the inventory. These two numbers determine the entire decision. [C10 pp. 241–243; C10 p. 257]

The derivative of the flat surplus with respect to time remaining is $2a_f[s/2-x]_+$, because the flat dealer has two possible executions. That of the long surplus is $-\phi+a_f[s/2+x]_+$, because it has only its ask. Subtracting gives the evolution of $x$. Assume $\alpha>0$. When very little time remains, the flat dealer stays out and the long dealer offers. On this branch $x'=\phi-a_f(s/2+x)$. Its solution is $x=\phi/a_f-s/2+(s+\alpha-\phi/a_f)e^{-a_f\tau}$ for positive $a_f$. If $a_fs\le\phi$, that solution stays at or above $s/2$. Here $a_fs$ is a spread times the effective rate on one side, in the same currency per time as the running charge $\phi$ for one lot. The potential round-trip revenue buys too little relief from the charge on time spent holding stock for a flat desk ever to start dealing. If $a_fs>\phi$, it reaches $s/2$ when the remaining time equals [C10 pp. 241–243; C10 p. 257]

$$
\tau_{\rm open}=\frac1{a_f}\log\!\left(1+\frac{a_f\alpha}{a_fs-\phi}\right).
$$

For longer remaining times the flat desk posts both sides. On that branch $x'=\phi+a_f(s/2-3x)$, so $x$ tends toward $(\phi/a_f+s/2)/3<s/2$ and the bid and ask remain worth posting. For scale, take the 300-second example’s spread 0.01, per-side rate $50/300$ per second and terminal quadratic coefficient 0.01, with running charge $10^{-4}$, but impose the one-lot cap of this calculation. With certain fills, the desk can open from flat until about 4.35 seconds before the close. If just one in ten arrivals executes the order, the cutoff increases to about 75.2 seconds. At one in twenty the desk never initiates a position from flat. A worse chance of execution on a single quote makes the eventual reversal harder as well. Merely discounting the expected spread on entry leaves out that second effect. When failures to fill are related to future price moves, the independent probability used in this calculation must be replaced by the corresponding conditional state transitions. [C10 pp. 241–243; C10 p. 257; B17 pp. 327–329]

## 13.6 Which distance earns the most on the fills it attracts?

The exponential law in §12.3 loses the same fraction of fills per extra price unit at every distance. When a fill curve steepens or flattens, the optimal concession changes with the quote itself. GLF and GOM supply the models for the damaged Guéant market-making chapter. [GLF pp. 4–5; GLF p. 20; GOM pp. 5–8; G7 pp. 125–126]

Let $\Lambda(\delta)$ be one side’s rate of $\Delta$-share fills at distance $\delta$ from reference $S$. For surplus $h(t,q)$ in currency, $p=[h(t,q)-h(t,r)]/\Delta$ is the continuation cost per share of moving to $r=q+\Delta$ on a bid or $r=q-\Delta$ on an ask. A fill yields $\Delta(\delta-p)$ including continuation. Only inventories reachable within the cap are eligible. [GLF pp. 4–5; GOM pp. 5–8]

Under the running-penalty objective the charge for time spent holding inventory enters the backward equation separately. During a short interval, the expected contribution of the quote is its fill rate times that interval times its gain on execution. Under exponential utility, take the change in utility on execution and divide by the positive marginal utility of current marked wealth plus its continuation surplus. Writing $\xi=0$ for the first objective or $\xi=\gamma>0$ for the second, the optimized contribution per unit time is [GOM pp. 6–8]

$$
H_{\xi}^{\rm fill}(p)=\sup_{\delta}
\begin{cases}
\Lambda(\delta)\Delta(\delta-p),&\xi=0,\\[2pt]
\dfrac{\Lambda(\delta)}{\xi}\big(1-e^{-\xi\Delta(\delta-p)}\big),&\xi>0 .
\end{cases}
\tag{13.10}
$$

For $\xi=0$, differentiation gives $\Lambda+\Lambda'(\delta-p)=0$ at the optimum. The first term values a price improvement on every execution still obtained. The second counts the gain lost when the higher concession reduces arrivals. Define the local price scale $d_\Lambda(\delta)=-\Lambda(\delta)/\Lambda'(\delta)$, the reciprocal of the proportional fall in fills per unit of additional distance. With utility, the derivative becomes $\Lambda'(1-e^{-\xi\Delta(\delta-p)})+\xi\Delta\Lambda e^{-\xi\Delta(\delta-p)}=0$. Both conditions give the required concession, evaluated at the distance that produces it. [GOM p. 5; GOM pp. 8–10]

$$
\delta^*-p=
\begin{cases}
d_\Lambda(\delta^*),&\xi=0,\\[2pt]
\log(1+\xi\Delta d_\Lambda(\delta^*))/(\xi\Delta),&\xi>0 .
\end{cases}
\tag{13.11}
$$

A desk can use (13.11) when the rate is positive, twice continuously differentiable, has strictly negative slope, tends to zero far from the reference, and satisfies $\sup_\delta \Lambda\Lambda''/(\Lambda')^2<2$. To see why curvature matters, in the cash case solve $p=\delta+\Lambda/\Lambda'$. The derivative of its right side is $2-\Lambda\Lambda''/(\Lambda')^2>0$. Any rise in the continuation cost therefore gives a unique, more distant optimal price. The same bound makes the utility first-order relation strictly increasing. The optimized reward per unit time decreases with $p$, since every feasible quote then gives up more value on a fill. Putting the two side-specific rewards into the finite inventory equations yields a unique finite-horizon surplus under these assumptions. When $\Lambda=Ae^{-\kappa\delta}$, the local price scale is $1/\kappa$ everywhere. This recovers the level-independent concession in §12.3 and identifies precisely which assumption made that shortcut possible. [GOM pp. 5–12; GLF pp. 4–5]

On a tick grid compare (13.10) at feasible prices with keeping or withdrawing the order. Repricing can forfeit time priority. The France Telecom replay (§10.3) rounded quotes and held them until execution or timeout. Its trade-at-quote fill convention lets a hypothetical posting receive executions that standing orders ahead could absorb. Rounding continuous quotes cannot by itself recover that selection effect. [GLF p. 20; G7 pp. 125–126; G7 pp. 135–137]

Here each arrival credited to the dealer fills one complete lot. In §12.5 the chosen posting size has its own full-fill probability. For a partially reached posting use the distribution of executed shares, including zero, to value each resulting inventory. Venue rates already measured in shares per second include quantity. Converting an event count requires its conditional size distribution. [C10 pp. 241–246; G7 pp. 129–131; GOM pp. 5–8; L3 pp. 242–244]

## 13.7 When should the dealer rest, reprice or cross?

An execution schedule can allow a band around its target because forecast volume and impact are uncertain. Guéant chooses a band where optimal speed changes little, and it may tighten toward the deadline. A dealer disposing of inventory has discretion over this child order even when the parent must finish. [G7 pp. 127–132; L3 pp. 231–233]

A resting seller compares its execution price with the later bid *conditional on missing*, as in §13.1. A dark midpoint fill likewise saves a concession on the shares matched but leaves the rest to trade. A fixed per-share shortfall cost makes the missed-path price an explicit model input. [G7 pp. 124–126; G7 pp. 129–131]

For the fixed-cost case, consider a buyer seeking $D$ shares in one slice. It buys $M$ shares immediately and posts $L$ shares at the bid, initially behind $V^b$ shares. Write $U_b$ for the model’s outflow at the bid over the slice, counting queue removals from marketable orders and cancellations. The volume available to the child is $(U_b-V^b)_+$, where $(x)_+=\max(x,0)$. Let $Y$ be the passive shares credited to it. With full spread $s$, signed maker fee $f_M$, taker fee $f_T$, and positive charge $c_{\rm miss}$ per share of shortfall, its modeled cost over the initial midpoint is [G7 pp. 130–131]

$$
\begin{aligned}
Y&=\min\{L,(U_b-V^b)_+\},\\
C_{\rm slice}&=(s/2+f_T)M+(f_M-s/2)Y+c_{\rm miss}(D-M-Y)_+ .
\end{aligned}
\tag{13.12}
$$

The first $V^b$ shares of outflow advance the buyer without filling it. Further outflow gives a partial or full execution. The rebate $f_M<0$ applies only to shares credited to the order. Minimize expected cost under the outflow distribution for the slice. A feed reporting aggregate cancellations alone cannot distinguish those ahead, which advance the child, from those behind it. [G7 pp. 130–131; G7 pp. 135–136; L3 pp. 239–243]

The decision for the *last* share makes the dependence on that distribution explicit. In the single-venue optimum of the quoted model, $M+L=D$. Replace an immediately bought share by one additional share at the back of the passive child. With probability $\Pr(U_b>V^b+L)$ in the continuous-volume marginal calculation, it fills and costs $f_M-s/2$ relative to the initial mark. Otherwise the desk pays $c_{\rm miss}$. An interior solution equates this weighted marginal cost to $s/2+f_T$. If $c_{\rm miss}>s/2+f_T>f_M-s/2$, a marginal passive share must fill with probability at least $(c_{\rm miss}-s/2-f_T)/(c_{\rm miss}+s/2-f_M)$ to be as cheap as the immediate purchase. At equality this comparison selects the last share to leave in the queue. A longer queue reduces the tail probability for any fixed $L$. A more severe shortfall charge raises the cost of relying on that tail. For integer shares the same reasoning compares the expected costs of adjacent choices, using the probability of satisfying the next whole share. Across venues the trader may post a total larger than $D$ to improve its chance of meeting the deadline. Simultaneous executions can then buy more than required, which introduces a cost for excess inventory as well as a cost for finishing short. [G7 pp. 129–132]

For dynamic placement, let midpoint $S$ be a martingale, spread $s$ be measured in price units on a tick grid, and $Z$ be a finite state for depth or imbalance. Guéant adds the generators of independent spread and signal chains, or allows a joint matrix if they are dependent. A passive sale of $z$ shares at offset $j$ from the best ask earns $S+s/2+j\Delta_{\rm tick}$. Join at $j=0$, stand behind at $j=1$ or improve at $j=-1$ when the spread exceeds one tick. Waiting and an immediate sale at the bid are also feasible. The fill-rate estimate must correspond to that state, price and full-lot execution. [G7 pp. 132–134]

The seller targets $q^*(t)$, incurs running tracking cost $g_{\rm tr}(q-q^*(t))$, and maximizes expected $X_T+q_TS_T-\ell(q_T)$ less accumulated tracking costs. Write value as $X+qS+J_{s,Z}(t,q)$. The martingale midpoint disappears from the surplus equation, although volatility may enter the target or terminal cost. At the current state write $\lambda_j$ for the rate of a complete passive fill at offset $j$ and $m$ for the number of shares in an admissible immediate sale. In the next two equations $J(t,q)$ abbreviates $J_{s,Z}(t,q)$ with spread and signal held fixed. [G7 pp. 132–135; L3 pp. 231–233]

$$
\begin{aligned}
R_{\rm post}&=\max\left\{0,\max_j\lambda_j
 \left[z(s/2+j\Delta_{\rm tick})+J(t,q-z)-J(t,q)\right]\right\},\\
J_{\rm cross}&=\sup_m\left\{-ms/2+J(t,q-m)\right\}.
\end{aligned}
\tag{13.13}
$$

$R_{\rm post}$ is a currency gain *per time*, including zero for abstention. $J_{\rm cross}$ is the currency value reached immediately by paying half the spread on each share sold. Continuous depths can miss the best feasible choice when only a few ticks fit inside the spread. For the book-state generator $\mathscr L_{s,Z}$, each transition contributes its rate times its surplus change. The limit-order Hamilton–Jacobi–Bellman equation gains a second condition for immediate market sales, giving the quasi-variational inequality [G7 pp. 133–135]

$$
\min\left\{-\partial_tJ-\mathscr L_{s,Z}J
       +g_{\rm tr}(q-q^*(t))-R_{\rm post},\quad J-J_{\rm cross}\right\}=0,
\qquad J_{s,Z}(T,q)=-\ell(q).
\tag{13.14}
$$

When waiting beats every positive immediate sale, the first expression vanishes. When a positive $m$ attains $J$ in (13.13), immediate execution realizes that value. The book allows $m=0$, which always reproduces $J$. Even when all positive sales are worse, the crossing supremum can therefore equal $J$. To implement the rule, require an attaining positive size for an immediate sale and use the waiting equation when continuation is optimal. The policy can be tabulated by time, inventory, spread and signal. At the same spread, a seller behind schedule may cross where a seller on target still waits. [G7 pp. 132–135]

Finer conditioning by venue, spread and selection needs enough recent events in each state. Longer windows can mix regimes. Posting the next child while the first still rests may gain priority, reveal the seller’s intent, or cause an unwanted fill during cancellation. Choosing simultaneous postings requires including pending orders in the state. [G7 pp. 135–137; L3 pp. 239–244]

## 13.8 How much of an order belongs in each queue?

A dealer covering a short has decided to bid for 500 shares at €95. The same bid can be sent to three venues. The shortest visible queue need not finish first. A busier venue may have more shares waiting in front *and* enough arriving sellers to consume them sooner. Nor is the venue that could finish all 500 shares by itself necessarily the right home for the largest child when the parent is split. The dealer can exploit several streams of sellers at once. For a passive buy, the relevant flow is selling against the bid. The first line describing the rates on Lehalle and Laruelle p. 240 calls it buying, although the worked calculation and the preceding definition require incoming sales. [L3 pp. 239–242; G7 pp. 129–131]

Write $D$ for the total shares to buy, $Q_n^{\rm ahead}$ for the shares with execution priority over a new bid on venue $n$, and $r_n$ for the rate in shares per second at which incoming sales consume those shares and the new order. The shares ahead include bids at *better* prices on the same venue, as well as those already at €95. In the example Euronext shows 325 shares at €95 but there are 75 ahead at €96 and 50 at €97. The priority burden is 450 shares. The other two burdens are 100 on Chi-X and 200 on Turquoise. The estimated consumption rates are respectively 10, 5 and 5 shares per second. These rates summarize recent trading in a stylized example. A newly observed queue can shrink by cancellation, grow at a better price, or lose its status as the relevant quote altogether. [L3 pp. 239–241; B21 pp. 397–399]

For a positive child of size $z_n$, the predicted last share executes at $(Q_n^{\rm ahead}+z_n)/r_n$ seconds under a constant-flow approximation. Sending everything to Euronext, Chi-X or Turquoise would then take 95, 120 or 140 seconds. The clock for the *whole* parent stops at the last child’s completion. Among venues carrying positive orders, if one child finishes early and another finishes late, transferring shares from the late venue to the early venue reduces the latest finish until either their times agree or one child is removed. Equivalently the capacity to fill our *own* shares by time $u$ on venue $n$ is $[r_nu-Q_n^{\rm ahead}]_+$, where $[x]_+=\max(x,0)$. The smallest common deadline $u^*$ and the associated continuous split solve [L3 pp. 239–242]

$$
\sum_n[r_nu^*-Q_n^{\rm ahead}]_+=D,\qquad
z_n=[r_nu^*-Q_n^{\rm ahead}]_+ . \tag{13.15}
$$

An unused venue has too much ahead to reach the new bid by that deadline. Including only the active venues, $u^*=(D+\sum Q_n^{\rm ahead})/\sum r_n$. The plus sign counts work others have already placed in line. The minus sign printed in the book’s time formula on p. 241 would produce a negative time for this example. All three venues are active here, so the continuous finish is $(500+750)/20=62.5$ seconds. Euronext takes 175 shares, Chi-X 212.5 and Turquoise 112.5. Rounding to the book’s 175, 212 and 113 preserves the total and gives finish times of 62.5, 62.4 and 62.6 seconds. The table’s common 62.5 is the result before rounding. The fastest venue for an unsplit order takes fewer shares than Chi-X because its first 45 seconds of selling are needed merely to reach this bid. [L3 pp. 239–242]

Equation (13.15) treats consumption as deterministic. Equal mean completion times do not determine the expected last finish when venue flows fluctuate together. A print on one venue can trigger cancellations elsewhere. Compare shares per second at equal price, or price at equal share flow. Figure 3.17 names opposite-best distance in its caption but midpoint distance on its axis. Choose one consistently when venue spreads differ. Order counts require conditional quantities before they become share rates. [L3 pp. 239–244; G7 pp. 135–137]

### Which queue will be there when the order arrives?

A one-way link delay $\tau_{\rm link}$ and decision time $d_{\rm decide}$ make the observed book $2\tau_{\rm link}+d_{\rm decide}$ seconds old on arrival. With negligible decision time, one update per round trip occurs at $f=1/(2\tau_{\rm link})$. A two-millisecond link gives 250 updates per second. In the Barclays and Total comparison of top-five-level updates across venues and at the primary, 500 per second corresponds to a one-millisecond link. Clustering can stale the order even below that average rate. [L0 pp. 21–25; L3 pp. 239–243]

A book-or-cancel order rejects an unintended cross at arrival and may sacrifice the fill. A lit snapshot can omit hidden size or double-count interest shown across venues. A dark venue may expose only trade reports and the desk’s own fills. Past prints establish traded size and price, while the child’s rank and state at arrival determine which shares it can obtain before its deadline. [L0 pp. 22–25; L3 pp. 239–244; G7 pp. 135–137; B17 pp. 327–329]

## 13.9 Across the five books

**Overlap.** Harris’s missed GM purchase and Bouchaud’s martingale experiment both price the later execution on a miss. Under time priority, whether a touch fills the bid depends on volume ahead and incoming sale size. What the dealer then owns also depends on the future price conditional on that execution. [H4 pp. 73–78; H18 pp. 380–382; B21 pp. 394–399; B17 pp. 327–329; G7 pp. 129–131; L3 pp. 239–243]

**Extension.** Cartea uses price-dependent fill rates to optimize a new quote after each sale. Guéant lets the seller wait, post at a feasible tick, or cross when its schedule justifies immediate execution. Lehalle and Laruelle carry the placement decision across venues using queue burden and the rate of shares reaching each child. [C2 pp. 38–39; C8 pp. 178–183; C10 pp. 241–246; GLF pp. 4–5; GOM pp. 6–8; G7 pp. 132–137; L3 pp. 239–244]

**Disagreement and gaps.** A dealer negotiating a fixed lot can use a full-fill rate at each distance. In a one-tick public book, priority can dominate a small price improvement. Both fill frequency and the subsequent price move depend on the size of the orders that reach that rank. An independent miss probability adjusts frequency alone. Estimating richer transitions requires recent observations in every state used. [B17 pp. 327–329; B21 pp. 397–401; C10 p. 257; G7 pp. 124–126; G7 pp. 135–137; L0 pp. 22–25; L3 pp. 242–244]

## 13.10 Summary for the market maker

- Compare the quote price on fills with the conditional cost of completing the order when it fails. Include both outcomes in the comparison with crossing immediately. (§13.1)
- Value the priority already earned using the number of shares ahead, the orders that can reach it, and the cost of chasing a change at the opposite quote. (§13.2)
- Estimate a posting’s chance of trading using comparable submissions, including cancellations, and preserve the distinction between distance at entry and at exit. (§13.3)
- For a compulsory sale, recompute the marginal value of one fewer share after each fill and as time to the deadline runs out. (§13.4)
- For a two-sided desk, charge for the possibility that the opening fill succeeds and no offsetting fill arrives before liquidation. (§13.5)
- Match the size and price units of the fill curve to those of the contract; use the local change in execution intensity to price an additional unit of concession. (§13.6)
- Give a posting a feasible tick and compare its expected continuation value with waiting or crossing under the parent order’s inventory constraint. (§13.7)
- Split passive orders using queue burden and opposing flow at the expected time of arrival. State whether the split buys faster completion or a better price. (§13.8)
