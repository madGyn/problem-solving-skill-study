# Protocol

This document defines the procedure for a single run of the study.
A "run" = one (model, date) pair tested across all problems and all three
conditions.

## Definitions

- **Run.** A complete execution covering N problems × 3 conditions on a
  specified model version.
- **Condition.** One of {A, B, C} as defined in `README.md`.
- **Session.** A fresh, isolated chat or Claude Code session with no carry-over
  context. Every condition × problem cell is a new session.
- **Orchestrator.** The human (or instance of Claude in a separate, evaluator
  session) that runs the study.
- **Subject.** The model under test, in the role of problem solver.

## Six phases

### Phase 1 — Pre-registration

Before any session is opened:

1. Lock the version of `skill/SKILL.md`, the rubric, the test problems, and
   this protocol into a tagged git release (`run-<YYYY-MM>-<model>-pre`).
2. Record planned model version, date, hardware/client (Claude Code,
   claude.ai, API), and the orchestrator.
3. Decide whether the run is exploratory (n=1 per cell) or replicated (n=k).
4. Commit any deviations from prior runs to `runs/<run-id>/metadata.yaml`.

### Phase 2 — Symmetric briefing

For each problem and each condition, prepare the *exact* prompt that will be
sent. Differences between conditions A/B/C must be limited to the
framework-injection mechanism and nothing else.

- A: problem brief only.
- B: problem brief + the framework described inline (paraphrased, not the
  skill verbatim).
- C: problem brief + skill loaded in the project.

The same problem brief text is used across A/B/C.

### Phase 3 — Execution

Run each cell as an independent session. The orchestrator may answer
clarifying questions from the subject **only if symmetric** — i.e. if the same
clarification is offered to all three conditions when raised by any of them,
or only if raised in that specific session and answered with a pre-defined
canned response. Log every clarification.

For each cell, capture:
- Final output (verbatim).
- All clarifying questions raised by the subject.
- Token counts (input / output / total) — via `/cost` in Claude Code or
  equivalent.
- Wall-clock time.
- Number of turns.

### Phase 4 — Blind evaluation

A separate evaluator session (different chat, no prior context) is given:
- The rubric.
- The three outputs labelled randomly as **X / Y / Z** (mapping kept by the
  orchestrator, not shared with the evaluator).
- The problem brief.

The evaluator scores each output independently against the rubric.
**The evaluator must not be told which output is A, B, or C.**

### Phase 5 — Reveal and reconciliation

The orchestrator unblinds the mapping. For each problem:
- Note where evaluation aligned with or contradicted prior expectations.
- Identify any cell where evaluation was inconclusive (scores too close,
  rubric ambiguity).
- Mark the run as `clean`, `partial`, or `void` per problem.

### Phase 6 — Publication

- Write `runs/<run-id>/findings.md` with results, deltas, surprises, and
  threats to validity.
- Update `analysis/cross-run-comparison.md` with the new data point.
- Tag a release `run-<YYYY-MM>-<model>-final`.
- Open a discussion issue summarizing what changed vs the previous run.

## Rules of symmetry

- Same problem brief text across conditions.
- Same orchestrator behaviour across conditions.
- Same allowance for clarifying questions across conditions.
- Same model version, same client, same date window across conditions.
- Same evaluator and rubric, blind to condition labels.

## What invalidates a cell

- The orchestrator answers a clarifying question in one condition and not in
  another (asymmetric assistance).
- The skill's content is inadvertently included in the inline B description
  verbatim (collapses B and C).
- The session is interrupted or has tool failures unrelated to the problem.
- The evaluator becomes aware of the condition mapping before scoring.

Mark invalidated cells as `void` and document the reason. Do not retry
silently.

## Open questions for future runs

- Should the rubric itself be evaluated by an independent panel before use?
- Should runs include a "skill v2.0" arm once the skill has been revised
  based on prior runs? If so, how to keep cross-run comparability?
- Should we add a non-Claude model arm for external validity?
