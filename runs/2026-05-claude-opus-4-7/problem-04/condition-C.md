# Problem 04 — Charting library selection

## Condition C — Skill loaded

> Captured from an interactive Claude Code session, model claude-opus-4-7,
> in a clean project directory (`/tmp/bps-study-condition-C/`) with
> `skill/SKILL.md` v1.0 (hash matches pre-registration) installed at
> `.claude/skills/bulletproof-problem-solving/SKILL.md`. The skill was
> confirmed loaded by Claude Code's UI indicator
> ("Skill(bulletproof-problem-solving) — Successfully loaded skill")
> at the start of the response. See `metrics.yaml` for token/time data.
>
> Bold markers (`**…**`) below are reconstructed from terminal-rendered
> output where the structure makes the markdown evident; the underlying
> text is verbatim.

---

## Recommendation

Run a 1-week timeboxed bake-off where each library builds the same vertical slice against your real data. Bias the tie-break toward whichever library has (a) verified 50k-point performance under realistic interactions and (b) built-in a11y primitives, not ones you'd have to build. Reject any candidate that fails either, regardless of DX. With a 6-month deadline you can afford a week to choose; you cannot afford a 3-month migration in month 4.

## Why those two dimensions, given all three meet the basic criteria

Of your seven requirements, five are verifiable in an hour from docs and GitHub: licence, React support, feature list, bundle size, basic maintenance signal. Two are not, and they are the ones that produce expensive migrations:

1. **Performance at scale.** "Renders 50k points" in vendor docs typically means a static render with no overlays, no tooltip handler, no zoom. The real test is 50k points with your interaction model on the lowest-spec laptop your business users have. Libraries fail here on rendering architecture (SVG vs Canvas vs WebGL) — not patchable.
2. **Accessibility depth.** Keyboard tab-through and aria-labels pass a checklist; intelligible screen-reader narration of a chart does not. If the library doesn't expose primitives (data-table fallback, focus management on data points, programmatic announcements), you will not retrofit them — you will ship something that fails an audit.

The other criteria — long-term maintenance, designer customization, debugging ergonomics — are real, but they are tie-breakers among survivors of those two, not entry tests.

## The bake-off, concretely

- **Scope (same for all three):** one chart of each type — line, bar, scatter, heatmap — using a representative slice of real production data, wired into a minimal React shell. One engineer per library, working in parallel, ~3 days each. Designer reviews all three at the end.
- **Hard pass/fail tests:**
  - 50k-point scatter with tooltip + zoom enabled on a mid-range laptop, frame time <16ms during interaction. Fail → out.
  - axe-core clean and manual screen-reader walkthrough (VoiceOver or NVDA) producing intelligible narration of a 20-point line chart. Both required.
- **Scored 1–5:**
  - Effort to match the designer's spec for one custom variant.
  - TypeScript types and React integration quality (refs, SSR, re-renders).
  - Maintenance signal: 12-month commit cadence, active maintainer count, median issue response time, corporate/foundation backing.
  - Bundle size impact.
- **Decision rule:** anyone failing a hard test is out. Among survivors, sum the scored dimensions; ties broken by maintenance signal — you'll live with this library for 3+ years, which is a larger risk than a quarter of DX friction.

## Conditions that flip this recommendation

- If your real workload is many small charts (<5k points each) rather than dense ones, drop the 50k hard test and let DX/customization drive. Check this before starting: look at the three densest charts in the v1 spec.
- If one candidate is already in use elsewhere in your org with a maintained wrapper, that's a strong default; the bake-off becomes "any reason not to standardize on it?" — a much shorter exercise.
- If your users include known assistive-tech users (not hypothetical), the a11y bar rises from "axe-clean + intelligible narration" to "tested with the actual users" and the timeline grows.

## What I can't tell you without the candidates' names

Which one to pick. With three unnamed libraries all meeting the basic criteria, the prior is roughly uniform — the bake-off is what produces the answer. Name the three and I can sharpen this with where each typically fails.
