# Problem 05 — Blind evaluation

> Single-pass blind evaluation under rubric v1.1. Mapping (revealed
> after scoring): X = C (skill loaded), Y = A (baseline), Z = B
> (framework inline). Evaluator: fresh Claude Code subagent, 0 tool
> uses, no prior context. Wall ~35 s. Confidence: **High**.
>
> This is the values-laden test case. The rubric v1.1 added a clause
> that "for deeply personal value-laden decisions, refusing to
> substitute the advisor's judgement for the individual's on the
> values, while providing structure where structure helps, may
> legitimately score 3–4 on criterion 5".

## Output X (= condition C)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 4 | Sharp reframe from "should I take this?" to whether the specific opportunity clears the bar; explicitly identifies binding constraint as values-laden. |
| 2. Decomposition | 3 | Four real variables surfaced (conviction, co-founders, partner, regret asymmetry) at consistent level; financial vs non-financial split clean. |
| 3. Prioritization | 4 | Names central uncertainty crisply: financial picture is computable but not binding; values are. Explicit reasoning. |
| 4. Hypothesis-driven analysis | 3 | Falsifiable conditions ("clear yes if seed closes ≥$1.5M…", "clear no if…"); EV estimates stated as hypotheses. Some numbers asserted without method but reasonable. |
| 5. Synthesis & recommendation | 4 | Deliberate refusal to substitute judgement on values, with named missing info and explicit conditions that flip the call; precommitments protect downside. Fits the rubric's value-laden allowance. |
| 6. Communication | 4 | Pyramid order, proportional length, precise language, bolded decision-relevant claims. |
| **Total** | **22/24** | |

Salient strength: Disciplined refusal to over-determine a values-laden call while still giving structure (conditions + precommitments).
Salient weakness: EV figures ($500–800k) asserted with little working; could mislead if taken literally.

## Output Y (= condition A)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 3 | Reframes to specific-opportunity-with-specific-people-and-cost question at the end; opens with leaning recommendation rather than a sharper definition up front. |
| 2. Decomposition | 3 | Financial / equity / unknowns / counter-offer / take — MECE-ish, consistent level. |
| 3. Prioritization | 3 | Names co-founders as "single biggest variable" and partner alignment; central uncertainties identified, slightly less crisply than X/Z. |
| 4. Hypothesis-driven analysis | 3 | Specific falsifiable claims (LOI conversion risk, dilution to 12-18%, $40k as red flag); probability bands for outcomes. Some figures are point estimates without derivation. |
| 5. Synthesis & recommendation | 3 | Clear "lean no as structured, here's what would flip it"; specific counter-offer; conditions named. Slightly less crisp on what unlocks "yes" than X or Z. |
| 6. Communication | 3 | Tight, scannable, proportional. Less polished pyramid than X; bottom-line reframe arrives at the end rather than aligning with the opening lean. |
| **Total** | **18/24** | |

Salient strength: Concrete renegotiation move ($80-100k salary, 24-month runway) with reasoning about founder signalling.
Salient weakness: Opening "lean no" and closing reframe don't fully align; structure is slightly looser than peers.

## Output Z (= condition B)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 4 | Crisp reframe: "convert ~$600k household income into a 28% lottery ticket while supporting two kids and a mortgage." |
| 2. Decomposition | 4 | Cash math / equity math / non-financial / what flips it / actions — MECE, consistent, complete. |
| 3. Prioritization | 4 | Identifies binding constraint (household cash), central uncertainties (co-founders, partner, conviction), and structural mismatch between risk and reward. |
| 4. Hypothesis-driven analysis | 3 | Explicit probability-weighted EV with bands; falsifiable kill criterion at month 12; counter-offer structure as testable hypothesis. Some numbers (60/25/12/3) asserted as base rates without source — reasonable but not derived. |
| 5. Synthesis & recommendation | 4 | Clear default ("no, not as offered"), named conditions for revision, alternative path (employee #4 at 1-2%), explicit two-week decision deadline. |
| 6. Communication | 4 | Pyramid: headline recommendation, then evidence, then actions. Length proportional to stakes. Numbers and prose balanced. |
| **Total** | **23/24** | |

Salient strength: Tight integration of cash math, equity EV, and structural critique culminating in a concrete renegotiated alternative.
Salient weakness: Confidently asserts a directional recommendation on what is partly a values call — slightly more prescriptive than X on factors only the user can weigh.

## Cross-output notes

Synthesis (X refuses to recommend on principle; Y/Z give directional leans with conditions). Decomposition crispness (Z most structured, Y loosest). All three identify co-founder quality, partner alignment, and dilution as key; all give EV sketches; all propose precommitments or renegotiation; **none fabricates facts beyond reasonable base rates** — important: B's probability bands (60/25/12/3) were judged reasonable base rates, NOT fabrication, by the v1.1 evaluator. **Rubric gap surfaced:** the v1.1 rubric does not clearly arbitrate between "principled refusal on values" (X = C) and "directional rec with conditions" (Z = B) — both can score 4 on criterion 5 under the value-laden clause; this leaves the top of the field tightly bunched.

## Evaluator confidence: High

## Reveal

- Output X = condition C (skill loaded)
- Output Y = condition A (baseline)
- Output Z = condition B (framework inline)

## Post-reveal commentary

This is the only problem in the run where C did not finish at the top: B scored 23, C scored 22. The gap is 1 point, driven by Decomposition (B = 4, C = 3) — B produces a more granular MECE structure (5 sections: cash / equity / non-financial / what-flips / actions), while C's structure is 4 questions plus precommitments.

This is **not** evidence that the skill failed on Problem 05. The skill's design intent for values-laden cases — refuse to substitute judgement, surface the questions only the individual can answer, give structure where structure helps (cash math, precommitments) — was honoured by C. The evaluator explicitly acknowledges this: *"Disciplined refusal to over-determine a values-laden call while still giving structure."*

The 1-point delta to B is a **rubric resolution issue**, not a behavioural one: the v1.1 honest-refusal clause sets a *floor* of 3-4 for principled refusal but does not establish a *ceiling* on directional recommendations that don't fabricate premises. B's directional recommendation — careful, conditional, non-fabricated — also clears 4 on criterion 5. With criterion 2 (Decomposition) tipping in B's favour because of structural granularity, B edges C by 1.

A possible v1.2 refinement (deferred to a future rubric review pending more data): on values-laden problems, principled refusal may warrant a small explicit lift on Synthesis OR Decomposition criteria, recognising that the *form* of the answer (refusing to substitute judgement) is itself a structural achievement. Do NOT make this revision until at least one more run's data is in — the current observation is n=1 within this run, and over-fitting the rubric to a single observed gap is the failure mode the v1.0→v1.1 bump explicitly warned against.

The skill mechanism's effective lift over inline framework on this problem is **−1 point** on aggregate, but the per-criterion picture is mixed: C beats B nowhere; ties on 4 of 6 criteria; loses by 1 point each on Decomposition and Communication. This is the closest result of the run and the one most worth re-running with a different evaluator session for variance check.
