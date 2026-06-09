# CLAUDE.md — rules for the Levo Visual Cues repo

This repo holds **self-contained HTML pages** that explain Levo logic and show Levo UI, used for
internal demos. It's a private working repo that's public only so GitHub Pages can serve it. There
is **no build step or generator** — the indexes are maintained by hand, so keeping them in sync is
your job whenever you touch a page.

## Two types — decide first

- **Explainer** (`explainers/…`) — interactive, **logic-faithful** port of real Levo code. The
  reader pokes at inputs and watches which rule fires. To *build* one, follow the
  **`interactive-explainer-guide`** skill (`.claude/interactive-explainer-guide/SKILL.md`) — it has
  the four non-negotiables, the three-act structure, the visual standard, and the explainer header.
- **Visualizer** (`visualizers/…`) — static **mockup / dashboard** showing the shape of a UI or
  data. No live logic, no faithful port required.

If there's a real algorithm the reader should understand by playing → explainer. If you're showing
what a screen/report looks like → visualizer.

## The model

- **One page = one self-contained HTML file.** Inline CSS + SVG + JS only. No external assets, no
  CDN, no frameworks. It must render by opening the file directly with no network.
- **Type is the top folder, product area is the second folder:**

  ```
  <type>/<product-area>/<section>-<topic>.html
  ```

  - `<type>` = `explainers` or `visualizers`.
  - `<product-area>` = top-level area of Levo (`insights`, `builder`, `campaigns`, …).
  - `<section>` = the surface within it (`dashboard`, `page-serving`, `targeting`, …).
  - `<topic>` = the specific thing, when needed (`trigger-rules`, `conversion-logic`, …).

  All lowercase, kebab-case, no dates/spaces/underscores. ~2–4 words; name the subject, not the
  format (no `-mockup`, `-v2`, `-final`). Don't repeat the type or area in the filename — the folders
  encode them. **Areas grow organically** — add a new `<product-area>` folder only when none fits.

  Examples:
  - `explainers/builder/page-serving.html`        → Explainer › Builder › Page serving
  - `visualizers/insights/dashboard-popup.html`   → Visualizer › Insights › Popup dashboard

- **Two hand-maintained indexes** that must always match what's on disk, both grouped by type
  (Explainers section, Visualizers section), each entry tagged with its product area:
  - `index.html` — the GitHub Pages landing page (card grid).
  - `index.md` — the same catalogue as tables.

## Every page must carry the standard metadata header

Right after `<!DOCTYPE html>`, before `<html>`. Same field set/order for both types; only the banner
and the source line differ. Bump `Version` + `Updated` whenever you change a page.

- **Explainer header** (`LEVO · INTERACTIVE EXPLAINER`): defined in the skill; see
  `explainers/builder/page-serving.html`. Its source line names the **code files it ports**.
- **Visualizer header** (`LEVO · VISUALIZER`): use this template, modeled on
  `visualizers/insights/dashboard-popup.html`. Its source line names the **data source** (or says
  it's illustrative):

  ```html
  <!--
  ═══════════════════════════════════════════════════════════════════════════════
   LEVO · VISUALIZER  —  STANDARD HEADER v1
   (Copy this block, replace the values, keep the field set and order identical.)
  ═══════════════════════════════════════════════════════════════════════════════
   Title       : <one line>
   Topic       : <e.g. Popup Performance & Conversion Analytics>
   Category    : Visualizer (static mockup)
   Module      : <e.g. Insights — Popups dashboard>
   Status      : Static mockup — illustrates the intended shape; not wired to live data
   Version     : 1.0
   Created     : <YYYY-MM-DD>          Updated : <YYYY-MM-DD>
   Owner       : <name>
   Audience    : Product · Design · Engineering

   Data source (this page is a MOCKUP; figures illustrate shape, not a live feed):
     • <what's real, if anything — e.g. ClickHouse, workspace X, date range>
     • <what's illustrative>
   Notes       : Self-contained — no network, no build step. Update figures and bump
                 Version + Updated when the design or the data snapshot changes.
  ═══════════════════════════════════════════════════════════════════════════════
  -->
  ```

  Also add `<meta name="description|author|category">` in `<head>`.

## ⭐ Core rule: adding a page = updating the indexes

**Never add (or rename, or remove) a page without updating BOTH `index.html` and `index.md` in the
same change.** A page that isn't in the indexes doesn't exist — the landing page won't link to it.
Every time you add one:

1. **Decide the type** (explainer vs visualizer) and **place the file** at
   `<type>/<product-area>/<section>-<topic>.html`. Create the area folder only if none fits.
2. **Add the standard metadata header** for that type (above), filled in accurately.
3. **Add it to `index.md`** — a row in the matching type's table, with its product area:
   `| [Title](<type>/<area>/file.html) | Area | One-line description |`
4. **Add it to `index.html`** — a new `<a class="card">…</a>` inside the matching type's
   `<section class="cat">`, with a type pill + area pill. Copy an existing card and edit it.
5. **New product area?** Just use it in the path + tag it in both indexes — no new section needed
   (sections are by type, not area). **New top-level type?** That's a bigger change — add a folder,
   a section in both indexes, and update this file + the README.
6. **Keep the two indexes in sync** — same pages, same descriptions, same grouping.

Removing or renaming follows the same rule in reverse: update the file *and* both index entries
together. Never leave a dead link.

## Other rules

- Self-contained inline HTML only — if you find yourself wanting a bundler, package manager, or build
  script, stop. The point of this repo is zero-friction static HTML.
- Keep product areas coarse (`insights`, `builder`, `campaigns`, `billing`, …). An area should
  plausibly hold several pages — don't make one per file.
- To build an **explainer**, the `interactive-explainer-guide` skill is authoritative (logic ports,
  three acts, palette, gotchas). This file only governs where it lives and how it's catalogued.
- **This repo is public.** Never commit secrets, keys, tokens, internal access URLs, or customer PII.
  Mockups may use real prod numbers only as non-sensitive aggregates. If you spot a committed secret,
  flag it (rotation + history scrub needed, not just deletion).
