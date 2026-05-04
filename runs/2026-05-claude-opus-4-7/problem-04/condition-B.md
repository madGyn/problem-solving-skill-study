# Problem 04 — Charting library selection

## Condition B — Framework inline (no skill)

> Captured verbatim from a fresh Claude Code subagent session, model
> claude-opus-4-7, 0 tool uses, no file access. The seven-step framework
> description (paraphrased, content of `framework/seven-steps.md` minus
> meta sections) was provided inline in the prompt as a reference.
> See `metrics.yaml` for token/time data and pilot deviations.

---

# Charting Library Selection — Recommendation

## Recommended outcome: **Apache ECharts** (with a fallback to **Plotly.js** if licensing or bundle size becomes a blocker)

For a 4-engineer team shipping a v1 in 6 months to internal business users, with chart types that include heatmaps and dataset sizes up to 50k points, ECharts is the lowest-risk choice among the three typical finalists in this space (Recharts, Apache ECharts, Plotly.js). Recharts is elegant but struggles past ~5–10k points and has no native heatmap; Plotly.js handles the data volume and chart variety but ships a heavy bundle and the MIT-licensed core is paired with a commercial extension story that some teams find muddying. ECharts gives you all four chart types out of the box, Canvas + WebGL rendering that handles 50k points comfortably, mature accessibility hooks (ARIA decal patterns, keyboard nav via `aria` config), Apache 2.0 licence, and a maintainer base (Apache Foundation + ByteDance) that gives the strongest long-term-maintenance signal of the three.

The remainder of this note is the selection process I'd recommend the team follow to confirm or overturn that recommendation in roughly **5 working days**, before committing.

---

## Selection process (one week, time-boxed)

### Day 1 — Lock the decision criteria, weighted

Before touching any library, write down the criteria with weights agreed by the lead engineer + designer. Suggested split:

| Criterion | Weight | Why |
|---|---|---|
| Performance at 50k points (real data, not demos) | 25% | Hardest to fix later; library-level constraint |
| Accessibility (keyboard + SR, audited, not claimed) | 20% | Internal business users, likely compliance need |
| Chart-type coverage incl. heatmap | 15% | Heatmap is the differentiator across candidates |
| Long-term maintenance signal | 15% | 6-month v1 implies multi-year lifetime |
| React integration ergonomics | 10% | Affects velocity of the 4 engineers |
| Licence (permissive, no copyleft, no dual-licence trap) | 10% | Hard constraint, but binary |
| Bundle size / TTI impact | 5% | Internal tool — less critical than for public web |

Agree the weights *before* seeing benchmarks. This is the single most important step — it's what stops the evaluation from being driven by whoever demos most prettily.

### Day 2 — Spike: build the same chart in all three

One engineer per candidate (3 of the 4), same afternoon, same dataset:
- One line chart, one bar, one scatter at **50k real points**, one heatmap.
- Wired into a throwaway React shell.
- Tooltip + zoom enabled.
- Output: a screen-recording, a bundle-size number, a "did the engineer want to throw the laptop" qualitative score.

This is the knock-out round. Anything that can't render 50k points at interactive frame rates on a mid-spec laptop is out, regardless of how nice the API is.

### Day 3 — Accessibility audit on the survivors

Don't trust the marketing page. For each surviving candidate:
- Tab through the chart with the keyboard. Can you reach data points? Can you read values?
- Run it through NVDA or VoiceOver on the scatter and heatmap specifically (heatmap is where most libraries fail accessibility).
- Check whether ARIA labels are auto-generated or require manual config per chart.

Score 0/1/2 per chart type. A library that needs hand-rolled ARIA on every chart is a hidden tax across a 6-month build.

### Day 4 — Maintenance and licence due diligence

For each survivor, pull and record:
- GitHub: commits in last 90 days, open-vs-closed issue ratio, time-to-first-response on recent issues, number of maintainers with commits in last year.
- Releases in last 24 months — is there a steady cadence or a single hero?
- Licence file — read it, don't just trust the badge. Watch for "free for non-commercial" carve-outs in extensions.
- Major dependents (who else ships this in production?).

### Day 5 — Score, decide, document

Apply the Day-1 weights to the Day-2-to-4 scores. The winner should be obvious; if it isn't, the criteria weren't sharp enough — go back to Day 1, don't fudge it.

Write a one-page decision record: criteria, scores, choice, **and the conditions under which we'd revisit** (e.g. "if v1 user research surfaces a need for 3D plots or geographic maps, re-evaluate Plotly").

---

## Why I'd bet on ECharts before the spike runs

- **50k points**: ECharts' Canvas renderer with `large: true` and `progressive` rendering handles this comfortably; Plotly's WebGL traces also handle it; Recharts (SVG-based, like Victory and Nivo) does not.
- **Heatmap**: First-class in ECharts, first-class in Plotly, requires a third-party add-on for Recharts.
- **Accessibility**: ECharts ships an `aria` config with decal patterns for colour-blind users and auto-generated chart descriptions — the most thought-through of the three out of the box.
- **Licence**: Apache 2.0 — cleanest of the three for internal commercial use.
- **Maintenance**: Apache top-level project + active corporate backing; lower bus-factor risk than a single-vendor library.
- **React**: `echarts-for-react` is thin and well-maintained; the team won't fight the wrapper.

The one place I'd genuinely worry is **API ergonomics**: ECharts is config-object-driven rather than component-driven, which can feel un-React-like. That's why the Day-2 spike matters — if the team comes out of it actively disliking the API, prefer Plotly.js even at the cost of bundle size, because a library the team resents will slow the 6-month delivery more than any technical limitation will.

---

## Next actions for you

1. This week: get Day-1 weights agreed and signed off (you, designer, one senior engineer). 30 minutes.
2. Block 3 engineers for one afternoon for the Day-2 spike. Dataset must be real, not synthetic.
3. Decide by end of next week, lock the choice in an ADR, and don't reopen it before v1 ships unless one of the documented revisit conditions fires.

Happy to review the spike outputs or the decision record before it's locked in if useful.
