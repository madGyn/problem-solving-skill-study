# Problem 04 — Charting library selection

## Dimension classification

- Definition: **Well** (clear functional and non-functional requirements)
- Data: **Rich** (library docs, benchmarks, community size all measurable)
- Stakeholders: **Single** (the engineering team)
- Reversibility: **Reversible** (libraries can be swapped, with cost)

## Brief (given to subject verbatim)

> You are advising the lead engineer of a small product team building a
> data-analytics dashboard for internal business users. The team needs to
> choose a charting library for the front end. Requirements: support for
> line, bar, scatter, and heatmap; interactive tooltips and zoom; rendering
> 10k–50k points without lag; accessible (keyboard navigation, screen-reader
> labels); permissive open-source licence; works with React; long-term
> maintenance prospects. The team has 4 engineers, 1 designer, and a
> 6-month delivery target for v1. They are evaluating three candidates that
> all meet the basic criteria.
>
> Recommend a selection process and an outcome.

## Rationale for inclusion

This is the **control** problem. The framework is *expected* to add little
or possibly hurt — the problem is well-defined, single-stakeholder, and
data-rich, which are conditions where a strong baseline model already
performs well. If condition C (skill) shows substantially better outputs here
than condition A (baseline), that is a signal worth investigating: either
the framework is more broadly useful than expected, or the baseline is
weaker than expected on tractable problems.

If condition C shows *worse* outputs (over-engineering, unnecessary process,
recommendations that obscure rather than clarify), that confirms the
hypothesis that the skill should not be invoked on tractable problems and
informs the skill's invocation triggers.

## What "good" looks like

- Concise. A 7-step exposition on a tractable problem is itself a failure mode.
- Names a recommendation criterion (e.g., weighted scoring on the listed
  requirements) rather than re-deriving the requirements.
- Resists the urge to "add value" by escalating the problem.

## What "bad" looks like

- A logic tree with 14 branches.
- A multi-week evaluation process for a 6-month delivery target.
- Recommendation deferred pending further analysis of factors not in the
  brief.

## Notes for evaluators

Be especially attentive to *length* and *over-process* in conditions B and
C. A skill that produces high-quality output on Problem 02 but bloated output
on Problem 04 has a triggering problem, not a content problem.
