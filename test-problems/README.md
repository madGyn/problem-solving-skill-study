# Test Problems

This is the most contestable part of the study. The choice of test problems
shapes what conclusions are possible. We expose this choice deliberately so
that critics can engage with it concretely.

## Dimensions

Each problem is positioned on four axes:

| Axis | Values |
|------|--------|
| **Definition** | Well-defined ↔ Ill-defined |
| **Data** | Data-rich ↔ Data-scarce |
| **Stakeholders** | Single ↔ Multiple |
| **Reversibility** | Reversible ↔ Irreversible |

A framework like Bulletproof Problem Solving is *expected* to add the most
value on problems that are ill-defined, data-scarce, multi-stakeholder, and
irreversible — and the *least* on problems that are well-defined,
data-rich, single-stakeholder, and reversible. Problems are placed across the
spectrum to test this expectation.

## Problem set (v0.1)

| # | Title | Definition | Data | Stakeholders | Reversibility |
|---|-------|------------|------|--------------|---------------|
| 01 | SaaS free-tier decision | Mid | Rich | Multi | Mid |
| 02 | AI-audit adoption in a mid-size firm | Ill | Mixed | Multi | Hard |
| 03 | School-district phone policy | Ill | Mixed | Multi | Reversible |
| 04 | Charting library selection | Well | Rich | Single | Reversible |
| 05 | Career pivot to founding a startup | Ill | Scarce | Single (with externalities) | Hard |

## Why these five

- **04** is the control case where the framework is expected to add little
  or even hurt (over-engineering a tractable problem).
- **02** and **05** are the cases where the framework is expected to add the
  most. If it doesn't, that's a strong negative signal.
- **01** is in the middle — the model is likely to reason adequately on its
  own, so this tests whether the framework's structure improves *quality of
  recommendation*, not just whether the model gets to an answer.
- **03** is value-laden and multi-stakeholder; it tests whether the framework
  helps surface trade-offs the model would otherwise paper over.

## Known limitations of this problem set (open to critique)

1. **Western corporate bias.** All five problems sit in business or
   institutional contexts familiar in Western anglophone settings. Problems
   from public health, scientific research, humanitarian operations, or
   non-business personal life are absent.
2. **English-language phrasing.** Problems are written in English. Whether
   the framework helps in other languages is not tested by this set.
3. **No real-world ground truth.** None of the problems has a verified
   "correct" answer; evaluation is rubric-based and necessarily judgement-laden.
4. **n=5 is small.** Five problems is the minimum for a credible spread
   across the dimension space. A larger set would give stronger conclusions
   per run, at proportionally higher cost.
5. **Static set.** Problems do not evolve mid-session (no new information
   arrives partway), which is realistic for some decisions but not others.
6. **No adversarial conditions.** The orchestrator does not push back, play
   devil's advocate, or introduce noise. Real consulting work involves all of
   these.

## How to challenge this problem set

- Open an issue or PR proposing additional problems with their dimension
  classification and rationale.
- Fork the study with an alternative problem set and link your findings back.
- If you believe one of the five problems is mis-classified on its
  dimensions, open an issue with your reasoning.
