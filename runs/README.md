# Runs

Each subfolder is one (model, date) run. Naming convention:

```
runs/YYYY-MM-<model-id>/
```

For example:
- `runs/2026-06-claude-opus-4-7/`
- `runs/2026-12-claude-opus-5-0/`
- `runs/2027-03-other-model-xyz/`

Inside each run folder:

```
metadata.yaml          — run-level info (model, date, orchestrator, hashes)
problem-01/
  condition-A.md       — verbatim output from condition A session
  condition-B.md       — verbatim output from condition B session
  condition-C.md       — verbatim output from condition C session
  clarifications.md    — every clarifying question raised + answer given
  evaluation.md        — blind evaluator's scoring (see rubric)
  metrics.yaml         — token counts, wall time, turn counts per condition
problem-02/
  ...
findings.md            — narrative summary, surprises, threats to validity
```

The `TEMPLATE/` folder contains empty versions of these files. Copy it
to start a new run.

## Cross-run comparability

Cross-run comparisons assume:

- The skill version is held constant across all runs in a comparison set.
- The rubric version is held constant across all runs in a comparison set.
- The problem briefs are unchanged.

If any of these change, runs are in *different comparison sets*. Mark the
boundaries clearly in `analysis/cross-run-comparison.md`.
