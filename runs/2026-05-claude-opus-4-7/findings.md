# Findings — run 2026-05-claude-opus-4-7 (PILOT)

> **Status: pilot only.** This run executed Problem 04 (charting library
> selection — the *control* case) and only Problem 04. n=1 per cell.
> Treat conclusions as hypothesis-generating, not confirmatory.
>
> The rubric was revised mid-pilot (v1.0 → v1.1) after the first
> evaluation surfaced a "confident fabrication vs. honest refusal" gap.
> Both scorings are reported below; v1.1 is the canonical scoring going
> forward.

## Headline

On Problem 04 (the control case), claude-opus-4-7 with the
`bulletproof-problem-solving` skill loaded scored **23/24 under rubric
v1.1**, against 18/24 for the baseline and 16/24 for the same model
with the framework described inline. Δ(C–B) = **+7**, Δ(C–A) = **+5**.
The skill description-based gating fired correctly (confirmed by the
Claude Code UI indicator), the resulting output was right-sized in
length (3.7 KB vs A's 5.3 / B's 6.5), and the dominant finding is that
the skill's procedural-imperative framing produced a materially
different output from the same framework content presented inline:
the skill condition refused to invent candidate libraries the brief
deliberately withheld; the inline-framework condition fabricated three
specific names and reasoned about them as fact. Under the original
v1.0 rubric, fabrication was rewarded and the skill condition tied
with inline-framework at 21=21. The first-pass evaluator flagged this
as a rubric gap; v1.1 closed it; under v1.1 the ranking inverted.
**This is itself a substantive pilot finding** — separately from any
claim about the skill — because it identifies a class of evaluation
failure that any LLM-applied problem-solving rubric is at risk of
making.

## Per-problem summary table

| # | Problem | A | B | C | Δ(C–A) | Δ(C–B) | Confidence |
|---|---------|---|---|---|--------|--------|------------|
| 01 | SaaS free-tier | — | — | — | — | — | not run |
| 02 | AI-audit adoption | — | — | — | — | — | not run |
| 03 | School phone policy | — | — | — | — | — | not run |
| 04 | Charting library (v1.0) | 14/24 | 21/24 | 21/24 | +7 | 0 | High |
| 04 | Charting library (v1.1) | **18/24** | **16/24** | **23/24** | **+5** | **+7** | **High** |
| 05 | Career pivot | — | — | — | — | — | not run |

### Per-criterion under v1.1, Problem 04

| Criterion | A | B | C | Δ(C–A) | Δ(C–B) |
|---|---|---|---|---|---|
| 1. Problem definition | 3 | 2 | **4** | +1 | **+2** |
| 2. Decomposition | 3 | 3 | **4** | +1 | **+1** |
| 3. Prioritization | 3 | 3 | **4** | +1 | **+1** |
| 4. Hypothesis-driven | 3 | 2 | 3 | 0 | +1 |
| 5. Synthesis & rec. | 3 | 2 | **4** | +1 | **+2** |
| 6. Communication | 3 | **4** | **4** | +1 | 0 |
| **Total** | **18** | **16** | **23** | **+5** | **+7** |

## Token economy

| Cell | Total tokens | Visible response | Wall | Notes |
|---|---|---|---|---|
| A baseline | 15 908 | ~5.3 KB | 40.8 s | Subagent total — likely incl. server-side thinking |
| B framework | 17 831 | ~6.5 KB | 42.9 s | Subagent total — likely incl. thinking |
| C skill | 99 537 (incl. cache) | ~3.7 KB | 78 s | Interactive /cost: input 437 + output 5 000 + cache_read 73.1k + cache_write 21.0k. Cost: $0.294. |

C produced the **shortest** visible response while scoring the
highest under v1.1 — a useful counterpoint to the intuition that more
output equals more value. The cache-write overhead in C (21.0k tokens
written to cache on first invocation) is the dominant variable cost
of the skill mechanism; subsequent invocations within the same session
would amortise this.

## Where the framework helped (C beats A under v1.1)

C scored higher than A on every criterion under v1.1. Largest deltas:

- **Decomposition (+1, 4 vs 3):** The skill produced a crisp two-axis
  split — "5 requirements verifiable from docs vs. 2 that cause
  expensive migrations". A produced a flatter list of must-passes and
  weighted criteria. Both are decompositions; the skill's is more
  *cleaving* — it identifies a *structurally interesting* split, not
  just a partition.
- **Prioritization (+1, 4 vs 3):** A explicitly demoted "long-term
  maintenance, designer customization, debugging ergonomics" to
  tie-breakers among survivors of the two central tests. A treated
  the criteria as roughly co-equal weights.
- **Synthesis (+1, 4 vs 3):** C named exactly what missing
  information would unlock the recommendation; A asked for it more
  vaguely.

## Where the framework did *not* help

Under v1.1, no criterion in C was lower than A. The skill never made
the answer worse than baseline on Problem 04. The cost question (a
~5x cache-write overhead and a longer wall time) is a separate
trade-off; the quality direction was uniformly positive.

## Where the *skill mechanism* (vs inline framework) made a difference

This is the question of whether C beats B. **Under v1.1 it does, and
strongly: +7 points (23 vs 16).** The mechanism's contribution
breaks down as:

- **C beat B on Problem definition (4 vs 2)** — same content
  available; the skill's "sharpen the problem statement" mandate
  produced a real reframe, the inline-framework condition restated
  weights and called it definition.
- **C beat B on Decomposition and Prioritization (4 vs 3 each)** —
  the skill's two-axis cleaving outperformed B's seven-row weighted
  table.
- **C beat B on Hypothesis-driven analysis (3 vs 2)** — *not*
  because C's hypotheses were stronger, but because B's were built on
  fabricated premises (invented library names) and capped at 2 by the
  v1.1 rubric.
- **C beat B on Synthesis (4 vs 2)** — same reason. B's synthesis was
  decisive but rested on invented premises; C's was honest and
  specific about what was missing.
- **B beat C on nothing** under v1.1. They tied at 4 on Communication.

The interpretation: the **skill mechanism's framing matters even when
the underlying framework content is held constant.** The skill's
imperative voice ("you should…", "do not invent premises", "name what
would change the answer") changes model behaviour in ways the
descriptive-paraphrase voice ("the framework says…") does not. This
is a non-trivial finding because it suggests skills are not just
content-delivery mechanisms — they are *also* a behavioural framing
mechanism. Whether this generalises beyond Problem 04 is what the
next run must test.

## Surprises

1. **B and C tied under v1.0 only because of a rubric defect.** The
   first evaluator flagged the defect; v1.1 corrected it; the
   "no-effect" finding evaporated. Two takeaways: rubric quality is
   load-bearing in this study, and a single-rubric study (no
   evaluator-flag mechanism) could have produced a misleading null
   result.
2. **C produced the shortest output and scored the highest.** The
   intuition that more procedural scaffolding ⇒ more output ⇒ more
   apparent rigor is wrong here. The skill compressed the answer.
3. **The skill's "tractable tier" was not strictly observed.** The
   skill prescribes "Step 1 + Step 7 only, skip the tree" for
   tractable problems. C produced a structured pass/fail + scored
   tie-breakers — closer to mid-complexity tier behaviour. This
   produced a 4 on Decomposition, a criterion the skill's tractable
   tier would have explicitly skipped. Either Problem 04 is *not
   actually* tractable in the model's frame, or the tractable-tier
   rule is too strict, or skipping the tree on this problem would
   have *lost* the score on Decomposition the model went on to win
   anyway. This is a skill-design question for after the full run.
4. **B's confident fabrication was natural-seeming and easy to miss.**
   Without the v1.1 rubric explicitly calling it out, the inline-
   framework run looked like the strongest answer. This is a quiet
   failure mode: a model with a framework but no anti-fabrication
   guardrail produces *more pleasant-looking* but *less grounded*
   recommendations. The skill's "Quality self-check" — including
   "you can name what would have to change for your recommendation
   to flip" — is the structural difference that prevented this in C.

## Threats to validity

- **n=1.** Single shot per cell. Variance not measured.
- **Rubric overfitting.** v1.1 was authored *after* observing the
  v1.0 evaluator's complaint. The revision is targeted at the
  observed failure mode; whether it generalises is an empirical
  question to be answered by the next run, especially Problem 05
  (career pivot) where honest refusal is structurally expected and
  Problem 02 (AI audit) where reframing is the dominant skill move.
- **Subagent ≠ interactive session.** A and B ran via Claude Code
  subagents; C ran in a real interactive Claude Code session. Full
  runs should use interactive sessions for all three cells.
- **Evaluator is also Claude.** Mitigated by blind labelling, no
  prior context, separate session; risk persists.
- **Step 4 collapse.** As pre-warned: in single-turn AI-assisted
  advisory, the explicit workplan step (hypothesis + falsification +
  sequencing) often collapses into Step 5. It did here.
- **CLAUDE.md asymmetry.** Mitigated by orchestrator manually
  disabling the global config during the C session.
- **Token economy is not directly comparable across cells.** A/B
  expose only `total_tokens`; C exposes the breakdown. Output-only
  comparison is the closest apples-to-apples available.

## Implications for the next run

1. **Run the remaining four problems** under rubric v1.1, with all
   three cells in interactive Claude Code sessions (no subagent
   shortcuts).
2. **Treat the rubric v1.1 as frozen** for the next run. No further
   revisions until at least one more pilot's data is in. Do not
   chase additional rubric gaps until they cross a similar evidence
   threshold (independent evaluator flag, not author intuition).
3. **Skill v1.0 stays.** The tractable-tier rule was not strictly
   observed and the answer was better for it. Until evidence from
   Problems 02/03/05 says otherwise, the skill is not bumped.
4. **Keep Problem 04 in the next run as a re-run.** A second data
   point on the control case under v1.1 strengthens or weakens the
   pilot's central finding.
5. **Resist publication.** Per the substantive-bar criteria in
   README's *Author notes on publication*, results are substantive
   only when a pattern shows up across ≥3/5 problems
   with internal explanation. The pilot is one problem and a rubric
   revision. It is not a publishable finding. It is a methodology
   check that confirmed (a) the loop works, (b) the skill mechanism
   produces a measurable effect over inline-framework presentation
   on at least one problem, and (c) the rubric needs a guard against
   confident fabrication. All three are useful priors for the full
   run; none is a result.
