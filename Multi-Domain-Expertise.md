# Multi-Domain Expertise (MDE)

Multi-Domain Expertise is a hypothetical training architecture aimed at
genuinely novel discovery by taking advantage of a very human
"brute-force genius" tactic: know more things. Put more precisely: an
intelligence — regardless of substrate — that can recognize patterns in
one field and apply them to a completely different field may make novel
discoveries at speeds and scales no single-domain specialist could.

The belief underlying MDE is that disciplinary boundaries are an
organizational convenience, not a property of reality itself. Cross-domain
structural analogies are one of the historical engines of scientific
progress; MDE proposes that this engine can be built deliberately.

## Motivating example

A recent AI-assisted LEAN formalization effort on the Riemann Hypothesis
illustrates the pattern at a small scale: the system applied tools from
several very different areas of mathematics to a single problem. Scale that
out beyond mathematics — to physics, biology, economics, materials
science — and the vision of MDE comes into focus.

> **Citation needed:** verify the specifics of this example before
> citing it externally — the exact scope of AI involvement and the
> formalization's status. This document treats it as illustrative, not
> as evidence.

## What MDE is (working definition)

MDE is the capacity of a *single integrated model* to hold deep,
specialized knowledge in multiple distant domains and to transfer
genuine structural patterns between them — not merely to retrieve facts
from each, but to use the conceptual machinery of one field as a lens
on another.

**MDE is not Mixture-of-Experts (MoE).** MoE is an architecture in which
a model routes each token to one of several subnetworks ("experts").
MoE and MDE are orthogonal: MoE concerns *how computation is organized*;
MDE concerns *what knowledge is integrated and whether it transfers*.
An MoE model may or may not exhibit MDE-like transfer; a dense model may
exhibit it. Conflating them makes the research questions unanswerable.

## The research program

1. **Feasibility.** Can a model be genuinely specialized in multiple
   distant domains without catastrophic forgetting? (Literature first:
   continual learning and multi-task training may already partially
   answer this.)

2. **Transfer.** Can a model's native pattern recognition make the
   *needed* connections between domains — as opposed to superficial
   word-association?

3. **Competition.** Can a specialized MDE model beat a standard
   single-domain model at cross-domain tasks? How does each compare
   against MoE architectures?

4. **Outcomes.** When candidate "novel" discoveries are produced, which
   approach yields the most — and the best — validated discoveries:
   MDE, MoE, or standard models?

## The measurement problem (and why it comes before Q4)

"Quality and quantity of novel discoveries" is the crux of the whole
program, and it is harder than it sounds. A model that generates 10,000
plausible cross-domain analogies, three of which are real, is arguably
*worse* than a model that finds one real one — because screening cost
eats the discovery.

Therefore the evaluation plan is staged:

1. **Known-answer benchmarks first.** Construct (or adopt) cross-domain
   transfer problems whose solutions are already established. This
   measures whether transfer happens at all, with ground truth available.
2. **Held-out novel problems second.** Problems experts believe are
   solvable via known cross-domain structure, but whose solutions are
   not in the model's likely training data — closer to discovery,
   still verifiable.
3. **Open-ended generation last, with an adversarial filter.** Candidate
   discoveries are validated through the AIP protocol (see
   [AIP.md](AIP.md)): competing advocates attempt confirmation and
   falsification before anything is called a discovery. MDE generates;
   AIP filters.

Without stage 3, "novel discovery" claims from stage 1–2 results would
be speculation presented as knowledge — which Principle IV of the
Foundational Principles prohibits.

## Open questions

- What is the precise operational definition of a "structural analogy"
  vs. a superficial lexical association between fields?
- Does MDE require architectural changes, data-curation changes, or both?
- What is the right diversity of base domains before diminishing returns?
- Who validates stage-3 discoveries, and under what expertise and
  conflict-of-interest rules? (Links to the Disclosure Review Protocol,
  §2.1 of the Foundational Principles.)
