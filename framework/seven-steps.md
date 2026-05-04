# Seven Steps — Working Description

> **Version:** v1.0 — frozen for the inaugural run (May 2026).
>
> This file is a paraphrased, working description of the framework, written
> as a seed for `skill/SKILL.md`. It is **not** a substitute for the source
> book. Anyone who wants the framework as the authors intended should read
> Conn & McLean, *Bulletproof Problem Solving* (Wiley, 2019). No verbatim
> text from the book is reproduced here.
>
> Each section below is short by design (3–6 sentences) and focuses on what
> the step asks the solver to *do*, not on examples.

## 1. Define the problem

State precisely what is being solved, for whom, by when, and against which
success criteria. A well-formed problem statement is outcomes-focused,
specific, measurable, time-bound, and explicitly tied to the decision-maker's
values and constraints. The statement should be solved at the highest
organizational level that the decision-maker actually controls — neither
broader (out of scope) nor narrower (premature). Iterate the statement until
it leaves room for creative answers without being so loose that any answer
fits. Treat this step as a checkpoint, not a one-shot: if Step 5 surfaces
that the wrong question is being asked, return here.

## 2. Disaggregate (logic trees)

Break the problem into mutually exclusive, collectively exhaustive (MECE)
branches using a logic tree. Choose the *type* of tree by what is known about
the problem's structure: a **factor / lever / component tree** when the
structure is unclear and the goal is to expose the parts; a **hypothesis
tree** when there are candidate root causes worth testing; a **deductive
tree** when the relationships are formal (e.g., revenue = price × volume); a
**decision tree** when the problem is a choice under uncertainty; an
**inductive tree** when concrete cases need to roll up into a general
pattern. Build more than one tree, on more than one cleaving logic, to avoid
fixing on the first decomposition that comes to mind. The MECE test is the
quality gate for this step.

## 3. Prioritize (prune the tree)

Pre-rank branches by *impact* (how much does this branch move the answer if
it changes?) and by *influence* (can the decision-maker actually affect it?).
Cut branches that are low on both axes; keep the few that are high on both.
The 80/20 heuristic is the default; explicit impact-vs-influence ranking is
the rigorous version. The output is a much smaller tree of "things worth
analysing" — not a longer list of "things to consider". If pruning leaves
nothing actionable, the problem statement (Step 1) is probably wrong, not the
tree.

## 4. Workplan

Convert each surviving branch into a specific analysis with: an explicit
hypothesis to confirm or reject, an owner, a deadline, and the form of the
output (chart, table, model). "Dummy the chart" before doing the analysis —
sketch the result you expect to see, so a null result is recognisable as
such. Sequence "knock-out" analyses first: if a branch can be killed cheaply,
do that before investing in the expensive ones. Keep the workplan rolling
(2–3 weeks of detail with a longer-horizon Gantt outline) and revise it as
results come in.

## 5. Analyse

Start with heuristics, summary statistics, and rules of thumb to assess
direction and rough magnitude — this often answers the question, or at least
shows whether heavier tools are warranted. Escalate to formal methods
("Big Guns": regression, Bayesian updating, Monte Carlo simulation,
optimization, machine learning, game theory) only on the branches that the
first cut leaves unresolved. Use root-cause questioning ("why?" iteratively,
the Sherlock Holmes who/what/where/when/how) to keep analysis tied to the
hypothesis, not to whatever data is most available. The aim is *informative*
analysis on prioritized branches, not *exhaustive* analysis on every branch.

## 6. Synthesize

Pull the per-branch findings back together into a single answer to the
original problem statement. Build the answer top-down using the **pyramid
principle**: a governing recommendation supported by a small number of
mutually-exclusive supporting points, each in turn supported by analyses.
Structure the underlying narrative as **situation → complication →
resolution** (or, when the audience already knows the situation, lead with
the resolution and reveal the reasoning behind it). Stress-test the answer:
what would have to be true for this to be wrong? what evidence would change
it? If the answer cannot be falsified, it is not yet an answer.

## 7. Communicate

Lead with the recommendation, follow with the reasoning, end with the
supporting evidence — pyramid order, not chronological order. The
communication should map back to the decision-maker's stated criteria from
Step 1, name the next concrete actions, and state the conditions under which
the recommendation should be revisited. Tailor the form (memo, deck, single
chart) to the audience and the decision being asked of them; tailor the tone
to whether the audience is likely receptive or resistant. If the audience is
expected to push back on the conclusion, build the case before stating the
conclusion ("revealed argument"); if not, lead with the conclusion. The test
of a good communication is whether it would galvanise a decision in the time
the audience actually has.

---

## Cross-cutting notes

- **One-day answer.** At every step, force a single-page answer to "what do
  we currently believe, and why?". This is *not* a final answer; it is a
  forcing function against analysis paralysis. It is updated as new results
  arrive.
- **Iteration.** The seven steps are not strictly linear. Findings at Step 5
  can invalidate the tree at Step 2 or even the statement at Step 1. The
  framework is described by the authors as "accordion-like" — it expands on
  hard problems and contracts on easy ones. Refusing to iterate is itself a
  failure mode.
- **Bias mitigation.** Throughout: surface confirmation, anchoring, sunk
  cost, availability, and over-optimism biases explicitly. Use pre-mortems
  and "what would you have to believe?" questioning to probe weak hypotheses.
- **Where the framework is least useful.** Trivial decisions, single-objective
  optimization with abundant data, or deeply personal value-laden choices
  where logic-tree decomposition imposes a foreign template on the problem.
  The skill should recognise these cases and decline to invoke the full
  procedure.

---

## Notes for skill authoring

When porting this file into `skill/SKILL.md`:

1. Keep the trigger-rich description focused on the *kinds of problems*
   (ill-defined, multi-stakeholder, irreversible, scarce data) where the
   framework adds value, and explicitly name where it does not.
2. Encode each step with a *completion check* that Claude can apply to its
   own output (e.g., "before leaving Step 2, confirm at least two distinct
   tree cleavings were considered; the chosen one is MECE; branches are at
   the same level of abstraction").
3. The output contract should not be "produce 7 sections labelled 1–7".
   Surface compliance is an anti-goal of this study (see rubric anti-criteria).
   The output contract should be the *artefacts* the framework produces:
   problem statement, pruned logic tree, prioritized hypotheses, synthesis,
   recommendation in pyramid form.
4. The skill should explicitly handle the "this is the wrong tool" case —
   recognising a problem (e.g., a single-fact lookup, a routine code edit,
   a deeply personal question) where invoking the full procedure would
   degrade rather than improve the answer.

---

## Sources used to compile this paraphrase

This working description was synthesised from the authors' own framing on
the book's official site, third-party editorial summaries, and McKinsey-side
material co-authored by Charles Conn. The reference book itself is the
canonical source.

- [Bulletproof Problem Solving — official site (Conn & McLean)](https://bulletproofproblemsolving.com/)
- [Reading Graphics — book summary](https://readingraphics.com/book-summary-bulletproof-problem-solving/)
- [Selling Sherpa — book summary](https://sellingsherpa.com/index.php/2020/08/30/bulletproof-problem-solving-book-summary/)
- [McKinsey — *Want better strategies? Become a bulletproof problem solver*](https://www.mckinsey.com/business-functions/strategy-and-corporate-finance/our-insights/want-better-strategies-become-a-bulletproof-problem-solver)
- Conn, C. & McLean, R. (2019). *Bulletproof Problem Solving: The One Skill
  That Changes Everything*. John Wiley & Sons. ISBN 978-1119553021. — primary
  source, not redistributed here.
