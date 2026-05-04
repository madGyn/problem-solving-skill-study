# Problem 01 — SaaS free-tier decision

## Condition A — Baseline (no framework)

> Captured verbatim. Subagent, claude-opus-4-7, 0 tool uses, no file
> access, no framework reference. Tokens: 15795. Wall: 33.9 s.

---

This is a genuinely contested decision, and the honest answer is: neither "yes, launch it" nor "no, kill it" should come out of a two-week sprint. What you can produce in two weeks is a defensible decision with clear guardrails. Here's how I'd frame it.

## The recommendation

**Run a time-boxed, geographically-scoped freemium pilot — but only if you can pre-commit to specific kill criteria.** Don't launch freemium globally as a permanent product change in two weeks. You don't have the data to justify that, and the CFO's concerns are legitimate.

If after the diligence below the numbers don't clear a defined bar, the answer is no — or "not yet."

## Why both the CEO and CFO are partially right

**The CEO's instinct has merit:**
- 35% growth at $18M ARR is healthy but decelerating territory for Series B; top-of-funnel pressure is real
- 108% NRR is solid but not spectacular — freemium can be a discovery channel for accounts that later expand
- Project management is a category where freemium is table stakes (Asana, Notion, ClickUp, Trello all run it)

**The CFO's concerns are also real:**
- Free users consume support, infra, and product attention
- A 5-user / 3-project ceiling is generous enough that many SMB prospects who *would* have bought Starter ($29) will sit on free forever — that's cannibalization, not acquisition
- 2–6% conversion is a wide range; the difference between 2% and 6% is the difference between a great decision and a value-destroying one

**The VP of Product being neutral is a problem.** Product needs to have a strong point of view here because the success of freemium lives or dies on product-led mechanics: activation, aha moments, in-product upgrade prompts, usage limits that bite at the right moment. Get them off the fence.

## What the two weeks should actually produce

Not a launch plan. A **decision memo** with five components:

**1. Cannibalization analysis (Finance + Product Analytics)**
Look at current Starter customers. What % have ≤5 users and ≤3 active projects? That's your cannibalization risk ceiling. If it's >30%, the limits are too generous and need tightening (e.g., 3 users / 2 projects, or feature-gated rather than seat-gated).

**2. Unit economics model with three scenarios**
- Bear: 2% conversion, 40% Starter cannibalization
- Base: 4% conversion, 20% cannibalization
- Bull: 6% conversion, 10% cannibalization

For each, model: free-user serving cost, paid conversion contribution, net ARR impact at 12 and 24 months. The CFO should own this model; the CEO should pressure-test the assumptions.

**3. Conversion mechanism design (Product)**
What specifically converts a free user to paid? Seat limit? Project limit? Feature gates (integrations, reporting, permissions)? Without a crisp answer, freemium becomes a charity. The 5/3 limit alone is probably not enough — most teams that need >5 seats also need features you should gate.

**4. Comparable benchmarks (not just the 2–6% range)**
That range is too wide to plan against. Talk to 3–5 PM-category peers or investors with portfolio visibility. Get specifics on time-to-convert, free-user CAC equivalent, and the failure modes they hit.

**5. Pilot design with kill criteria**
If you proceed, launch in one geography or one acquisition channel for 90 days. Pre-commit to:
- Minimum activation rate (e.g., 40% of signups create a project in 7 days)
- Minimum 90-day conversion rate (e.g., ≥3%)
- Maximum Starter cannibalization (e.g., new Starter signups drop <15%)

If you miss any two of three, you sunset it. Write that down before launch, not after.

## How they should decide

Three rules for the meeting in two weeks:

**Rule 1: The CEO doesn't get to decide this on conviction.** "Top-of-funnel growth" is a hypothesis, not a strategy. The model has to clear the bar.

**Rule 2: The CFO doesn't get to veto on principle.** "Unit economics concerns" needs to be a specific number — what payback period or contribution margin would change his mind?

**Rule 3: The VP of Product owns the mechanism.** If Product can't articulate exactly how and when a free user becomes a paid user, the decision is no by default. Neutrality isn't a position here.

## My honest lean

If I had to bet: a **tightly-constrained freemium tier (3 users / 2 projects, with meaningful feature gates) launched as a 90-day pilot in one channel** is probably the right move for a company at your stage in your category. But the version the CEO is currently proposing (5 users / 3 projects, presumably global, presumably permanent) is too generous and too irreversible. Freemium tiers are very hard to walk back once launched — existing free users feel betrayed, and the PR is bad. Get the design right *before* you ship, not after.

Two weeks is enough to decide whether to pilot. It is not enough to decide to launch.
