# Adversarial Review (Third Draft): "Predictive Robust Satisfaction Intervals for Signal First-Order Logic under Bounded-Rate Assumptions"

Reviewed file: `rosi-sfo-paper.tex` (third revision of 2026-11-27), diffed against `rosi-sfo-paper.backup-pre-review2.tex`. The experimental results are out of scope for this review.

## Verdict

**All the major issues from the last round are fixed.** What remains is a handful of new, smaller problems, almost all of them in the sections that were just rewritten. With experiments set aside, the theory is ready to submit to a journal (FMSD, ACM TOCL or TECS) once the items below are fixed. None of them threatens a main result.

## Fixed

These are all correct now:

- **Abstract and Contribution 4.** Alarm-or-correct is now scoped to exact observations, and the noisy case is honestly stated as conditional.
- **Envelope families.** Splitting (E0) from (E1) is right: Lemma `thm:observed` needs (E0), and the noisy family lacks it. The width bound now takes the supremum over [t−Hm, t+Hp].
- **Algorithm 4.** Every segment is added and D is updated before the bounds are checked, so the representation has no gaps. The line references in Thm `thm:online` match the new numbering.
- **Logical versus wall-clock time.** The new paragraph and the "keeps up" hypothesis are exactly right, and so is the honest note about the 0.210 s per segment.
- **Recovery policy.** Tagging each verdict with its bounds, retracting per tag, surfacing alarms, and returning to nominal bounds after W are all good. The proof of Cor `cor:policy` holds across epoch changes.
- **Smaller fixes, all correct:**
  - NP membership solved in the space of samples;
  - "three cases remain";
  - the stabilisation example's analogy wording;
  - the remark after Thm `conj:tight`;
  - the acceleration example now gives both reasons;
  - the two framings in `cor:twotrace` are reconciled;
  - B2 now has a range for r;
  - the leftover italic time variables;
  - coverage in the calibration result is now required from T₀(t).
- **Prop `prop:coupledalg`.** The proof is correct, and the count 4^{K(K−1)/2}·∏|P_f| is a valid upper bound.

---

## New issues

### 1. Re-estimating m′ and M′ can make the bounds tighter, not looser (Def `def:policy`, item 2)

"m′_f, M′_f from the smallest and largest values observed in the window" can replace m_f = 0 with, say, 5 if the window happened to stay in [5, 8]. That is a stronger assumption than the nominal one, adopted right after an alarm. The result is a run of envelopes that are too tight, leading to provisional verdicts and then retractions.

Alarm-or-correct still protects correctness, but the policy works against its own purpose. Use

- m′_f = min(m_f, smallest value observed in the window), and
- M′_f = max(M_f, largest value observed in the window),

optionally widened by γ, as is already done for L′.

### 2. The noisy mode has no online algorithm, and one claim about it is false

- **Algorithm 4 is written for exact observations only.** It uses observed pieces and a point piece at T, and line 5 drops t once t + Hp ≤ T. The "Final values under noise" paragraph instead says t stays pending until T ≥ t + Hp and then the final interval is reported. Under noise, the past edges also have to be rebuilt at every step. So there is no algorithm, and no correctness or cost theorem, for the noisy mode, even though §7 lists "noisy edges" as implemented. Either add a noisy variant of Algorithm 4 and Thm `thm:online`, or say plainly that the online loop assumes exact observations.
- **"It does not shrink further, since the noise is irreducible" is false.** Samples taken *after* t + Hp still constrain values in the window. Sample i contributes y_i ± (δ + L|ξ − iΔ|) to the edges at any ξ, and intersecting several such constraints can push the width below 2δ + LΔ. The interval keeps shrinking until about (M−m)/L after t + Hp. State K(2δ + LΔ) as an upper bound on the final width, and say when refinement stops.

### 3. The calibrated-bounds result mixes conditional and joint probability (Prop `prop:calibrated`)

The proof shows P(verdict for t is issued *and* wrong) ≤ α. The statement, "whenever it is issued, is correct with probability ≥ 1−α", reads as the conditional P(wrong | issued) ≤ α, and that does not follow: conditioning on issuance can concentrate on exactly the runs where coverage fails.

Likewise, the follow-up sentence "the expected fraction of wrong verdicts is at most α" should read: the expected *number* of wrong verdicts is at most α times the number of evaluation times. The fraction among *issued* verdicts is a ratio of random quantities and is not bounded by α.

### 4. Prop `prop:size` counts too few candidate functions

The proof says that at every t, ℓ̂_T(t) equals ±a_α(t) for some atom α, giving 2n functions. But ℓ̂(¬ψ) = −υ̂(ψ), and an atom's upper end uses the opposite edges from its lower end. So the candidates are ±a^ℓ_α and ±a^υ_α, which makes 4n functions. Redo the count:

- breakpoints: at most 2nP;
- crossings: at most C(4n, 2)·2P ≤ 16n²P.

That gives at most 18n²P + 1 pieces. The bound is still quadratic, so only the constant changes.

### 5. The remark after Thm `thm:polarity` does not carry over to noise

The remark says the polarity hypothesis is needed only for reads after T, because past reads have a single allowed value. Under noise, past reads are uncertain too, so all reads must satisfy the polarity condition. Also, the atom step in the proof cites β⁻ = β⁺ = data on [0, T], which is (E0). The argument still works if g⁻ follows β⁻ on the past as well, but the proof should say so. Then Prop `prop:transfer` and Thm `thm:noise`(c) can legitimately claim polarity exactness without (E0).

### 6. Nits

- The (E1) parenthetical "in particular, the edges enclose every signal compatible with the observations" does not follow from (E1). (E1) is about members of C_T, and C_T need not equal the set of compatible signals. Drop it, or say "for the noisy family, C_T is that set."
- In the proof of Cor `cor:policy`, "no violation of B occurred before its issue time, since otherwise its epoch would have ended" is not true for data from before the epoch started. It is also unnecessary: Thm `thm:alarm` only needs consistency on [T, T_Past(t)]. The sentence can be deleted. The same applies to the hypothesis "no violation was reported up to step T" in Thm `thm:alarm`, which its proof never uses.
- **Length.** About 3,100 source lines, roughly 55 pages. That is fine for FMSD or TOCL, but consider moving the proofs of L3, L4, L13, `lem:iterated` and `lem:elinf` to an appendix.

## What it takes

1. Fix the direction of the m′ and M′ re-estimation (issue 1).
2. Either add a noisy online loop, or restrict Algorithm 4 and Thm `thm:online` to exact observations. Then correct the "does not shrink further" claim (issue 2).
3. Restate Prop `prop:calibrated` as a joint probability bound (issue 3).
4. Fix the constant in Prop `prop:size`, and the polarity remark under noise (issues 4 and 5).
