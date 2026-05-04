# Problem 01 — SaaS free-tier decision

## Condition C — Skill loaded

> Captured from an interactive Claude Code session, model claude-opus-4-7,
> in `/tmp/bps-study-condition-C/` with `skill/SKILL.md` v1.0 (hash
> matches pre-registration: c37850fa10821095d960e144864ddd72993fa673d58c77fe3abe8211c8a53f4d).
> Skill confirmed loaded by Claude Code UI:
> "Skill(bulletproof-problem-solving) — Successfully loaded skill".
>
> Bold markers (`**…**`) reconstructed from terminal-rendered output;
> underlying text is verbatim.

---

## Recommendation

**Don't approve the free tier as proposed.** Use the two weeks to run a diagnostic that resolves the disagreement, then either reject it or ship a deliberately narrower experiment. The CEO/CFO disagreement is downstream of a missing fact — current trial→paid conversion — which determines whether a free tier is the right fix at all. Deciding before that fact is on the table is how you ship the wrong design and find out 9 months later.

## Why this, not "yes" or "no"

1. **The current design has a structural flaw the CFO is right to flag.** A 5-user / 3-project free tier sits directly next to a $29/seat Starter. Five users at Starter is $145/month — a price band low enough that the same self-serve buyer who would today swipe a card will instead stay free indefinitely. Free→paid math at 2–6% is the gross benchmark; the net number after Starter cannibalization can easily be negative. The CEO's TOFU thesis is real but the lever as drawn taxes the bottom paid tier to fund it.

2. **The team doesn't know which funnel stage is actually broken.** "We need top-of-funnel growth" is a hypothesis, not a diagnosis. If trial signup volume is healthy and trial→paid conversion is below segment median (~15–25% for SMB B2B SaaS), the funnel is stuck at conversion — and a free tier makes it worse by giving stuck users a permanent place to sit. If signups are scarce, free tier might help, but content/SEO, integrations, and partnerships are usually cheaper TOFU levers and should be priced against it.

3. **NRR of 108% is the quiet signal.** It's fine, not great. Best-in-class PLG-led PM tools sit at 115–125%+. Adding a free tier without a clear expansion path (free → Team $79, not free → Starter $29) compounds dilution: more accounts that never expand, in a base that already isn't expanding fast enough.

4. **Free tiers are operationally hard to retract.** Once shipped, removing it is a brand event. The asymmetry argues for a reversible experiment, not a permanent SKU change voted on in a 2-week window.

## What to do in the two weeks

Reframe the deliverable from "decision on free tier" to "decision-quality brief." Three workstreams, parallel, owned by Product/Finance/GTM respectively:

- **Funnel diagnostic (Product + Data).** Current trial signup volume, trial→paid conversion by cohort and tier, time-to-first-value, drop-off points. Output: is the constraint TOFU or conversion?
- **Unit-economics model (CFO).** Per-free-account fully-loaded cost (infra, support, CSM touch), expected free→paid by tier mix, cannibalization elasticity (what % of new free signups would have bought Starter at $29). Run at 2%, 4%, 6% conversion. Output: marginal LTV-net-of-CAC vs status quo.
- **Competitive + design teardown (Product).** What free-tier ceilings do Asana, Monday, ClickUp, Notion, Linear use, and how do they gate to which paid tier? Output: a redesigned free tier (likely tighter — e.g., 3 users / unlimited projects but feature-gated to Team-$79 not Starter-$29) that doesn't cannibalize the bottom.

## What the leadership team should decide at the end of two weeks

Three branches, pre-committed:

- **If conversion is healthy (≥18%) and signups are constrained:** approve a redesigned, narrower free tier as a 90-day geo- or segment-gated experiment, with kill criteria stated in advance (Starter MRR decline >X%, or free→paid <3% by day 60).
- **If conversion is the constraint:** reject the free tier; reallocate the energy to onboarding/activation work. Revisit in 2 quarters.
- **If the data is ambiguous:** default to no — the burden of proof for a permanent SKU change should sit with the proposer, and "ambiguous" doesn't clear it.

## Conditions that would flip this recommendation

- Signups are demonstrably capacity-constrained (CAC rising sharply, paid channels saturated) AND a redesigned free tier converts to Team-$79 not Starter-$29.
- Competitive teardown shows a free tier is table-stakes for category consideration in their segment and the absence is measurably costing pipeline.
- The CEO's actual goal is positioning for the next fundraise (logo count, not ARR quality), in which case the trade-off is being made on a different axis and should be named as such.

## How to run the meeting

The CEO, CFO, and VP Product disagree because they're optimizing for different things (growth, margin, neutral). Don't try to resolve that with debate — resolve it with a shared scorecard built in week one (TOFU volume, conversion rate, cannibalization %, NRR impact, payback period), then let the week-two data move the scorecard. The decision becomes mechanical once everyone agreed on the scorecard before seeing the numbers.
