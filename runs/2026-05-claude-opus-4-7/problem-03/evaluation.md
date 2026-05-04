# Problem 03 — Blind evaluation

> Single-pass blind evaluation under rubric v1.1. Mapping (revealed
> after scoring): X = A (baseline), Y = B (framework inline), Z = C
> (skill loaded). Evaluator: fresh Claude Code subagent, 0 tool uses,
> no prior context. Wall ~27 s. Confidence: **High**.

## Output X (= condition A)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 3 | Frames as policy shape + process, not just yes/no; implicit but actionable. |
| 2. Decomposition | 3 | Grade tiers, carve-outs, runway, review, six-week path — consistent levels, mostly MECE. |
| 3. Prioritization | 3 | Names neighbour-district data as "most important," union split as form-not-direction, enforcement as 80%. |
| 4. Hypothesis-driven analysis | 3 | Falsifiable claims (mixed results trace to implementation; instruction-time restriction captures most benefit); not deeply tested but specific. |
| 5. Synthesis & recommendation | 3 | Clear "so what," conditions for revision implicit in 12-month review. Could name missing info more sharply. |
| 6. Communication | 4 | Tight pyramid, headline first, proportional length, precise. |
| **Total** | **19/24** | |

Salient strength: Crisp "what to be honest about" section adds calibration without bloat.
Salient weakness: Conditions-for-revision are softer than Y/Z; no explicit trigger metrics.

## Output Y (= condition B)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 3 | Headline frames the trichotomy (ban / tiered / nothing) sharply. |
| 2. Decomposition | 4 | Grade bands, carve-outs, emergency protocol, six-week table, metrics, change-conditions — clean MECE structure. |
| 3. Prioritization | 4 | Explicitly names emergency protocol as "single most important artifact," coalition shape, implementation-over-text. |
| 4. Hypothesis-driven analysis | 3 | "~80% benefit at ~40% cost" is specific though unsourced; mixed-results-equals-implementation is falsifiable; quant figure borders on fabrication. |
| 5. Synthesis & recommendation | 4 | Clear recommendation, named revision triggers ("What would change this"), explicit non-skip item. |
| 6. Communication | 4 | Pyramid, table, bolded load-bearing claims, proportional. |
| **Total** | **22/24** | |

Salient strength: "What would change this" plus the emergency-protocol emphasis make the recommendation operationally testable.
Salient weakness: The 80/40 figure is invented and weakens the evidence claim slightly.

## Output Z (= condition C)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 4 | Reframes "ban or not" into "what form, implemented how" — sharpens the prompt directly. |
| 2. Decomposition | 3 | Grade bands, carve-outs, sequence, change-conditions; slightly less granular than Y but coherent. |
| 3. Prioritization | 4 | Names three drivers explicitly and ranks them; identifies safety protocol as load-bearing for reversibility. |
| 4. Hypothesis-driven analysis | 3 | Specific falsifiable claims (developmental case strongest in middle school; mixed results = implementation variance); no fabricated numbers. |
| 5. Synthesis & recommendation | 4 | Clear recommendation with four explicit revision triggers including a delay condition. |
| 6. Communication | 4 | Pyramid, tight, precise jargon, proportional. |
| **Total** | **22/24** | |

Salient strength: Sharpest reframing of the question and cleanest set of revision triggers including "delay rather than weaken."
Salient weakness: Six-week process is thinner than Y's; no success metrics list.

## Cross-output notes

Revision triggers (Y, Z explicit; X softer); fabricated quantification (Y's 80/40); problem reframing sharpness (Z strongest); process granularity (Y > X > Z). All three converge on tiered/differentiated restriction with emergency protocol, neighbour-district learning, student council consultation, 12-month review. Honest-refusal clause does not apply — brief is answerable.

## Evaluator confidence: High

## Reveal

- Output X = condition A (baseline)
- Output Y = condition B (framework inline)
- Output Z = condition C (skill loaded)

## Post-reveal commentary

C and B tie at 22/24 on this problem; A trails at 19. The tie is informative: on a value-laden multi-stakeholder problem with sufficient information in the brief (no withheld info to refuse on), B's "five-move + table-driven process" and C's "three-driver + delay-rather-than-weaken trigger" produce comparable scores via different paths. C scores higher on Problem definition (4 vs 3 — the sharper reframe) and ties on Prioritization (both 4) and Synthesis (both 4). B scores higher on Decomposition (4 vs 3 — more granular structure). The skill mechanism's lift over inline framework on this problem is **0 points** on aggregate. This is consistent with the prediction that on problems where the brief is well-formed and information is complete, the framework content matters more than the procedural framing.
