# Contributing

This study welcomes three kinds of contributions, in roughly increasing
order of involvement:

## 1. Critique without running

Open an issue if you believe:

- A test problem is mis-classified on its dimensions.
- The problem set systematically excludes a class of decision the framework
  is or isn't well-suited to.
- The rubric does not differentiate the qualities the framework is supposed
  to improve.
- The skill (once authored) misrepresents the underlying framework.
- The protocol has a methodological flaw.

These critiques are valuable even before the first run. The pre-registration
philosophy is: lock the design, then run it, then defend or revise.

## 2. Replicating a run

You can replicate the study on:

- A different Claude version.
- A different LLM (with a note on portability — the skill mechanism is
  Anthropic-specific, but the framework can be loaded inline as condition B).
- A different orchestrator/evaluator pair (testing rater reliability).

To submit a replication:

1. Fork the repo.
2. Create a new folder under `runs/` following the naming convention.
3. Run the protocol exactly as specified, or document deviations in
   `metadata.yaml`.
4. Open a PR adding the run folder.

Null and negative results are explicitly welcome.

## 3. Extending the study

- Adding new problems: PR against `test-problems/`. Include the dimension
  classification and rationale, and bump `problem_set_version`. Existing
  runs do not retroactively cover new problems.
- Revising the rubric: PR against `rubric/`. Bump `rubric_version`.
  Comparisons across rubric versions require recomputation.
- Authoring a v2 of the skill: PR against `skill/`. Bump `skill_version`.
  Old runs remain valid for the version they tested.

## What this study is not interested in

- Claims of the form "Claude with skills is better than Claude without"
  unsupported by per-problem, per-criterion, blind-evaluated data.
- Single-run conclusions presented as trends.
- Modifications that increase apparent effect size by relaxing methodology
  (e.g., dropping the blind evaluation, removing condition B).

## Code of conduct

Disagreement on substance is welcome. Personal attacks are not.
