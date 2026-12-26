# Adversarial Intellectual Pluralism (AIP)

AIP is a proposed protocol for improving scientific reliability through
structured competition among independent reasoning processes. Its origin
was informal: two agents, red and blue, arguing competing hypotheses
under strict ethical constraints, with a neutral third party adjudicating
and human experts concluding. The more it was examined, the better it
held up. This document develops that intuition into a technical sketch.

The core insight: a single reasoner's confidence is not evidence.
Agreement between genuinely independent reasoners is.

## Core protocol

AIP investigates a question Q through structured competition among
independent hypothesis advocates, adjudicated against evidence rather
than rhetoric.

### Phase 1 — Hypothesis commitment

Each advocate (Red, Blue, and optionally Green) independently proposes
its best hypothesis H_i for Q, with explicit assumptions, predictions,
and falsification criteria. Once committed, hypotheses may not be silently
revised; amendments are logged with rationale.

### Phase 2 — Evidence generation

Advocates may gather evidence for their own hypothesis and against the
others. Experiments are subject to the full ethical constraints of
Principle II of the Foundational Principles — no human or sentient
subjects without an established governance framework, regardless of
how strongly an advocate believes it is right. All evidence is logged
with provenance (Principle IV).

### Phase 3 — Cross-examination

Each advocate receives the strongest evidence against its position and
must respond in writing: concede, rebut, or propose a decisive
experiment.

### Phase 4 — Adjudication

A neutral arbiter evaluates the competing cases against the evidence,
not their persuasiveness. Prediction accuracy against held-out or newly
generated data outranks eloquence. Human domain experts review the
arbiter's reasoning, per Principle V.

### Phase 5 — Resolution

The conclusion is recorded with its confidence level and provenance.
The argument is closed: advocates do not relitigate a resolved question
absent new evidence. A record of who argued what, and who was right, is
kept.

## Persistence of the rivalry

Advocates are long-lived agents with track records across questions —
win/loss history, calibration, and concession behavior — that persist
into future investigations. This is what "the rivalry stays" means in
practice. Two cautions:

1. The rivalry must remain epistemic, not motivational. Advocates should
   be scored on truth-seeking behavior (accurate concession, good-faith
   engagement with disconfirming evidence), never on "winning." An agent
   that wins by rhetorically capturing the arbiter is a failure of the
   system, not a success.
2. Track records exist to weight judgment, not to create entrenched
   identity. An advocate's standing is earned per-question and decays.

## The hard problem: independence

Adversarial pluralism only reduces error if the advocates are genuinely
independent. If Red and Blue are the same base model with different
prompts, they share training data, inductive biases, and blind spots —
they will fail together on exactly the cases that matter. Plausible
independence sources:

- **Different base models** (different pretraining corpora and
  architectures)
- **Different data access** (advocates see different subsets of the
  evidence)
- **Different roles** (one seeded to defend the null, one the novel
  hypothesis)
- **Deliberate shared-blind-spot audits:** a third party searches for
  assumptions *both* sides accepted without examination

## Known failure modes

- **Judge capture:** both advocates optimize for persuading the arbiter
  rather than being correct. Mitigation: score against outcomes and
  replication, not argument quality.
- **Convergence on shared error:** adversaries agree because they share a
  hidden assumption. Mitigation: the shared-blind-spot audit above.
- **Endless debate:** competition without termination criteria.
  Mitigation: Phase 5's closure rule and the human expert backstop.
- **Adversarial deadlock on low-stakes questions:** sometimes the honest
  answer is "insufficient evidence." The protocol must permit that
  verdict.
- **Protocol gaming:** advocates collude to split questions rather than
  genuinely compete. Mitigation: random advocate assignment per
  question, and scoring that rewards correct concession.

## Relationship to MDE

AIP is the validation layer for MDE's output (see
[Multi-Domain-Expertise.md](Multi-Domain-Expertise.md), "The measurement
problem"). MDE generates cross-domain candidates; AIP subjects them to
confirmation and falsification before any candidate is called a
discovery. The concepts compose: breadth generates, adversarial depth
filters.
