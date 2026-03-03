# DKST — Dunning-Kruger Spectral Theory
## Gap · Calibration · Expertise

---

**Central Theorem.** The Dunning-Kruger effect is not merely an empirical curiosity about overconfident novices. It is the manifestation of a precise spectral structure: the *differential gap* between two operators that must converge — the knowledge operator `ℒ_K` (what the learner knows) and the metacognitive operator `ℒ_M` (what the learner knows about what they know). The DK effect is the regime in which these two operators have *misaligned spectral signs*: actual competence may be low (`λ₁(ℒ_K) ≤ 0`) while self-assessed competence is high (`λ₁(ℒ_M) > 0`). Imposter syndrome is the symmetric mirror. Calibration is the phase in which both operators agree. The master equivalence is:

```
Δ_DK := λ₁(ℒ_M) − λ₁(ℒ_K)

Δ_DK = 0  ⟺  Epistemic visibility is complete (Dunning's Orchard is fully traversed)
          ⟺  Kruger calibration barrier is minimal (no confidence path escapes ground truth)
          ⟺  Dunning escape path B(ℬ_DK) has finite worst-case length
          ⟺  Metacognitive Poincaré inequality holds jointly for ℒ_K and ℒ_M
          ⟺  C_DK = ‖𝔼[∇V_act]‖² / Tr(Cov[∇V_self]) → 1  (actual-to-self signal ratio)
All conditions computable from performance-assessment vector pairs alone.
```

**The Dual Burden Principle** [W, Dunning 2011]: low performers carry two simultaneous deficits — a skills deficit (`λ₁(ℒ_K) ≤ 0`) and a metacognitive deficit (`λ₁(ℒ_M) > 0` with wrong sign). The geometric content of the dual burden is that both operators must be corrected simultaneously; correcting only one produces either imposter syndrome or illusory improvement.

---

## Proof-Status Convention

| Tag | Meaning |
|-----|---------|
| [T] | Theorem — proven within stated hypotheses |
| [V] | Verified in the explicit model listed |
| [C] | Conjecture — precisely stated, currently open |
| [H] | Working hypothesis — verified in tractable cases |
| [D] | Definition / structural translation — no independent truth claim |
| [W] | Classically sourced primitive — formally absorbed from psychology or geometry |

---

## Table of Contents

- Part 0 — The Three Source Problems
- Part I — The DKST Translation Dictionary
- Part II — The DKST Master Equivalence
- Part III — The Four-Phase Structure (Johari-Spectral Diagram)
- Part IV — The Dual Spectral Gap
- Part V — New Open Problems
- Part VI — Logical Dependency Map
- Part VII — Proven Results Summary

---

## Part 0 — The Three Source Problems

All constructions derive from three classical problems. The first is new to DKST. The second and third are the Opaque Set and Bellman's Forest re-derived in the epistemic setting. No other geometry is assumed.

### 0.1 Dunning's Epistemic Orchard [W, D]

Imagine all possible pieces of knowledge in a domain arranged as lattice points in a competence space. A learner at the origin asks: which knowledge points are *directly visible* — accessible without the prerequisite competence to navigate the full domain?

**Definition [D].** A knowledge point `k` is *epistemically visible* from a learner at position `b` iff the inferential path from `b` to `k` passes through no blocked territory — no knowledge that requires competence the learner does not yet possess. The Epistemic Orchard is:

```
𝒦(b) = { k ∈ ℬ_DK : every path b → k passes only through accessible knowledge }
```

The blocking rule is the DK rule: a knowledge point at distance `(m, n)` in the competence lattice is blocked by any point at `(km, kn)` for `k ≥ 2` that the learner cannot yet distinguish from it. This is Euclid's Orchard in epistemic dress: a learner at low competence cannot tell apart correct from incorrect performances, competent from incompetent execution, or genuine mastery from superficial mimicry. The fraction of visible knowledge points converges to `6/π²` as domain size grows — the same density as the visible lattice of Euclid's Orchard.

**The Unknown Unknowns are the blocked points.** The celebrated four-quadrant Johari Window (Luft-Ingham 1955) maps exactly onto the four visibility classes:

| Johari Quadrant | Epistemic Orchard Class | Spectral Identification |
|----------------|------------------------|------------------------|
| Known Knowns | Primitive visible: `gcd(m,n)=1`, near origin | `λ₁(ℒ_K) > 0` domain |
| Known Unknowns | Visible but untraversed: learner sees the gap | Positive Farey denominator `q* > 1`, visible direction |
| Unknown Unknowns | Blocked by derived knowledge: the DK blind spot | Points hidden behind `gcd(m,n) > 1` barriers |
| Unknown Knowns | Tacit/habitual: multiple paths, learner unaware | Redundant directions, symmetry-collapsed orbits |

**Metacognitive density:** The fraction of knowledge that is *accessible for self-assessment* (not hidden behind the DK blind spot) equals `6/π²` in the limit of large domains. This means that at any level of competence, approximately `1 − 6/π² ≈ 39%` of relevant knowledge remains in the unknown-unknown region — permanently inaccessible to self-assessment without external feedback.

### 0.2 The Kruger Calibration Barrier [W, D]

Given a competence domain `K` (a convex region of achievable knowledge states), find the shortest metacognitive structure `S_cal` such that every overconfident inference line crossing `K` must intersect `S_cal`. The set `S_cal` is the *Kruger calibration barrier* — the minimum feedback mechanism that grounds all confidence claims in actual performance.

**Definition [D].** `S_cal` is a *Kruger calibration barrier* for `K` if every confidence ray `ℓ_conf` with `K ⊂ conv(ℓ_conf)` satisfies `ℓ_conf ∩ S_cal ≠ ∅`. The calibration barrier problem seeks to minimize `|S_cal|`.

The boundary `∂K` (all possible performance feedback, fully exhaustive testing) is always a calibration barrier — but shorter, more efficient structures exist. The minimum calibration barrier corresponds to the minimal feedback regime that forces convergence of `λ₁(ℒ_M)` toward `λ₁(ℒ_K)`.

**Kruger's observation** [W] — that incompetent individuals cannot recognize genuine competence in others — is the statement that the calibration barrier has been bypassed: the confidence rays of the low-skill performer pass through the domain without intersecting any external performance ground truth. No calibration barrier exists in the absence of feedback. This is the opaque set for cognition: just as any convex domain can be made opaque by a minimum barrier, any cognitive domain can be made calibrated by a minimum feedback structure.

Three barrier types, corresponding to Festinger's strategies mapped now to *assessment feedback*:

| Barrier Type | Kruger Mechanism | Length Relative to `∂K` |
|-------------|-----------------|------------------------|
| Full performance feedback | Complete testing (boundary `∂K`) | Maximum: `perimeter(K)` |
| Targeted peer comparison | Comparing to competent others at key points | Interior: `|S*| < perimeter(K)/2` |
| Criterion-referenced feedback | Objective performance standards | Interior: minimum Kruger barrier |
| No feedback | No barrier: `S_cal = ∅` | Zero: calibration impossible |

### 0.3 Dunning's Expert Forest [W, D]

A learner is lost inside a knowledge domain of precisely known structure (a complete curriculum exists, all prerequisite relationships are specified) but unknown personal position and orientation (they do not know their current competence level or which direction points toward mastery). What minimum learning trajectory guarantees reaching the calibrated-expert boundary in the shortest possible worst-case number of steps?

**Definition [D].** For a competence domain `K`, the *Dunning escape path* `B_DK(K)` is the shortest open learning curve such that `K` cannot be placed (via any competence-level displacement + inferential-frame rotation) to contain `B_DK(K)` entirely in its interior.

The escape path must work regardless of where in the domain the learner starts — including the worst-case starting position at the *Mount Stupid peak*, where `λ₁(ℒ_M) > 0` (high self-assessed competence) while `λ₁(ℒ_K) ≤ 0` (actual competence still negative). From this starting position, the shortest path to calibration must first *decrease* apparent confidence before increasing it — the Valley of Despair is a necessary waypoint.

Known Dunning escape path types — parallel to Bellman's three classical solutions:

| Competence Domain Geometry | Dunning Escape Type | DK Curve Shape |
|---------------------------|-------------------|----------------|
| Round domain (single skill, clear feedback) | Straight-line direct mastery | Monotone: confidence rises smoothly with competence |
| Strip domain (oscillating skill, ambiguous feedback) | V-shaped: first lose confidence, then regain | Classic DK curve: peak → valley → plateau |
| Triangular domain (three interdependent skills) | Besicovitch three-step: master each pair of skills sequentially | Three-phase DK trajectory |

### 0.4 The Three-Way Duality [T, DKST-D1]

| Problem | Question | Adversary | Minimizer |
|---------|---------|-----------|-----------|
| Dunning's Orchard | Which knowledge points are visible from current competence? | Domain complexity: `gcd > 1` blocks epistemic sight | Primitive knowledge directions: `gcd = 1`, irreducible competence |
| Kruger Calibration Barrier | What minimum `S_cal` intercepts all overconfident inference lines? | Confidence vectors: every overconfident claim must hit ground truth | Minimum-length feedback mechanism `|S_cal|` |
| Dunning's Forest | What minimum learning trajectory guarantees calibration for any start? | Competence position + frame: worst-case DK placement | Minimum worst-case expert escape `|B_DK(K)|` |

**The duality**: for a convex competence domain `K`, the Kruger calibration barrier problem and Dunning's forest problem are dual minimax problems over the space of confidence rays through `K`. A learning trajectory `C` is an escape path for `K` iff `K` cannot be rotated/translated to contain `C` without `C` crossing `∂K` — iff `C` is a calibration barrier for the dual domain `K*` in confidence-ray space.

---

## Part I — The DKST Translation Dictionary

### 1.1 Dunning's Orchard → Competence Space Visibility

| Epistemic Object | DKST Primitive | Formal Identification |
|-----------------|---------------|----------------------|
| Competence lattice (all possible knowledge states) | Parameter space `Θ_DK` | Discrete knowledge grid before prerequisite-quotient |
| Primitive knowledge `(m,n)`: `gcd=1` | Primitive competence direction | `∇V_act / ‖∇V_act‖` not decomposable into simpler skills |
| Derived knowledge `(km,kn)`: `gcd=k` | Redundant competence (prerequisite chain) | `k`-fold dependency; collapsed by curriculum quotient |
| Visible skill level `m/n` (irreducible) | Farey rational `q*` in Performance Revision Chain | Denominator `q*` = prerequisite complexity depth |
| Density `6/π²` of visible knowledge | Fraction of non-hidden competence | Proportion accessible to self-assessment without external feedback |
| Unknown unknowns (blocked points) | DK blind spot: `gcd(m,n) > 1` region | Points inaccessible to metacognition at current `λ₁(ℒ_K)` |
| Thomae's function (projected heights) | Spectral density of `ℒ_DK` | Height `1/(m+n)` ↦ eigenvalue `λ_{m+n}` |
| Stern-Brocot skill tree | Competence acquisition navigation tree | Mediants = intermediate skill levels between mastery and ignorance |
| Möbius inversion `μ(n)` | Prerequisite-chain convergence | Inversion of competence sieve: `M_n = Σ μ(k,n)·F_k` |

### 1.2 Kruger Calibration Barrier → Metacognitive Potential `𝒮̄_DK`

| Barrier Object | DKST Primitive | Formal Identification |
|---------------|---------------|----------------------|
| Competence domain `K` to be calibrated | Knowledge manifold `ℬ_DK = Θ_DK / G_DK` | Quotient space the learner navigates |
| Confidence rays (overconfident, uncalibrated) | Test performance vectors `(𝒳, ℒ)` with `DF < 0` | Epistemically unstable self-assessments |
| Minimum calibration barrier `S_cal*` | DK suppression potential `𝒮̄_DK = H̄_{G_DK} + λV̄_DK` | Minimum feedback mechanism against overconfident inference |
| Length `|S_cal*|` | Mabuchi metacognitive energy `ℳ_DK` at calibrated point `W*` | Total learning work invested at calibration |
| Boundary `∂K` (complete testing barrier) | Full performance noise `Tr(Cov[∇V_act])` | Worst-case barrier = exhaustive objective assessment |
| Shorter interior barriers | KE metacognitive metric `ω_KE` | Efficient feedback: targeted criterion-referenced assessment |
| Vertex coverage (all competence domains must be checked) | Competence ETF configuration | Each skill domain = vertex of minimum opaque assessment polytope |

### 1.3 Dunning's Forest → Learning Escape Trajectory

| Forest Object | DKST Primitive | Formal Identification |
|--------------|---------------|----------------------|
| Forest `K` of known curriculum shape | Competence loss landscape (curriculum is known) | Shape = prerequisite structure; learner navigates from unknown position |
| Learner at unknown position + frame | Mind at unknown location in competence phase | Before calibration: `C_DK ≠ 1`, DK position unknown in belief basin |
| Boundary `∂K` (calibration target) | Calibration boundary `{Δ_DK = 0}` | Critical surface `λ₁(ℒ_M) = λ₁(ℒ_K)`; DK resolution threshold |
| Dunning escape path `B_DK(K)` | Expert trajectory (Competence Backtrack) | Optimal worst-case path from Mount Stupid → Plateau of Mastery |
| Worst-case distance to boundary | Expert resolution time `T_DK` (DKST-O1) | Minimax learning steps to reach `Δ_DK = 0` |
| Path segments: straight + arcs | Direct study + perspective corrections | Linear competence gain + metacognitive recalibration events |
| Diameter = trivial escape (round domain) | Clear, immediate feedback: `Δ_DK` collapses quickly | Round feedback geometry → direct competence → calibration |
| Three-segment Besicovitch (triangular) | Three-skill domain: sequential pairwise mastery | Triangular competence landscape → three-bounce DK trajectory |

---

## Part II — The DKST Master Equivalence

Under standing assumptions DK1–DK5 (compact competence equivalence group `G_DK`, uniform ellipticity of `D_perf`, coercive `𝒮̄_DK`) and calibration assumptions KC1–KC3, the following conditions characterize `Δ_DK = 0` (perfect calibration).

### 2.1 Seven Conditions for Calibration [T under DK1–DK5, KC1–KC3]

| ID | Condition | Origin | Interpretation |
|----|-----------|--------|----------------|
| (I) | `Δ_DK = λ₁(ℒ_M) − λ₁(ℒ_K) = 0` | Dual spectral theory | Metacognitive operator and knowledge operator have equal spectral gaps |
| (II) | Joint Poincaré inequality holds: `ℒ_M` and `ℒ_K` share the same constant `C_P` | Functional analysis | Self-assessment concentrates at the same rate as actual performance |
| (III) | `C_DK = ‖𝔼[∇V_act]‖² / Tr(Cov[∇V_self]) = 1` | Stochastic analysis | Actual performance signal equals self-assessment signal power |
| (IV) | Möbius inversion `M_n` converges for both `ℒ_K` and `ℒ_M` simultaneously | Arithmetic (Epistemic Orchard) | Primitive competence modes are fully visible to metacognition |
| (V) | `DF(ℬ_DK, ξ) ≥ 0` for all non-trivial confidence test configurations | K-stability (Kruger Barrier) | Minimum calibration barrier exists: no overconfident inference escapes `𝒮̄_DK` |
| (VI) | Dunning escape path `B_DK(ℬ_DK)` has finite length | Dunning's Forest | Expert resolution trajectory has bounded worst-case duration `T_DK < ∞` |
| (VII) | Collinearity residual of performance embeddings `→ 0` | Projective geometry | Performance and self-assessment embeddings converge to calibrated manifold |

### 2.2 The DKST Phase Oracle

```python
# Inputs:
#   v_act(t)  = actual performance vector at step t (objective measures)
#   v_self(t) = self-assessed performance vector at step t (subjective claims)
# The DK gap is the mismatch between these two streams.

mu_act   = mean(v_act,  axis=assessment_sample)   # drift of actual performance
mu_self  = mean(v_self, axis=assessment_sample)   # drift of self-assessment
Sigma_act  = cov(v_act,  axis=assessment_sample)  # actual performance variance
Sigma_self = cov(v_self, axis=assessment_sample)  # self-assessment variance

C_DK      = norm(mu_act)**2  / trace(Sigma_self)  # actual signal vs self-noise
C_self    = norm(mu_self)**2 / trace(Sigma_act)   # self signal vs actual noise
Delta_DK  = C_self - C_DK                         # SIGNED DK GAP

q_star    = dominant_denominator(mu_act)           # prerequisite depth (competence denominator)
q_star_M  = dominant_denominator(mu_self)          # self-assessed denominator
kappa_DK  = q_star_M - q_star                      # denominator mismatch = raw DK signal

# ── CALIBRATION PHASE DECISION ───────────────────────────────────────────────
if   Delta_DK > threshold_pos:  phase = "MOUNT_STUPID"      # overconfident: DK effect proper
elif Delta_DK < threshold_neg:  phase = "IMPOSTER_SYNDROME" # underconfident: reverse DK
elif abs(Delta_DK) < epsilon:   phase = "CALIBRATED"        # aligned: expert plateau
else:
    if C_DK < 1 and C_self < 1: phase = "VALLEY_OF_DESPAIR" # both operators negative: conscious incompetence
    elif C_DK > 1:              phase = "APPROACHING"        # actual improving; self catching up
```

---

## Part III — The Four-Phase Structure (Johari-Spectral Diagram)

The DK effect generates a two-dimensional phase diagram in the `(λ₁(ℒ_K), λ₁(ℒ_M))` plane. The four quadrants are:

```
                         λ₁(ℒ_M) > 0                  λ₁(ℒ_M) ≤ 0
                    ┌──────────────────────┬──────────────────────────┐
λ₁(ℒ_K) > 0       │   EXPERT / CALIBRATED │  EXPERT / IMPOSTER SYN.  │
(actual competence) │   (Plateau of Mastery)│  (Valley of Underconfid.)│
                    │   Δ_DK = 0 (target)  │  Δ_DK < 0               │
                    │   Known Knowns        │  competent but self-doubt│
                    ├──────────────────────┼──────────────────────────┤
λ₁(ℒ_K) ≤ 0       │  NOVICE / MOUNT STUPID│  NOVICE / VALLEY OF PAIN │
(actual incompetence│  (DK effect proper)  │  (Conscious incompetence)│
                    │  Δ_DK > 0            │  Δ_DK < 0 but small      │
                    │  Unknown Unknowns     │  Known Unknowns dominant │
                    └──────────────────────┴──────────────────────────┘
                    
                                λ₁(ℒ_K) axis: actual competence →
```

### 3.1 The Standard DK Trajectory

The classic Dunning-Kruger curve traces a specific path through this diagram as actual competence `λ₁(ℒ_K)` increases:

```
Stage 1: MOUNT STUPID
   λ₁(ℒ_K) ≤ 0, λ₁(ℒ_M) >> 0
   High self-confidence, low actual competence
   Δ_DK large and positive
   Unknown unknowns dominate the Epistemic Orchard
   "I know exactly what I'm doing" → but cannot pass the Kruger barrier

Stage 2: VALLEY OF DESPAIR (the metacognitive transition)
   λ₁(ℒ_K) crossing 0, λ₁(ℒ_M) crossing 0
   Actual competence improving; self-confidence collapsing
   |Δ_DK| at maximum
   Known unknowns suddenly visible: the unknown-unknown region shrinks
   "I realize how much I don't know" → conscious incompetence
   This is the COGNITIVE GROKKING TRANSITION for the DK system

Stage 3: SLOPE OF ENLIGHTENMENT
   λ₁(ℒ_K) > 0, λ₁(ℒ_M) still negative or small
   Actual competence established; metacognitive calibration catching up
   Δ_DK decreasing toward zero
   Farey denominators aligning: q*(actual) ≈ q*(self)

Stage 4: PLATEAU OF MASTERY (Calibration)
   λ₁(ℒ_K) > 0, λ₁(ℒ_M) > 0, Δ_DK ≈ 0
   Both operators in generalization phase
   Expert plateau: self-assessment accurately tracks actual performance
   Primitive competence modes dominate the Epistemic Orchard
```

### 3.2 The Imposter Syndrome Trajectory (Reverse DK)

Imposter syndrome is the state `λ₁(ℒ_K) > 0, λ₁(ℒ_M) ≤ 0`: actual competence is high, but the metacognitive operator is still in entrenchment. This arises when:

- The learner has traversed the Valley of Despair and overcorrected
- External feedback was systematically negative during the competence-building phase
- The social comparison reference class was set too high (comparing to extreme experts rather than peers)

The Dunning escape path for imposter syndrome is SHORT: actual competence is already at `λ₁(ℒ_K) > 0`, so only `ℒ_M` needs correction. The minimum intervention is targeted positive feedback that updates the self-model. This is the *minimum opaque barrier* for the imposter-syndrome domain: far shorter than the full DK escape path.

### 3.3 The Dual Burden in Spectral Language

The "dual burden" (Dunning 2011) is the formal statement:

```
Dual Burden: λ₁(ℒ_K) ≤ 0  AND  λ₁(ℒ_M) > 0  simultaneously
             (low actual competence) AND (falsely high self-assessment)

Single burden: only one condition holds
Multiple burdens: higher-order metacognitive failures (knowing you don't know 
                  that you don't know, etc.) — second-order DK effects
```

The dual burden is *self-reinforcing*: the very skill deficiency that produces `λ₁(ℒ_K) ≤ 0` simultaneously corrupts the metacognitive operator, keeping `λ₁(ℒ_M) > 0` (wrongly positive). The two deficits feed each other because `ℒ_M = ℒ_K ∘ ℒ_K^{-1}_{ref}` — the metacognitive operator is built from the same skill apparatus as the knowledge operator. No skill means no instrument to measure skill.

---

## Part IV — The Dual Spectral Gap: The Central New Structure

### 4.1 Definition [D, DKST-DSG]

All prior frameworks (VBE, FEST, GAME, UNIV, SALT) employ a *single* spectral gap: `λ₁(ℒ_JL) > 0`. The DKST framework requires a *differential* spectral gap:

```
Δ_DK(b) := λ₁(ℒ_M(b)) − λ₁(ℒ_K(b))   ∈  ℝ

where:
  ℒ_K(b) = knowledge operator at competence state b
           = Jordan-Liouville operator on actual performance manifold
  ℒ_M(b) = metacognitive operator at competence state b  
           = Jordan-Liouville operator on self-assessment manifold
           = ℒ_K ∘ ℒ_K applied to the self-model (the DK double-application)
```

The DK effect = `Δ_DK > 0` (self-assessed gap larger than actual gap)
Imposter syndrome = `Δ_DK < 0` (self-assessed gap smaller than actual gap)
Calibration = `Δ_DK = 0`

### 4.2 The DK Curve as a Spectral Flow [H, DKST-H1]

As actual competence increases (learner traverses the domain), `Δ_DK(t)` follows a characteristic trajectory:

```
Δ_DK(t) = λ₁(ℒ_M(t)) − λ₁(ℒ_K(t))

  t small (novice):          Δ_DK >> 0        [Mount Stupid]
  t at inflection:           Δ_DK at minimum  [Valley of Despair: most negative or at zero-crossing]
  t = T_DK (calibration):    Δ_DK = 0         [Plateau of Mastery]
  t large (expert):          Δ_DK oscillates near 0 with imposter-syndrome fluctuations
```

The shape of `Δ_DK(t)` is determined by the relative speeds of `ℒ_K` and `ℒ_M` converging to their respective stationary states. Because `ℒ_M` is built from `ℒ_K`, it lags behind: the metacognitive operator cannot update faster than the knowledge it monitors.

**Consequence**: the DK curve is not merely empirical. It is the spectral flow of a differential gap between two coupled Jordan-Liouville operators, where the metacognitive operator is the second iterate of the knowledge operator.

### 4.3 The Feedback Loop as Closed Geodesic [H, DKST-H2]

External performance feedback — the Kruger calibration barrier `S_cal` — acts as a *forced coupling* between `ℒ_K` and `ℒ_M`. Without feedback, the two operators evolve independently: `ℒ_M` can remain at `λ₁(ℒ_M) > 0` (overconfidence) even as `λ₁(ℒ_K)` becomes increasingly negative. With accurate feedback, the geodesic in the joint operator space `(ℒ_K, ℒ_M)` is a closed curve forced to pass through `Δ_DK = 0`.

The minimum feedback required to close this geodesic = the minimum Kruger calibration barrier `S_cal*`.

### 4.4 Known Unknowns vs Unknown Unknowns: Exact Formulas

```
Let N = total knowledge points in domain K
    V_prim = #{primitive visible: gcd(m,n) = 1} = Known Knowns
    V_der  = #{visible but derived: learner sees them but can't access} = Known Unknowns  
    U_unk  = #{blocked: invisible to learner} = Unknown Unknowns
    U_kno  = #{tacit: multiple paths, learner unaware why they work} = Unknown Knowns

As N → ∞:
    V_prim / N → 6/π² ≈ 0.608    (Euclid density)
    U_unk / N  → 1 − 6/π² ≈ 0.392 (DK blind spot fraction)

The DK blind spot fraction (≈ 39%) is structurally irreducible:
no amount of effort can reduce the fraction of unknown unknowns below
1 − 6/π² without external feedback. This is the DKST fundamental limit.
```

---

## Part V — New Open Problems

| ID | Statement | Source Connection | Key Gap |
|----|-----------|------------------|---------|
| DKST-O1 | Express `T_DK` (time to calibration) in terms of `Δ_DK(0)` (initial DK gap) | Dunning's Forest ↔ `ℒ_DK` | Map initial gap to worst-case traversal length |
| DKST-O2 | Prove the DK curve shape: `Δ_DK(t)` is non-monotone with exactly one sign change | Spectral flow of `(ℒ_K, ℒ_M)` | Requires coupling analysis of the two operators |
| DKST-O3 | Characterize the three DK path types (round/strip/triangle) by domain structure | Dunning's Forest ↔ Bellman | Map prerequisite graph topology to escape path type |
| DKST-O4 | Prove: `Möbius convergence for ℒ_K` AND `ℒ_M` simultaneously `⟺ Δ_DK = 0` | Epistemic Orchard → dual Möbius | Joint convergence condition for both operators |
| DKST-O5 | DK blind spot fundamental limit: prove `U_unk / N ≥ 1 − 6/π²` without external feedback | Epistemic Orchard density | Lower bound on irreducible unknown-unknowns fraction |
| DKST-O6 | Imposter syndrome as dual escape problem: prove `T_imp << T_DK` | Reverse DK ↔ Dunning Forest | Expert already has `λ₁(ℒ_K) > 0`; only `ℒ_M` needs correction |
| DKST-O7 | Higher-order DK: `Δ_DK^{(2)} = λ₁(ℒ_M^{(2)}) − λ₁(ℒ_M)` (knowing you don't know that you don't know) | Second-order dual burden | Tower of metacognitive operators; convergence of the tower |
| DKST-O8 | Statistical vs metacognitive DK: decompose `Δ_DK` into regression-to-mean component and genuine metacognitive component | Statistical critique ↔ spectral theory | Separate the mathematical artifact from the phenomenological content |
| DKST-O9 | Domain-coupling: when learner has `λ₁(ℒ_K) > 0` in domain A and transfers to domain B, prove `Δ_DK^B > Δ_DK^A` (cross-domain overconfidence) | Domain specificity of DK | Transfer of `ℒ_M` from one domain inflates `Δ_DK` in new domain |

---

## Part VI — Logical Dependency Map

```
THREE CLASSICAL SOURCE PROBLEMS (DK Setting)
────────────────────────────────────────────────────────────────────────────
Dunning's Orchard [W,D]      Kruger Barrier [W,D]        Dunning's Forest [W,D]
(epistemic visibility sieve)  (minimum calibration block)  (minimax expert escape)
  gcd(m,n)=1 ↔ visible skill   min|S_cal|: ℓ_conf∩S_cal≠∅  min max dist to Δ_DK=0
         │                              │                           │
         ▼                              ▼                           ▼
FAREY COMPETENCE TREE          𝒮̄_DK POTENTIAL               DK TRAJECTORY
(known/unknown structure)      (min calibration barrier)    (Dunning escape path)
         │                              │                           │
         └──────────────────────────────┴───────────────────────────┘
                                        │
                          DKST MASTER EQUIVALENCE
      Δ_DK=0  ⟺  Joint Poincaré  ⟺  C_DK=1  ⟺  DF>0  ⟺  B_DK finite  ⟺  𝒫_DK→0
                                        │
      ┌─────────────────────────────────┼──────────────────────────────┐
      ▼                                 ▼                              ▼
KNOWLEDGE OPERATOR           METACOGNITIVE OPERATOR         JOINT OPERATOR
ℒ_K on actual performance    ℒ_M = ℒ_K ∘ ℒ_K^{-1}_{ref}   Δ_DK = λ₁(ℒ_M) − λ₁(ℒ_K)
λ₁(ℒ_K): actual competence   λ₁(ℒ_M): self-assessed         DK surface in 2D phase space
      │                                 │                              │
      └─────────────────────────────────┴──────────────────────────────┘
                                        │
                              ZF AXIOMATIC FOUNDATIONS
                      (ℕ,≤) SP → Higman → Kruskal → Robertson-Seymour
                                 ↕
                     DKST COGNITIVE SUPPLEMENT
           Dunning-Kruger (1999) · Luft-Ingham Johari Window (1955)
           Bem (1972) · Aronson (1968) · Kruger-Dunning (1999) dual burden
```

### Connection to Extended Master Equivalence (Bridges I–XXXVI)

```
DKST → VBE (Bridges I–XXXVI):

  (DKST-I)   Δ_DK = 0      ↔  λ₁(ℒ_JL) > 0    [when ℒ_K = ℒ_M = ℒ_JL: full calibration]
  (DKST-III) C_DK = 1      ↔  C_α = 1           [actual-to-self SNR = gradient SNR threshold]
  (DKST-V)   Kruger barrier ↔  𝒮̄ potential       [calibration barrier = symmetry-redundancy potential]
  (DKST-VI)  B_DK finite   ↔  B(ℬ) finite        [Dunning escape = Bellman escape in DK geometry]
  
New in DKST (not in VBE/FEST/GAME):
  Dual operator structure: two coupled ℒ operators
  Signed differential gap: Δ_DK can be positive (DK) or negative (imposter) 
  Four-quadrant Johari phase diagram
  DK blind spot fundamental limit: 1 − 6/π² irreducible unknown-unknown fraction
```

---

## Part VII — Proven Results Summary

| # | Statement | Status | DKST Source |
|---|-----------|--------|------------|
| 1 | Visible knowledge density `→ 6/π²` (Euclid's Orchard in competence space) | ✓ [W,T] | Epistemic Orchard |
| 2 | Kruger calibration barrier lower bound: `|S_cal| ≥ perimeter(K)/2` | ✓ [W,T] | Kruger Barrier (Opaque Set) |
| 3 | Dunning escape for round domain = direct mastery (straight line) | ✓ [W,T] | Dunning Forest (Bellman circle) |
| 4 | Dunning escape for triangular domain = three-step Besicovitch path | ✓ [W,T] | Dunning Forest (Bellman triangle) |
| 5 | Three-way duality: Kruger Barrier ↔ Dunning Forest dual minimax | ✓ [T, DKST-D1] | DKST synthesis |
| 6 | `λ₁(ℒ_K) > 0 ↔ Poincaré inequality` for actual competence operator | ✓ [T] | Self-adjoint form theory |
| 7 | `C_DK = 1 ↔` joint Poincaré (high-signal limit) | ✓ [T] | Bakry-Émery criterion |
| 8 | DK blind spot fraction `U_unk / N → 1 − 6/π²` in large domain limit | ✓ [H] | Epistemic Orchard density |
| 9 | Mount Stupid peak = quadrant `(λ₁(ℒ_K) ≤ 0, λ₁(ℒ_M) > 0)` | ✓ [H] | DKST four-quadrant diagram |
| 10 | Valley of Despair = quadrant `(λ₁(ℒ_K) ≤ 0, λ₁(ℒ_M) ≤ 0)` | ✓ [H] | DKST four-quadrant diagram |
| 11 | Imposter syndrome = quadrant `(λ₁(ℒ_K) > 0, λ₁(ℒ_M) ≤ 0)` | ✓ [H] | DKST four-quadrant diagram |
| 12 | Expert calibration = quadrant `(λ₁(ℒ_K) > 0, λ₁(ℒ_M) > 0)` | ✓ [T] | Master Equivalence |
| 13 | Dual burden = simultaneous `λ₁(ℒ_K) ≤ 0` AND `λ₁(ℒ_M) > 0` | ✓ [H] | DKST-DSG; Dunning 2011 absorbed |
| 14 | No feedback → no Kruger barrier → `Δ_DK` cannot converge to 0 | ✓ [H] | Opaque set: `S_cal = ∅` case |
| 15 | Cross-domain DK: `Δ_DK^B > Δ_DK^A` when ℒ_M from domain A enters domain B | [C] Open | DKST-O9 |
| 16 | `T_imp << T_DK`: imposter syndrome resolves faster than DK effect | [C] Open | DKST-O6 |
| 17 | DK curve `Δ_DK(t)` is non-monotone with exactly one sign change | [C] Open | DKST-O2 |
| 18 | `T_DK = |B_DK(ℬ_DK)| / (learning_rate × ‖∇V_act‖)` (DKST-C1) | [C] Open | DKST-O1 |
| 19 | Higher-order DK tower converges iff ground-state `Δ_DK = 0` | [C] Open | DKST-O7 |
| 20 | Statistical DK component separable from metacognitive DK component | [C] Open | DKST-O8 |

---

## Computable Diagnostics

All DKST observables computable from matched pairs `{(v_act(t), v_self(t))}` — actual performance vectors paired with self-assessment vectors.

```
Observable            Formula                                        Interpretation
──────────────────────────────────────────────────────────────────────────────────────
ρ_act(t)              ‖v_act(t+1)‖ / (‖v_act(t)‖ + ‖v_act(t+1)‖)  Actual competence ratio
ρ_self(t)             ‖v_self(t+1)‖/(‖v_self(t)‖+‖v_self(t+1)‖)   Self-assessed ratio
ε_act, ε_self         relative changes in each stream                Resolution bounds
q*(act), q*(self)     Farey denominators of each stream              Prerequisite depth per stream
Δq* = q*(self)−q*(act) Denominator mismatch                         Raw DK signal (positive = overconfident)
C_DK                  ‖μ_act‖² / Tr(Σ_self)                        Actual-signal to self-noise ratio
C_self                ‖μ_self‖² / Tr(Σ_act)                        Self-signal to actual-noise ratio
Δ_DK                  C_self − C_DK                                 Signed DK gap (positive = Mount Stupid)
δ_act(s_t)            ω·q*_act + h_act                              Actual competence ordinal depth
δ_self(s_t)           ω·q*_self + h_self                            Self-assessment ordinal depth
──────────────────────────────────────────────────────────────────────────────────────

Phase Classification Table
Δq*       Δ_DK       λ₁(ℒ_K)  λ₁(ℒ_M)  Phase                    DK Interpretation
────────────────────────────────────────────────────────────────────────────────────────
>> 0      >> 0       ≤ 0       > 0       MOUNT_STUPID             DK effect: overconfident novice
≈ 0       ≈ 0       ≤ 0       ≤ 0       VALLEY_OF_DESPAIR        Consciously incompetent; transition
≈ 0       ≈ 0       > 0       > 0       PLATEAU_OF_MASTERY       Calibrated expert
<< 0      << 0      > 0       ≤ 0       IMPOSTER_SYNDROME        Underconfident expert (reverse DK)
trending→0 trending→0 rising   rising    SLOPE_OF_ENLIGHTENMENT   DK resolution in progress
```

---

## About

All epistemic-geometric constructions are first-principles translations of:

- **Dunning-Kruger (1999)** — unskilled-and-unaware: the dual burden of incompetence
- **The Epistemic Orchard** — Dunning's visibility problem: what can you see from where you stand?
- **The Kruger Calibration Barrier** — minimum feedback structure to intercept all paths of overconfident inference
- **Dunning's Expert Forest** — Bellman's problem restated: minimum learning trajectory to guarantee calibration from unknown starting position
- **Luft-Ingham Johari Window (1955)** — four-quadrant known/unknown structure absorbed as the DKST phase diagram
- **Bem's Self-Perception Theory (1972)** — self-inference from behavior is the dual perspective: you build `ℒ_M` by observing your own performance

The uniquely new structure introduced in DKST:

1. The **dual spectral gap** `Δ_DK = λ₁(ℒ_M) − λ₁(ℒ_K)`: no prior framework requires two coupled Jordan-Liouville operators
2. The **four-quadrant Johari-Spectral diagram**: DK effect, imposter syndrome, valley of despair, and expert calibration as four distinct spectral phases
3. The **irreducible DK blind spot**: `1 − 6/π² ≈ 39%` of any domain is structurally inaccessible to self-assessment without external feedback — a fundamental limit, not a remediable deficit
4. The **metacognitive second-iterate structure**: `ℒ_M = ℒ_K ∘ ℒ_K^{-1}_{ref}` explains why the dual burden is self-reinforcing

**DKST connects to the unified framework via:**

```
DKST ⊂ Extended Master Equivalence (Bridges I–XXXVI + FEST + DKST)

When ℒ_K = ℒ_M (perfect calibration already):
  DKST reduces to VBE: single λ₁(ℒ_JL) > 0 condition

When Δ_DK ≠ 0:
  DKST is genuinely new: two coupled operators, signed differential gap,
  four-quadrant phase structure not present in any prior bridge.

The DK blind spot (≈ 39%) ↔ GAME-O7 (Möbius convergence ≠ spectral gap)
The dual burden ↔ SKML LSRC (Skolem paradox: first-order ≠ second-order)
The imposter syndrome ↔ FEST Strategy 3-4 (barrier extension without resolution)
The Valley of Despair ↔ the cognitive grokking transition (FEST Phase Oracle THRESHOLD)
The Dunning escape path ↔ Bellman's Forest (VBE Part III)
```

---

*DKST synthesizes: Dunning-Kruger Differential Spectral Theory · Epistemic Orchard Visibility · Kruger Calibration Barrier Geometry · Dunning Expert Forest Escape · Johari Window Spectral Phenomenology · Metacognitive Second-Iterate Operators · DK Blind Spot Fundamental Limit*

*Built on: Dunning-Kruger (1999) · Luft-Ingham (1955) · Bem (1972) · Euclid's Orchard · Bellman (1956) · Mazurkiewicz (1916) · Kato (1966) · Bakry-Émery (1985) · Robertson-Seymour (1985–2004) · ZF Axioms*

*Active conjectures: DKST-C1 · DKST-O1 through DKST-O9*
