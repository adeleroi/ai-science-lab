# Deliverable 2 — Learning Charter

**Validated:** December 31, 2026.

## Mission and strategic objectives

The AI Science Lab is a multi-year independent educational and scientific undertaking. It develops the ability to understand, derive, investigate, evaluate and eventually extend mathematical and scientific foundations of AI.

1. **Mathematical independence:** independently study unfamiliar disciplines, construct proofs, identify prerequisites and investigate mathematical questions.
2. **AI scientific understanding:** understand architectures from mathematical foundations, including assumptions, behavior, limitations and design decisions.
3. **Research engineering:** read scientific literature, reproduce experiments, formulate hypotheses and investigate scientific questions.
4. **Cross-layer expertise:** connect model mathematics with computational implementation, execution characteristics and infrastructure requirements.

Mathematics has intrinsic value beyond its machine-learning applications.

## First-principles commitment

No important concept is mastered solely because it was previously studied or calculations can be performed correctly. Reconstruct linear algebra, calculus, probability and statistics from foundations, with no presumed mastery from prior actuarial coursework.

Foundational depth does not require infinite foundational recursion. Understand relevant properties of real numbers and how they support reasoning; formal construction of the reals can wait for analysis.

## Principles

| Principle | Practice |
|---|---|
| Definitions before manipulation | Know exactly what the object is. |
| Derivation before memorization | Reconstruct important formulas from established results. |
| Rigor and intuition | Combine formal, geometric and computational understanding. |
| Examples and counterexamples | Investigate cases in which results hold or fail. |
| Explicit assumptions | State the conditions for validity. |
| Progressive abstraction | Move from concrete examples to general structures. |
| Independent reasoning | Attempt problems and proofs before complete solutions. |
| Scientific skepticism | Verify with textbooks, proofs and experiments. |
| Cumulative learning | Revisit concepts at increasing levels of depth. |
| Concurrent AI study | Include AI theory and applications from Milestone 001. |

For central concepts, investigate motivation, precise definition, assumptions, intuition, properties, proofs, examples, counterexamples, relationships, generalization, experimentation and application. Use these dimensions selectively rather than as a burdensome checklist for every concept.

## Three integrated pillars

| Pillar | Initial weekly allocation at the minimum 10 h |
|---|---:|
| Mathematical foundations: definitions, structures, proofs and mathematical reasoning | 5 h (50%) |
| AI science and theory: statistical learning, representations, neural networks and architectures | 3 h (30%) |
| Computational experimentation: Python, NumPy, PyTorch, prediction and interpretation of results | 2 h (20%) |

Ten hours per week is a **minimum**, not a maximum. The initial baseline is approximately 260 hours across 26 weeks (130/78/52 hours by pillar). The allocation is flexible. Extra available hours should deepen learning, proofs, experiments and retention instead of continually expanding scope.

## First major scientific goal

By approximately June 2027, develop mathematical and computational understanding of a standard decoder-only Transformer. The target is provisional and subject to actual learning progress, not a reason to sacrifice foundational understanding.

Success includes:

- Explain mathematical objects and track tensor dimensions through the forward pass.
- Understand tokenization, embeddings, positional information, affine projections, scaled dot-product attention, multi-head attention and causal masking.
- Explain feed-forward sublayers, normalization and residual connections.
- Explain logits, softmax and next-token distributions.
- Understand the cross-entropy training objective and basic gradient/backpropagation principles.
- Implement a small decoder-only Transformer without a prebuilt Transformer module.
- Explain autoregressive generation and the mathematical basis of KV caching.

A representative flow: tokens → embeddings/positional information → repeated Transformer blocks (query/key/value projections → masked scaled dot-product attention → multi-head output projection → feed-forward network, with residual and normalization components) → vocabulary logits → next-token probability distribution. Actual residual/normalization placement depends on the architecture.

Measure theory, functional analysis, stochastic calculus, advanced learning theory and rigorous deep-learning convergence theory are not required within this first six-month period. Nor is frontier-scale training or every architecture variant.

## Progressive depth

Study foundational concepts in coherent passes. For example: concrete vectors and geometry → structural vector spaces and linear maps → deeper spectral theory and decompositions → numerical conditioning, stability and operator theory. The initial pass should provide genuine understanding, not superficial coverage that requires repair.

## Relationship to other projects

- **AI Science Lab:** model mathematics, probability, optimization, architecture, scientific experiments.
- **AI Infrastructure/Inference Lab:** Linux, networks, distributed execution, serving, hardware, memory and performance.
- **Storage Engine:** storage structures, memory management, I/O, indexing and durability.

Use shared scientific questions to connect projects without duplicating effort. For example, Science Lab explains why keys and values may be reused for autoregressive attention, while Infrastructure Lab investigates memory allocation and serving performance. Do not create independent projects for each new interest.

## Mentorship and progression

Move from guided learning to assisted exploration, independent investigation and research collaboration. The learner progressively selects readings, identifies prerequisites, attempts proofs and formulates scientific questions. The mentor explains, critiques, gives hints and eventually challenges independent work.

Distinguish working understanding, foundational mastery and investigative mastery. Not every concept requires investigative mastery before moving forward. Use cumulative revision and unfamiliar problems to test retention and transfer.

Proofs, textbooks, papers and reproducible experiments are primary verification sources; AI-generated explanations are not mathematical authority.

Long-term trajectory: initial foundations and Transformer understanding → deeper mathematics and advanced AI → research-oriented development → lifelong mathematical and scientific independence. No arbitrary dates are imposed beyond the provisional six-month target.
