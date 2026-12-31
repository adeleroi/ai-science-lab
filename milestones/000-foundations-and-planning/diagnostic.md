# Deliverable 1 — Consolidated Mathematical Diagnostic

**Validated:** December 31, 2026.

## Context and interpretation

The learner graduated in actuarial science in 2020; some subjects were studied eight or nine years before the assessment and not practiced regularly afterward. No dedicated linear algebra course was taken; numerical analysis provided limited exposure.

Five categories distinguish retained understanding, dormant knowledge, demonstrated misconception, foundational gap and unassessed material. These are not mutually exclusive: computational proficiency can coexist with misconceptions. Failure to recall is not proof of inability, and correct computation is not proof of mastery. Dormant knowledge is a plausible explanation, not an assumption that mastery will return quickly.

## Linear algebra

| Category | Findings |
|---|---|
| Retained | Basic vector arithmetic, dot products and norms; elementary matrix multiplication and noncommutativity; linear combinations; concrete span and dependence; simple linear transformations and rank. |
| Misconceptions/imprecision identified | Vector versus point; geometric vector addition and negative scalar orientation; orthogonality and dot products; normalization; zero vector; ambient space versus image. |
| Foundations to develop | Vector-space axioms, precise span and basis, dimension, independence, domain and codomain, linear maps, kernel and image. |
| Unassessed | Rank-nullity theorem, change of basis, inner product spaces, eigenvalues/eigenvectors, decompositions/SVD, tensor algebra, numerical conditioning, formal proof-writing. |

Evidence: the projection matrix $M=\begin{pmatrix}1&0\\0&0\end{pmatrix}$ preserves the first coordinate, eliminates the second, can send distinct inputs to the same output, is not surjective onto the original plane and has rank one. The learner recognized these facts. The image is $\{(x,0):x\in\mathbb R\}$, a subspace of $\mathbb R^2$ isomorphic to $\mathbb R$, not literally the same set.

**Implication:** build linear algebra systematically as a mathematical discipline. Treat matrices as representations of linear transformations, not simply arrays to manipulate.

## Calculus

| Category | Findings |
|---|---|
| Retained | Polynomial differentiation, partial derivatives, simple chain rule, removable-discontinuity limits, basic integration, local approximation and elementary gradient-descent calculations. |
| Dormant/partial | Formal limits and continuity, derivative interpretation, foundations of integration, relationship between differentiation and integration. |
| Misconceptions/imprecision identified | Instantaneous versus average change; zero derivative does not imply optimum; conditions for continuity; integration constant; approximation versus equality; learning-rate effects. |
| Unassessed or not established | Rigorous limits, fundamental theorem of calculus, sequences/series, Taylor expansions beyond basic approximation, directional derivatives, Jacobians, Hessians, multivariable chain rule, constrained optimization, real analysis and convergence proofs. |

Evidence: for $f(x,y)=x^2+3xy+y^2$, the learner correctly obtained partial derivatives $2x+3y$ and $3x+2y$. For $(x^2-1)/(x-1)$, they found the limit 2 at 1 while correctly identifying that the function is undefined there. A stationary point may be a minimum ($x^2$), maximum ($-x^2$) or stationary inflection ($x^3$).

**Implication:** rebuild calculus and progressively introduce analysis; retained computation is not a reason to skip foundations.

## Probability theory

| Category | Findings |
|---|---|
| Retained | Elementary sample spaces, events, probabilities, discrete distributions, partial familiarity with continuous distributions, expectation and variance, structure of total probability, sequence probabilities and dependence. |
| Dormant/partial | Axioms, conditional probability, independence, CDFs, expectation and variance properties, relationships between random variables and distributions. |
| Misconceptions/imprecision identified | Conditional probability application and effect of conditioning; formal independence; omission of conditional notation; CDF over the entire real line; affine variance transformation; numerical error in total probability. |
| Foundations to develop | Probability spaces; random variables as functions; joint, marginal and conditional distributions. |
| Unassessed or insufficient evidence | Covariance/correlation, laws of large numbers, CLT, modes of convergence, conditional expectation, stochastic processes and measure-theoretic probability. |

Evidence: in a two-token example, the learner obtained sequence probabilities 0.48 and 0.36, but omitted conditional notation. The total-probability expression $0.2(0.6)+0.9(0.4)=0.48$ was set up correctly, but the learner reported 0.66.

Distinguish the general multiplication rule $P(A\cap B)=P(A)P(B\mid A)$ (where defined) from the independent case $P(A\cap B)=P(A)P(B)$. This leads directly to autoregressive sequence probabilities.

**Implication:** reconstruct formal probability concurrently with language-model examples. Measure theory is a future foundation, not an initial prerequisite.

## Mathematical statistics

The assessment was deliberately curtailed because recall was limited; it is the least comprehensive of the four. English terminology may have contributed to difficulty.

| Category | Findings |
|---|---|
| Retained | Population, sample, examples of statistics, sampling variability, intuition about sample-size effects, intuitive estimate of coin-head probability after eight heads in ten trials. |
| Dormant/not established | Parameter versus adjustable variable; statistic definition; estimator versus estimate; sampling distribution; bias and consistency; likelihood; partial intuition for estimator variance. |
| Unassessed | Confidence intervals, testing, Bayesian inference, sufficient statistics, decision theory, asymptotic and advanced estimation theory. |

Key structure: population model with unknown parameter $\theta$ → random sample $(X_1,\ldots,X_n)$ → estimator $T(X_1,\ldots,X_n)$ → observed estimate and sampling distribution. These are distinct objects. Selecting 0.8 in the coin example is evidence of intuition, not formal maximum-likelihood mastery.

Use bilingual terminology as needed: estimator (*estimateur*), estimate (*estimation*), sampling distribution (*distribution d'échantillonnage*), unbiased estimator (*estimateur sans biais*), consistent estimator (*estimateur convergent*), likelihood (*vraisemblance*), expectation (*espérance mathématique*).

**Implication:** rebuild statistics from probability and formal inference.

## Consolidated profile

| Discipline | Computational knowledge | Conceptual understanding | Formal foundations |
|---|---|---|---|
| Linear algebra | Retained elementary skills | Developing | Build |
| Calculus | Strongest retained computation | Partial | Rebuild |
| Probability | Partial | Partial | Rebuild |
| Statistics | Limited recall | Partial | Rebuild |

Strengths include computational fluency, applied intuition, transfer to unfamiliar AI contexts and metacognitive awareness. Priority areas: definitions, assumptions, geometric and probabilistic intuition, rigorous reasoning and proofs, structural relationships, generalization and independent investigation.

The diagnostic's central finding is an imbalance between computational proficiency and structural understanding. The learner explicitly wants to ask what an object is, under what assumptions it exists, what properties it has, why they hold, how it relates to other objects and when results cease to hold.

## Curriculum implications

1. Make logic, sets, functions, relations, quantifiers and proofs explicit from the beginning.
2. Establish linear algebra as an early foundational discipline.
3. Reconstruct calculus, not merely refresh procedures.
4. Connect probability, statistics, statistical learning and generative models.
5. Integrate AI and experiments from the start (embeddings, layers, loss, backpropagation, conditional probabilities, estimation, numerical precision).
6. Progressively introduce advanced analysis, measure theory and related specializations.

## Limitations

The assessment consolidation is based on recovered conversation portions and summaries, not a complete verbatim transcript. Some answers followed explanations. Proof-writing, independent textbook study, open-ended investigation, numerical algorithm implementation and retention of new learning were not established. Optimization and numerical analysis were not formally assessed as independent disciplines. No percentages, fixed mathematical rank or predictions of learning speed are justified.

The learner validated this qualitative diagnosis and explicitly requested that no previous curriculum be assumed mastered. All foundations will be relearned from first principles while keeping AI integral to the lab.
