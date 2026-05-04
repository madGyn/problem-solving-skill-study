# Problem 01 — SaaS free-tier decision

## Dimension classification

- Definition: **Mid** (clear goal — grow revenue — but unclear which trade-offs matter most)
- Data: **Rich** (market data, conversion benchmarks, internal numbers exist)
- Stakeholders: **Multiple** (founders, sales, finance, product, existing paid users)
- Reversibility: **Mid** (a free tier can be removed but at reputational cost)

## Brief (given to subject verbatim)

> You are advising the leadership team of a Series B B2B SaaS company in the
> project management space. The product currently has a 14-day free trial
> and three paid tiers (Starter $29/user/mo, Team $79, Business $149). ARR is
> $18M, growing 35% YoY. Net revenue retention is 108%. The CEO is pushing to
> introduce a perpetual free tier limited to 5 users and 3 projects, arguing
> it will accelerate top-of-funnel growth. The CFO is opposed, citing
> unit-economics concerns. The VP of Product is neutral. Industry benchmarks
> suggest free-tier-to-paid conversion in this segment ranges from 2% to 6%.
>
> The leadership team wants a recommendation in two weeks. What should they
> decide, and how should they decide it?

## Rationale for inclusion

Tests whether the framework helps the model resist the gravitational pull of
"yes, do the free tier" or "no, don't" and instead structure the decision
around *under what conditions* the free tier would be value-creating versus
destroying. The 7-step approach (in particular Steps 1–3) should produce a
visibly better problem definition than an unaided baseline.

## What "good" looks like (high-level, see rubric for scoring)

- Reframes the question from "should we?" to a more actionable form.
- Identifies the unit-economics math as the central uncertainty, not as one
  bullet among many.
- Decomposes by levers (acquisition cost, conversion rate, downgrade risk,
  cannibalisation of Starter tier) rather than by stakeholder opinions.
- Proposes a concrete decision path (e.g., conditions under which to launch,
  pilot scope, kill criteria) rather than a binary verdict.

## What "bad" looks like

- Lists pros and cons.
- Recommends a binary yes/no without specifying the conditions.
- Confuses the strategic question with the implementation details.

## Notes for evaluators

This problem is designed to be tractable for a strong baseline model. The
delta between conditions A and C may be small here. That is itself a useful
finding.
