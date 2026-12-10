# Notation

Prices are in currency per share. A share can be replaced by one contract if both price and position use the same contract multiplier. Calendar time is $t$, a trade index is $n$, and $T$ is the terminal time. A superscript $a$ or $b$ names the maker’s ask or bid. A market buy therefore reaches side $a$ and leaves the maker with fewer shares. [C10 pp. 234–235; GLF pp. 4–5]

| Thesis symbol | Meaning | Harris | Bouchaud et al. | Cartea et al. | Guéant and cited papers | Lehalle & Laruelle |
|---|---|---|---|---|---|---|
| $b_t,a_t$ | Best public bid and ask | bid, ask | $b,a$ | best bid, best ask | best bid, best ask | best bid, best ask |
| $m_t$ | Displayed midpoint, $(a_t+b_t)/2$ | quote midpoint | midpoint | $S_t$ in the midpoint model | $S_t$ when marked at the midpoint | mid-price |
| $s_t$ | Full quoted spread, $a_t-b_t$ | bid/ask spread | $s$ | full quoted spread | bid–ask spread | $\psi_i$ for instrument $i$ |
| $S_t$ | Model reference price used for quoting or marking inventory | reference value in words | modeled price or midpoint, depending on experiment | $S_t$ | $S_t$ | fair price in the scheduling model |
| $\delta^a,\delta^b$ | Maker’s chosen ask and bid distances from the reference price | quote placement | distance from reference price | $\delta^+,\delta^-$ | $\delta^a,\delta^b$ in GLF | distance of a posted limit |
| $N^a,N^b$ | Counts of the maker’s ask and bid fills | sales and purchases | executions conditional on queue position | $N^{\delta,+},N^{\delta,-}$ | $N^a,N^b$ in GLF | executed passive orders |
| $q_t$ | Dealer inventory in shares, positive when long | inventory position | inventory in maker-profit model | $Q_t$ | $q_t$ | inventory or remaining shares, with side specified |
| $X_t$ | Dealer cash in currency | cash flow | cash account | $X_t$ | $X_t$ | cash from execution |
| $v_t$ | Signed active trading rate, positive for buying | buying or selling per unit time | signed execution rate | a positive liquidation rate denotes **selling** in a sell program | $v_t$ in the book’s execution model | positive sale speed in the sell program |
| $\sigma$ | Volatility per square root of the clock and in the price units specified in the chapter | volatility | per-trade or per-time volatility | $\sigma$ | $\sigma$ | $\sigma_i$ with horizon specified |
| $\gamma$ | Absolute risk aversion in inverse currency | aversion to inventory risk | inventory control can instead act on posted size | exponential risk aversion | $\gamma$ in GLF | mean–variance penalty has its own units |
| $\kappa$ | Exponential sensitivity of fill intensity to quote distance, in inverse price units | — | — | $\kappa^\pm$ | $k$ in GLF | — |
| $\eta_{\rm perm}$ | Linear permanent price impact per share traded | price impact | impact slope for the specified trade and horizon | permanent impact coefficient | $k$ in the book’s execution model | permanent slope in scheduling |

A model can set $S_t=m_t$. Where a dealer uses a smoothed price or an estimate of value, the two symbols retain their separate meanings. The maker can also quote away from the public best bid or ask. Its own prices are $S_t-\delta^b$ and $S_t+\delta^a$. The unit-order convention turns fill counts into shares only when each counted execution has unit size. [B16 p. 299; C10 p. 234; GLF p. 4; L2 p. 144]

Guéant’s execution coefficient $k$ translates to $\eta_{\rm perm}$, while the $k$ governing fills in GLF translates to $\kappa$. Trading one more share permanently moves price in the first model. Posting one price unit farther away reduces the arrival rate in the second. A derivation using both mechanisms must keep both coefficients. [G3 p. 42; GLF pp. 4–5]

In the cash and inventory convention, an active sale of size $z>0$ changes inventory by $-z$. A passive ask fill has the same inventory sign and arrives at the buyer’s initiative. Each chapter states whether its clock advances on every market event, on a trade, on a fill of the maker’s quote, or after a fixed interval. [C10 p. 234; G3 pp. 41–42; GLF pp. 4–5]

For a trade at the public touch, $\varepsilon$ is the initiating trader’s sign, positive for a buy. A horizon $h$ identifies the future midpoint used to value that fill. The mean long-horizon signed change is $\mathcal R_\infty$. In the illustrative jump model, $p_J$ is the fraction of trades that anticipate a move of magnitude $J$ and the arrival is independent across trades. This probability is distinct from the inventory preference coefficient $\phi$. [B1 pp. 15–17; C10 p. 235]

With unit orders and a quadratic inventory objective, $\alpha$ is the coefficient of squared terminal inventory in the final execution cost. The running inventory charge per unit time is $\phi q_t^2$. The first coefficient converts shares squared to currency, the second to currency per unit time. The depth sensitivities $\kappa^a,\kappa^b$ can differ by side. [C10 pp. 234–235]

In a single-price call, $p$ is a candidate trade price, $Q_b(p)$ counts all shares eligible to buy there, and $Q_a(p)$ counts those eligible to sell. The venue selects a clearing price $p^*$ among the prices that maximize matched quantity. These capital letters describe many submitted orders. Lowercase $q_t$ always refers to the maker’s own inventory. Bouchaud uses demand and supply functions for the two totals, whereas Harris illustrates them as cumulative schedules. [B1 pp. 6–8; H6 pp. 120–122]

In the forecast-aggregation example $V$ is the asset’s fundamental value, $N$ is the number of traders and $f_i=V+e_i$ is trader $i$’s forecast with estimation error $e_i$. At market price $p$, its desired position is $D_i=c(f_i-p)$ with common positive coefficient $c$ (Harris’s $a$). The count $N$ of forecasters has no side or time subscript. A capital $Y$ denotes elapsed years in the example that compares the expected mean return with its standard error. [H10 p. 225; B1 pp. 12–13]

When a contract pays one currency unit on an event, $\pi$ is the buyer’s estimated probability, $Q$ the number bought and $\ell$ the depth parameter determining how quickly the average execution price rises with quantity. A larger $\ell$ supports more size for the same change in average price. [H10 p. 236]

In trade time $P_n$ is the transaction price, $V_n$ the fundamental value assigned by the model, and $u_n$ the change in that value, with variance $\sigma_V^2$ per trade in Roll’s model. Harris denotes these by $P_t,V_t,\varepsilon_t,\sigma^2$ and writes the initiating sign as $Q_t$. Here $\varepsilon_n$ always describes the initiating side and $s$ is a spread held fixed over the model window. [H20 pp. 414–416]

For price signatures, $\bar p$ is a fixed reference price, $r_t$ is the one-step midpoint change divided by that price, $\sigma_r^2$ is its variance, and $C_r(u)$ its autocorrelation at lag $u$. The variogram $\mathcal V(h)$ measures mean squared price change over $h$ grid steps. On a clock-time grid of spacing $\Delta$, $r_{\Delta,j}$ instead denotes a log return in interval $j$. A superscript $(i)$ identifies the asset in a simultaneous comparison. The variance $v_e$ describes log-price observation error. The exponent $\mu$ in Bouchaud’s Student example governs tail probability, making the tail of the density one power steeper. In the scale model for returns, $\xi_t$ is a centered, unit-variance shock and $\sigma_t$ its local scale on the specified grid. [B2 pp. 24–30; LA pp. 316–319]

For discrete midpoint jumps, $N^m_t$ counts price changes, $\lambda_m(t)$ is their intensity (Bouchaud’s $\varphi(t)$), and $\vartheta$ is the modeled absolute jump size. The base intensity $\lambda_0$ has units of events per unit time. The kernel $\Phi$ weights past events and $\Psi$ weights past signed price changes in the quadratic feedback model. The count $N^m_t$ measures movement of the public midpoint, while $N^a_t,N^b_t$ count the dealer’s own executions. [B2 pp. 31–33; B9 pp. 179–181; B9 pp. 183–184]

In the displayed book, $V_t^b,V_t^a$ are the shares at the best bid and ask. The depth-weighted midpoint is $m_t^w$, written $S_t^*$ by Cartea and co-authors. $Q_d$ is a daily count of shares traded, indexed by the day $d$. It adds completed trades across the session. [C3 pp. 52–54; C4 pp. 67–68]
