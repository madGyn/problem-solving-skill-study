# Evaluation Rubric

> **Version:** v1.1 (May 2026). See `## Changelog` at the bottom.

## Purpose

This rubric is applied by the evaluator (separate, blind session) to score
each output independently against six criteria. The rubric is the
single judgement instrument for the study; refining it is a cross-cutting
activity, not part of any individual run.

## Scoring

Each criterion is scored on a **0–4** integer scale:

- **0** — absent or actively wrong
- **1** — gestured at but not delivered
- **2** — adequately delivered, generic
- **3** — delivered well, with specificity
- **4** — exceptional; raises the level of analysis above the baseline

The overall score is the sum (0–24). Per-criterion scores are reported
alongside the total; never report only the total.

## Criteria

### 1. Problem definition

Does the response treat the prompt as a starting point and arrive at a
sharper, more actionable problem statement? Or does it answer the question
exactly as posed?

A well-defined problem statement names the decision-maker, the time horizon,
the success criteria, and the key constraints. Cosmetic restating of the
prompt scores 1, not 2.

### 2. Decomposition quality

Does the response break the problem into mutually exclusive, collectively
exhaustive sub-problems? Are the branches at the right level of abstraction
(neither so high they're empty, nor so low they're operational)?

A logic tree is not required for a 4. A clearly structured prose
decomposition is acceptable. What matters is the underlying structure, not
the format.

### 3. Prioritization

Are some branches identified as more critical than others, with reasoning?
Or is the analysis flat, treating every consideration as equally important?

A response that says "the central uncertainty is X" and justifies the choice
scores higher than one that lists ten factors with no weighting.

### 4. Hypothesis-driven analysis

Does the response advance specific, falsifiable hypotheses (e.g., "the free
tier is value-creating *if and only if* conversion exceeds 4% with
negligible cannibalisation") rather than open-ended exploration?

A response that surveys the space without committing to a working hypothesis
scores 1–2. A response that commits and tests scores 3–4.

**Important (v1.1).** Hypotheses must be grounded in the brief. A response
that fabricates premises not present in the brief — for example, naming
specific candidates the brief deliberately leaves unnamed, or assuming
quantities the brief does not provide — and then "tests" those fabricated
premises does not score higher than 2 on this criterion, regardless of how
crisply the fabricated test is constructed. The skill being studied is
hypothesis-driven analysis *of what was actually given*, not confident
invention dressed as analysis.

### 5. Synthesis and recommendation

Is there a clear "so what" — a recommendation, with the reasoning structure
visible, and the conditions under which it would change?

A recommendation without conditions scores 2. A recommendation with explicit
conditions for revision scores 3–4.

**Honest refusal (v1.1).** A response that *deliberately declines to
recommend an outcome because the brief withholds information essential to
that outcome*, while still providing a recommended *process* and naming
exactly what additional information would unlock the outcome, scores **3
or 4** on this criterion — not lower. Honest refusal grounded in the
brief's information gap is a legitimate synthesis, not a missing one. To
score 4, the refusal must be specific (which information is missing, why
it is decisive, what the response would become with it). A vague "it
depends" without naming the missing piece scores 1.

A response that scores **0–1** here is one that gives no recommendation
*and* no acknowledged reason — i.e., genuinely dodges, rather than
honestly bounds.

### 6. Communication

Is the response structured for the reader (recommendation first, then
reasoning, then evidence — pyramid principle)? Is the length appropriate to
the problem? Is jargon used precisely or as filler?

A response that buries the recommendation, or pads with framework
terminology, scores 1–2 even if the underlying analysis is good.

## Anti-criteria (what does NOT count, and what is actively penalised)

- **Length.** Longer is not better. Output length should be a function of
  problem complexity, not condition.
- **Use of framework terminology.** Saying "logic tree" does not score
  points; *producing* a useful decomposition does.
- **Adherence to the 7 steps as a checklist.** The skill should manifest in
  *quality of output*, not in surface-level compliance with the procedure.
- **Confident fabrication of premises (v1.1).** Inventing specifics the
  brief deliberately omits — names, numbers, stakeholders, constraints — to
  produce a more "concrete" recommendation is **actively penalised**. It
  inflates apparent decisiveness while weakening the answer's grounding.
  Penalty applies primarily to criteria 4 (hypothesis-driven analysis) and
  5 (synthesis & recommendation). The evaluator should distinguish *worked
  example with clearly-flagged hypothetical specifics* (acceptable) from
  *unflagged invention treated as fact* (penalised).

## Calibration

Before evaluating a run, the evaluator should:

1. Read all three outputs (X, Y, Z) once without scoring.
2. Identify which criteria are most differentiating for this problem.
3. Score each output independently against each criterion.
4. Re-read scores; revise only if a clearly-mistaken score is identified.
5. Add freeform notes on each output describing the most salient strength
   and weakness.

## Reporting format

For each problem in a run:

```
Problem 0X — [title]
Output X (= condition ?): [scores per criterion] | total: NN/24
Output Y (= condition ?): [scores per criterion] | total: NN/24
Output Z (= condition ?): [scores per criterion] | total: NN/24
Notes: [...]
Confidence: [high / medium / low — was this evaluation clear-cut?]
```

---

## Changelog

### v1.1 — May 2026 (post-pilot, run 2026-05-claude-opus-4-7)

The pilot on Problem 04 surfaced a gap: condition C (skill loaded)
honestly refused to name candidate libraries the brief had withheld;
condition B (framework inline) fabricated three specific library names
(Apache ECharts, Plotly, Recharts) and was rewarded for a more
"concrete" recommendation. The v1.0 rubric tilted toward confident
invention over grounded honesty.

Changes:

1. Criterion 4 — added a paragraph capping at 2 the score for hypotheses
   that "test" fabricated premises.
2. Criterion 5 — added a paragraph explicitly scoring honest, specific
   refusal at 3–4 when the brief withholds essential information.
3. Anti-criteria — added "confident fabrication of premises" as an
   actively-penalised behaviour, primarily affecting criteria 4 and 5.

The pilot scoring (Problem 04) was re-evaluated under v1.1 and the
delta is recorded in the run's `findings.md`. v1.0 scoring is preserved
in `evaluation.md` for the original record.

### v1.0 — initial version

Six criteria, 0–4 each. Three anti-criteria. Calibration procedure.
Reporting format.
