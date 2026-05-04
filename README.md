# Problem-Solving Skill Study

A longitudinal, peer-reviewable study on whether — and **where** — codifying a
structured problem-solving framework as a Claude *skill* provides measurable
advantages over unaided model reasoning, across different model versions over time.

## What this is not

- A demonstration that skills "win". Skills can also be redundant, harmful, or
  framework-specific. The point is to map the boundary, not defend a position.
- A one-shot benchmark. The study is designed to be re-run on future Claude
  versions (and ideally other models) to track how the skill/model relationship
  evolves.

## What this is

A reproducible protocol that runs the same set of test problems under three
conditions and compares outcomes across multiple dimensions:

| Condition | Description |
|-----------|-------------|
| **A** | Baseline — no mention of the framework, plain prompt only |
| **B** | Framework described inline in the prompt (no skill mechanism) |
| **C** | Framework loaded as a Claude skill (`SKILL.md` in the project) |

The A/B/C design separates two confounded variables: the value of the
*framework itself* (B vs A) from the value of the *skill mechanism* (C vs B).

## Framework under study

The framework is the **7-step Bulletproof Problem Solving** approach by
Charles Conn and Robert McLean (Wiley, 2019). See `framework/` for attribution
and a working summary. The book is the reference; this repo does not reproduce
its content.

> **Why this framework?** It has clear, enumerated steps; it is
> structurally well-defined (logic trees); it is widely taught; and it is
> well-known enough that future readers can recognize it without prior exposure.
> A different framework would yield a different study; this one is a starting
> point, not the only valid choice.

## Repo structure

```
.
├── PROTOCOL.md            # the 6-phase procedure, run rules, definitions
├── framework/             # attribution + working description of the 7 steps
├── skill/                 # the SKILL.md being studied (versioned)
├── test-problems/         # the 5 problem briefs + dimension matrix
├── rubric/                # blind-evaluation criteria
├── runs/                  # one folder per (model, date) run
│   └── TEMPLATE/          # copy this for each new run
├── analysis/              # cross-run comparisons and findings
├── CONTRIBUTING.md        # how to replicate or contest the study
└── LICENSE.md             # licensing notes
```

## How to replicate

1. Read `PROTOCOL.md`.
2. Pick a Claude (or other) model version.
3. For each problem in `test-problems/`, run conditions A, B, C in three
   separate fresh sessions.
4. Log outputs under `runs/<YYYY-MM-model-name>/problem-NN/`.
5. Submit findings as a PR — including divergent or null results.

## How to contest

The most criticizable parts of this study are **(a)** the choice of test
problems and **(b)** the rubric. Both are intentionally explicit and
versioned so that disagreement is concrete. See `CONTRIBUTING.md` for how to
propose alternative problems or revise the rubric. Forks with different
problem sets are welcome and will be cross-linked here.

## Status

**First run completed:** all 5 problems, claude-opus-4-7, rubric v1.1.
n=1 per cell. Aggregate (mean / 24): A baseline = 18.2; B framework inline
= 19.4; C skill loaded = **22.0**. C wins on 3/5 problems, ties on 1/5,
loses by 1 point on 1/5 (the values-laden case, attributed by the
evaluator to a residual rubric resolution issue rather than a behavioural
failure of the skill).

The full per-problem table, per-criterion breakdown, threats to validity,
and implications for the next run live in
`runs/2026-05-claude-opus-4-7/findings.md`. Per-problem blind evaluations
under rubric v1.1 live in `runs/2026-05-claude-opus-4-7/problem-XX/evaluation.md`.

This is **one run, n=1 per cell, evaluator was Claude.** Treat the
findings as hypothesis-generating, not confirmatory. Replication on a
second Claude version, on a non-Claude model, and with at least one
human evaluator are the tightenings flagged in the next-run section of
`findings.md`.

## Author notes on publication

These notes record design choices about *how* this study should be conducted
and (eventually) published. They are not part of the protocol; they are
commitments about the protocol's use.

### Substantive bar for publication

The study runs to its conclusion regardless of outcome. *Publication*,
however, is conditional on the result being substantive enough to add
signal rather than noise. "Substantive" means, at minimum:

- The results show a clear pattern across at least 3 of the 5 problems.
- The pattern is internally explainable — the *why* is articulable, not
  just the *what*.
- The conclusion would not have been obvious without running the study.

Null results count as substantive. Inconclusive results do not — if the
rubric does not discriminate or deltas are within noise, the run is held
back, methodology is revised, and a new run is planned.

### Terminology

Words preferred: *open methodology*, *exploratory study*, *replicable
protocol*, *findings to date*, *this run suggests*. Words avoided:
*scientific study* (n is too small and methodology is too author-controlled
for the label to be honest), *peer-reviewed* (the study invites peer
review; it is not peer-reviewed until it has been), *proves* (even strong
results from this design *suggest*; they don't prove).

### Scope discipline

Tempting additions deferred unless directly justified by results from
the first run, and explicitly out of scope for v1:

- Multi-vendor model comparison.
- Larger problem set (beyond the five problems here).
- Multiple human evaluators for inter-rater reliability.
- Public-facing dashboard or visualization.
- An accompanying paper.

Each of these is a project of its own. Resist absorbing them into v1.

### Self-check on publication

The question to ask before publishing is **not** "will this go viral?"
but: *"would I be proud of this in two years, regardless of how it
performed?"* If the answer depends on engagement metrics, the artefact
needs to be rewritten before it is published.

## License

- Code: MIT
- Content (protocol, problems, rubric, analysis): CC-BY 4.0
- Framework attribution: see `framework/README.md`. The 7-step framework
  itself is © Conn & McLean and not redistributed here.
