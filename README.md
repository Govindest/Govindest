# Govind Ramanan

**AI research · Mathematics · Formal verification**

Undergraduate at the University of Pennsylvania (Wharton), exploring how frontier language models can be organized into persistent, reliable systems for mathematical and scientific discovery.

## Research focus

I develop **MathLab**, an experimental research harness for autonomous mathematical reasoning. Its research agenda centers on inference-time orchestration, adaptive proof search, reusable verified lemmas, computational experimentation, and rigorous evaluation of long-horizon reasoning.

The central question: **Can better research architectures unlock mathematical capabilities beyond those of individual models under comparable computational budgets?**

## Research highlight: Spending limits under uncertain settlement

How much spending authority should a software agent have while earlier payments are still unsettled?

Our AI-assisted research develops a mathematical accounting model for overlapping spending limits and uncertain settlement. Lean verifies that valid atomic accounting steps preserve every modeled fixed limit and that finalized amounts remain fixed, assuming sound settlement evidence and coverage of every still-possible debit. The least safe reserve for each policy row is the maximum possible pending debit, an application of established robust optimization.

In one synthetic comparison with binding budgets and reserves for one modeled settlement-assumption failure:

| Metric | Independent reservations | Correlation-aware reservations |
| --- | ---: | ---: |
| Mean initial organization-wide reserves | $508,937.50 | $312,250 |
| Offers admitted (out of 384) | 106 | 184 |

The mean initial reserve reduction was **38.65%**. Both policies admitted every offer with ample budgets. When every modeled settlement guarantee could fail, the reserve and admission advantages disappeared. Across a wider sensitivity study, correlation-aware reservations admitted fewer offers in 46 of 2,400 episode–setting pairs.

These are model-level guarantees and synthetic results, not production safety guarantees or realized savings. Priority for the exact combination of techniques remains unestablished. The work is unrefereed.

## MathLab Mathematical Discovery

| Project | Current result | Evidence |
| :--- | :--- | :--- |
| **One-sided restricted sumsets** | Sharp threshold for sufficiently large primes in Ouyang’s conjecture. The general all-prime case remains open. | [MathLab research note v0.1.0](https://github.com/Govindest/ouyang-restricted-sumsets/releases/tag/v0.1.0) · Written proof with independent AI-assisted audits and partial Lean verification |
| **Asymmetric rainbow matching** | Sharp thresholds for three families on three equal parts. The sharp leading coefficient is proved for the half range 2 ≤ s ≤ 2k in an independently audited written manuscript; unrestricted parameters remain open. | [(3,3) manuscript and Lean](https://github.com/Govindest/sharp-rainbow-matching/releases/tag/v1.0.0) · [Half-range proof and arithmetic replay](https://github.com/Govindest/rainbow-matching-half-range/releases/tag/v0.1.0) · [Palomar registration](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-04-000021&version=1) |
| **Erdős Problem 340 (5 ppm coefficient bound)** | For the positive, one-based Mian–Chowla sequence, limsup (6aₙ/n³) < 1 − 1/200000. The original growth exponent remains open. | [Research package](https://github.com/Govindest/erdos-340-cubic-bound) · [Palomar registration](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000072&version=1) |
| **Gowers–Long (width four)** | For all natural n, F(4,n,n) = 2n − (n mod 2). For all natural m,n, F(4,m,n) ≤ m+n. Here F is the maximum length of a 2-increasing sequence in the indicated box. | [Research package](https://github.com/Govindest/gowers-long-fixed-width) · [Palomar registration](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000075&version=1) |

The linked packages distinguish written proofs, kernel verification and computational exhaustion. They document substantive AI contributions and the limits of the priority assessments. These are unrefereed research artifacts.

## MathLab Scientific Discovery

| Field | Research package |
| --- | --- |
| Quantum foundations | [Bell-setting saturation](https://github.com/Govindest/quantum-bob-setting-saturation/releases/tag/v0.1.0) |
| Quantum information | [LDOI state discrimination](https://github.com/Govindest/ldoi-local-discrimination/releases/tag/v0.1.0) |
| Computational biology | [Weighted phylogeny extremal theory](https://github.com/Govindest/weighted-phylogeny-extrema/releases/tag/v0.1.0) |
| Astrophysics | [Reduced-shear identifiability](https://github.com/Govindest/reduced-shear-identifiability/releases/tag/v0.1.0) |
| Information theory | [Binary non-overlapping codes](https://doi.org/10.5281/zenodo.24841553) |

The [Scientific Discovery catalogue](SCIENTIFIC_DISCOVERY.md) gives the original questions, exact contributions, verification scope and open problems.

## Selected research

| Project | Contribution | Research artifacts |
| :--- | :--- | :--- |
| **Gowers–Long conjecture** | At first-coordinate width three, the maximum length of a 2-increasing sequence in `[3] × [n] × [n]` is `⌊8n/5⌋` for every natural `n`. In a 2-increasing sequence, each later tuple exceeds each earlier tuple in at least two coordinates. The project also gives width-four formulas and partial width-five bounds. | [Manuscript](https://github.com/Govindest/gowers-long-fixed-width/releases/download/v0.1.0/fixed_width.pdf) · [Lean proofs](https://github.com/Govindest/gowers-long-fixed-width) · [Palomar registration](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000075&version=1) |
| **Bala supercongruence** | Full-domain formalization of a generalized binomial supercongruence, including signed upper indices. | [Lean proof](https://github.com/Govindest/bala-supercongruence) · [Palomar registration](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-29-000122&version=1) |
| **Erdős Problem 340** | Strict improvement to a cubic upper coefficient for the Mian–Chowla sequence. The original exponent conjecture remains open. | [Manuscript and proof](https://github.com/Govindest/erdos-340-cubic-bound) |
| **Greedy additive sequences** | For each fixed integer `h ≥ 3`, the greedy `B_h` sequence starting at zero satisfies `a_h(n) ≤ (C_h − D_h)n^(2h−1) + K_h n^(2h−2)` for some `K_h ≥ 0` and every sufficiently large `n`, where `C_h = 1/((h−2)!(h+1)!)` and `D_h = (h−1)/(4^h 2^(h−1) h! (h−1)!)`. | [Manuscript and proof](https://github.com/Govindest/greedy-bh-coefficient) · [Palomar registration](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000076&version=1) |

These research artifacts are AI-assisted and unrefereed. The repositories document mathematical antecedents, verification scope, reproducibility and provisional novelty assessments.

## MathLab · Experimental AI research

The research infrastructure integrates persistent scheduling, heterogeneous model orchestration, Lean 4 verification, computational search, strategy evolution and controlled inference budgets.

**Preliminary validation** · 30 mathematical problems, Claude Sonnet configurations

| Reasoning strategy | Verified solves |
| :--- | ---: |
| One-shot generation | 7 / 30 (23%) |
| Iterative refinement | 27 / 30 (90%) |
| Tool-using agent | 29 / 30 (97%) |

These are exploratory results, with unmatched inference budgets and potential benchmark contamination. Ongoing work investigates compute-controlled comparisons, generalization, robustness, and failure modes. The harness is currently a private developer preview; access can be requested for research review.

## Selected accepted contributions

Four merged contributions to the LeftToSolve mathematical proof community:

- [Arithmetic iteration conjecture (A349825)](https://github.com/lefttosolve2/open-math-agents/pull/54602): 1,952-character Lean proof, replacing an 8,249-character accepted proof.
- [Binomial supercongruence (A357508)](https://github.com/lefttosolve2/open-math-agents/pull/55834): accepted formal proof of the registered specialization.
- [Mersenne prime congruence (A135659)](https://github.com/lefttosolve2/open-math-agents/pull/48709): historical proof-length optimization, from 757 to 251 characters across [two accepted contributions](https://github.com/lefttosolve2/open-math-agents/pull/12924). Subsequently surpassed.

## Background

Previously conducted computational astrophysics research at Penn, investigating machine learning for galaxy morphology and weak gravitational lensing. Interested in the intersection of mathematical reasoning, artificial intelligence, computational science and entrepreneurship.

**Research interests:** autonomous reasoning · additive and extremal combinatorics · machine-checked mathematics · AI evaluation and reliability

---

Open to research collaboration, independent verification and feedback on the mathematical work.
