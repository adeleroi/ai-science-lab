# Deliverable 6 — Milestone 001: Mathematical Language and Representations

**Scope validated:** December 31, 2026.  
**Study status:** Ready to begin; no mastery criteria have yet been marked complete.

Estimated total effort: **30 hours** (approximately 2–3 weeks, depending on actual availability and learning pace). This is provisional, not a deadline.

## Objective

Develop the mathematical language and reasoning skills necessary to study advanced mathematics and AI from first principles. Learn to define objects, read statements, construct arguments and reason about functions rather than merely manipulate expressions.

AI science and computational experimentation are integrated from the beginning; the dedicated AI section synthesizes rather than initiates them.

## Scope and sequence

| Section | Topic | Estimate |
|---|---|---:|
| 001.1 | Sets and mathematical objects | 5 h |
| 001.2 | Logic and mathematical statements | 5 h |
| 001.3 | Mathematical proofs | 6 h |
| 001.4 | Relations and functions | 6 h |
| 001.5 | AI models and numerical representations | 5 h |
| 001.6 | Synthesis and mastery assessment | 3 h |

### 001.1 — Sets and mathematical objects

| Topic | Initial depth |
|---|---|
| Mathematical objects and definitions | Conceptual |
| Membership, equality, subsets and proper subsets | Structural |
| Empty set | Conceptual |
| Set-builder notation | Working proficiency |
| Union, intersection, difference, Cartesian products | Structural |
| Power sets | Conceptual |
| Natural numbers, integers, rationals and reals | Conceptual |
| Finite and infinite sets | Introductory |

AI: datasets, vocabulary, possible inputs/outputs, parameter spaces and ordered sequences. A vocabulary with three tokens gives nine ordered pairs in its Cartesian square.

Experiment: represent small vocabularies with Python sets, construct Cartesian products and investigate the growth of possible token sequences with length.

Reading: *Book of Proof*, Chapter 1, selected sections.

### 001.2 — Logic and mathematical statements

| Topic | Initial depth |
|---|---|
| Propositions, truth values | Conceptual |
| Negation, conjunction, disjunction | Structural |
| Implication, converse, inverse, contrapositive | Structural |
| Logical equivalence, necessary and sufficient conditions | Structural |
| Universal/existential quantifiers, their negations | Structural |
| Definitions, axioms, theorems | Conceptual |

AI: distinguish particular observed correct predictions from universal claims about model behavior; connect assumptions with generalization, robustness and scientific claims.

Experiment: logical operations and truth tables in Python; compare mathematical implication and conditional execution.

Reading: *Book of Proof*, Chapter 2.

### 001.3 — Mathematical proofs

| Topic | Initial depth |
|---|---|
| Structure of arguments | Structural |
| Direct proof, contraposition, contradiction | Structural |
| Disproof by counterexample, set equality proofs | Structural |
| Existence and uniqueness, mathematical induction | Introductory |
| Common logical errors | Conceptual |

Use elementary objects so the difficulty is reasoning rather than computation. Establish the statement, assumptions and definitions; construct a logically valid argument; verify that the conclusion establishes the entire claim.

AI: distinguish guarantees from empirical observations. Even many correct cases do not in general prove universal correctness.

Reading: *Book of Proof*, selected Chapters 4–10 (direct, contrapositive, contradiction, non-conditional, set proofs, disproof, induction). Prioritize meaningful proofs over repetitive exercise volume.

### 001.4 — Relations and functions

| Topic | Initial depth |
|---|---|
| Binary relations, equivalence relations | Conceptual |
| Function definition, domain and codomain | Structural |
| Image/preimage, function equality | Structural |
| Composition, injectivity, surjectivity, bijectivity, inverse | Structural |
| Identity function | Conceptual |
| Indexed families and summation | Working proficiency |

Introductory order relations and indexed notation, including products, belong to the milestone's broader mathematical-language scope.

AI: describe models as compositions of functions, e.g. $y=(g\circ f)(x)=g(f(x))$. Investigate distinct inputs sharing outputs and information preservation, preparing for linear transformations and neural networks.

Experiment: function composition, finite-set mappings, injective/surjective/bijective examples.

Reading: *Book of Proof*, Chapters 11–12.

### 001.5 — AI models and numerical representations

| Topic | Objective |
|---|---|
| AI, ML and deep learning | Distinguish these areas. |
| Models | Understand mathematical descriptions/approximations versus implementations. |
| Parameterized functions | Parameters define a family of functions; distinguish inputs, outputs, parameters and hyperparameters. |
| Data representation, features | Represent discrete/continuous information numerically. |
| Tokens and vocabulary | Map text to discrete symbols and identifiers. |
| Prediction and loss | Evaluate models and quantify prediction error. |
| Training and inference | Distinguish selecting parameters from evaluating a trained model. |
| Generalization | Explain why training performance alone is insufficient. |

First model: $f_{w,b}(x)=wx+b$. Specify input/output/parameter spaces. Changing input evaluates a chosen model; changing parameters changes the represented function.

Experiment: build a simple predictive function, evaluate it on a dataset, quantify errors and manually investigate parameter changes. No automatic differentiation or gradient descent yet.

Reading: *L'apprentissage profond*, selected Chapter 1; *Understanding Deep Learning*, selected Chapter 2.

### 001.6 — Synthesis and mastery assessment

Capstone: **From mathematical functions to predictive models**.

Construct, formally describe, implement and investigate a simple parameterized model.

| Component | Expected demonstration |
|---|---|
| Mathematical formulation | Define spaces for inputs, outputs and parameters. |
| Logic | State assumptions; distinguish universal claims and observations. |
| Proof | Establish selected elementary properties. |
| Implementation | Translate formulation to Python. |
| Experiment | Investigate parameter and input changes. |
| Interpretation | Explain predictions, errors and limitations. |
| Reflection | Identify gaps and formulate questions. |

The capstone is deliberately small. Allow extra assessment time if necessary.

## Study method

Minimum 10 h/week, flexible initial allocation: 50% mathematics, 30% AI and 20% experiments. Use extra hours to deepen and consolidate.

For each coherent group: motivation/context → precise definitions → intuition → properties/proofs → independent exercises → AI connections → computational experiments → reflection. Proceed interactively, not by presenting an entire chapter and asking whether it is understood. Increase independent textbook engagement over time.

Record notes, exercises, proof attempts, experiments and a final reflection. Avoid unnecessary repository tooling.

## Completion criteria

- [ ] Read and write elementary statements using sets, logic and quantifiers.
- [ ] Independently construct elementary direct, contrapositive and contradiction proofs.
- [ ] Disprove selected false statements through counterexamples.
- [ ] Define and reason precisely about functions, composition, injectivity, surjectivity and bijectivity.
- [ ] Explain models, parameters, representations, predictions, training and inference.
- [ ] Implement and interpret required mathematical and AI experiments.
- [ ] Demonstrate understanding on unfamiliar problems without substantial guidance.
- [ ] Document acquired knowledge, unresolved questions and readiness for linear algebra.

Apply the [mastery framework](../../docs/mastery-framework.md). The next milestone is linear algebra and transformations, not an automatic move based on elapsed hours.

## Out of scope for this milestone

Axiomatic set theory, formal construction of the reals, advanced logic, infinite cardinal arithmetic, abstract algebra, advanced probability, gradient descent/backpropagation, and Transformer architecture. These exclusions are boundaries for this pass, not judgments of importance.

Exact textbook exercises will be selected during study; effort has not been calibrated. No study or assessment is presumed complete from the validation of this scope.

## Start

Use [the opening prompt](opening-prompt.md) to begin Section 001.1.
