# Deliverable 4 — Textbook and Educational Resource Roadmap

**Validated:** December 31, 2026.

## Resource strategy

Use one primary reference per discipline where practical, complementary material for intuition or applications, and advanced references when prerequisites are established. Read selected sections, not entire books indiscriminately. Textbooks will progressively become the main learning medium; the mentor assists, critiques and evaluates.

The core library is available digitally at no additional purchase requirement. The learner already owns the French edition of Goodfellow, Bengio and Courville's *Deep Learning*.

## First-six-month references

### Mathematical reasoning

**Richard Hammack — Book of Proof, 3rd edition** ([author's site and PDF](https://richardhammack.github.io/BookOfProof/)). Primary reference in 001.

| Chapters | Assignment |
|---|---|
| 1–2 | Sets and logic — essential |
| 3 | Counting — revisit in probability |
| 4–6 | Direct proof, contraposition, contradiction — essential |
| 7 | Non-conditional statements — selected |
| 8–9 | Proofs involving sets, disproof — essential |
| 10 | Induction — introductory |
| 11–12 | Relations (selected), functions (essential) |
| 13 | Cardinality — later |
| 14 | Calculus proofs — revisit in calculus |

Use selected sections and exercises. The purpose is mathematical reasoning, not specialization in formal logic.

### Linear algebra and machine-learning mathematics

**Marc Peter Deisenroth, A. Aldo Faisal and Cheng Soon Ong — Mathematics for Machine Learning (2020)** ([official open textbook](https://mml-book.github.io/)). Concrete/geometric initial reference and bridge to AI, not the sole mathematical reference.

| Chapter | When |
|---|---|
| 2–3: Linear algebra, analytic geometry | 002 |
| 4: Matrix decompositions | Later |
| 5: Vector calculus | 003 |
| 6: Probability and distributions | 004 |
| 7: Continuous optimization | 003–005 |
| 8: Connecting models with data | 004–005 |
| 9: Linear regression | 005 |
| 10: PCA | Later |

**Sheldon Axler — Linear Algebra Done Right, 4th edition (2024)** ([official open-access book](https://linear.axler.net/)). Structural reference; primarily designed as a second course, so combine selected material with concrete examples.

- Chapters 1–3: vector spaces, finite-dimensional spaces, linear maps (selected) in 002.
- Chapter 6: selected inner-product sections in 002.
- Chapter 4: polynomials, Chapter 5: eigenvalues/eigenvectors, Chapters 7–8: operators, Chapter 9: multilinear algebra/determinants — later.

### Calculus

**Gilbert Strang — Calculus, 3rd edition** ([MIT OCW full book](https://ocw.mit.edu/courses/res-18-001-calculus-fall-2023/resources/mitres_18_001_f17_full_book_pdf/)). Primary in 003.

Select material on derivatives, limits, continuity, approximation, exponential/logarithmic functions, integration, partial derivatives and optimization. Supplement with Chapter 5 of *Mathematics for Machine Learning* for vector-valued functions, Jacobians and composed functions. Real analysis is a subsequent dedicated study.

### Probability

**Joseph K. Blitzstein and Jessica Hwang — Introduction to Probability, 2nd edition** ([official book](https://probabilitybook.net/), [Harvard Stat 110](https://stat110.hsites.harvard.edu/)). Primary in 004. Focus on reasoning and arguments rather than formula recognition.

| Chapters | Assignment |
|---|---|
| 1–5 | Probability/counting, conditioning, random variables/distributions, expectation, continuous random variables — essential |
| 6 | Moments — selected |
| 7 | Joint distributions — essential |
| 8–11 | Transformations, conditional expectation, inequalities/limit theorems and Markov chains — later |

The course lectures and exercises provide supporting material. Elementary calculus and matrix familiarity motivate its placement.

### Mathematical statistics

**Marco Taboga — StatLect** ([Fundamentals of Statistics](https://www.statlect.com/fundamentals-of-statistics)). Initial primary online reference in 004. Select statistical models, random samples, estimators, sampling distributions, bias, consistency, likelihood and MLE.

**George Casella and Roger L. Berger — Statistical Inference, 2nd edition.** Later reference after probability/calculus/proof foundations. Chapters 5–10: random samples, data reduction, point estimation, testing, interval estimation and asymptotic evaluations.

## AI science references

### Central classical textbook

**Ian Goodfellow, Yoshua Bengio and Aaron Courville — Deep Learning (2016)** ([free English edition](https://www.deeplearningbook.org/)). Use the learner's existing French edition, *L'apprentissage profond*, throughout.

| Chapter | Subject | When |
|---|---|---|
| 1 | Introduction | 001 |
| 2 | Linear algebra | 002 |
| 3 | Probability and information theory | 004 |
| 4 | Numerical computation | 003–005, selected |
| 5 | Machine learning basics | 004–005 |
| 6 | Deep feedforward networks | 005 |
| 7 | Regularization | 005 and later |
| 8 | Optimization for training deep models | 005 and later |
| 9–12 | Architectures, methodology, applications | Later |
| 13–20 | Advanced deep learning research | Long-term |

Published before the Transformer; supplement with contemporary material. French pagination was not independently verified.

### Modern architectures

**Simon J. D. Prince — Understanding Deep Learning (2023)** ([official textbook, lectures, notebooks](https://udlbook.github.io/udlbook/)). Contemporary complement to Goodfellow.

| Chapter | When |
|---|---|
| 2: Supervised learning | 001–005 |
| 3–4: Neural networks | 005 |
| 5: Loss functions; 6: Model fitting | 003–005 |
| 7: Gradients and initialization; 8: Measuring performance | 005 |
| 9: Regularization | 005 and later |
| 11: Residual networks | 005–006 |
| 12: Transformers | 005–006 |
| 15–18: Generative architectures | Later |

Select the appropriate text per concept; do not systematically read the same material twice.

### Language models and research

**Stanford CS336 — Language Modeling from Scratch** ([course site](https://stanford-cs336.github.io/)). Select lectures and portions of Assignment 1 for 006; do not attempt the entire implementation-heavy course within the first six months. Model architecture/tokenization, optimizers/training and evaluation overlap Science; profiling, distributed training and benchmarking align Infrastructure; attention optimization and scaling laws involve both.

**Vaswani et al. — Attention Is All You Need (2017)** ([arXiv:1706.03762](https://arxiv.org/abs/1706.03762)). First major paper, in 006. Investigate mathematical formulation, motivations, architecture, complexity, methodology and limitations. Distinguish the original encoder-decoder architecture from the decoder-only capstone.

## Advanced mathematical library (later, not initial assignments)

| Discipline | Reference | Foundation |
|---|---|---|
| Real analysis | Stephen Abbott, *Understanding Analysis*, 2nd ed. | Calculus and proofs |
| Convex optimization | Stephen Boyd & Lieven Vandenberghe, [Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/) | Linear algebra, multivariable calculus, introductory optimization |
| Numerical linear algebra | Trefethen & Bau, *Numerical Linear Algebra* | Linear algebra, calculus |
| Information theory | Cover & Thomas, *Elements of Information Theory* | Probability, reasoning |
| Measure theory | Axler, *Measure, Integration & Real Analysis* | Real analysis |
| Functional analysis | Kreyszig, *Introductory Functional Analysis with Applications* | Analysis, linear algebra |
| Advanced probability | Durrett, *Probability: Theory and Examples* | Measure theory, probability |
| Statistical learning | Shalev-Shwartz & Ben-David, *Understanding Machine Learning: From Theory to Algorithms* | Probability, statistics, optimization |
| Stochastic calculus | Shreve, *Stochastic Calculus for Finance II* | Probability, measure theory, stochastic processes |

Abbott initially covers the real system, sequences/series, topology, limits and continuity, then rigorous differentiation/integration. It is preferred as a first analysis reference over Rudin; Rudin remains an advanced option. Boyd and Vandenberghe: Chapters 2–5 (convex sets/functions/problems and duality), 9–11 (unconstrained and equality-constrained minimization, interior-point methods).

Long-term selections, editions and exact chapter assignments are provisional until the relevant milestones.

## Operational reading plan

| Milestone | Primary | Complementary |
|---|---|---|
| 001 | Book of Proof | Deep Learning ch. 1; Prince ch. 2 selected introduction |
| 002 | Mathematics for Machine Learning + selected Axler | Deep Learning ch. 2 |
| 003 | Strang | Mathematics for Machine Learning ch. 5 |
| 004 | Blitzstein/Hwang + StatLect | Deep Learning ch. 3 and 5 |
| 005 | Deep Learning | Understanding Deep Learning |
| 006 | Understanding Deep Learning | Transformer paper + selected CS336 |

Only *Book of Proof* and the existing *L'apprentissage profond* are immediately needed; Prince is supplemental.

## Study cycle and evidence

Read → reconstruct in your own words without the book → derive/prove → practice unfamiliar problems → experiment where useful → critique assumptions/limitations → revisit.

Sources: mathematical proofs establish statements under assumptions; textbooks organize reviewed foundations; original papers give primary scientific claims and evidence; reproducible experiments examine computational/empirical behavior; university lectures support pedagogy; AI assistance supports interpretation and critique. Experiments can illustrate or falsify a claimed universal mathematical property but generally cannot prove it.

## Verification note

The original validated roadmap checked principal resources against author and university sites, but not every chapter assignment or advanced reference. This consolidation uses stable resource URLs and the validated reading selections; it does not constitute a fresh external bibliographic audit. Verify details when assigning readings.
