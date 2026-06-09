# Levo · Visual Cues

Internal visual explainers and mockups for Levo logic. Open any file in a browser to walk through it.

> Live version: [`index.html`](index.html) (GitHub Pages).

Two kinds of pages live here:

- **Explainers** — interactive, logic-faithful ports of real Levo code. You poke at inputs and watch
  which rule fires. Built per the [interactive-explainer-guide](.claude/interactive-explainer-guide/SKILL.md) skill.
- **Visualizers** — static mockups / dashboards that show the *shape* of a UI or data, not live logic.

## Explainers

Interactive walk-throughs of real logic (`explainers/<area>/…`).

| Explainer | Area | Description |
| --- | --- | --- |
| [Which page does a user see?](explainers/builder/page-serving.html) | Builder | Interactive port of page-variant selection — country variant vs language localization, with a tiebreak game. |

## Visualizers

Static mockups and dashboards (`visualizers/<area>/…`).

| Visualizer | Area | Description |
| --- | --- | --- |
| [Popup Insights — Dashboard](visualizers/insights/dashboard-popup.html) | Insights | Static mockup of the popup insights dashboard — KPI cards, leaderboard, conversion funnel and trigger breakdown. |
