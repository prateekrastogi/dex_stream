# Reading and writing a strategy

An entry is one financial algorithm, paired with its Python policy. Its signature identifies what earns the concession, what information the dealer has, and which controls allow it to earn the concession. Each of its three modes uses the same public market, valuation rule and capital accounting. Compare modes by their executed orders and wealth distribution. [Market and venue definitions](environment.md) · [Profile definitions](metrics.md)

## Entry and header

Use `easy/E01-slug.md` through E20, `medium/M01-slug.md` through M20, and `hard/H01-slug.md` through H10, each paired with the same stem ending in `.py`. The first line is a level-one heading with the strategy ID and name. The header has five rows in this order.

| Field | Value |
|---|---|
| Tier and class | easy, medium or hard, and one primary mechanism class A–K |
| Signature | Seven fields in order: payer and edge source, fair-value model, information, controls, inventory rule, venues and instruments, venue mechanism |
| Requires | Symbols for required venue features and named reference modules, including an accessible hedge or borrow if used |
| Classes | Skew sign, convexity sign at the named horizon, tail class, latency class, capacity constraint. Qualify by mode, horizon or regime when a label changes. |
| Sources | Verified thesis sections/equations, book keys with pages, arXiv papers with pages, or official venue page keys in the environment register |

## The three order policies

From observations delivered by time $t$ the strategy computes a valuation $\widehat S_t$, sizes $z^b,z^a$, maximum fee-inclusive buy price $p^b=\widehat S_t-\delta^b$, and minimum net sale price $p^a=\widehat S_t+\delta^a$. Declare the holding horizon and information set for each forecast. The marking reference $S_t$ used for comparisons is specified by the environment. A mark unavailable to the trader can still value inventory for the evaluator. The public touch is the best executable external price at the time relevant to the instruction. The algorithm separately states what it knows at decision and what it checks at effect. [T §2.2] [T §2.5] [T §14.1] [arXiv:1806.05849 pp. 5–9]

- **Maker.** For a fixed fee per share, the unrounded buy limit is $p^b-f_M$, the sell limit $p^a+f_M$. Round buys down and sells up on the venue's grid, move a limit back far enough to make it passive, then enforce the post-only rule at the matcher. With notional fee rate $u$, solve $P(1+u)=p^b$ or $P(1-u)=p^a$ first, assuming positive denominators. Withhold an infeasible order. Inventory can change only on actual passive fills, including on a second book if the strategy requires one.
- **Taker.** Hold no resting orders. Buy only when the accessible ask plus taker fee is at most $p^b$. Sell only when the accessible bid less taker fee is at least $p^a$. Submit a price-bounded immediate instruction in lots up to the admissible size. Honor its actual settlement role and discard any unfilled residual. A later, deeper or delayed fill must still respect the limit.
- **Mixed.** For each side apply the taker inequality; take when it holds and otherwise apply the passive rule. State the precedence among multiple active sides, cancellations, hedges and emergency unwinds. Any additional aggressive action must follow the strategy's explicit trigger and limit. Reserve capacity while a previous instruction can still execute.

Zero fee-incidence, positive rebates and tier changes follow the same cash tests with their actual signs. If withdrawal, stale information, margin restrictions or expiry suppress an action in a mode, its profile must include the resulting time and opportunity cost. A post-only order canceled on arrival produces no inventory and can still consume message resources. [T §2.2] [T §18.4] [arXiv:1806.05849 pp. 7–9, 13–15]

For each mode exhibit a reachable state sequence with positive probability and a fill, from the declared initial condition. A mid-price valuation and positive buy/sell concessions at a positive spread cannot cross either touch from flat. A displaced midpoint, genuine forecast or a marginal inventory/service value needs a physical law and an admissible observation trail. Symmetric changes to one's own mark cannot create an executable edge. For the **mode frontier**, give inequalities in physical regime numbers where each active mode maximizes $\mu/\sqrt{c_2}$. Specify tie boundaries, signs before squaring comparisons, admissibility and undefined Sharpe when the book never trades. Validate leading-order frontiers on both sides when feasible. [T §14.1] [T §14.3] [arXiv:1303.7177 pp. 4–9]

## The twelve sections

Use these level-two headings, with the text after each heading providing the content described here.

| Heading | What an implementer must be able to recover |
|---|---|
| 1. Idea | In one paragraph identify the payer, the economic service or informational error, the cash flow and the relevant CLOB mechanism. |
| 2. Environment and assumptions | Name the required features/modules, accessible instruments and admissible inequalities in the regime numbers. State the mark, operating clock, initial holdings and eligibility of each preset. |
| 3. Formal problem | Give the physical state and the smaller observation set, parameter symbols with domains and units, controls, objective, horizon, boundary conditions, capital and admissibility constraints. Distinguish live policy state from the larger evaluation state. |
| 4. Policy | Derive fair value, two reservation prices, sizes and any additional controls. State the sense in which the policy is optimal, or the order and range of its approximation. Resolve ties, grid rounding, boundary states and unavailable actions. |
| 5. Algorithm | Supply event-driven pseudocode for the applicable book updates, trades, own fills, timers/blocks and funding. Specify event order, initialization, outstanding messages, partial fills, invariants, stopping and complexity. |
| 6. Modes | State the executable maker, taker and mixed branches and any hedge/unwind rules. Give the three-mode activation witnesses and frontier. |
| 7. Profile | Present a table for each mode. Every metric has its expression, signed scaling law, calculator values over admissible illustrative environments and status. Put generated values between the profile markers below. Give capital and units. |
| 8. Derivations | Derive or cite every expression and scaling law. Identify the conditioning, event timing and limit behind each sign. Include numerical verification and its starting state where appropriate. |
| 9. Calibration interface | For each unknown physical input or policy parameter, identify the later observation, estimator, clock and limitations. Keep model verification synthetic. |
| 10. Limits and failure modes | Give regions of negative edge, hardware costs, market/model conditions that invalidate quoting, and exact conditions for stopping or reducing risk. Account for orders still live when stopping. |
| 11. Neighbours and when to choose it | Identify the three nearest other IDs, exact structural differences, and inequalities for nonempty preferred regions on equal capital and common market laws. State the risk criterion and show calculator comparisons. |
| 12. Provenance | Attribute each borrowed model and component to a page read. Identify the new combination, assumptions and deductions. Link to the source notes; name a published claim if the derivation changes it. |

The generated block opens with `<!-- profile:begin -->` and closes with `<!-- profile:end -->`. A fresh run must reproduce its values. Printable comparisons use a row per metric and mode, with one value per eligible environment; compound entries such as quantiles retain labels and horizon. A preset excluded by a feature requirement has an explicit reason. Use the shared definition of signed ES and a strict loss. A zero probability, infinite exponent, absent profitable region and unidentified regression coefficient have different meanings. [Metric conventions](metrics.md)

## Scope, tiers and admission

| Tier | Mathematical and operational scope | Depth |
|---|---|---|
| Easy · 20 | One venue and one instrument, at most three policy state variables beyond the snapshot and five policy parameters. Closed-form controls, running moments at most, constant event work and storage, no numerical policy solver. | About 1,200–2,000 words. Show where the simple rule pays and how it can actually take liquidity. |
| Medium · 20 | Exactly one additional step: an offline control solve (ODE, linear system, one- or two-dimensional grid), a stateful filter/estimator, a second venue/instrument, or an explicit queue/on-chain mechanism. | About 2,500–4,000 words. Describe and check numerical convergence when applicable. |
| Hard · 10 | At least two of the medium steps or a harder problem, e.g. coupled inventories, impulse control, partial information, competing makers, option hedging, robust control or online learning with a guarantee. | About 5,000–8,000 words. Prove the policy's claim or bound its error. Include separate ±50% misspecification of $\kappa$, volatility and markout, keeping the physical truth and decision inputs identifiable. |

Names A–K denote static spread pricing, inventory risk, adverse selection, queue/tick mechanics, short-horizon fair value, reference/cross-venue pricing, perpetuals/derivatives, several assets/portfolios, on-chain market structure, robust/adaptive making, and impact/unwinding. Each class holds three to seven selected policies, and each tier spans at least seven classes. A strategy is distinguished by the primary mechanism through which it earns its edge. Adding a state coordinate with no decision consequence cannot establish a new class.

Admission requires all of the following.

1. Every component has a source, and the new combination is identified.
2. State, controls, objective, executable equations and pseudocode form a complete algorithm.
3. Required venue behavior exists in the environment, and the reference policy fits a single ordinary 16–32 GB machine: decision latency at least one millisecond, at most 10 ms live compute, at most 8 GB working memory and at most 30 minutes of offline preparation on eight cores.
4. All three modes trade with positive probability somewhere admissible.
5. At least one mode has a derived nonempty region of strictly positive edge after costs.
6. The seven-field signature is unique.
7. The policy is structurally distinct from every other admission. Merge a special case, limiting rule or approximation that earns the same edge on the same information with the same controls. Record the candidate's disposition.
8. The policy beats its three nearest neighbours somewhere under the stated Sharpe or risk criterion at equal capital. Use the shared calculator and make the market and trading opportunities comparable.

## Implementation and verification

The companion Python file declares modules, state grid, parameters and `policy(state, env, mode)`. It delegates market dynamics, execution, cash accounting, profile calculations and simulation to `framework/profile.py`. An offline solution belongs to the policy; the simulation of its market belongs to the framework. Retain the original policy when computing tilted moments. Measure the Python branch that actually makes the decision. [arXiv:1501.00676 pp. 19–22] [arXiv:2301.00224 pp. 5–6]

### Reproducing the common-market comparison

Running a companion with `python3 -B <companion.py> --common` writes a single JSON object to standard output. Its three keys are `maker`, `taker` and `mixed`. For each mode, call `catalogue_headline(profile)` on the policy's **Common** result. The returned list has five entries in this order.

1. Mean one-day ROI from the declared start and committed capital, as a fraction.
2. Long-run Sharpe rate per square-root second.
3. Signed skew time in seconds.
4. Kurtosis time in seconds.
5. The cash buffer scale $1/R^*$ divided by committed capital.

Use a finite JSON number for each identified value. JSON `null` renders as “undefined”. A zero adjustment exponent gives the buffer string `"unbounded"`, while an infinite exponent gives a zero buffer scale. Explain each exceptional outcome in the strategy's profile. The common calculation uses the published Common market, accessible feeds and funded accounts. A reduced kernel used to verify order arithmetic has its own declared market law. Any projection supplying the common headline needs independent checks against the physical Common market. [Environment and ledger](environment.md) · [Numerical profile accuracy](metrics.md#accuracy-of-a-numerical-profile)

From the repository root, `python3 -B strategies/framework/profile.py catalogue --write` replaces the comparison block in `strategies/catalogue.md`. Run `python3 -B strategies/framework/profile.py catalogue --check` to reproduce it and detect a difference. With neither flag the calculator prints the generated block. Each planned ID has three pending rows. Once an ID is drafted, regeneration calls its companion and prints all five values in each row. A companion error stops regeneration before the catalogue is written.

For each mode evaluate every admissible preset, compare simulated finite-horizon exponential moments and mean against the fixed-start analytical kernel, check closed forms symbolically or at three or more parameter points to relative error $10^{-6}$, and reproduce the generated block. On a large model give the numerical method, uncertainty or refinement result, and an exact reduced-grid comparison. On a first simulation miss rerun once with a new seed and four times as many paths. Resolve a second miss in the mathematics or implementation. The tier audit recomputes all profiles and reads the pseudocode and the pairwise overlap and preference arguments. A row advances from planned to drafted after its own checks, and to done after its tier audit.
