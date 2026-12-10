# Chapter 6: The limit order book

*Sources: H4, B3, B4, B5, B6, B7, B8, C1, C3, C4, L3*

A dealer sees two hundred fewer shares at its quoted bid. An aggressive seller has traded, another buyer has canceled, or a price change has promoted a different queue. Each leaves a different exposure. Distinguishing them starts with the messages and ends with the probability that the dealer’s price survives until it can trade. [H4 pp. 84–85; B3 pp. 50–51; B6 pp. 102–105; C1 pp. 21–26; C3 pp. 47–49; L3 pp. 215–219]

## 6.1 Reconstructing the queue

Displayed depths $V^b_t,V^a_t$ sum the visible shares at the best bid $b_t$ and ask $a_t$. Under first-in, first-out priority at a given price, canceling shares ahead advances the dealer, whereas canceling shares behind leaves its priority intact. The same decrease in total shares is compatible with either. Under pro rata allocation the decrease changes the denominator of the dealer’s allocation (§2.3). [B3 pp. 50–51; C1 pp. 21–25; C3 pp. 47–48]

Reconstruct the displayed book from the Nasdaq ITCH order-message feed by storing each submission’s identifier, side, price and remaining shares. Subtract partial executions and cancellations, remove fully depleted orders, and sum the survivors by price. A cancellation's zero price refers back to its submission. A full execution’s zero quantity field refers to its outstanding remainder. A resting sell execution identifies aggressive buying. Grouping same-price executions in the same millisecond into one incoming order was an analytical choice in the AAPL sample of July 30, 2013. [C1 pp. 21–24; C3 pp. 47–50; C4 p. 85]

Two QQQQ sells at \$45.48 shared a timestamp but offered 2,000 and 500 shares under different identifiers. Recover the outstanding quantity and original price of each earlier order deleted at that time before calculating net depth. Level totals conceal which instruction was withdrawn. A dark venue also conceals the pretrade queue. [C3 pp. 47–48; C1 pp. 22–24]

On Euronext a seller posted 90,000 shares at 408 francs and displayed 10,000. A buyer took 60,000 at that price, leaving a refreshed display of 10,000 and 20,000 hidden. Identical snapshots bracketed six times the original display in executions at one price. Nasdaq identifies executions against nondisplayed orders, revealing that part of the reserve only after a match. [H4 pp. 84–85; C1 pp. 23–24; C3 pp. 47–48]

The 10,000th Nasdaq event on October 1, 2013 arrived at about 09:42 for HPQ and 12:04 for FARO. HPQ stood at \$21.15/\$21.16, compared with a twenty-cent spread for FARO near \$41. The reported depth in the first two levels on the two sides exceeded 1,000 shares for HPQ and fell below 100 for FARO. Equal event counts expose dealers to different clock times and different costs of consuming the touch. [C1 pp. 21–22; C1 pp. 24–29; B4 pp. 58–62]

## 6.2 Measuring depth around a moving price

Measure a bid at $p$ by $d=b_t-p$ and an ask by $d=p-a_t$. A submission inside the old spread has negative distance from the old quote. A resting order has nonnegative current-quote distance. Distance from the opposite best is $d^\dagger=d+s_t$, with $s_t=a_t-b_t$. This coordinate avoids anchoring the mean profile at a queue occupied by definition. [B3 pp. 50–51; B4 pp. 64–69]

In 2015 Nasdaq data for Cisco, Intel, Tesla and Priceline, mean dollar depth against distance from the opposite best rose to an interior maximum, then fell slowly with local round-distance peaks. Snapshots at 10:30 on August 3, especially for Tesla and Priceline, had empty ticks where the mean showed appreciable volume. A forced sale crosses these gaps to the next occupied price. [B3 pp. 50–51; B4 pp. 68–70; C1 pp. 24–27]

In 120 Nasdaq stocks with a one-cent tick, mean spread for fine-grid names was roughly 0.001 times the share price. Below \$10 this extrapolates below one tick. Sampling on best-quote events, Intel usually had a one-tick spread. At that spread a dealer could improve priority by arriving earlier, while a one-tick price improvement would trade. Small-tick books admitted spreads of tens of ticks with roughly exponential upper tails. [B4 pp. 58–60; B4 pp. 62–65; B4 pp. 69–70; C1 pp. 24–27]

Submissions peaked at the same-side best but extended far behind it. Inside orders rapidly closed occasional wide spreads in large-tick stocks. Sparse small-tick names had a secondary placement peak at about one spread. Cancellations by distance resembled submissions, consistent with rapid withdrawals. Marginal profiles leave the fate of an individual order ahead unresolved. [B4 pp. 63–66; C1 pp. 21–24]

For most market and limit orders sizes were small, but the observed upper-tail fraction above $z$ fell approximately as $z^{-5/2}$, with an exponent that varies across markets. One exceptional placement can generate a heavy tail in total best depth. Many small orders can coexist, making extremely small queues less common than extremely small orders. [B4 pp. 66–68; C4 pp. 82–85]

Averaging each two-minute slot across trading days, the four-stock study found about four times as much submitted and aggressive dollar volume in the busiest slots as in the quietest. Best depth near the close was around twenty times opening depth in the two large-tick names. AAPL in 2013 instead had somewhat elevated opening depth, wide opening spreads and a closing depth surge. Even restricting the four-stock study to 10:30–15:00, takers selected narrower spreads than random timestamps. They selected larger opposing queues in small-tick names and smaller ones in large-tick names, where the last shares may soon disappear. [B4 pp. 59–65; B4 pp. 67–68; C4 pp. 79–84]

The upper quartile of one-minute time-weighted best depth stayed below 1,000 shares for ISNS, FARO, MENT and AAPL in 2013. AAPL’s median and upper quartile were 161 and 210 shares, versus a median traded-volume/execution-count ratio of 115.4. Large buyers can wait for replenishment, switch venues or walk the book (§4.3). Simulating independent trade size and depth omits the taker’s choice of when and where to trade. [C4 pp. 82–85; B4 pp. 59–60; B4 pp. 66–68]

## 6.3 What keeps a queue at the best price?

Count one-lot orders at a fixed best by $k$. While $k>0$, independent Poisson additions, market removals and cancellations have rates $\lambda,\mu,c_0$ per unit time. Here $c_0$ applies to the entire queue. Both removal types reduce $k$, but only a trade transfers inventory. [B5 pp. 79–81; L3 pp. 220–221]

Write $\omega=\mu+c_0$. The next event adds or removes one lot with probabilities $\lambda/(\lambda+\omega)$ and $\omega/(\lambda+\omega)$. If every depleted queue restarts at $k_0\ge1$, its occupancy probability $p_k(t)$ evolves as [B5 pp. 80–82]

$$
\frac{dp_k}{dt}
=\lambda p_{k-1}+\omega p_{k+1}-(\lambda+\omega)p_k
 +J_{\rm dep}(t)\mathbf 1_{\{k=k_0\}}.
$$

Neighboring states supply the first two inflows, and the current state loses mass whenever an event occurs. Instantaneous replacement sets $p_0=0$ and returns the depletion flow $J_{\rm dep}(t)=\omega p_1(t)$ to $k_0$. [B5 pp. 81–83]

In stationarity, balance above the source gives successive probability ratio $r=\lambda/\omega$. Below it, the downward current $\omega p_k-\lambda p_{k-1}=J_{\rm dep}$ is constant. Sum this recurrence from zero, match the tail at $k_0$ and normalize to obtain [B5 pp. 81–83]

$$
p_k=
\begin{cases}
(1-r^k)/k_0,&1\leq k\leq k_0,\\[2pt]
(1-r^{k_0})r^{k-k_0}/k_0,&k>k_0,
\end{cases}
\qquad
J_{\rm dep}=\frac{\omega-\lambda}{k_0},\qquad r<1.
$$

At a fixed modest reset size this model sustains deep queues through excursions when additions nearly balance departures. If arrivals exceed departures there is a positive probability of escaping to arbitrarily large depth. Smoothing the one-lot steps gives another way to see the role of the reset. When the depth distribution varies slowly across one lot, its interior evolution has drift $F=\lambda-\omega$ lots per unit time and diffusion coefficient $D=(\lambda+\omega)/2$ lots squared per unit time. With continuous depth $x$ in lots and density $P(x,t)$, the interior equation is $\partial_tP=-F\partial_xP+D\partial_x^2P$. The density is absorbed at zero and gains a source at the replacement size. Even assuming that the replacement is drawn from the stationary distribution leaves a family of possible depletion rates. The second-best queue has been protected from market orders until the instant it becomes best, so assigning it the best queue’s stationary law requires a separate assumption. [B5 pp. 81–83; B5 pp. 87–89; L3 pp. 224–225]

Compare the implied depth dispersion with the second-level calibration in §6.7. [L3 pp. 220–223; B5 pp. 81–83]

## 6.4 How long until the displayed depth disappears?

Let $\tau_k$ be the time to first reach zero from $k$ lots in the constant-rate model, and let $h_k=\mathbb E[\tau_k]$. The wait to the next event has mean $1/(\lambda+\omega)$. Once that event occurs the process starts afresh from the resulting queue size. With $h_0=0$, conditioning first on the wait and then on the direction gives [B5 pp. 83–85]

$$
(\lambda+\omega)h_k=1+\lambda h_{k+1}+\omega h_{k-1}.
$$

With net outflow $g=\omega-\lambda>0$, the queue must pass each of the $k$ levels immediately below its starting point before emptying. Each downward passage has the same distribution, independently of past passages. Consequently $h_k=kh_1$, and substitution gives $h_1=1/g$. The same argument gives the dispersion. Write $A(z)=\mathbb E[e^{-z\tau_1}]$ for the one-level transform, with $z$ in inverse time. The transform from $k$ is $A(z)^k$. Conditioning on the first step gives $\lambda A^2-(\lambda+\omega+z)A+\omega=0$. Expanding the bounded root with $A(0)=1$ gives the two results [B5 pp. 84–86]

$$
\mathbb E[\tau_k]=\frac{k}{g},
\qquad
\operatorname{Var}(\tau_k)=\frac{k(\lambda+\omega)}{g^3}.
$$

At four additions and five departures per second a nine-lot queue lasts nine seconds on average, with standard deviation nine seconds. Its reciprocal mean gives the regenerative exit rate when every queue restarts at nine. For fixed $g>0$ many downward passages give an asymptotically normal centered, scaled lifetime. At exact balance depletion is certain but the lifetime density decays as $t^{-3/2}$ and its mean diverges. At fixed activity small $g>0$ cuts off that tail on a scale proportional to $g^{-2}$. [B5 pp. 83–87]

Independent per-lot cancellations at rate $\nu$ give departures $\omega(k)=\mu+\nu k$. With $\lambda>\mu$, the restoring drift $F(k)=\lambda-\mu-\nu k$ vanishes at $k^*=(\lambda-\mu)/\nu$ and relaxes on time scale $1/\nu$. The local variance rate $2D(k)=\lambda+\mu+\nu k$ is affine in depth, giving a shifted Cox–Ingersoll–Ross diffusion up to the boundary. [B5 pp. 89–94; B5 pp. 96–97]

Consider the case $\mu=0$ and $k^*=\lambda/\nu\gg1$. To see how an equilibrium queue can empty, first reflect it at one lot. In this auxiliary model the upward flow out of $k$ balances the downward flow out of $k+1$, so the stationary probabilities are proportional to $(k^*)^k/k!$ on positive integers. The one-lot state has exponentially small weight. Restoring absorption at zero then scarcely alters most of the depth distribution over a relaxation time. For a direct lifetime calculation define $U_k=\nu(h_{k+1}-h_k)$. Conditioning on the first step as before, now with departure rate $\omega(k)$, gives $\lambda U_k-\omega(k)U_{k-1}=-\nu$ for $k\geq1$. For $\mu=0$, divide by $\nu$ and multiply by $(k^*)^{k-1}/k!$. Summing over $k\ge1$ telescopes the terms involving $U_k$ and leaves $U_0=\sum_{k\ge1}(k^*)^{k-1}/k!=(e^{k^*}-1)/k^*$. Summing the increments up to a starting depth near $k^*$ gives, to leading order, [B5 pp. 90–93]

$$
h_{k^*}\sim\frac{e^{k^*}}{\nu k^*}.
$$

After relaxation, approximately exponential waiting times give nearly Poisson depletions, largely independent of initial depth near $k^*$. Yet replacing discrete steps by diffusion changes the leading factor from $e^{k^*}$ to $e^{(4\ln2-2)k^*}$. A good fit at ordinary depth can badly misprice rare exits. Valuable front priority can also make the cancellation rate increase more slowly than the number of resting lots. [B5 pp. 93–99; L3 pp. 222–224]

## 6.5 How the best queue empties and what replaces it

A tick of 0.2% and independent symmetric one-tick moves require roughly $(0.02/0.002)^2=100$ moves for 2% daily volatility, about one every five minutes over eight hours. At a one-tick spread no limit can improve price while both queues survive. A wider spread allows inside placements. Sparse depth on a fine grid also lets one aggressive order traverse several price levels. [B6 pp. 101–103; L3 pp. 225–227]

Let $x$ denote the displayed shares on the side being followed, either the best bid $V^b$ or the best ask $V^a$. Write $P(x,t)$ for its probability density. Over an interval $\tau_c$ long enough for successive flow increments to be approximately uncorrelated, an insertion increases $x$ and a cancellation or marketable execution decreases it. Until a quote changes, the probability of arriving at $x$ is the sum over previous sizes of their probabilities times the probabilities of the respective increments $\Delta x$. Expand that sum through second order in the increment. Its first moment transports probability across sizes and its second moment spreads it out. The local drift $F$ and diffusion coefficient $D$ therefore obey [B6 pp. 102–106; L3 pp. 218–221]

$$
F(x)=\frac{\mathbb E[\Delta x\mid x]}{\tau_c},\qquad
D(x)=\frac{\mathbb E[(\Delta x)^2\mid x]}{2\tau_c},\qquad
\partial_tP=-\partial_x(FP)+\partial_x^2(DP).
$$

This interior approximation requires a density smooth over ordinary increments and $\tau_c$. For unit events the difference of addition and removal rates gives drift, their sum twice diffusion. With variable sizes, weight first and second moments by shares and squared shares respectively. [B6 pp. 104–106; L3 pp. 220–223]

On depletion, the same side refills the vacated price with probability $\phi_0$. Otherwise an opposite order enters there. After bid depletion this establishes an ask at the old bid and promotes the second bid. Both quotes fall one tick. Ask depletion is symmetric. The model restores a one-tick spread immediately, distinguishing depletion, repricing and the execution of a particular quote. [B6 pp. 101–104; L3 pp. 224–226]

The absorbing boundary sets $P(0,t)=0$. For the ordinary diffusion, the outward probability per unit time on one side is $J_0=\left.\partial_x(DP_{\rm st})\right|_{x=0}$ in a symmetric stationary book, with $P_{\rm st}$ the stationary density. To see how this can describe a book that stays populated, let $g_0(x)$ be the size density of the first order entering a gap and $g_2(x)$ the size density of a promoted queue. On the bid, depletion of the bid adds probability at sizes drawn from $\phi_0g_0+(1-\phi_0)g_2$. Depletion of the ask replaces the present best bid by a newly posted bid on the fraction $1-\phi_0$ of occasions when the price rises. With the same exit rate on each side, the combined source in the forward equation is $J_0[g_0+(1-\phi_0)(g_2-P_{\rm st})]$. Its integral equals $J_0$, exactly replacing the probability lost through zero. [B6 pp. 103–105]

If very few queues empty before they relax toward a characteristic size, the probability current is small in the interior. Setting it to zero gives $(DP_{\rm st})'=FP_{\rm st}$, where the prime differentiates with respect to size. Integration yields $P_{\rm st}(x)\propto e^{-\mathcal W(x)}/D(x)$ with $\mathcal W(x)=-\int_0^x F(y)/D(y)\,dy$. A deep minimum at $x^*$ describes an accumulation of restoring drift relative to noise between that size and zero. The mean time for ordinary changes to empty a queue near $x^*$ then scales with $e^{|\mathcal W(x^*)|}$, while the time to relax locally is approximately $1/k_{\rm rel}$, where $k_{\rm rel}=-F'(x^*)>0$. When these times differ greatly, the interior profile retains little memory of the size used to refill it. Applying this approximation at the absorbing boundary itself would miss the exit current. [B6 pp. 104–107]

A sweep bypasses gradual depletion. At depth $x$ an own-side sweep removes density at rate $\Pi(x)P$ and redistributes it by the refill laws. An opposite sweep at rate $\Pi^{\rm opp}(x)$ replaces the queue on repricing. A sweep rate at $x^*$ between $J_0$ and $k_{\rm rel}$ can dominate exits while barely changing typical depth. Rates comparable to relaxation change the profile. Even with positive constant drift $F_0$, diffusion $D_0$ and constant common sweep rate $\Pi_0$, small resets and similar first/second queues yield an exponential tail $e^{ax}$ with $a$ the negative root of $D_0a^2-F_0a-\Pi_0=0$. [B6 pp. 107–110]

Intel and Cisco measurements excluded the first and last trading hours and advanced on visible changes to the tracked queue. Mean depths were respectively 5,112 and 9,047 shares, mean absolute changes 6.5% and 6.0% of local mean depth $\bar x$. Drift switched from growth to contraction near $x/\bar x=1.5$. Cancellations grew sublinearly and squared increments generally rose with depth. Measured coefficients plus sweeps reproduced the broad peak and declining tail, leaving scope for gradual exits. [B6 pp. 110–116]

Fresh versus promoted Intel queues started at 14% versus 145% of mean depth and lasted 63 versus 180 queue events. Cisco figures were 11.4% versus 146% and 78 versus 248 events. Same-price refill followed 21.9% and 23.4% of depletions respectively. Sweeps were only 0.59% and 0.46% of events but became much likelier opposite a full queue or on a thin side. [B6 pp. 111–115; L3 pp. 223–226]

## 6.6 Which best price changes first?

At a one-tick spread ask depletion first moves the midpoint upward, bid depletion downward, before any refill. For independent queues with current depths $V^b,V^a$, ask lifetime density $f_a$ and bid survival $G_b$ give ask-first probability $p_+=\int_0^\infty f_a(t)G_b(t)\,dt$. First-step conditioning equivalently averages over four rate-weighted successors, with boundary values one on an empty ask and zero on an empty bid. [B6 pp. 101–103; B7 pp. 118–121; L3 pp. 223–224]

Suppose each side has constant and equal addition and removal rates, equal across sides, and take the continuum limit. Opposite one-lot steps cancel to first order in the backward recursion, leaving Laplace’s equation in the positive quadrant of bid and ask depths. Multiplying both depths by the same positive constant preserves the boundaries and the equation, so the bounded solution depends only on angle. Measure the angle $\theta_{Q}=\arctan(V^b/V^a)$ from the empty-bid boundary. A function of angle alone satisfies $d^2p_+/d\theta_{Q}^2=0$. Interpolating the boundary values at angles zero and $\pi/2$ gives [B7 pp. 121–123]

$$
p_+=\frac{2}{\pi}\arctan\!\left(\frac{V^b}{V^a}\right).
$$

Equal depth gives even odds. Balanced queues with different addition rates $\lambda_a,\lambda_b$ require scaling each depth by its own square-root rate. The arctangent argument becomes $(V^b/V^a)\sqrt{\lambda_a/\lambda_b}$, so faster ask activity increases its exit probability. [B7 pp. 122–124]

The measured relationship supplies a test beyond predicting the sign. At times sampled uniformly, classify the displayed pair by the bid share $I=V^b/(V^b+V^a)$, then follow each pair until one queue empties. In the Intel and Cisco data the ask-first fraction rises from about 0.1 to nearly 0.9 across the observed imbalance bins. Its slope is relatively small near balanced depth and grows near either extreme. The independent diffusion yields a stronger response near the middle and a weaker response near the ends. A plausible source of dependence is a growing bid that prompts sellers to withdraw asks and buyers to lift them, producing negatively correlated volume changes. In the equal-variance, zero-drift model with correlation $\rho_{ba}$, the sum and difference of the two depths are independent Brownian coordinates with variance rates proportional to $1+\rho_{ba}$ and $1-\rho_{ba}$. Rescaling each by its own volatility turns the domain into a wedge. As in the independent case, the exit probability interpolates linearly in angle between its two boundaries. With perfect negative correlation total depth stays fixed and the fair one-dimensional walk gives $p_+=I$. Even this linear response misses the observed curvature. An imbalance changes the odds of the next move. If the adjacent levels are one tick apart, the first midpoint change is half a tick either way, and its conditional mean is half a tick times the difference between the probabilities of an uptick and a downtick. [B7 pp. 119–126; L3 pp. 223–224]

If relaxation precedes depletion, independent exponential lifetimes of means $h_a,h_b$ give $p_+\simeq h_b/(h_a+h_b)$. Identical queues then yield even odds until one starts sufficiently thin to exit before relaxing. Moderate restoring drift fits the Intel curvature better than either free diffusion or deep equilibrium. [B5 pp. 93–97; B7 pp. 126–127]

Conditional on both depths over a fixed-price interval $h$, estimate $F_i=\mathbb E[\Delta V^i]/h$ and $D_{ij}=\mathbb E[\Delta V^i\Delta V^j]/(2h)$ for $i,j\in\{b,a\}$. The joint density evolves as $\partial_tP=-\sum_i\partial_i(F_iP)+\sum_{ij}\partial_i\partial_j(D_{ij}P)$. Even $D_{ba}=0$ permits opposite depth to change bid drift. State-dependent arrival rates in §6.7 incorporate such dependence. [B7 pp. 127–129; L3 pp. 222–224]

For Intel and Cisco the joint measurements use blocks of ten events, counting a change to either best queue, with each side’s depth scaled by its own mean. Both small queues grow on average and both large queues shrink. The drift approaches zero near the pair of mean depths. Each variance rate depends chiefly on its own side’s depth, and the cross term is negative with magnitude about one fifth of the diagonal components. A two-dimensional stationary density derived from a single potential requires extra conditions, for example equal diagonal diffusion coefficients, zero cross term and drift divided by that common coefficient equal to a negative gradient. The fitted field points roughly toward one center, but unequal variances and correlated changes limit that approximation. A simulated book should be checked against the conditional moves as well as the frequency with which each pair of depths occurs. [B7 pp. 128–131; L3 pp. 222–225]

The race stops before the refill in §6.5. A same-side refill reverses the initial half-tick movement. Opposite-side entry can leave a small new queue facing a full promoted one, changing the odds of the following move (§6.7). [B6 p. 103; B7 pp. 130–131; L3 pp. 224–227]

## 6.7 What the other queues reveal about the next event

In a common book an eligible order matches best resting interest, generating one public trade and private confirmations. A ranked request-for-quote display looks similar but dealers choose whether to answer and the customer chooses one response. In the exchange feed, an execution transfers shares between the resting and arriving participants. An equal-sized cancellation changes depth alone. [L3 pp. 215–219; B6 pp. 103–105]

Conditional intensity is expected next count increment per unit elapsed time given the observed state. Write $\lambda^+,\lambda^c,\lambda^x$ for additions, cancellations and executions at a level. For a homogeneous Poisson clock its reciprocal intensity is mean wait. Event, trade and uniform-time observations weight busy periods differently. Unconditional-rate simulation concentrated the second-level depth distribution too strongly, with peak probability about 0.11 per bin against 0.06 observed. [L3 pp. 219–223; B6 pp. 110–113]

Group rates by event type and queue size in rounded units of mean event size. Fit improves at the second level. At levels one and three, include neighboring depths. With best bid, second bid and best ask of four, two and one units, best-bid cancellation rate is $\lambda^c(4,2,1)$. Ten seconds entirely there gives mean count $10\lambda^c(4,2,1)$. Estimate exposure separately when states change (§7.7). Thin queues opposite thick ones tend to go first. Second-level cancellations rise behind a large best. Even a sub-tick forecast can change a posting decision. [L3 pp. 222–225; B6 pp. 112–114]

For equal event units, $\lambda^+/(\lambda^c+\lambda^x)>1$ implies growth and a ratio below one contraction. A queue behind the touch can build, then drain after promotion exposes it to executions. Variable event sizes require the share-weighted drift of §6.5. [L3 pp. 223–225; B6 pp. 104–105; B6 pp. 111–114]

Tracking queues through promotion makes simulated price moves reverse too often and understates volatility. With probability $\theta$ after repricing, draw the surrounding book from empirical configurations or a fitted joint law, treating the new price as accepted. Otherwise retain the promoted book. In the symmetric model, independently redrawing both queues on every move erases the memory of promotion and gives a diffusive midpoint. This full-book reset occurs after a move. $\phi_0$ in §6.5 is the probability of averting it. [L3 pp. 225–227; B6 pp. 102–104]

The queue-reactive example had a mean spread of about 1.3 ticks. Its conditional rates count events per elapsed second. The changes per visible queue event in §6.5 need a separate arrival clock to predict how long inventory is financed. [L3 pp. 220–223; L3 pp. 225–227; B6 pp. 110–116]

## 6.8 A whole book built from random orders

A full-book model promotes the actual resting queue and allows a new inside order to intervene. Direct estimation is difficult because joint depth configurations grow exponentially with the number of levels, leaving many successors poorly measured even in millions of events. [B8 pp. 134–137]

In the Santa Fe model each order is one lot on a grid of tick $\Delta_{\rm tick}$. Buy limits arrive at rate $\lambda$ at each tick at or below midpoint $m_t$, sells at each tick at or above. Either side is eligible at a grid midpoint. Each lot cancels at rate $\nu$, while market orders hit each best at rate $\mu$. Recomputing midpoint and eligible prices after depletion couples the queues despite independent Poisson clocks. Unlike a real sweep, a model trade reaches one level. [B8 pp. 136–138; C4 pp. 85–86]

### Depth and empty ticks

Far from executions, balance $\lambda p_k=(k+1)\nu p_{k+1}$ gives Poisson lot count with mean $\lambda/\nu$ and empty probability $e^{-\lambda/\nu}$. Unlike the reflected queue of §6.4 this level can remain empty. Near the touch, recent exposure to executions during lifetime $1/\nu$ depletes depth relative to a sheltered queue. [B8 pp. 137–139; B8 p. 145]

Let $\ell_i$ count empty ticks between occupied prices, with $0$ inside, positive indices on the ask and negative on the bid. The spread is $\Delta_{\rm tick}(1+\ell_0)$ and the first ask gap $\Delta_{\rm tick}(1+\ell_1)$. Independent deep occupancies give geometric empty runs of mean $1/[\exp(\lambda/\nu)-1]$. A zero empty count still leaves a one-tick price move on depletion. [B8 pp. 148–151; B4 pp. 68–70]

Near the spread the index of a gap changes as well as its length. A submission into an interval with $k$ empty ticks splits it into two intervals whose empty counts sum to $k-1$. A depletion removes an occupied tick, joining two adjacent intervals and adding one to the sum of their empty counts. An event closer to the spread can relabel an untouched outer gap into or out of the position under study. These are the gain and loss terms in the equation for the probability of a given gap at a given index. Its merger term needs the joint law of adjacent gap sizes. The book closes the equations by treating these sizes as independent, so the probability of a combined length is obtained by summing the products of their marginal probabilities over all pairs producing that length. This operation is a convolution. A generating function turns that convolution into a product. The inside interval has contributions from both best queues by bid–ask symmetry. This approximation retains the sequence in which levels are exposed while discarding correlations between neighboring gap lengths. [B8 pp. 148–151]

With mostly single-lot bests, either best disappears at aggregate rate about $2(\mu+\nu)$. Balancing that against placements inside yields the frequency-only estimate $\mathbb E[s_t]\approx\Delta_{\rm tick}[1+2(\mu+\nu)/\lambda]$. Accounting for distances instead gives $\mathbb E[\ell_0]\sim\mu^{3/4}\nu^{1/4}/\lambda$ when $\mu\gg\nu\gg\lambda$. [B8 pp. 138–139; B8 pp. 150–152]

In the large-gap approximation $\mathbb E[\ell_0]\approx\sqrt{(\pi/2)\chi_0\mathbb E[\ell_1]}$, with best depletion/inside placement ratio $\chi_0$ of order $\mu/\lambda$ and first outer gap of order $\sqrt{\mu\nu}/\lambda$. For $1\ll|i|\ll\mu/\nu$, outer gaps scale as $\sqrt{\mu\nu/|i|}/\lambda$. Summing gaps gives distance proportional to square-root rank. At roughly one lot per occupied level, cumulative volume grows quadratically and marginal depth linearly until deep-book equilibrium. [B8 p. 138; B8 pp. 150–152]

### A resting order must survive the price path

Another way to obtain a mean depth profile is to take a fine price grid and approximate the midpoint as a diffusion independent of the book. Let $D_m$ be its price variance per unit time, $d_m$ the order's distance from the midpoint in price units and $\rho(d_m)$ the mean resting volume per unit price on one side. The argument is measured from the midpoint here, while §6.2 took distances from a quote. An order of age $u$ survives cancellation with probability $e^{-\nu u}$. It also needs the price path to stay on its side of the order throughout those $u$ units of time. Returning to the starting price after crossing the order cannot restore that order. Neglecting the width of the spread turns the midpoint into an absorbing boundary for resting volume. The diffusive calculation counts paths that avoid the boundary by subtracting their reflected Gaussian density from the unrestricted density. Integrating the surviving arrivals over ages gives a characteristic price distance $d_c=\sqrt{D_m/(2\nu)}$. The price diffusion is an imposed approximation on horizons beyond the book's memory time $1/\nu$. The original model generates the midpoint from the queues. [B8 pp. 152–154]

Constant placement yields mean profile proportional to $1-e^{-d_m/d_c}$. For placement decaying exponentially on scale $d_p$, depth instead follows $e^{-d_m/d_p}-e^{-d_m/d_c}$ up to a signed normalizer, or $d_m e^{-d_m/d_c}$ for equal scales. Nearby orders are consumed and distant orders rarely submitted, explaining the hump measured in §6.2. [B8 pp. 152–154; B4 pp. 64–66; B4 pp. 68–70]

## 6.9 Which features survive calibration?

Calibrate to near-best submissions, best cancellations and market orders that execute displayed volume. Pool sides and use mean submitted size as one lot. Scale executed volume by event count, placements additionally by mean eligible near-touch prices at arrival (both sides at an on-grid midpoint), cancellations by mean best depth. Convert pooled totals to per-side rates. Multiplying all three rates by the same positive constant scales the clock without changing stationary spreads or gaps. [B8 pp. 139–141; B4 pp. 63–67]

Initialize one order per eligible tick, allow equilibration and use a grid at least ten mean spreads wide. From eligible rates draw the exponential wait and select an event proportionally, then update the midpoint. In ten stocks mean simulated spread was slightly low, plausibly because near-touch placement overstates outer rates. Dividing by each stock’s mean reproduced broad small-tick spread shapes for Tesla and Priceline. [B8 pp. 136–137; B8 pp. 140–144; B4 pp. 62–65]

First same-side gap divided by spread was near one in large-tick simulations against about 0.8–0.95 observed. For small ticks it reached roughly 0.4 simulated versus 0.2 observed. Uniform placement improves by many ticks inside wide spreads where an actual dealer can win priority with one tick, leaving the previous best nearby. [B8 pp. 143–145; B4 pp. 64–66]

Strong restoration makes large-tick simulated queues empty too rarely and volatility too low (§6.4). In small-tick books volatility is too high because immediate recentering gives a cancellation the same lasting effect as an equally large trade-induced move, contrary to data. Sheltered queues also cause short-horizon reversals (§6.7). Diffusion emerges after cancellations erase the initial book. [B8 pp. 145–147]

A unit market buy moves the model midpoint only at a one-lot ask, then by half the next gap. Independent signs add little later pressure, allowing long-run response below half-spread and artificial passive profit (§10.3). On Nasdaq, July 30, 2013, another buy followed an AAPL buy above 300 shares within ten milliseconds about 43% of the time, a sell about 8%. Clustered arrivals, size selection and replenishment need distinct fill-conditioned checks. [B8 pp. 146–148; B8 pp. 154–156; C4 pp. 85–89; B4 pp. 63–68]

## 6.10 Across the five books

**Overlap.** Harris’s reserve order and Cartea’s order identifiers delimit what Bouchaud and Lehalle and Laruelle can infer about queue position. For instance, an order-level cancellation can advance a FIFO dealer without transferring shares, while a hidden execution can transfer stock without reducing the display. [H4 pp. 84–85; B3 pp. 50–51; C1 pp. 21–24; C3 pp. 47–49; L3 pp. 215–219]

**Extension.** Bouchaud measures ordinary conditional increments and sweeps, separating two routes to depletion in the books observed by Cartea. Lehalle and Laruelle extend the conditioning to neighboring levels, where promotion exposes a sheltered queue to different rates and changes the dealer’s next sale price. [B4 pp. 62–69; B6 pp. 110–115; B7 pp. 127–131; C1 pp. 24–28; C4 pp. 82–85; L3 pp. 220–227]

**Disagreement and gaps.** Per-lot cancellation can fit average depth yet predict exponentially rare exits. Intel and Cisco often reached shallow depths. Santa Fe understates large-tick volatility, while promotion alone in the queue-reactive model causes excessive reversals. Resetting the whole book can match volatility without identifying who learned what at depletion. [B5 pp. 92–99; B6 pp. 113–116; B7 pp. 129–131; B8 pp. 154–156; L3 pp. 224–227]

## 6.11 Summary for the market maker

- Reconstruct each visible order’s remaining quantity when the feed permits it. Record the information lost when only price-level totals or trade reports are available. (§6.1)
- Measure the prices and gaps in actual snapshots by side, time of day and tick regime before using an average depth profile to size an order. (§6.2)
- Identify whether removals depend on the number of lots waiting. This choice changes both the usual depth and the force that pulls it back. (§6.3)
- Compare the time needed to approach a typical depth with the time to first depletion. A rare exit can be much harder to estimate than the center of the queue distribution. (§6.4)
- Estimate gradual queue changes and sweeps separately, using the unit of time and the units of volume in which the estimates were actually made. (§6.5)
- Condition the next price direction on both queues and on how the depleted level is refilled. (§6.6)
- After a price change, estimate the size and behavior of the newly promoted queue before using the new imbalance to quote. (§6.7)
- Test a simulated book against both its spread and its price fluctuations before treating simulated spread capture as a business return. (§6.9)
