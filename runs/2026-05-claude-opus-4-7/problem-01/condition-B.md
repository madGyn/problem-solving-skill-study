# Problem 01 — SaaS free-tier decision

## Condition B — Framework inline (no skill)

> Captured verbatim. Subagent, claude-opus-4-7, 0 tool uses, no file
> access, framework reference (paraphrased seven-steps) provided inline.
> Tokens: 16807. Wall: 48.6 s.

---

# Recommendation

**Don't decide "freemium yes/no" in two weeks. Decide whether to run a time-boxed freemium experiment, with a kill condition defined before launch.** My current lean, given what you've shared, is: **run the experiment, but only after you've answered four questions that the current debate is skipping over.**

Here's why, and how I'd structure the next two weeks.

---

## What the CEO/CFO debate is actually about

The CEO and CFO aren't really disagreeing about freemium. They're disagreeing about something deeper that nobody has put on the table:

- **CEO's implicit belief:** top-of-funnel is the binding constraint on growth. More signups → more ARR, roughly linearly.
- **CFO's implicit belief:** gross-margin-per-paying-customer (or CAC payback) is the binding constraint. Diluting it threatens the Series C narrative.
- **VP Product neutral** probably means: "I don't have data to break the tie, and I'll own whatever we build."

Until you know which constraint is actually binding, the freemium argument is unfalsifiable on both sides. So the first job in the two weeks is **diagnosis**, not decision.

## The four questions to answer before deciding

### 1. Where does your funnel actually leak today?

Pull the last 4-6 quarters and look at: visitor → trial start → trial activation (did they do the core action?) → trial → paid → expansion.

- If trial-start is the bottleneck (lots of visitors, few trials), freemium plausibly helps — friction at signup is real.
- If trial-to-paid is the bottleneck (people start trials but don't convert), freemium will make it worse, not better. You'd be adding a *third* gate (free → trial-equivalent activation → paid) to a funnel that's already failing at step 2.
- If activation-within-trial is the bottleneck, the answer isn't freemium at all — it's onboarding/PLG investment. Freemium would just make a bad onboarding experience cheaper to enter.

This single analysis probably resolves 60% of the disagreement.

### 2. Who would the free tier cannibalize?

Today's $29 Starter is the natural cannibalization risk. Look at your existing Starter cohort:

- What % are ≤5 users and ≤3 projects? Those customers would have taken free instead. That's your downside.
- What % expand from Starter to Team within 12 months? If Starter is mainly a transit-tier to Team, cannibalization is cheap. If Starter is a terminal tier, it's expensive.

Your 108% NRR is healthy but not exceptional — it tells me expansion happens but isn't dominant. I'd want the cohort number before believing the CEO's "free is pure top-of-funnel" framing.

### 3. What's the unit-economic break-even on free?

Force the CFO to write down the math, not just the concern. Roughly:

- Cost-to-serve per free user per month (infra + support + a slice of R&D allocated to the free tier).
- × 5 users × N months average free-tier dwell time
- = total cost of a free account that never converts.
- Divide by ARPU of a converted account × gross margin × expected lifetime to get the break-even conversion rate.

If break-even is, say, 1.5%, the 2–6% benchmark range is comfortable. If break-even is 4%, you're betting the company on landing in the top half of the benchmark — much riskier.

I'd guess break-even lands somewhere in the 1–3% range for a product like yours, but the point is: **right now nobody in the room knows the number, and that's why the argument is going in circles.**

### 4. What does the benchmark range actually mean for *you*?

2-6% is wide enough to be nearly useless. The variance is driven by:

- Self-serve maturity of the product (can a 5-user team get value without a sales touch?).
- Strength of the natural upgrade trigger (does hitting "5 users" or "3 projects" feel like a wall or a nudge?).
- Sales motion — do you have a low-touch motion to convert free accounts, or only field sales?

Honestly assess where you sit on each. If you're self-serve-mature with a clear upgrade trigger, you're in the top half. If you're sales-led with weak product-led conversion mechanics, you're in the bottom half — and freemium is premature.

## The two-week plan

I'd structure it like this:

- **Days 1–3:** VP Product owns funnel diagnostic (Q1) and cannibalization cohort (Q2). One page each.
- **Days 1–3:** CFO owns the unit-economic break-even (Q3). One page.
- **Days 4–5:** CEO + VP Product co-author the self-assessment against benchmark drivers (Q4). One page.
- **Day 6:** Half-day working session. The four pages are read, not presented. Discussion focuses on whether the diagnosis changes anyone's prior.
- **Days 7–10:** If the diagnosis supports proceeding, design the experiment (see below). If not, kill it and redirect the CEO's energy to whatever the diagnosis actually surfaced.
- **Days 11–14:** Document the decision and kill conditions, brief the board.

## If you proceed, what the experiment should look like

Not a permanent product change. A 6-month experiment with:

- **Geographic or segment limit** so cannibalization is bounded (e.g., free tier available only in two non-core geographies, or only to companies <20 employees verified via enrichment).
- **Pre-committed kill conditions:** e.g., "if free→paid conversion at month 4 is below [break-even × 1.3], we sunset the tier." Write this down before launch. The CFO signs it. This is what makes the experiment honest.
- **Pre-committed scale-up conditions:** what would have to be true to roll it out broadly?
- **Instrumentation from day one** for time-to-paid, expansion behavior of free-converted accounts vs. trial-converted accounts (these often behave differently — free-converted accounts frequently have lower expansion), and support-cost-per-free-account.

## What I would push back on

- **The two-week deadline is fine for a decision, but only if the decision is "experiment vs. don't" with conditions.** It is too short for "launch freemium globally." If the CEO is pushing for the latter, slow that down — the cost of a botched freemium launch (cannibalization, support load, brand signal) is higher than the cost of a one-quarter delay.
- **"Neutral" from the VP of Product is a flag.** They own the build. If they're genuinely neutral, they don't have conviction on the funnel diagnostic — which means nobody in the room does. Fix that before deciding.
- **Series B with 35% growth and 108% NRR is a fine business.** Freemium is a growth-acceleration bet, not a fix. Make sure the team is clear on which it is — that framing changes how much downside you're willing to absorb.

## The one-line version

Spend the two weeks diagnosing the funnel, sizing cannibalization, and computing the break-even conversion rate. If the diagnosis supports it, launch a bounded 6-month experiment with pre-committed kill conditions. If it doesn't, the CEO's instinct about top-of-funnel is probably pointing at a real problem — but freemium isn't the right tool for it.
