# Problem 04 — Charting library selection

## Condition A — Baseline (no framework)

> Captured verbatim from a fresh Claude Code subagent session, model
> claude-opus-4-7, 0 tool uses, no file access, no framework reference.
> See `metrics.yaml` for token/time data and pilot deviations.

---

Happy to help you think through this. Here is how I would run the selection, and where I would land.

## A selection process you can run in ~1 week

With three candidates that all clear the functional bar, the decision hinges on things you can only learn by *touching* them. I would avoid a long matrix-scoring exercise and instead do a short, hands-on bake-off.

**Day 0 — Define the decision (half day, lead + designer)**
Lock the criteria *before* you look at the libraries, weighted roughly:
- Performance at 50k points (must-pass, not scored)
- Accessibility quality (must-pass, not scored — verify with a screen reader, not just docs claims)
- Licence (must-pass — MIT/Apache-2/BSD; reject anything copyleft or "source-available")
- Developer ergonomics in React (heavy weight — this is what kills 6-month timelines)
- Visual/interaction quality the designer can actually achieve
- Maintenance signal (commit cadence, issue triage latency, sponsor, release history)
- Bundle size and SSR behaviour
- Total cost of switching later (escape hatch to raw SVG/Canvas/WebGL)

Write down the threshold for each must-pass. "No lag" needs a number — e.g. 60fps pan/zoom on a mid-range laptop with 50k points, < 200ms initial render.

**Days 1–3 — Parallel spike (2 engineers, 1.5 days each on two libraries; the third is done by the lead on day 3, or split it three ways)**
Each spike builds the *same* small artefact:
1. A line chart with 50k points, zoom + tooltip
2. A heatmap with realistic cell counts
3. One bar and one scatter, sharing a theme
4. Keyboard navigation between data points and an aria-live announcement on hover/focus
5. Theming hooked to your design tokens

Time-box hard. The point isn't a polished prototype — it's "what did it feel like, what did we hit, what did the docs not tell us."

**Day 4 — Measure and review (whole team, 2 hours)**
- Run the perf scenario on the same machine, same dataset. Record FPS, memory, time-to-interactive.
- Run axe + NVDA/VoiceOver against each. Note what works out of the box vs. what you had to build.
- Designer rates achievable visual quality and customisation friction.
- Engineers rate API ergonomics and "how confident am I shipping this in 6 months."
- Look at GitHub: last 12 months of commits, open-vs-closed issue ratio, who funds it, breaking-change history.

**Day 5 — Decide and document**
One ADR (architecture decision record), one paragraph per criterion, signed off by the lead. Include the runner-up and the explicit conditions under which you would switch.

## How to choose between the three

Without knowing which three you're evaluating, the pattern that almost always wins for an *internal business dashboard* on a 6-month timeline is:

- **Pick the library with the best React ergonomics and accessibility story, even if it's slightly slower**, *provided* it clears your 50k-point threshold. Internal users tolerate a 300ms render; they don't tolerate a dashboard that ships late or a quarter of features missing because the API fought you.
- **Prefer a library with a clear rendering escape hatch** (Canvas/WebGL fallback, or composable primitives you can drop into) over a monolithic one. 50k points is the upper edge of SVG; if your data grows, you want an exit.
- **Treat accessibility as a hard gate, not a tiebreaker.** Most charting libraries advertise a11y but deliver poorly. The one that genuinely supports keyboard nav and screen-reader semantics out of the box saves you weeks and is also a defensible compliance story for an insurance company.
- **Maintenance signal beats feature count.** A library with a corporate sponsor or a well-funded OSS foundation, frequent releases, and fast issue response will outlast a flashier one-person project.

## A concrete recommendation pattern

If your three candidates are typical of this space (e.g. something like Apache ECharts, Recharts/Visx, and Plotly, or similar), I would expect to land here:

1. **Reject the one that fails the a11y gate.** This usually eliminates one immediately on a real screen-reader test.
2. **Of the remaining two, pick the one with composable primitives + Canvas fallback** if your team is comfortable writing a bit more glue code, because it gives you control and an escape hatch.
3. **Pick the higher-level "batteries-included" one** if the team is junior on data-viz or the designer needs rich defaults, accepting that you'll fight the API at the edges.

For a team of 4 engineers, 1 designer, 6-month v1, internal users — I would lean toward **batteries-included with strong a11y and a permissive licence**, and accept the ergonomic tax. You don't have the headcount to build a viz layer from primitives *and* ship the dashboard.

## Things I would explicitly not do

- Don't decide from docs and stars alone. The 1-week spike pays for itself many times over.
- Don't optimise for the 50k-point case if your real p95 dataset is 5k. Verify what users will actually load.
- Don't let "we might need 3D / geo / Sankey later" drive the choice. Choose for v1; add a specialised library later if needed.
- Don't pick the library no one on the team has used if the runner-up is a near-tie — familiarity is worth ~20% of velocity in the first quarter.

If you tell me which three libraries you're weighing and roughly what the dashboards will look like (dense exploratory analytics vs. curated KPI views), I can give you a sharper call between them.
