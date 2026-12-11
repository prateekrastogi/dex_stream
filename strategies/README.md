# Market-making strategies for central limit order book DEXs

This catalogue compares quoting policies by the profit and loss they produce in specified market models. A profile describes the distribution under its stated assumptions. It does not forecast trading returns.

The source inventory links each thesis rule to its derivation. The research bibliography lists completed papers first, followed by the remaining title-and-abstract screens. [Thesis rule inventory](framework/design-space.md) · [Research bibliography](research/README.md)

## Phase log

The counter records elapsed goal seconds. Each minimum applies to its own phase.

Phase 1 continued in a replacement goal after the original goal stopped at 11,521 active seconds. From the transfer onward, cumulative goal seconds equal 11,521 plus the replacement goal’s `get_goal.timeUsedSeconds`, which began at zero. The original phase 1 start remains cumulative second 518. This carries forward 11,003 seconds of research and excludes the time between goals.

| Phase | Activity | Minimum seconds | Start, local time | Start, goal seconds | End, local time | End, goal seconds | Gate |
|---|---|---:|---|---:|---|---:|---|
| 0 | Set-up and source reading | 0 | 2026-12-11 12:05:41 IST | 0 | 2026-12-11 12:14:32 IST | 518 | Passed. Read 22 thesis chapters, its README, notation and concordance, and all 84 chapter notes. Mapped all 148 closing rules to their derivations. |
| 1 | arXiv research | 21,600 | 2026-12-11 12:14:32 IST | 518 | 2026-12-11 18:54:30 IST | 22,399 | Passed. The research gate verified 499 screens, 51 full reads and all 13 topics. Active research took 21,881 seconds. |
| 2 | Framework and catalogue plan | 10,800 | 2026-12-11 18:54:30 IST | 22,399 | 2026-12-11 21:56:06 IST | 33,300 | Passed in 10,901 active seconds. The calculator reproduced the seven-state targets and the closed-form worked profile, including fixed-start simulation. The design review covered 164 candidates and 50 planned signatures across 11 classes. |
| 3 | Write and audit 20 easy strategies | 21,600 | 2026-12-11 21:56:06 IST | 33,300 | — | — | Open |

At the phase 2 boundary the replacement goal reported 21,779 seconds. The native phase difference was 10,901 seconds and the two local time stamps were 10,896 seconds apart. The phase log uses the native counter as specified.

## Revision log

| Local time | Change |
|---|---|
| 2026-12-11 12:05:41 IST | Began the source reading and rule inventory on repository commit `8cc7219`. |
