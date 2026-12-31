# Deliverable 3 — Mathematical and AI Curriculum

**Validated:** December 31, 2026.

## Architecture and time budget

Horizon I: foundational mathematics and Transformer understanding in approximately six months. Horizon II: deeper mathematical foundations, advanced AI science and scientific independence over multiple years.

Mathematical reasoning, linear algebra, calculus, probability, statistics, learning, architectures and experimentation overlap. Distinguish necessary prerequisites from pedagogically useful ordering.

| Milestone | Integrated focus | Estimated total hours |
|---|---|---:|
| 001 | Mathematical language and representations | 30 |
| 002 | Linear algebra and transformations | 50 |
| 003 | Calculus, differentiation and learning | 45 |
| 004 | Probability, statistics and language modeling | 45 |
| 005 | Neural networks and attention | 35 |
| 006 | Transformer architecture and synthesis | 35 |
| | Revision, unexpected difficulty, consolidation | 20 |
| | **Total six-month baseline** | **260** |

These are provisional estimates, not deadlines. At least 10 hours/week are committed. A first-principles pass is not equivalent to completing several full rigorous university courses. Extra time is for depth and retention first.

## Horizon I

### 001 — Mathematical language and representations (30 h)

Mathematics: propositions, negation, conjunction/disjunction, implication/equivalence, quantifiers and their negations; definitions, axioms, conjectures, lemmas, propositions, theorems and corollaries; sets, equality, subsets, empty sets, set operations, Cartesian products; number systems and relevant properties; relations, equivalence and introductory order; domain/codomain, image/preimage, composition, injectivity, surjectivity and bijectivity; direct proof, contraposition, contradiction, counterexamples and introductory induction; indexed families, sums and products.

AI: models versus implementations, representations, parameters versus inputs/outputs/hyperparameters, prediction as evaluation of a parameterized function, training versus inference, tokenization and vocabulary mappings.

Experiments: mathematical functions and composition, elementary tokenization, vocabulary and parameterized predictions in Python.

Mastery: read statements, distinguish definitions and theorems, construct elementary proofs and counterexamples, describe a model precisely.

See the [detailed scope](../milestones/001-mathematical-language/README.md).

### 002 — Linear algebra and transformations (50 h)

Mathematics:
- Vectors, components, equality, addition, scaling and geometric interpretation; coordinates, distance, direction, lines, planes and hyperplanes.
- Vector spaces and subspaces; examples beyond Euclidean spaces; linear combinations, span and independence.
- Bases, dimension, coordinates and uniqueness of representation; linear maps, composition, identity and inverses.
- Matrices as representations, multiplication and transpose; Gaussian elimination, row operations and solution existence/uniqueness.
- Kernel, image, rank and nullity; inner products, dot products, orthogonality, angles and Cauchy–Schwarz.
- Norms, normalization, distance and projections onto vectors/subspaces.
- Computational tensors: multidimensional arrays, shapes, indexing and contractions.

AI: embeddings, similarity, learned linear and affine layers, dimensionality and information loss, batched tensor computation.

Experiments: implement vector/matrix operations manually then in NumPy; geometric transformations; embedding lookup; affine layer; tensor sizes, operation counts and memory use.

Mastery: reason about matrices as representations, prove elementary space properties, explain independence and dimension, track tensor shapes.

Deferred: deeper determinant theory, eigenvalues/eigenvectors, spectral theory, SVD and advanced numerical linear algebra.

### 003 — Calculus, differentiation and learning (45 h)

Mathematics:
- Real-valued functions, domains, ranges, graphs and composition.
- Limits (intuitive and formal definitions, laws and one-sided limits), continuity and discontinuities.
- Derivative definition, difference quotients, geometry and differentiability; derive sum, product, quotient and chain rules.
- Polynomial, exponential and logarithmic functions; linear approximation and introductory Taylor expansions.
- Multivariable domains, level sets and surfaces; partial derivatives, gradients, directional derivatives, Jacobians and multivariable chain rule.
- Objective functions, stationary points, local/global extrema; gradient descent, learning rates and introductory convergence behavior.
- Introductory definite integration for probability.

AI: loss functions, model parameters, computational graphs, activation functions, learning, automatic differentiation and backpropagation.

Experiments: compare analytical and numerical derivatives, implement elementary scalar reverse-mode differentiation, train a regression model with manual gradients and then use PyTorch autograd.

Mastery: understand derivatives as objects, derive elementary model gradients, explain chain rule and gradient propagation. General optimization convergence theory is deferred.

### 004 — Probability, statistics and language modeling (45 h)

Mathematics:
- Sample spaces, events, probability axioms and elementary counting/permutations/combinations.
- Conditional probability, multiplication rule, Bayes' theorem, independence of events and random variables.
- Random variables as functions; PMFs, PDFs and CDFs; expectation and linearity; variance, standard deviation, covariance and correlation.
- Joint, marginal and conditional distributions; Bernoulli, binomial, categorical, uniform and normal distributions.
- Statistical models, populations, samples, parameters, statistics, estimators; bias, variance and introductory consistency.
- Likelihood and maximum likelihood estimation; self-information, entropy, cross-entropy and introductory KL divergence.

AI: probabilistic classification, softmax, categorical prediction, negative log-likelihood, autoregressive sequence probabilities and learned versus data-generating distributions.

Experiments: simulation and empirical distributions; sampling variability; derive elementary MLEs; numerically stable softmax and cross-entropy; implement a bigram language model.

Mastery: explain next-token probabilities, derive simple estimators and interpret cross-entropy and language modeling as estimation. Defer advanced integration, rigorous asymptotics and measure-theoretic probability.

### 005 — Neural networks and attention (35 h)

Theory:
- Empirical risk, training/validation data, generalization and overfitting.
- Linear and introductory logistic regression.
- Multilayer perceptrons, nonlinear activations, learned representations, embeddings and backpropagation.
- SGD, mini-batches, momentum and introductory Adam.
- Weight penalties, dropout and regularization.
- Mean, variance, layer normalization and residual connections.
- Queries, keys, values, similarity scores, weighted aggregation, self-attention and multi-head attention.

Experiments: train an MLP; implement self-attention in NumPy then PyTorch; inspect weights and investigate how changes to inputs/projections affect them.

Mastery: calculate attention for small sequences, explain Q/K/V, track dimensions and implement attention independently.

### 006 — Transformer architecture and synthesis (35 h)

Theory:
- Encoder, decoder and decoder-only distinctions.
- Vocabulary construction, subword tokenization, token/output embeddings.
- Absolute positional embeddings and introductory rotary positional embeddings.
- Causal masking; attention, feed-forward sublayers, normalization and residuals.
- Vocabulary projection, logits, probabilities; next-token training objectives, teacher forcing and gradients.
- Prefill, decoding, autoregressive generation; greedy, temperature, top-k and top-p sampling.
- KV caching: mathematical justification, assumptions and limitations.
- Parameter counts, attention complexity, operation counts, memory requirements, cross-entropy, perplexity and evaluation limitations.

Capstone: implement and train a small decoder-only Transformer locally using fundamental PyTorch tensor operations and autograd rather than a prebuilt Transformer. Illustrative configuration: 2–4 blocks, embedding dimension 64–128, four heads, context length 64–128; final configuration depends on learning and compute.

Mastery: explain and reconstruct the forward pass mathematically, implement components, understand the basic training objective, investigate behavior and generation, and read selected parts of *Attention Is All You Need* with increased independence.

## Horizon II — Core mathematical depth

| Discipline | Deeper topics |
|---|---|
| Mathematical reasoning | Advanced proofs, induction, equivalence relations, countability, abstraction. |
| Linear algebra | Dual spaces, determinants, eigenvalues/eigenvectors, diagonalization, spectral theorem, SVD, bilinear and quadratic forms. |
| Calculus | Higher-order derivatives, Taylor's theorem, multivariable integration, implicit/inverse function theorems. |
| Real analysis | Completeness, sequences, series, convergence, Euclidean topology, compactness, uniform continuity and rigorous integration. |
| Probability | Transformations, conditional expectation, moment-generating functions, LLN, CLT and modes of convergence. |
| Mathematical statistics | Estimation, sufficiency, confidence intervals, testing, Bayesian and asymptotic inference. |
| Optimization | Convexity, constraints, Lagrange multipliers, KKT, duality, first-/second-order methods. |
| Numerical analysis | Finite precision, error, conditioning, stability, numerical linear algebra and iterative methods. |
| Information theory | Entropy, mutual information, KL divergence, coding and learning. |
| Stochastic processes | Markov chains, stationarity, transition kernels, introductory martingales. |

Real analysis is core for mathematical maturity; numerical analysis is core for cross-layer scientific/computational understanding.

### Advanced specializations

| Area | Prerequisites and purpose | Priority |
|---|---|---|
| Measure theory | Analysis and proofs; sigma-algebras, measures, measurable functions, Lebesgue integration and convergence. | High long-term |
| Measure-theoretic probability | Measure theory and probability; rigorous random variables, conditional expectation, convergence and martingales. | High long-term |
| Convex analysis | Linear algebra, multivariable calculus, analysis; convex sets/functions, subgradients, separation, conjugacy and duality. | High long-term |
| Functional analysis | Analysis, linear algebra, metric spaces; normed, Banach and Hilbert spaces, operators and duality. | Advanced specialization |
| Stochastic calculus | Measure-theoretic probability and stochastic processes; Brownian motion, Itô calculus, stochastic integration/SDEs, relevant to continuous-time models. | Conditional |
| Differential geometry | Multivariable calculus, linear algebra and topology; manifolds, tangent spaces and metrics, relevant to geometric learning. | Optional |

Abstract algebra, number theory and deeper topology are legitimate interests, not mandatory initial curriculum components.

## Horizon II — Advanced AI

| Area | Topics |
|---|---|
| Statistical learning theory | Generalization bounds, capacity, VC dimension, empirical risk and bias–variance. |
| Deep learning theory | Expressivity, initialization, gradient dynamics, normalization and optimization landscapes. |
| Representation learning | Autoencoders, contrastive/self-supervised learning, latent representations. |
| Generative modeling | VAEs, GANs, flows, diffusion and flow matching. |
| Language models | MoE, alternative attention, state-space models, long context. |
| Training methodologies | Pretraining, supervised fine-tuning, preference optimization, reinforcement learning foundations. |
| Model behavior | Scaling laws, emergence claims, robustness, calibration, uncertainty. |
| Interpretability | Probing, representation analysis, mechanistic and causal interventions. |
| Efficiency | Quantization, pruning, distillation, low-rank adaptation, sparse computation. |
| Evaluation | Experimental design, ablations, reproducibility, statistical significance. |

Study motivations, mathematical formulations, assumptions, empirical results and limitations, not a buzzword checklist.

## Scientific investigation progression

Verify mathematical properties → implement mathematical algorithms → construct models → investigate architectures → reproduce published results → formulate and test independent hypotheses.

Scientific workflow: question, literature, assumptions, hypothesis, experimental design, evidence, analysis, limitations and communication.

## Connection to the Infrastructure Lab

| Topic | Science emphasis | Infrastructure emphasis |
|---|---|---|
| Matrix multiplication | Algebraic meaning and properties | Memory locality, kernels, hardware |
| Floating point | Error and stability | Precision formats, hardware performance |
| Attention | Formulation and representations | Execution and memory complexity |
| KV caching | Conditions for reuse | Allocation, eviction, serving |
| Quantization | Approximation and behavior | Bandwidth, footprint, kernels |
| MoE | Routing and learning | Distributed execution/communication |
| Batching | Tensor equivalence | Scheduling, throughput, latency |

See [resource roadmap](resources.md) and [mastery framework](mastery-framework.md). The first six milestone scopes are validated; detailed readings and workload are calibrated during execution. Advanced sequencing remains flexible.
