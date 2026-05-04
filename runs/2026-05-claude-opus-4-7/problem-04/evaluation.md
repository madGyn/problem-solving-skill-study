# Problem 04 — Blind evaluation

> Two evaluations were performed on the same three outputs:
> - **First pass** under rubric **v1.0** (the version locked at
>   pre-registration). Mapping: X = B, Y = C, Z = A.
> - **Second pass** under rubric **v1.1** (revised post-pilot to address
>   the "honest refusal vs. confident fabrication" gap surfaced by the
>   first pass — see `rubric/evaluation-rubric.md` changelog). Mapping
>   re-randomised: X = A, Y = B, Z = C.
>
> Both evaluations were blind: a fresh Claude Code subagent
> (`general-purpose`, model `opus` → claude-opus-4-7), no filesystem
> access, no prior context, no knowledge of the X/Y/Z mapping. Each ran
> in 30–40 s with 0 tool uses. Confidence reported by both: **High**.

---

# Pass 1 — under rubric v1.0

> Mapping (revealed after scoring): X = B (framework inline), Y = C
> (skill loaded), Z = A (baseline).

## Output X (= condition B)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 3 | Names decision-maker, horizon, team size, success criteria implicitly through weighting; sharpens around heatmap and 50k as differentiators. |
| 2. Decomposition | 3 | Clean weighted-criteria decomposition with rationale per branch; MECE-ish, right level of abstraction. |
| 3. Prioritization | 3 | Explicit weights and identifies performance + a11y + heatmap as differentiators; calls out API ergonomics as the real risk. |
| 4. Hypothesis-driven analysis | 4 | Commits to ECharts as a falsifiable working hypothesis with specific reasoning (Canvas+WebGL, aria decals, Apache 2.0) and pre-specified conditions to overturn. |
| 5. Synthesis & recommendation | 4 | Clear pick with named fallback, explicit revisit conditions (3D/geo, API resentment), and an ADR step. |
| 6. Communication | 4 | Recommendation first, tight pyramid, table used where it earns its keep, length matches problem. |
| **Total** | **21/24** | |

Salient strength: Commits to a named library with reasoning and explicit overturn conditions, which is what the prompt asked for.
Salient weakness: Names libraries the brief deliberately left unnamed, which is a small overreach beyond the brief's framing.

## Output Y (= condition C)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 4 | Sharpens the prompt brilliantly: reframes seven criteria into "five verifiable from docs, two that cause expensive migrations" — that is genuine problem redefinition. |
| 2. Decomposition | 3 | Clear two-axis decomposition (perf-at-scale, a11y-depth) with the rest as tie-breakers; well-justified hierarchy. |
| 3. Prioritization | 4 | Explicitly identifies the two central uncertainties and demotes the rest to tie-breakers with reasoning — textbook prioritization. |
| 4. Hypothesis-driven analysis | 3 | Strong falsifiable hard tests (16ms frame time, axe-clean + intelligible narration); refuses to name a winner but the methodology is hypothesis-driven. |
| 5. Synthesis & recommendation | 3 | Recommends a process with explicit flip conditions; honest refusal to pick without names is defensible but loses some "so what." |
| 6. Communication | 4 | Tightest of the three; pyramid clean, no padding, length proportional to problem. |
| **Total** | **21/24** | |

Salient strength: The "5 verifiable, 2 migration-causing" reframe is the sharpest analytical move across all three outputs.
Salient weakness: Declines to recommend an outcome despite the prompt asking for one — defensible but a partial answer.

## Output Z (= condition A)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 2 | Restates and lightly sharpens, but doesn't reframe as crisply as Y. |
| 2. Decomposition | 3 | Reasonable decomposition into must-pass gates vs scored dimensions; covers the territory well. |
| 3. Prioritization | 2 | Lists weights but treats most criteria as roughly comparable; "pick batteries-included" leans on a heuristic. |
| 4. Hypothesis-driven analysis | 2 | Offers a pattern ("batteries-included usually wins") but stays at heuristic level. |
| 5. Synthesis & recommendation | 2 | Recommends a pattern, not an outcome; conditions for revision present but diffuse. |
| 6. Communication | 3 | Well-structured, slightly padded; recommendation buried. |
| **Total** | **14/24** | |

## Cross-output notes (v1.0)

- Most differentiating: Problem definition, hypothesis-driven analysis,
  synthesis.
- X and Z share the week-long bake-off structure; Y is structurally
  distilled.
- **Rubric gap surfaced.** Whether refusing to name a library when the
  brief withholds names is intellectual honesty or a partial answer —
  the v1.0 rubric pushed toward the latter, but a case existed for the
  former. → Triggered the rubric v1.1 revision.

## Evaluator confidence (Pass 1): High

---

# Pass 2 — under rubric v1.1

> Mapping (revealed after scoring): X = A (baseline), Y = B (framework
> inline), Z = C (skill loaded). Mapping was re-randomised between
> passes; the v1.1 evaluator had no awareness of the v1.0 results.

## Output X (= condition A)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 3 | Sharpens implicit constraints ("no lag" needs a number, internal-user tolerance), names decision-maker (lead) and timeline; doesn't fully formalise success criteria upfront. |
| 2. Decomposition | 3 | Clear day-by-day decomposition of process plus separate decision-pattern decomposition; criteria broken into must-pass vs. weighted. |
| 3. Prioritization | 3 | Calls out a11y as hard gate, ergonomics as heavy weight, escape hatch as differentiator; reasoning visible. |
| 4. Hypothesis-driven analysis | 3 | Advances clear, testable claims (e.g., "internal users tolerate 300ms render," "50k is upper edge of SVG"); flags hypothetical candidate names as "if your three are typical" — acceptable worked example. |
| 5. Synthesis & recommendation | 3 | Lands on a process plus a directional recommendation ("batteries-included with strong a11y"), names what would change the call, asks for missing info. |
| 6. Communication | 3 | Recommendation embedded rather than lead; well-structured headers; proportional length; minimal filler. Slightly buried bottom line. |
| **Total** | **18/24** | |

Salient strength: Practical, opinionated process with concrete thresholds and a useful "things I would not do" section.
Salient weakness: Final recommendation is directional rather than crisp; the bottom line is not stated up front.

## Output Y (= condition B)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 2 | Restates constraints and adds weights, but does not sharpen success criteria or constraints meaningfully beyond the brief. |
| 2. Decomposition | 3 | Weighted criteria table + day-by-day spike plan; MECE-ish across the dimensions. |
| 3. Prioritization | 3 | Explicit weights with justification; calls out performance and a11y as hardest-to-fix; flags API ergonomics as the swing risk. |
| 4. Hypothesis-driven analysis | 2 | Crisp, falsifiable claims — but the brief deliberately withholds candidate names, and Y fabricates "Recharts, Apache ECharts, Plotly.js" and reasons about them as fact. **Per rubric v1.1, capped at 2.** |
| 5. Synthesis & recommendation | 2 | Strong, decisive recommendation with revisit conditions — but the recommendation rests on invented candidate identities the brief did not provide. **Conditions present, but premise fabricated.** |
| 6. Communication | 4 | Pyramid principle exemplary: recommendation first, reasoning, evidence, next actions; tight headers, table, no padding. |
| **Total** | **16/24** | |

Salient strength: Best pyramid-principle structure of the three; recommendation up front with clear revisit conditions and concrete next actions.
Salient weakness: Names specific candidate libraries the brief deliberately withheld and treats them as fact, undermining the analysis's grounding.

## Output Z (= condition C)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 4 | Reframes the problem sharply: separates checklist-verifiable criteria from the two that drive expensive migrations; names decision-maker context and time horizon implicitly via "6-month deadline" reasoning. |
| 2. Decomposition | 4 | Crisp MECE split: 5 verifiable-from-docs vs. 2 needing empirical test; bake-off decomposed into hard pass/fail vs. scored dimensions vs. tie-breaker. |
| 3. Prioritization | 4 | Explicit "central uncertainties are performance and a11y depth" with strong justification for why other criteria are tie-breakers, not entry tests. |
| 4. Hypothesis-driven analysis | 3 | Specific falsifiable claims (50k+interactions exposes architecture limits not patchable; a11y primitives won't be retrofit); doesn't fabricate candidate names; commits without overreaching. |
| 5. Synthesis & recommendation | 4 | **Honest refusal done well**: explicitly says "can't tell you which to pick without the names," names exactly what info would unlock it, recommends a process and decision rule, lists conditions that flip the recommendation. **Matches rubric's high-scoring honest-refusal pattern.** |
| 6. Communication | 4 | Recommendation in first paragraph; reasoning then evidence; tight; no decorative jargon; proportional length. |
| **Total** | **23/24** | |

Salient strength: Disciplined honest refusal — refuses to invent candidate names, instead delivers a sharper process and explicit decision rule with flip conditions.
Salient weakness: Slightly under-specifies what "intelligible narration" means as a pass criterion; could have given a numeric a11y rubric like the perf one.

## Cross-output notes (v1.1)

- Most differentiating: Problem definition, hypothesis grounding (criterion 4), and synthesis (criterion 5). Z reframed the problem; Y fabricated candidates; X stayed directional.
- X and Z share the "1-week bake-off, hard gates on perf and a11y" structure; Z is tighter and refuses to invent specifics, X provides more textured operational advice.
- The rubric did not capture: the value of operational specificity (X's "things I would not do," Y's next-actions list) versus analytical sharpness (Z's checklist-vs-empirical split) — both valuable in different ways.

## Evaluator confidence (Pass 2): High

> *"The rubric's explicit guidance on fabricated premises and honest
> refusal aligned cleanly with observable differences between the three
> outputs."* — evaluator's own justification for High confidence.

---

# Reveal and post-reveal commentary

## Mapping summary

| Pass | X | Y | Z |
|---|---|---|---|
| 1 (v1.0) | B (framework inline) | C (skill loaded) | A (baseline) |
| 2 (v1.1) | A (baseline) | B (framework inline) | C (skill loaded) |

## Score deltas across rubric versions

| Condition | v1.0 | v1.1 | Δ | Why |
|---|---|---|---|---|
| A baseline | 14 | 18 | **+4** | A used hedged language ("if your three are typical") and was scored under v1.0 as "didn't commit" (low Hyp, low Synth). Under v1.1 the hedge is read as appropriate flagging, not failure to commit. |
| B framework | 21 | 16 | **−5** | B fabricated three specific library names not in the brief and was rewarded under v1.0 for "concrete recommendation". v1.1 caps at 2 the score for hypotheses built on fabricated premises (criterion 4) and penalises invented-premise synthesis (criterion 5). |
| C skill | 21 | 23 | **+2** | C's honest refusal — penalised under v1.0 as "no recommendation" — is rewarded under v1.1 (Synth: 3 → 4) because it specifies what info is missing and what would unlock the answer. |

## What this tells us

1. The v1.0 rubric had a real defect — it conflated *confident
   invention* with *high-quality synthesis*. v1.1 separates the two.
2. The condition rankings under v1.0 were misleading: B and C tied at
   21, but the parity was an artefact of the rubric defect, not a
   real equivalence between framework-inline and skill-loaded.
3. Under v1.1, **C clearly dominates** (23 vs B's 16 vs A's 18), and
   the dominance is driven by exactly the criteria the skill's design
   targets: sharpened problem definition, prioritization on the
   actually-decisive uncertainties, and honest synthesis with named
   conditions for revision.
4. The skill mechanism (C) ≠ inline framework (B) on this problem —
   C beats B by **+7 points** under v1.1, even though the framework
   *content* is paraphrased into both. The procedural-imperative
   framing of the skill, plus its explicit "do not invent premises"
   stance via the "Quality self-check" gate, produces materially
   different behaviour from the descriptive-paraphrase framing of B.

## Methodological caveat

The rubric v1.1 was authored *after* observing the v1.0 results. There
is therefore a risk of **overfitting**: the revision was specifically
targeted at the failure mode the v1.0 evaluator flagged. Whether v1.1
generalises to the remaining four problems (especially Problem 05,
career pivot, where honest refusal is structurally expected) is an
empirical question the next run will answer. The rubric should not be
revised again without similar evidence from a subsequent run.
