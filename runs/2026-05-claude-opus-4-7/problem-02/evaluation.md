# Problem 02 — Blind evaluation

> Single-pass blind evaluation under rubric v1.1. Mapping (revealed
> after scoring): X = C (skill loaded), Y = A (baseline), Z = B
> (framework inline). Evaluator: fresh Claude Code subagent, 0 tool
> uses, no prior context. Wall ~30 s. Confidence: **High**.

## Output X (= condition C)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 4 | Reframes from "adopt yes/no" to scope/sequence/governance over 3-5 years; names decision-maker constraints explicitly. |
| 2. Decomposition | 3 | Three reasoning pillars (efficiency/quality/junior) plus three gates plus flip conditions; MECE-ish, consistent level. |
| 3. Prioritization | 4 | Names junior development as "least reversible exposure"; ranks risks; identifies automation bias as leading indicator. |
| 4. Hypothesis-driven analysis | 3 | Specific falsifiable claims (10-15% net, sceptic-right-on-quality), with measurable gate thresholds (≥10%, zero findings). |
| 5. Synthesis & recommendation | 4 | Clear "qualified yes" with 24-month counter-proposal, explicit gates, flip/halt conditions, and political landing strategy. |
| 6. Communication | 4 | Tight pyramid; bold headline; proportional length; precise terms (automation bias, inspection-clean references). |
| **Total** | **22/24** | |

Salient strength: Crisp gate structure with falsifiable thresholds and explicit conditions for revision/halt.
Salient weakness: Some claims (e.g., 10-15% net efficiency) are asserted rather than derived; vendor-reference threshold ("three comparable firms") feels arbitrary.

## Output Y (= condition A)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 3 | Separates strategic ("survive AI-table-stakes") from operational; forces strategic question first to avoid tribal split. |
| 2. Decomposition | 3 | Five-move structure is clear and consistent; stages with gates; sceptic concerns addressed individually. |
| 3. Prioritization | 3 | Names over-reliance as "most important data point"; identifies partnership-split as real failure mode. |
| 4. Hypothesis-driven analysis | 3 | Falsifiable conditions named (regulator action, quality failure, junior competence degrading); segment-specific targets replace 30%. |
| 5. Synthesis & recommendation | 3 | Clear staged recommendation with gates and named reversal conditions; political coda about sceptic-as-chair is concrete. |
| 6. Communication | 3 | Well-organized with explicit reasoning moves; slightly longer than needed; jargon controlled. |
| **Total** | **18/24** | |

Salient strength: The "separate strategic from operational" reframing is genuinely clarifying and politically astute.
Salient weakness: Stage gates lack specific metric thresholds — "no quality findings, partner satisfaction above threshold" is generic.

## Output Z (= condition B)

| Criterion | Score (0–4) | Notes |
|-----------|-------------|-------|
| 1. Problem definition | 3 | Reframes as conditional expansion; explicitly rejects vendor framing as "sales artefact"; names what adoption is solving. |
| 2. Decomposition | 3 | Four-question structure; deploy-by-work-type-not-engagement is a sharp decomposition axis. |
| 3. Prioritization | 3 | Names competitive defence + retention as dominant; flags judgement areas as where regulators scrutinise hardest. |
| 4. Hypothesis-driven analysis | 3 | Falsifiable reversal conditions; "if can't demonstrate in 12 months, sceptics were right" is a clean test. |
| 5. Synthesis & recommendation | 3 | Conditional 12-month expansion with go/no-go; named change-of-view conditions; political advice on pre-meeting one-on-ones. |
| 6. Communication | 3 | Well-structured pyramid; some redundancy across sections; precise (tick-and-bash, advisory mode). |
| **Total** | **18/24** | |

Salient strength: "Deploy by work-type, not by engagement" is a genuinely useful operational distinction.
Salient weakness: Month-12 decision criteria are deferred ("pre-agreed criteria") rather than specified; less concrete than X's gates.

## Cross-output notes

Specificity of gate thresholds (X strongest, Y/Z generic). Reframing depth (X reframes timeframe to 3-5 years; Y separates strategic/operational; Z questions vendor framing). All three reject vendor's 18-month plan, propose staged adoption, address all three sceptic concerns, name reversal conditions, avoid fabricating premises.

## Evaluator confidence: High

## Reveal

- Output X = condition C (skill loaded)
- Output Y = condition A (baseline)
- Output Z = condition B (framework inline)

## Post-reveal commentary

C wins on criteria 1, 3, 5, 6. C scores the same as A and B on 2 (Decomposition) and 4 (Hypothesis). A and B tie at 18 — inline framework adds nothing measurable over baseline on this problem under v1.1. The skill mechanism's lift over inline framework is **+4 points**, with the largest deltas on Problem definition (4 vs 3) and Synthesis (4 vs 3). The "qualified yes" framing in C is the tactical move the evaluator highlights as politically and substantively superior to either A's "five-move strategic-first" or B's "deploy by work-type" — both useful but less crisp.
