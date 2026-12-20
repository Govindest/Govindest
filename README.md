# Govind Ramanan

**AI research · Mathematics · Autonomous systems · Formal verification**

I'm an undergraduate at the University of Pennsylvania (Wharton), building financial infrastructure for autonomous AI agents. My long-term interest is making financial authority programmable and independently verifiable across autonomous systems and institutions.

I also direct **MathLab**, an AI-assisted research program investigating mathematical and scientific discovery, formal verification and reliable long-horizon reasoning.

[**MathLab research catalogue**](https://mathlab-research.vercel.app/) · [Scientific discovery index](SCIENTIFIC_DISCOVERY.md)

## Selected AI engineering projects

- [MEGASWARM](https://github.com/Govindest/megaswarm). Open-source orchestration for Claude Code and Codex, with isolated parallel workers, executable acceptance checks and independent review. Published benchmarks include negative results and limitations.
- [MathLab research catalogue](https://github.com/Govindest/mathlab-research). Public research infrastructure for versioned mathematical results, formal verification records and reproducible evidence.

## Research highlight

### Spending limits under uncertain settlement

How much spending authority should a software agent have while earlier payments are still unsettled?

Our AI-assisted research develops a mathematical accounting model for overlapping spending limits and uncertain settlement. Lean verifies that valid atomic accounting steps preserve every modeled fixed limit and that finalized amounts remain fixed, assuming sound settlement evidence and coverage of every still-possible debit. The least safe reserve for each policy row is the maximum possible pending debit, an application of established robust optimization.

In one synthetic comparison with binding budgets and reserves for one modeled settlement-assumption failure:

| Metric | Independent reservations | Correlation-aware reservations |
| --- | ---: | ---: |
| Mean initial organization-wide reserves | $508,937.50 | $312,250 |
| Offers admitted (out of 384) | 106 | 184 |

The mean initial reserve reduction was **38.65%**. Both policies admitted every offer with ample budgets. When every modeled settlement guarantee could fail, the reserve and admission advantages disappeared. Across a wider sensitivity study, correlation-aware reservations admitted fewer offers in 46 of 2,400 episode–setting pairs.

These are model-level guarantees and synthetic results, not production safety guarantees or realized savings. Priority for the exact combination of techniques remains unestablished. The work is unrefereed.

## Selected mathematical discoveries

| Research | Main result | Evidence |
| --- | --- | --- |
| [Sharp rainbow matching](https://github.com/Govindest/sharp-rainbow-matching) | Exact minimum offset for three families in three parts: 6, 8, 12 at n = 3, 4, 5; 3n − 2 for n ≥ 6. | Lean; [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-04-000021&version=1). |
| [Rainbow matching: half range](https://github.com/Govindest/rainbow-matching-half-range/releases/tag/v0.1.0) | Sharp leading coefficient for fixed 2 ≤ s ≤ 2k; unrestricted range remains open. | Written proof and exact arithmetic checks. |
| [Ouyang restricted sumsets](https://github.com/Govindest/ouyang-restricted-sumsets/releases/tag/v0.1.0) | Sharp one-sided bound under a + 2b ≤ p + 5 for sufficiently large primes; general all-prime case remains open. | Written proof, partial Lean. |
| [Gowers–Long](https://github.com/Govindest/gowers-long-fixed-width) | Exact fixed-width formulas F(3,n,n) = ⌊8n/5⌋ and F(4,n,n) = 2n − (n mod 2); F(4,b,c)² ≤ 4bc. | Lean; [width three](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000075&version=1), [width four](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000075&version=1). |
| [Coclass-two groups](https://github.com/Govindest/coclass-two-counterexample) | Infinite counterexample family for every odd prime to Ruscitti's proposed second-center inclusion. | All-odd-prime Lean development; [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000069&version=1). |
| [Erdős Problem 340](https://github.com/Govindest/erdos-340-cubic-bound) | limsup 6aₙ/n³ < 1 − 164/10⁶ for the Mian–Chowla sequence; original exponent question remains open. | Lean; [Palomar v2](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000072&version=2). |
| [Greedy additive sequences](https://github.com/Govindest/greedy-bh-coefficient) | Improved leading coefficient for every fixed h ≥ 3; h = 3 gives 21/512. | Lean; [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000076&version=1). |
| [Six-pole partial fractions](https://github.com/Govindest/partial-fraction-six-pole) | Nonunique conjugate-paired pole configurations with matching real parts and proportional normalized coefficients. | Lean and exact contraction certificate; [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000101&version=1). |
| [Bala supercongruence](https://github.com/Govindest/bala-supercongruence) | Full-domain formalization of a generalized binomial supercongruence, including signed upper indices. | Lean; [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-29-000122&version=1). |

## Selected scientific discoveries

| Research | Main result | Evidence |
| --- | --- | --- |
| [Spectral-gap certification](https://github.com/Govindest/lti-spectral-gap) | For every q ≥ 3, a clock chain has periodic gap 1 and exact local SDP optimum 1/q at every admissible level, refuting unrestricted exact convergence. A complementary written theorem proves finite convergence in the commuting unique-ground-state regime. | Lean checks the diagonal model, Hermitian SDP bridge and limit statement; positive theorem is written. |
| [Quantum Hamming measurements](https://github.com/Govindest/quantum-hamming-measurements) | Exactly 2r + 1 fixed stabilizer measurement bits are necessary and sufficient for every rank r ≥ 3 in the specified site-support fault model. | Lean all-rank abstract theorem and decoder bridge; physical circuit embedding is written and conditional. |
| [Asymmetric CSS codes](https://github.com/Govindest/asymmetric-css-dense-optima) | Exact maximum dimension for every binary CSS length n ≥ 16 with logical distances dX ≥ 3, dZ ≥ 4, including degenerate codes. | Written proof and six exact finite certificates; full Lean theorem not asserted. |
| [Binary non-overlapping codes](https://github.com/Govindest/nonoverlap-30/releases/tag/v1.3.0) | Exact unrestricted maxima at lengths 30–34 and exact counts of attaining codes; length 34 maximum 104,308,960. | Exact exhaustive computation and coverage audits; [archive for 30–33](https://doi.org/10.5281/zenodo.24841553). |
| [Bell-setting saturation](https://github.com/Govindest/quantum-bob-setting-saturation/releases/tag/v0.1.0) | Quantum behaviors requiring the full finite number of Bob settings, with locality restored after any one deletion. | Written theorem, rational certificates and supporting Lean lemmas. |
| [Point-scattering invariance](https://github.com/Govindest/point-scattering-invariance) | For every r ≥ 0, 2ʳ noncongruent arrays of 3ʳ⁺¹ identical sites have the same complex transmission and reflection intensities at every positive wavenumber. | Written induction, Lean transfer-matrix algebra and exact search. |
| [LDOI state discrimination](https://github.com/Govindest/ldoi-local-discrimination/releases/tag/v0.1.0) | Sharp LOCC discrimination bounds for structured quantum ensembles and weighted-filter examples. | Written theorems, exact checks and supporting Lean lemmas. |
| [Weighted phylogeny](https://github.com/Govindest/weighted-phylogeny-extrema/releases/tag/v0.1.0) | Extremal counts for positively weighted rooted binary trees, including caterpillar maximality. | Written proof, exact checks and supporting Lean lemmas. |
| [Reduced-shear identifiability](https://github.com/Govindest/reduced-shear-identifiability/releases/tag/v0.1.1) | Many-bin nonidentifiability constructions and sharp inverse stability in a shared efficiency-shift model. | Written proofs and synthetic exact checks. |
| [Structured sensing](https://github.com/Govindest/structured-sensing-optimality/releases/tag/v0.1.0) | All-period optimality of a repeating schedule in a specified noise regime and exact period-six transition. | Written proofs, exact arithmetic and supporting Lean lemmas. |
| [Mathematical kinetics](https://github.com/Govindest/formal-kinetics-connectivity/releases/tag/v0.1.1) | Parameter-region connectivity results for signed monomial models and a sharp three-variable two-component example. | Written proofs and supporting Lean replay. |

## Verification and research integrity

The linked repositories distinguish complete kernel-checked statements, supporting formal lemmas, written proofs and computational exhaustion. Palomar registrations record formal verification within their stated scope. The work is AI-assisted and generally unrefereed; priority remains provisional. I select research directions and coordinate investigation and verification. AI agents contribute substantively to discovery, proof development, formalization, computation and review, as documented in each package.

## MathLab · Experimental AI research

MathLab integrates persistent scheduling, heterogeneous model orchestration, Lean 4, computational search and controlled inference budgets. The central research question is whether better architectures improve mathematical discovery under comparable computational budgets.

An exploratory 30-problem experiment produced 7/30 one-shot solves, 27/30 iterative-refinement solves and 29/30 tool-using-agent solves. Inference budgets were unmatched and contamination was possible. A separate initial compute-matched six-task pilot tied 0/6 versus 0/6. These experiments do not establish architecture superiority.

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
