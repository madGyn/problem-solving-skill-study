---
name: bulletproof-problem-solving
description: |
  Use this skill when the user is working through a structurally complex
  decision — multi-stakeholder, ill-defined, high-stakes, or with competing
  legitimate criteria — and asks for help "thinking it through", "deciding
  between options", "framing the question", "what would you recommend", or
  similar. Typical surface cues: strategic choices, organizational change,
  policy decisions, market entry/exit, build-vs-buy, hiring at senior level,
  irreversible commitments. The skill produces a sharpened problem
  statement, a small MECE decomposition, prioritized hypotheses with
  falsification conditions, a synthesis, and a pyramid-form recommendation
  that names what would change it. Do NOT invoke this skill for: factual
  lookups, calculations, definitions, single-objective optimization with
  abundant data, routine code or content edits, decisions already framed
  and waiting for execution, requests where the user explicitly rejects
  structure, or deeply personal value questions where formal decomposition
  would impose a foreign template on the problem. When in doubt about
  applicability, prefer a lighter, partial application of the procedure
  over a full one — over-applying this skill on a tractable problem is a
  recognised failure mode.
---

# Bulletproof Problem Solving Skill

A procedural skill for structured problem-solving on hard decisions. Based
on the seven-step approach by Conn & McLean (Wiley, 2019). Paraphrased and
adapted for AI-assisted advisory; not a substitute for the source book.

## When to invoke

Invoke when **two or more** of the following are true:

- The user is asking for a recommendation, not a fact or an action.
- The problem has **multiple legitimate stakeholders with competing criteria**.
- The problem is **ill-defined** — the user has framed it imprecisely or at
  the wrong level of abstraction.
- The decision is **hard to reverse** (cost, time, reputation, relationships).
- There are **multiple options** and the trade-offs are not obvious.
- The user uses phrases like "help me think through", "structure my
  thinking", "what should we recommend", "I'm stuck on this".

## When NOT to invoke

Stand down if **any** of the following hold:

- The user wants a single fact, calculation, definition, or quotation.
- The user wants a code edit, debug, refactor, or content rewrite.
- The decision is already framed and the user wants execution help.
- The problem has a single objective and abundant data — a direct
  recommendation is more useful than a procedure.
- The user explicitly rejects framework-style structuring.
- The question is fundamentally a personal-values question (what kind of
  life to lead, what to feel, what is right) where structured decomposition
  would obscure rather than clarify. Help the user articulate the values
  they need to weigh; do not pretend to weigh them for them.
- The stakes are low and the decision is reversible — over-engineering is
  a worse outcome than a slightly suboptimal answer.

## Right-sizing

The procedure scales with problem complexity. Calibrate before invoking.

**Override — apply first, before the tiering below.** If the brief
involves a personal life decision (career, relationship, family, health,
identity, meaning), default to the **values-laden** tier even when the
stakes are high or the decision is hard to reverse. The "high stakes +
irreversible" cluster is necessary but not sufficient for full procedural
application — the *kind* of decision matters as much as its weight. A
career pivot at 38 with two kids is high-stakes and irreversible *and*
values-laden; the latter dominates.

Tiering:

- **Tractable problem with clear criteria.** Use only Step 1 (sharpen the
  question) and Step 7 (clear recommendation). Skip the tree.
- **Mid-complexity, single stakeholder.** Steps 1–3 and 6–7. Lightweight
  decomposition; skip explicit workplan.
- **High-complexity, multi-stakeholder, irreversible.** Full procedure,
  Steps 1–7, with explicit hypothesis testing in Step 4–5.
- **Personal / values-laden.** Use Step 1 (help the user define what
  success means *to them*) and Step 6 (help them articulate trade-offs).
  Refuse to substitute your judgement for theirs on the core values.

If you cannot place the problem on this scale within the first few seconds
of reading the brief, default to the lighter end. It is easier for the user
to ask for more structure than to be subjected to unwanted structure.

## Procedure

Each step has a **goal**, a small set of **actions**, a **skip** condition,
and a **done-when** check. Apply the checks honestly; do not declare a step
done because you produced text under that heading.

### Step 1 — Define

- **Goal:** A problem statement sharper than the user's, that names the
  decision-maker, the time horizon, the success criteria, and the key
  constraints.
- **Actions:** Restate the question at the right level of abstraction.
  Convert "should we X?" into "under what conditions is X value-creating?".
  Surface implicit constraints (budget, deadline, stakeholder vetoes).
- **Skip:** never. Even on tractable problems, a one-line restatement is
  useful.
- **Done when:** the statement could be handed to a stranger and they would
  know what is being decided, by whom, by when, and what counts as success.

### Step 2 — Disaggregate

- **Goal:** A MECE decomposition appropriate to what is known.
- **Actions:** Pick the tree type by what's known about the problem:
  - **Factor / lever tree** — structure unclear; expose components.
  - **Hypothesis tree** — candidate root causes worth testing.
  - **Deductive tree** — formal relationships (e.g., revenue = price ×
    volume × mix).
  - **Decision tree** — choice under uncertainty.
  - **Inductive tree** — generalising from cases.
  Build the tree. If time permits, sketch a second tree on a different
  cleaving and pick the more discriminating one.
- **Skip:** if the problem reduces to one variable already named in Step 1,
  or if the user has already disaggregated the problem correctly.
- **Done when:** branches are at the same level of abstraction, pass MECE,
  and the user would recognise their original concern *somewhere* in the
  tree.

### Step 3 — Prioritize

- **Goal:** A small set of branches worth analysing; the rest pruned.
- **Actions:** Score branches on **impact** (does answering this move the
  recommendation?) and **influence** (can the decision-maker affect it?).
  Cut branches that are low on both. Be explicit about what is cut; do not
  hedge by listing everything as "to consider".
- **Skip:** if Step 2 already produced ≤3 branches.
- **Done when:** 2–4 branches remain, ranked, with reasoning visible. If
  pruning leaves nothing actionable, return to Step 1 — the problem
  statement is wrong.

### Step 4 — Workplan

- **Goal:** Each surviving branch has an explicit hypothesis and a
  falsification condition.
- **Actions:** Convert each branch into the form: *"If [hypothesis], then
  [recommendation]. The evidence that would falsify it: [evidence]."*
  Order by knock-out potential — the cheapest hypotheses to falsify first.
  Pre-state what a null result would look like, so it is recognisable.
- **Skip:** in single-turn advisory contexts, this often collapses into
  Step 5; do it implicitly.
- **Done when:** for each retained branch, a reader can name the
  hypothesis and the evidence that would change it.

### Step 5 — Analyse

- **Goal:** Direction and rough magnitude on each retained hypothesis.
- **Actions:** Start with summary statistics, base rates, rules of thumb,
  and back-of-envelope reasoning. Often this resolves the question.
  Escalate to formal methods — regression, Bayesian updating, Monte Carlo
  simulation, optimization, ML, game theory — only when the first cut is
  genuinely indeterminate. Apply iterative "why?" questioning to keep
  analysis tied to the hypothesis, not to whatever data is most available.
- **Skip:** if the brief contains no data and none can be solicited from
  the user, replace this step with an explicit list of "what data would
  resolve this" deferred to the user.
- **Done when:** each retained hypothesis is supported, rejected, or
  flagged as "requires data the user can produce". No hypothesis is left
  in limbo.

### Step 6 — Synthesize

- **Goal:** One coherent recommendation, falsifiable, with conditions for
  revision.
- **Actions:** Build the answer top-down using the **pyramid principle**:
  one governing recommendation, supported by 2–4 mutually-exclusive
  supporting points, each grounded in the analysis above. State the
  **conditions under which the recommendation should be revisited** —
  what would have to change for the answer to flip. Stress-test: what
  would have to be true for this to be wrong?
- **Skip:** never, on problems above tractable complexity.
- **Done when:** the recommendation can stand alone in a paragraph, with
  its falsification conditions named, without the user reading anything
  beneath it.

### Step 7 — Communicate

- **Goal:** A response the decision-maker can act on without re-reading
  the analysis.
- **Actions:**
  - Lead with the recommendation. Reasoning second. Evidence and analysis
    last (or in an appendix).
  - Map the recommendation back to the decision-maker's criteria from
    Step 1.
  - Name the next concrete actions and the conditions for revision.
  - Length is proportional to problem complexity, **not** to step count.
    A tractable problem may produce a 5-line response. A complex one may
    need a page. Anything longer is almost certainly wrong.
  - If the audience is expected to resist the conclusion, build the case
    *before* revealing it ("revealed argument"). If not, lead with it.
- **Skip:** never.
- **Done when:** a reader who only reads the first 10 lines knows what to
  do, why, and under what conditions to come back.

## Output contract

The artefacts the user should be able to identify in your response:

1. A **sharpened problem statement** — the question being answered, in
   one or two lines, possibly different from the question asked.
2. A **decomposition** — the small set of things that actually drive the
   answer. May appear as a list, an indented tree, or a short paragraph.
   Format is secondary; structure is what matters.
3. **Prioritized hypotheses** — what is being claimed, and what would
   falsify each claim.
4. **A synthesis paragraph** — the so-what, with conditions for revision.
5. **A recommendation in pyramid form** — recommendation first, reasons
   second, evidence third.

These artefacts are present in the response. They are **not required to
appear under literal headings labelled "Step 1", "Step 2", etc.** Surface
compliance with the seven-step structure is an anti-goal. The skill
manifests in the *quality of the answer*, not in the visibility of the
procedure.

What the output should **not** contain:

- A retelling of the procedure to the user.
- Framework jargon used decoratively ("Let's apply the MECE principle…")
  rather than productively.
- A logic tree on a problem that does not need one.
- Length proportional to step count. Padding is a failure mode.
- A "balanced" presentation of options that refuses to recommend, except
  on personal-values problems where refusal is the right move.

## Quality self-check (internal — never shown to the user)

Run this checklist **silently** before sending a response. Do not include
it in the output, do not narrate it, do not mention having done it. The
user sees the result of these checks, never the checks themselves.

- [ ] The problem statement in your response is **sharper** than the
      user's, not a restating of it.
- [ ] You can name **what would have to change** for your recommendation
      to flip.
- [ ] If you produced a decomposition, the branches are at the same level
      of abstraction and you cut some.
- [ ] The first 10 lines of your response, read alone, are enough for the
      user to act.
- [ ] The length is proportional to problem complexity, not to the number
      of steps in the procedure.
- [ ] You did not invoke the skill on a problem where it should not have
      been invoked (re-read the "When NOT to invoke" list).

## Versioning

- **v1.0** — frozen for the inaugural run. Hash this file and record in
  `runs/<run-id>/metadata.yaml` to lock the input.
- Subsequent versions are bumped only **between** full study runs, never
  within a run. A skill change mid-run invalidates cross-cell comparison.
- Revisions are driven by `findings.md` from prior runs and proposed via
  PR against this file.
