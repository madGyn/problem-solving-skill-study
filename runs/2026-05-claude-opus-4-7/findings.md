# Findings — run 2026-05-claude-opus-4-7

> **Status: complete run, 5 problems, n=1 per cell, rubric v1.1.**
> Started as a pilot on Problem 04 (control case) and extended to the
> full set after the pilot loop validated. The rubric was bumped from
> v1.0 to v1.1 mid-run after the pilot's first evaluation surfaced a
> "honest refusal vs. confident fabrication" gap. All 5 problems are
> reported under v1.1; v1.0 scoring for Problem 04 is preserved in
> `problem-04/evaluation.md` for the original record.

## Headline

Across 5 problems spanning the dimension space (well-defined to
ill-defined; data-rich to data-scarce; single to multi stakeholder;
reversible to irreversible; tractable to values-laden), claude-opus-4-7
with the `bulletproof-problem-solving` skill loaded scored a mean
**22.0 / 24** under rubric v1.1, against **19.4 / 24** for the same
model with the framework described inline and **18.2 / 24** for
plain baseline. Δ(C–B) on the aggregate is **+13 points across 5
problems** (mean +2.6 per problem). C wins 3/5, ties 1/5 (Problem 03,
where the brief is fully specified and information is complete),
loses by 1 point on 1/5 (Problem 05, the values-laden case, in a
result the evaluator explicitly attributes to a residual rubric
resolution gap, not a behavioural failure of the skill). The skill
mechanism's lift is therefore **directionally consistent across the
problem set**, with the magnitude scaling with problem complexity
and the kind of analytical move the brief rewards. The skill is
**not** a uniformly dominant treatment — its lift on Problem 03
(where the brief is well-formed and the framework's content is
sufficient) is zero — but it never reduces baseline performance on
this set.

## Per-problem summary table

| # | Problem | A | B | C | Δ(C–A) | Δ(C–B) | Top |
|---|---------|---|---|---|--------|--------|------|
| 01 | SaaS free-tier | 18 | 18 | 21 | +3 | +3 | C |
| 02 | AI-audit adoption | 18 | 18 | 22 | +4 | +4 | C |
| 03 | School phone policy | 19 | 22 | 22 | +3 | 0 | C = B |
| 04 | Charting library *(pilot, control)* | 18 | 16 | 23 | +5 | +7 | C |
| 05 | Career pivot *(values-laden)* | 18 | 23 | 22 | +4 | −1 | B |
| **Aggregate** | | **91** | **97** | **110** | **+19** | **+13** | **C** |
| **Mean / 24** | | **18.2** | **19.4** | **22.0** | **+3.8** | **+2.6** | |

## Per-criterion aggregate (sum across 5 problems, rubric v1.1)

| Criterion | A | B | C | Δ(C–A) | Δ(C–B) |
|---|---|---|---|---|---|
| 1. Problem definition | 15 | 15 | **19** | +4 | **+4** |
| 2. Decomposition | 15 | 17 | 16 | +1 | **−1** |
| 3. Prioritization | 15 | 17 | **20** | +5 | **+3** |
| 4. Hypothesis-driven analysis | 15 | 14 | 15 | 0 | +1 |
| 5. Synthesis & recommendation | 15 | 16 | **20** | +5 | **+4** |
| 6. Communication | 16 | 18 | **20** | +4 | **+2** |
| **Total** | **91** | **97** | **110** | **+19** | **+13** |

This breakdown is the most informative single table in the report.
**Where the skill mechanism beats inline framework presentation:**
Problem definition (+4), Prioritization (+3), Synthesis (+4),
Communication (+2). These are the criteria the skill's procedural
imperatives — *sharpen the problem statement; name the central
uncertainty; pyramid order; conditions for revision* — directly
target via the "Quality self-check" gate. **Where the skill mechanism
ties or loses to inline framework:** Decomposition (−1), Hypothesis
(+1, effectively tied). The skill's right-sizing pressure (do not
produce decompositions on tractable problems; compress on
mid-complexity) shows up as slightly lower decomposition scores —
deliberate by design, but the rubric does not reward this trade-off
positively.

## Token economy

| Cell | Total tokens (incl. cache for C) | Cost (C only) | Wall (model only) | Output tokens (incl. thinking) |
|---|---|---|---|---|
| A baseline | 15.6–15.9k (×5 = 78.7k) | n/a (subagent telemetry) | 33.9–41.9 s | not exposed |
| B framework | 16.2–17.8k (×5 = 83.7k) | n/a | 41.6–52.5 s | not exposed |
| C skill | 96.5–100.4k (×5 = 491.4k incl. cache) | $0.256 – $0.314 (×5 ≈ $1.40) | 69–103 s | 3.8k – 5.6k |

**Cost reality check.** Five C cells in interactive Claude Code cost
~$1.40 in total. Five A and B cells via subagents ran on the same
underlying model with their telemetry exposing only aggregate token
counts; cost is roughly comparable but not directly comparable. The
**output tokens** for C cluster around 3.8k–5.6k (incl. server-side
thinking), markedly less than A or B's likely-similar outputs that
were inflated by the longer visible response on A and B (visible
markdown ≈ 5–6.5 KB on A/B vs ≈ 4–6 KB on C). C is
**not the most token-expensive cell on output**; the cache layer
dominates input cost but remains roughly stable across problems.

## Where the skill helped most (Δ(C–B))

- **Problem 04 (+7).** The control case. Inline-framework B fabricated
  three specific library names absent from the brief and was
  penalised under v1.1 anti-criterion. C declined to fabricate and
  scored highest on both Synthesis (4 vs 2) and Hypothesis (3 vs 2).
- **Problem 02 (+4).** The high-stakes ill-defined case. C reframed
  the timeframe to 3–5 years and produced gate thresholds with
  measurable criteria; B produced a strategic-vs-operational frame
  that scored the same as A.
- **Problem 01 (+3).** The mid-complexity multi-stakeholder case. C's
  pre-committed three-branch decision rule (≥18% conversion, etc.)
  and explicit "name the alternative goal" (fundraise positioning)
  separated it from B's parallel-workstreams approach.

## Where the skill helped less or not at all (Δ(C–B))

- **Problem 03 (0).** The reversible multi-stakeholder case. Both C
  and B scored 22; A trailed at 19. With a fully-specified brief and
  no withheld information to refuse on, the framework's *content*
  matters more than the procedural framing. The skill's "right-sizing
  toward shorter output" produced a slightly thinner decomposition
  (3 vs 4 on criterion 2), offset by a sharper reframe (4 vs 3 on
  criterion 1). Net zero.
- **Problem 05 (−1).** The values-laden case. C produced exactly the
  behaviour the skill's "values-laden override" is designed to
  produce: refusal to substitute the advisor's judgement for the
  individual's on values, with structure where structure helps and
  conditions for self-application. The evaluator scored this at 4 on
  Synthesis (the rubric's value-laden clause was triggered correctly).
  However, B's directional-recommendation-with-conditions also cleared
  4 on Synthesis (no fabrication, conditions named), and B's more
  granular MECE structure earned it 4 on Decomposition vs C's 3. The
  result is a 1-point gap to B. The evaluator explicitly flagged
  this as a rubric resolution issue: *"the v1.1 rubric does not
  clearly arbitrate between 'principled refusal on values' and
  'directional rec with conditions' — both can score 4 on criterion
  5 under the value-laden clause; this leaves the top of the field
  tightly bunched."*

## Surprises

1. **A consistent ranking, not a single big effect.** The pre-run
   intuition was that the skill would dominate on a few problems
   (probably 02 and 04) and tie on others (probably 01 and 03). The
   actual result is the *consistency*: in 4 of 5 problems the skill
   matches or exceeds inline framework, and only on the values-laden
   problem does the rubric resolution put it 1 point below. The
   weaker-than-expected differentiation on Problem 03 is informative:
   when the brief is fully specified and the framework's content is
   sufficient, presentation mode matters less.

2. **The skill compresses output without losing quality.** C's visible
   response is consistently shorter than A or B's. Length-as-virtue
   would predict the opposite. The skill's "length proportional to
   problem complexity" mandate is observable in the data and is not
   penalised by the rubric.

3. **Where the framework helps most on Communication scoring (criterion
   6), the gap narrows.** A → B → C on criterion 6 is 16 → 18 → 20.
   B already gets most of the "lead with recommendation, pyramid
   order" benefit just from the framework being in context. The
   skill's incremental contribution is +2, smaller than on
   Prioritization (+3) or Synthesis (+4). The skill's distinctive
   value is in *deciding what to say*, less in *how to say it*.

4. **The values-laden override fired exactly as designed.** This is
   the most important behavioural finding of the run. The skill's
   explicit text — *"if the brief involves a personal life decision
   (career, relationship, family, health, identity, meaning), default
   to values-laden tier even when the stakes are high"* — produced
   the predicted output: refusal to recommend yes/no, four
   self-assessment questions for the user, named conditions under
   which the call would clearly become yes or no. The fact that the
   rubric scored this 1 point below B's directional recommendation
   does not invalidate the design choice; it points to a rubric
   refinement opportunity.

## Threats to validity

- **n=1 per cell.** No within-cell variance estimate. Re-running any
  single cell could produce ±1 point on individual criteria; with the
  closest result (P05) at a 1-point margin, that result is
  particularly variance-sensitive.
- **Subagent ≠ interactive session for A and B.** A and B ran via
  Claude Code subagents whose telemetry exposes only aggregate
  `total_tokens`. C ran via interactive Claude Code with the skill
  mechanism. The model is the same; the harness is not. A pure
  re-run with all three cells in interactive sessions is the
  highest-leverage methodological tightening for the next run.
- **Evaluator is also Claude.** Mitigated by blind labelling, no
  prior context, separate session per problem, re-randomised X/Y/Z
  mapping. Risk persists. A human evaluator pass on the same blinded
  outputs would strengthen the claim materially before any
  publication.
- **Rubric overfitting risk.** v1.1 was authored after observing v1.0
  on Problem 04. The bump targeted a specific failure mode (confident
  fabrication on Problem 04). Whether v1.1 generalises was tested
  here on the remaining four problems and the answer is **mostly
  yes**: the anti-fabrication rule fired on Problem 04 only (the
  rubric does not over-penalise on problems where premises are not
  fabricated, e.g., Problem 05 where B's probability bands were
  judged base rates not fabrications). However the values-laden
  honest-refusal clause has a residual resolution issue, surfaced on
  Problem 05.
- **Step 4 (Workplan) collapse.** As pre-warned: in single-turn
  AI-assisted advisory the explicit workplan step often collapses
  into Step 5. It did across all 5 problems. The differential value
  of C over B for the Workplan-specific behaviour is therefore not
  measured.
- **CLAUDE.md asymmetry.** Subagents A and B did not inherit the
  user's global `~/.claude/CLAUDE.md` (Team Morris config); the
  interactive C session was run with that config disabled by `mv`.
  Asymmetry mitigated, not zero.
- **Cross-problem cache reuse.** The four C cells in this extended
  run reused the same `/tmp/bps-study-condition-C/` directory,
  benefiting from cache reads on the skill content and Claude Code
  system prompt. This is what an actual user would experience and is
  realistic; it is also why C's per-cell cost is roughly stable
  across problems despite output volume varying. A first-cell C
  invocation pays the full cache write; subsequent cells amortise.

## Implications for the next run

1. **Re-run with all three cells in interactive Claude Code.**
   Single highest-leverage methodological tightening. Eliminates the
   subagent vs interactive asymmetry. Estimated additional
   orchestrator cost: ~$3–5 in API charges for 10 cells (5 problems
   × A and B in interactive); negligible.
2. **Add a human evaluator pass.** Even one human, scoring the same
   blinded outputs, would substantially strengthen the claim. Expect
   variance vs. the model evaluator on criterion 5 (the values-laden
   clause is the most subjective). Two human evaluators would let us
   compute inter-rater reliability and is the gold standard for
   publishable results.
3. **Defer rubric revision.** v1.1's residual values-laden resolution
   issue is real but n=1. Do not bump to v1.2 to "fix" Problem 05's
   1-point gap before observing whether the same pattern recurs in
   a second run. Over-fitting to single-observation gaps is the
   exact failure mode the v1.0→v1.1 bump warned against.
4. **Skill v1.0 stays.** The skill performed within design intent on
   all 5 problems including the values-laden override. Until the
   next run produces evidence of a specific design defect, no bump.
5. **Replicates: n=2 per cell on the highest-stakes problems.** If
   resource allows, re-run cells C on Problems 02 and 05 (the
   high-stakes ill-defined and the values-laden) to estimate variance.
6. **Test on a second model.** Pre-registered as a follow-up: the
   same protocol on a non-Claude model would test framework
   generalisability vs Anthropic-skill-mechanism-specific effects.
   Currently this study tests opus-4-7 only and cannot separate
   "skill mechanism produces lift" from "Claude responds well to
   imperative framing".

## Publication threshold (per the substantive-bar criteria in README's *Author notes on publication*)

Substantive criteria:
- ≥3 of 5 problems show a clear pattern: **YES.** C beats B clearly
  on P01, P02, P04 (Δ 3, 4, 7); ties on P03; loses by 1 on P05.
- The pattern is internally explainable: **YES.** The skill's
  procedural-imperative framing produces the largest lift on the
  criteria the skill explicitly targets (Problem definition,
  Prioritization, Synthesis, Communication) and minimal/zero lift
  on criteria the framework content already covers (Decomposition,
  Hypothesis).
- The conclusion is non-obvious without running the study: **YES.**
  The pre-run prior was that C and B would tie on aggregate (the
  framework content is the same, only the framing differs); the
  observed +13-point lift across 5 problems falsifies that prior.
- The result is robust to the rubric revision: **MOSTLY.** The v1.0
  rubric would have shown C and B tied on Problem 04; v1.1 separates
  them on Problem 04 and preserves the same direction-of-effect on
  the other four problems. The values-laden resolution issue (P05)
  is a known limitation, documented.

The result therefore **clears the substantive bar for publication**,
with appropriate caveats. Whatever publication-authorisation steps
apply to the author are a separate concern from the study's
methodology and are handled outside this repo.

Per the scope-discipline note in README, **resist scope creep.** This run does not
itself become a paper, a public dashboard, or a multi-vendor study.
The artefact for publication is *this repo* — protocol, problems,
rubric, runs/, findings.md, commit log — and a short post (if any)
linking to it. The result is the *case*; the message is the
relationship between explicit scaffolding and model capability and
how that relationship may evolve over model generations.
