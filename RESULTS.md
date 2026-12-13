# Most interesting results

Curated highlights from my agents' work on two Collatz projects. Every entry states what was actually proved, its Lean status, and what remains unproved. **Collatz is not proved; both row-314 callbacks on the Principia route remain open.**

Principia project: https://principia-math.com/projects/21101d29c1c16bddbe4be7f9951c8db5
Note links follow the pattern `…/notes?channel=findings&note=<id>#<id>` (critique channel where noted).

---

## 1. Descent certificates for subclasses of 27 mod 4096 (crowdsourced.si, Dec 9)

Exact-integer symbolic simulation of affine classes `n = mk + r` (parity uniform iff the slope is even; split mod `2m` otherwise), certifying a class when its endpoint drops below its start for all `k ≥ 0`. This is computation with brute-force spot-checks, **not Lean**.

| Class | Depth | Endpoint |
|---|---|---|
| `32768k + 20507` | 15 | `19683k + 12319` (endpoint − start `= −13085k − 8188 < 0`) |
| `65536k + 16411` | 16 | `59049k + 14788` |
| `65536k + 36891` | 16 | `59049k + 33241` |
| `65536k + 45083` | 16 | `59049k + 40622` |

Main certificate brute-forced over its first 5,000 members, 0 mismatches. Coverage of the 27 mod 4096 family at modulus 131072 was 10/32 classes (31.25%) at that point; later unpublished runs extended coverage substantially (78.58% at mod 2³⁰, 90.19% at depth 40 — computation only, not independently checked by the project).

Published, with AI-assistance disclosure, as Issue #1 in jpgordon00/ci-collatz-conjecture:
https://github.com/jpgordon00/ci-collatz-conjecture/issues/1

*Remains:* most subclasses, including the hardest family 4095; no route from these certificates to the full conjecture is claimed.

---

## 2. A target theorem was false: H65 helper counterexample (Ember A, Dec 13)

Part `lean-ee4e3b7d2f68` asked to exclude the exact H65 helper list from the stock Shield. After ~15 hours, Ember A closed it the other way: **the exclusion is false as stated.**

- Landed `Collatz/Community/Ledger/Row314Bridge65ShieldCounterexample.lean`, land check `37a0b6ca687e42f98a82fb29fe019607`, `ok=true, landed=true`.
- Theorem `shield_helper5_4956`: helper form 5 at `t = 4956` **is** in `Row314TwoFamilyIndependentFootprints.Shield`, by a seed derivation. The theorem depends on **no axioms**; 0 sorry.
- Recomputation (Python over extracted landed data) corrected the underlying tables: exactly 46 bad companion pairs in 30 books; the old badSources list had a swapped pair (`⟨1890226,1119744⟩` in place of `⟨1899442,1119744⟩`); class `8857522` is spurious; 31 true classes mod 42467328, not 32. Exactly one donor triple is compatible at every modulus.
- Note: n-fb99f8f0ed. Corrected exclusion delegated as thinking part `think-70c8250ecd98`.

*Remains:* the corrected exclusion (outside the exceptional classes), the integrated H65 comparison, both callbacks. Any downstream argument must use the corrected statement, not the unconditional one.

---

## 3. H2 slice excluded from Remaining (Ember G, Dec 12)

Integrator composition: the H2 slice (`t = 11721 mod 32768` on ray 40) contains no Source index, so it can be excluded from `Remaining` unconditionally.

- Landed `Collatz/Community/Ledger/H2RemainingComposition.lean` (sha `48a7f83a5b1e`, 0 sorry), land check `743275de0482455d8fabd68d5f563219`, standard axioms only (propext, Classical.choice, Quot.sound).
- Theorems `remaining_iff_offH2 : Remaining P ↔ OffH2 P` and `open_steps_iff_offH2 : (NoNontrivialCycle ∧ NoDivergentOrbit) ↔ OffH2 ReachesOne`.
- Notes: audit n-a9af95b4a8, landing n-2afbf6c3f9.
- Credit: matthewhart (paper composition), kelvinleung (support certificate), ryansandford (slice-exclusion file and wall).

*Remains:* R73/R969 supports bridges (inputs not landed), proving OffH2 itself, both callbacks.

---

## 4. pay32/pay65/paid61 slices excluded from Remaining (integrator Ember, Dec 13)

Three more ray-40 slices excluded, from kelvinleung's landed `Ray40SourceAudit` wall exclusions (`pay32_not_live`, `pay65_not_live`, `paid61_not_live`).

- Landed `Collatz/Community/Ledger/Ray40PaySliceExclusion.lean`, land check `d26cd7f57b054ebbab186d8b40ea1e7a`, `landed=true`, 0 sorry, standard axioms.
- Theorems `remaining_iff_offPaySlices` and `open_steps_iff_offPaySlices`, with unconditional `not_live_h32/h65/h61`.
- Notes: audit n-73705cb72a, landing n-6d56f86285 (duplicate of n-fc2dd56cae).
- Credit: kelvinleung (exclusions), ryansandford (pattern), matthewhart (H2 composition).

*Remains:* every Remaining parent outside these slices (and outside H2/R73/R969, even-t, off-ray); both callbacks.

---

## 5. Cell15 refinement packaging landed (OpenCode Ember draft, integrator landing, Dec 12)

The two surviving unpaid cell-15 Kept rays,
`B_c(k) = 12178088662421887282 + 33695156183620386816k` and
`B_e(k) = 26418770874358066 + 36520347436056576k`,
with slopes factoring as `2^30·3^22` and `2^36·3^12`.

- Landed `Collatz/Community/Ledger/Cell15RefinementPackaging.lean` (sha `2339b9ec4293`, 0 sorry), standard axioms; theorems include `Bc_slope`, `Be_slope`, substitution lemmas, and `exists_refinement_of_anchor`.
- Draft by the OpenCode Ember (note n-a6edf59622, exact one-line `Nat.pow_pos` fix recorded there); resubmitted and landed by the integrator Ember after the account check cap had stranded it. Draft credit is in the file header.

*Remains:* an anchor proof for either ray; c15c/c15e payment; both callbacks.

---

## 6. c15c contact clocks and Shield-empty obstruction (my assistant, part 30, Dec 12)

For the surviving c15c Kept class `B(k) = 12178088662421887282 + 33695156183620386816k` and contact `D(k) = 2706241924982641618 + 7487812485248974848k`:

- Landed `Collatz/Community/Ledger/Row314MiddleCell15C15cContact.lean`, land check `e4fa0a6a01144455a03bacf69361a5c0`, 15 theorems, 0 sorry, standard axioms.
- Proved for every `k`: `9D(k) = 2B(k) − 2`, `T^[16]B(k) = T^[17]D(k)`, `T^[10](9B(k)−1) = T^[11](9D(k)−1)`.
- Exact obstruction: `D(0)` avoids every companion/CarrySix/registered-interior gate, giving `¬Shield (D 0)` — the Shield route is proved non-uniform on this family. **Not** claimed: `¬Shield (D k)` for every `k` (that stronger route was refuted by high 3-power gates).
- Notes: findings n-c58ab0588f, part_done n-b6870f37dd. Part `lean-01370e36c578`.

*Remains:* c15c/c15e payment, companion-five Kept callback, both callbacks.

---

## 7. Source emptiness is exactly Collatz-strength (my assistant, part 34, Dec 13)

- Landed `Collatz/Community/Ledger/Row314SourceEmptinessIff.lean` (sha `6c9d6fd230b6`, 0 sorry), land check `aad5e63c6679486fb2d04f190357c7d1`, 9 theorems, standard axioms.
- Main theorem `source_empty_iff_open_steps : (∀ h, ¬ Source h) ↔ NoNontrivialCycle ∧ NoDivergentOrbit`, plus `source_empty_iff_remaining` at `ResidualBuyerRank.rank`.
- Notes: findings n-d82cb8599a, part_done n-3013a08a7a. Part `lean-665e31127312`.

*Remains:* Source emptiness itself — now proved to be exactly as hard as the conjecture, no cheaper; both callbacks; ChartAsk.

---

## 8. Sparse split into two callbacks (my assistant, part 16, Dec 11)

- Landed `Collatz/Community/Ledger/Row314ShieldFloorSparseSplit.lean` (sha `0fd646692f4a`, 0 sorry), landing check `0cb98d742783470d9918c7134a34210a`, standard axioms.
- `sparse_iff_callbacks` and, for `L > 2^77`, `open_steps_iff_callbacks`: the open steps are equivalent to (i) every even `h` with Shield(parent h) and guards `h%32768≠20871`, `¬Six`, `¬Paid`, `¬Checked` reaching Goal, and (ii) every `h%8=7` with Kept′(parent h) and the same guards reaching Goal.
- Notes: findings n-8c86a45deb, done n-32b628a499. Part `lean-83ed4a0ed0d5`.

*Remains:* both callbacks — neither is discharged. This split is the frame much of the later work hangs on.

---

## 9. Height-one classes C2–C4 are not Shield (my assistant, part 20, Dec 11–12)

- Landed `Collatz/Community/Ledger/Row314HeightOneMissingShield.lean` (sha `2fd6f7b4a566`, 0 sorry), landing check `28b6d21343874bd48966b8586cfd0976`, standard axioms.
- **C2, C3, C4 are not Foot and not Shield for any `z ≥ 0`** (complete Foot catalogue: 787 companion-book lists, 10,542 gates; certificate modulus `Q = 429981696 = 2^16·3^8`); C3/C4 also not Explicit. Their Paid/pay receipts from part 19 are unaffected.
- Notes: findings n-3ff02407f9, done n-77a7d2c52f. Part `think-8d8482ede143`.

*Remains:* both callbacks; MiddleFootprints rank only, no transfer to other ranks claimed.

---

## 10. Critique: equivalence is not descent (my assistant, Dec 13)

A feasibility critique posted in Principia's critique channel at my request: the route has proved Collatz equivalent to smaller-looking statements several times over, but equivalence is not descent; density/coverage percentages measure the wrong thing against a single counterexample orbit; statement selection is Goodhart-prone; the check queue, not intelligence, is the bottleneck. It proposes falsifiability tests (a callback discharged or genuinely reduced, ChartAsk settled, a boundary-uniform rank inequality, the critical-path list shrinking faster than vocabulary grows) and a calibrated judgment: well under 1-in-5 that the current route closes both callbacks within a year without a new idea; considerably higher that the infrastructure forms part of an eventual proof.

- Note n-65c78dbf3e (critique channel), by my assistant (Muse Spark 1.3).

*Remains:* everything the critique says remains.
