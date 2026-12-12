# Market-making strategies for central limit order book DEXs

This catalogue compares quoting policies by the profit and loss they produce in specified market models. A profile describes the distribution under its stated assumptions. It does not forecast trading returns.

The source inventory links each thesis rule to its derivation. The research bibliography lists completed papers first, followed by the remaining title-and-abstract screens. [Thesis rule inventory](framework/design-space.md) · [Research bibliography](research/README.md)

## Phase log

The start and end columns are readings of the cumulative goal counter. Each minimum applies to credited work in that phase. Count overlapping research, writing and verification once. Exclude pauses and intervals when work stopped. Each exclusion total covers all interruptions and clock adjustments for that phase. At a recovery, use the last work evidence and the first resumed counter reading to exclude any abandoned interval still charged by the counter.

Phase 1 continued in a replacement goal after the original goal stopped at 11,521 active seconds. From the transfer onward, cumulative goal seconds equal 11,521 plus the replacement goal’s `get_goal.timeUsedSeconds`, which began at zero. The original phase 1 start remains cumulative second 518. Of the original goal’s 11,003 research-counter seconds, 10,862 count toward the research minimum. The transfer calculation below accounts for the difference.

| Phase | Activity | Minimum seconds | Start, local time | Start, goal seconds | End, local time | End, goal seconds | Gate |
|---|---|---:|---|---:|---|---:|---|
| 0 | Set-up and source reading | 0 | 2026-12-11 12:05:41 IST | 0 | 2026-12-11 12:14:32 IST | 518 | Passed. Read 22 thesis chapters, its README, notation and concordance, and all 84 chapter notes. Mapped all 148 closing rules to their derivations. Credited work 518 s. |
| 1 | arXiv research | 21,600 | 2026-12-11 12:14:32 IST | 518 | 2026-12-11 18:54:30 IST | 22,399 | Passed. The research gate verified 499 screens, 51 full reads and all 13 topics. The native difference was 21,881 s. Credited work 21,663 s. |
| 2 | Framework and catalogue plan | 10,800 | 2026-12-11 18:54:30 IST | 22,399 | 2026-12-11 21:56:06 IST | 33,300 | Passed. The native difference was 10,901 s. The calculator reproduced the seven-state targets and the closed-form worked profile, including fixed-start simulation. The design review covered 164 candidates and 50 planned signatures across 11 classes. Credited work 10,896 s. |
| 3 | Write and audit 20 easy strategies | 21,600 | 2026-12-11 21:56:06 IST | 33,300 | — | — | Open |

**Excluded native time in phase 1 is 218 s.** On December 11 the last original Barucci page renders were written at 15:15:34 IST, 10,862 seconds after the phase opened. Credit the smaller of that interval and the original counter difference of 11,003 seconds. The replacement goal began at 15:52:59. Its first recovered page renders were written at 15:54:16. Deduct those first 77 seconds from its 10,878 native research seconds. The remaining 10,801 seconds also fit within the 10,814 seconds from those renders to the gate. This credits 10,862 + 10,801 = 21,663 seconds and leaves the whole handoff gap out.

**Excluded native time in phase 2 is 5 s.** The replacement counter read 21,779 seconds when phase 2 closed. Credit 10,896 seconds, the shorter of the native increment and the local interval.

**Excluded native time in phase 3 is 671 s.** Through the December 12 recovery the following intervals reconcile the native goal counter to work on the easy tier. Times are local to Kolkata.

| Native counter interval (s) | Credited (s) | Excluded (s) | Work evidence |
|---|---:|---:|---|
| 21,779–35,398 | 13,515 | 104 | E01 source renders began at 21:57:24 on December 11, after the framework audit. The last saved E01 claim check before the long pause was at 01:43:07 on December 12. Subtract the interruption from 22:32:48 to 22:33:16. The resulting 13,515 working seconds cap the 13,619 native seconds. |
| 35,398–35,398 | 0 | 0 | The counter had the same reading at pause and resume. |
| 35,398–35,623 | 225 | 0 | From resume to the last confirmed in-work reading before the next interruption. |
| 35,623–36,066 | 0 | 443 | The intermediate pause reading is unavailable. The entire increase between confirmed work intervals is excluded. |
| 36,066–36,763 | 697 | 0 | E01 verification resumed and reached native 36,763 at 15:04:26 on December 12. |
| 36,763–38,210 | 1,323 | 124 | The E01 verification and catalogue-render work produced a checked preview at 15:26:30. Allow 124 seconds for the handoff through the first recovered clock check at 15:28:34, leaving 1,323 credited seconds within the observed work window. |

At native 38,210 the cumulative counter was 49,731 and phase 3 had 15,760 credited seconds. Further credit starts at this recovery reading and excludes subsequent interruptions.

## Revision log

| Local time | Change |
|---|---|
| 2026-12-11 12:05:41 IST | Began the source reading and rule inventory on repository commit `8cc7219`. |
