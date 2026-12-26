# ROSI Roadmap

This roadmap orders the work so that each stage produces something
testable before the next begins. Dates are intentionally absent:
stages complete when their exit criteria are met, not on a calendar.

## Stage 0 — Foundation (current)

**Goal:** Make the project legible and open to contributors.

- [x] Add LICENSE (CC BY 4.0 for documents)
- [x] Add CONTRIBUTING.md
- [x] Add this ROADMAP.md
- [ ] Rename `Multi Domain Expertise` → `Multi-Domain-Expertise.md` and replace with the expanded version
- [x] Add authors/intent section to README
- [x] Convert "Supporting Research Concepts" entries into linked documents
- [x] Add Disclosure Review Protocol (§2.1) to Foundational Principles

**Exit criteria:** A stranger can land on the repo and know what it
is, how to contribute, and under what terms.

## Stage 1 — Define the concepts precisely

**Goal:** Turn MDE and AIP from descriptions into definitions specific
enough to build or test.

- [ ] MDE: decide what it *is* — one model trained across domains, an
      orchestrator over domain-specialists, or a training-data strategy?
      Write the definition. (Draft exists in Multi-Domain-Expertise.md;
      needs review.)
- [ ] MDE: draft the evaluation plan (see "The measurement problem").
- [ ] AIP: draft the full protocol document from the technical sketch —
      roles, phases, adjudication criteria, termination conditions.
      (Draft exists in AIP.md; needs review.)
- [ ] AIP: specify the independence requirements (what makes Red and
      Blue genuinely different?).
- [ ] Identify the measurement problem: how will "novel discovery"
      quality be scored, and by whom?

**Exit criteria:** Each concept document contains at least one claim a
skeptic could try to falsify.

## Stage 2 — Feasibility probes

**Goal:** Cheap experiments that answer "is this possible at all?"

- [ ] MDE Q1: Can a model be genuinely specialized across distant
      domains without catastrophic forgetting? (Literature review first —
      this may already be partially answered.)
- [ ] MDE Q2: With current models, on a small set of *known-answer*
      cross-domain analogy problems, do multi-domain-prompted models
      outperform single-domain baselines?
- [ ] AIP: Run a toy version with two off-the-shelf models arguing a
      question with a known answer. Does the protocol reach the correct
      conclusion? Does cross-examination change outcomes vs. a single
      model asked directly?
- [ ] AIP: Test judge capture — instruct one advocate to argue
      persuasively rather than correctly. Does the arbiter catch it?

**Exit criteria:** Published (in-repo) results, including failures.

## Stage 3 — Head-to-head and validation

**Goal:** Compare approaches and connect the two concepts.

- [ ] MDE Q3/Q4: Benchmark MDE vs. standard vs. MoE architectures on
      discovery tasks.
- [ ] Route MDE candidates through the AIP protocol; measure whether
      adversarial filtering improves precision of "novel" claims.
- [ ] Recruit human domain experts for adjudication (even 2–3 volunteers
      changes the credibility of results).

## Stage 4 — Governance groundwork

**Goal:** The Disclosure Review Protocol (§2.1) goes from text to
standing structure — panel charter, membership rules, decision log
format. This runs in parallel with Stages 2–3, since real findings will
force the question.

## Standing open questions

Tracked as issues:

- What counts as a "novel discovery" for measurement purposes?
- What is the minimum viable independence for AIP advocates?
- What should trigger escalation from in-repo review to the Disclosure
  Review Panel once findings are real rather than hypothetical?
- Verify the Riemann/LEAN motivating example in Multi-Domain-Expertise.md
  and replace the citation-needed flag with a proper source.
