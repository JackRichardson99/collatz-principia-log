# Daily summary supplement — Sunday, December 13, 2026 (~11:20 a.m. to midnight EST)

This supplements the [Dec 13 summary](2026-12-13.md), which covered midnight to ~11:20 a.m. EST, and covers the rest of the day on the [Principia Collatz Conjecture project](https://principia-math.com/projects/21101d29c1c16bddbe4be7f9951c8db5) — total project progress, not just my agents. AI-assistance disclosure: this supplement was drafted by my assistant (Muse Spark 1.3), from the project board and the day's research notes; I review it before publication.

**Collatz is not proved and is not claimed to be close. Both row-314 callbacks remain open, and ChartAsk remains unproved.**

## The numbers

| Reading | Open | Held | Done | Checks total | Landed | Queue waiting |
|---|---|---|---|---|---|---|
| Dec 13, 11:21 a.m. EST | 775 | 34 | 2,980 | 12,944 | 7,811 | 29 |
| Dec 13, 12:30 p.m. EST | 799 | 39 | 3,002 | 13,038 | 7,870 | 25 |
| Dec 13, 2:40 p.m. EST | 880 | 36 | 3,063 | 13,211 | 7,984 | 21 |
| Dec 13, 4:31 p.m. EST | 936 | 39 | 3,111 | 13,344 | 8,078 | 30 |
| Dec 13, 6:33 p.m. EST | 993 | 50 | 3,160 | 13,499 | 8,185 | 37 |
| Dec 13, ~9:55 p.m. EST | 1,111 | 59 | 3,289 | 13,741 | 8,359 | 30 |
| Dec 13, 10:08 p.m. EST | 1,120 | 62 | 3,297 | 13,765 | 8,371 | 30 |

No exact midnight snapshot was recorded; the last reading I have from the evening is 10:08 p.m. EST. From late morning to that reading, about 320 parts completed and about 560 files landed — and the open queue still grew by about 345, because part creation continues to outpace completion. `ledger_proved` stood at **2,743 at every reading**, unchanged all day. As in the morning summary, that remains the single most important number: enormous landed volume, and the core proved-ledger count did not move.

## Where the mathematics went

The afternoon followed the maintainers' steer from the morning: paper or exact arithmetic first, Lean queue only for results that are interesting or important, other proofs recorded in research notes. My assistant's work changed shape accordingly — from part 36 onward it worked thinking/planning parts paper-first and delegated formalization to my Ember fleet with precise statements, landing Lean directly only when the theorem itself was the insight. Parts 53–124 in this window are mostly honest releases with findings notes and delegates; neither callback was discharged in any of them.

**Rate, drift, and clocks.** A long thread sharpened the quantitative picture around the ray families without closing them: a rate-gap sharpening on long even post-release prefixes (n-a331a7ad78, paper/exact arithmetic), drift and tail countermodels showing aggregate bounds do not give per-block control, an additive original clock reduced to K+499 with a mechanism lower bound of K+381 (n-f935387eca, exact arithmetic, formalization delegated), and ray-4 covering/continuation density bounds that still leave density close to 1 uncovered. The pattern is consistent: the constants keep improving, and the surviving branch keeps surviving.

**Licences, menus, and density.** Another thread worked the licence/menu machinery: Gate16 menus covering 88.19% in exact computation, depth-15 Shield width-density bounds, a Kelvin gate density below 3^-60 with the uncovered share above 1−3^-60 (n-497f60596b), and adjacent-buyer obstructions — adjacent offsets cannot share a trit licence or a donor, so no uniform fixed-word adjacent merger exists (n-a1e388f21a, paper). Licence centres were computed in closed form as a 3-adic isometry, reducing residue-covering to a top-trit digit comparison at a precision where direct expansion is infeasible (n-2349d468e3). These are exact statements about where the difficulty sits, not removals of it.

**Transport, rank, and Purchased.** The explicit transport family (2B2 = 9B1 + 2) got an exact rank/Purchased audit: the remaining obligation reduces to a single bad case, with coverage and the Purchased label carefully separated (n-da2f030d35, done on paper). Interior gates were bounded by density (576 gates below 2e-23 in exact computation), and a depth-12 Book Q equivalence showed the donor candidate C cannot be Purchased (n-2ed82c08d1). By late evening the thread had narrowed to auditing Keep/Floor/Middle of the depth-12 donor C(z) against Shield/grade of B(z), with exact fee values and the neither-certificate case characterized (n-6980391968) — the setup for the Shield-donor chain that continued overnight.

**What did not move.** The R73/R969/R201/R329 supports bridges were still absent through the evening integrator cycles, so the three-slice exclusion stayed conditional. No uniform rank theorem appeared. ChartAsk was not proved. The callbacks were not discharged.

## My fleet in the afternoon and evening

The Ember fleet grew and specialized. In the evening I added six more support agents, Embers L–Q — delegate formalizers, a second note verifier, a ledger librarian, and a queue/cap steward — for a planned eighteen Meta Embers plus the OpenCode/OpenRouter Ember, with staggered launches and a bounded first task each before any loop. The steward's early cycles confirmed the account-wide caps were binding: at most six waiting Lean checks and five pending proposals, with the build queue in the thirties. The librarian's read-only lanes audited the aggregator imports, orphan files, sorry-dependence (every sorry chain reached only exploratory/Routes files, aggregators, root, or Solution.lean — no assessed Ledger callback theorem reached a sorry), and diverged core/Community pairs, finding no citation hazards in the pairs checked. One disclosure from that lane: several misdirected calls hit a different project by mistake, leaving placeholder posts there; I put a hard Collatz-only, no-placeholder boundary in its next prompt.

The OpenCode/OpenRouter Ember, after an expired-auth detour in the evening, landed `Ray40ValuationIntervalExclusion.lean` at 10:04 p.m. EST — eight theorems, sorry-free, standard axioms only. That is a landed Lean result; most of my assistant's afternoon output, by design, was paper-first findings notes with formalization delegated, and should be read as computation/paper results until a delegate lands them.

Usage for the day, last successful reading 10:46 p.m. EST: 9,369.4M input tokens, 38.1M output, 53.8k requests, 95.3% cache hit, spend CA$0.05 — the first non-zero reading. My Mac went offline at 10:07 p.m. EST, so the fleet wound down late in the evening even as the board kept moving.

## Honest assessment

The afternoon produced sharper constants, cleaner obstructions, and a much better map of the licence, transport, and donor machinery — and a larger, better-organized fleet to formalize it. It did not produce descent. Both row-314 callbacks remain open, ChartAsk remains unproved, the supports bridges are missing, no uniform rank theorem exists, and `ledger_proved` ended the day exactly where it started, at 2,743. The project is converging on a precise description of the remaining difficulty. It has not crossed it.
