---
name: interactive-explainer-guide
description: Use when building an interactive, self-contained HTML explainer or visualizer for a confusing concept — an algorithm, a decision flow, a state machine, a routing rule, a data model, a permission check. The goal is to teach engineers / support / PM how something works by letting them poke at inputs and watch the output, instead of reading prose. Covers the four non-negotiables, the three-act structure (Try it → The tricky one → Test yourself game), the Levo visual standard (palette + real logo + favicon), the standardized metadata header, the interaction patterns (tappable chips, gate trail, guess-and-reveal, slot-machine randomize, confetti, score), and the gotchas that bit us (flag emoji, dropdowns reading as "stuck", offline assets, wrong terminology, drift from code). Canonical worked example: explainers/builder/page-serving.html.
---

# Interactive Explainer Guide

## What this is

A way to explain a confusing piece of logic by **building a single HTML file the reader can play with** — not a wiki page, not a diagram. The reader sets inputs and watches which rule fires and what comes out. It works best for things that are hard to hold in your head from prose: a selection algorithm, a routing decision, a fallback chain, a state machine, a gating/permission check.

These files usually do **not** live in the codebase — they're shareable artifacts (drop in a scratch dir, a Slack message, a Notion page, `docs/explainers/`). This skill is the repeatable recipe so every one looks and behaves like a Levo product, and so the next one takes 20 minutes instead of an afternoon.

The reference implementation is **`explainers/builder/page-serving.html`** (page routing / variant selection). Read it alongside this guide — it embodies every rule below.

---

## The four non-negotiables

1. **One self-contained file, works offline-friendly.** Everything inline — CSS, JS, logo, favicon — so the reader double-clicks the `.html` and it just works. The **one** allowed external resource is the Google Fonts stylesheet for Inter + JetBrains Mono, and always behind a system-font fallback so the page still reads if it fails to load. No other CDN links (they break offline and rot), no npm, no framework.

2. **Port the real logic 1:1 — don't describe it.** The heart of the file is a pure JS function (we call it `decide()`) that is a faithful translation of the production code. The explainer is only trustworthy if it computes the same answer the real system would. Describe-in-prose explainers lie the moment the code changes. When you port, name the source files in a comment and keep the port honest.

3. **Progressive three-act structure** (see below). Simple first, the real edge case second, a game third. Never open with the hard case.

4. **Plain English first, correct terms always.** Lead with words a non-engineer follows; label the jargon after. And get the domain vocabulary *exactly* right — the wrong label teaches the wrong mental model. (For the routing explainer: "country variant" vs "language localization", "user country" vs "user browser language" — these are not interchangeable.)

---

## The three-act structure

Every explainer is three stacked sections, increasing in difficulty:

**Act 1 — "Try it" (deterministic).**
Introduce the world (a workspace, a set of entities) in a setup card, then give the reader **input pickers** and show the output live. No guessing — they change an input, the answer updates, a one-line "why" explains it. This is where they build the basic mental model. Default the inputs to the most *surprising* true case so the first thing they see is the non-obvious lesson (e.g. "country beats language").

**Act 2 — "The tricky one" (the real edge case).**
The scenario that actually caused confusion / a bug in production. Same input pickers, but the data set now contains the trap (e.g. two pages claiming the same country). Tag it visibly ("this really happened"). End the act with a small **static example strip** listing every outcome so the reader can scan the full truth table. Separate the interactive part from the example strip with a labeled divider.

**Act 3 — "Test yourself" (the game).**
Now make them predict. A **🎲 Deal a random user** button runs a slot-machine roll and lands on a persona; the persona appears as a "now playing" challenger card; the reader taps the output they think wins; reveal animates and scores it. Confetti + score + streak on a correct guess. Manual selection tucks into an "or pick someone yourself ▾" expander so the roster doesn't read like a form. Each persona should teach one distinct rule; include a pair that differ in only one input but land differently — that's the payoff.

All three acts share **one** `decide()` function and **one** card renderer, so they can never drift apart.

---

## The Levo visual standard

Light, minimal theme — calm and uncluttered, colourful but low-key (aim for a clean docs site, not a busy dashboard). **Colour is intentionally swappable**: everything keys off a single `--accent` token, so the whole look re-skins from one line. The placeholder accent below is Levo blue — replace it with the official Levo accent when one is chosen. Drop this `:root` block in verbatim:

```css
:root{
  /* neutral light base */
  --bg:#fafafa; --card:#ffffff; --ink:#1a1d21; --muted:#6b7280; --line:#ececec; --locked:#d1d5db;
  /* ONE accent — swap this when the official Levo accent is picked */
  --accent:#0867ec; --accent-soft:#eaf1fe;
  /* soft tints for sections / semantics (low-saturation, used as fills) */
  --blue:#0867ec;  --blue-soft:#eaf1fe;
  --green:#16a34a; --green-soft:#e9f9ef;
  --amber:#d97706; --amber-soft:#fff6e6;
  --teal:#0d9488;  --teal-soft:#e7faf6;
  --rose:#ec0867;  --rose-soft:#fdeaf1;
  --grey-soft:#f3f4f6;
  --shadow:0 1px 3px rgba(17,24,39,.06),0 1px 2px rgba(17,24,39,.04); --r:16px;
}
```

- **Fonts:** **Inter** (UI, weights 400–800) + **JetBrains Mono** (code). Load once from Google Fonts, with a system fallback:
  ```html
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet" />
  ```
  ```css
  body{font:16px/1.55 "Inter",system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
  code{font:13px "JetBrains Mono",ui-monospace,Menlo,Consolas,monospace}
  ```
- **Colour discipline (this is the point) — key everything off `--accent`.** Calm neutral base, near-black text. Use **one** accent for the primary action and the reader's own choices, referenced only via `--accent`/`--accent-soft` so it re-skins from one place. Give each section / idea **one** soft tint fill (`*-soft`) with the matching colour for text/numerals (semantics: green = success, rose = negative, amber = caution). Low-saturation and minimal — **never** stack gradients or use the loud blue→pink look; tints do the colouring, not gradients.
- **Section markers:** soft tinted tiles, a *different* pastel per act (e.g. act 1 blue, act 2 amber, act 3 green) — `background:var(--blue-soft);color:var(--blue)`, etc.
- **Radius:** 16px cards, 12px controls, 999px pills. **Shadows:** soft and low (`var(--shadow)`).
- **Confetti colours:** `['#0867ec','#16a34a','#d97706','#ec0867']`.

### Logo + favicon (use the real asset)

Never ship a generic placeholder. The official Levo wordmark SVG (navy `#0F2852`) is in production at:

```
https://static.levocdn.com/WLZ1TXTD/levo-logo-1d79aL5RofBZz.svg
```

(It's the same one `libraries/infra/server/src/templates/error-page.ts` uses. Constants: `libraries/core/constants/src/constants.ts` → `logo`, `icon`.)

Fetch it and **paste the `<svg>` inline** in the header (keeps the file offline). Then set the favicon from that same inline SVG at runtime — no second asset, no network:

```js
const _logo = document.querySelector('.doc-logo svg');
if(_logo) document.getElementById('favicon').href =
  'data:image/svg+xml,' + encodeURIComponent(_logo.outerHTML);
```

```bash
# grab the SVG markup to inline:
curl -sL "https://static.levocdn.com/WLZ1TXTD/levo-logo-1d79aL5RofBZz.svg"
```

---

## The standardized header (copy this)

Two parts, kept in sync: a **code-comment block** (for maintainers) and a **visible header bar** (for readers).

### Code-comment block — paste at the very top, after `<!DOCTYPE html>`

```html
<!--
═══════════════════════════════════════════════════════════════════════════════
 LEVO · INTERACTIVE EXPLAINER  —  STANDARD HEADER v1
 (Reusable template: copy this block, replace the values, keep the field set/order.)
═══════════════════════════════════════════════════════════════════════════════
 Title       : <one line>
 Topic       : <e.g. Page Routing & Localization>
 Category    : Engineering Explainer (interactive)
 Module      : <e.g. services/builder — page selection>
 Status      : Maintained — kept in sync with the source code below
 Version     : 1.0
 Created     : <YYYY-MM-DD>          Updated : <YYYY-MM-DD>
 Owner       : <name>
 Audience    : Engineering · Support · Product

 Source of truth (this page MIRRORS the code; it does not replace it):
   • <path/to/file.ts>   <functions it ports>
 Branch      : <branch the work shipped on, if any>

 Notes       : Self-contained — no network, no build. Every rule is a faithful JS
               port (see `decide()`). If the rules change in code, update decide()
               here and bump Version + Updated.
═══════════════════════════════════════════════════════════════════════════════
-->
```

Also add `<meta name="description|author|category">` and `<link rel="icon" id="favicon" />` in `<head>`.

### Visible header bar

```
[Levo logo]  [chip: Engineering Explainer]  [chip: <Module · Topic>]
<h1>Title</h1>
<p class="lede">One-paragraph plain-English description.</p>
──────────────────────────────────────────────
● Kept in sync with code   ·   Audience: …   ·   Updated: …   ·   Owner: …   ·   v1.0
```

Then a `<div class="divider">` to separate the header from Act 1. **Don't write "Living"** or other doc jargon in the status — say what it means ("Kept in sync with code").

---

## Interaction patterns that work

- **Tappable chips, never `<select>` for the primary choice.** Native dropdowns read as inert — testers literally thought the page was stuck. Use pill buttons that fill brand-blue when active; put them *first*, above the output, so cause→effect is obvious.
- **The gate trail.** Visualize the decision as a row of "gates" (the rules in order). The one that fires turns green and stops; earlier ones grey out as failed; later ones show "not reached". This makes an `if/else if` ladder legible at a glance.
- **Guess-and-reveal** for the game act, with a staged animation (each gate resolves ~750ms apart) so the decision *unfolds* rather than snapping.
- **Slot-machine randomize:** flash random choices, ease-out the interval, settle on one. Cheap, and it makes the section feel like a game.
- **Confetti + score + streak** reward correct guesses. Keep them in the brand palette.
- **Card badges** to classify outputs (kind/type), and a winner state (green glow + "✓ served") with the others dimmed.

---

## Gotchas (every one of these bit us)

- **Flag emoji (`🇫🇷` `🇯🇵`) render as bare letters on Windows and many systems** — regional-indicator codepoints aren't real glyphs there. Use a **styled 2-letter country-code badge** instead (a coloured rounded tile with `FR`, `IN`). The plain globe `🌐` and standard emoji (`💬` `🌍` `🎲`) render fine; only the flags fail.
- **Dropdowns look broken.** See above — chips.
- **Inline everything except fonts.** Inline the logo, build the favicon from it. The *only* external resource allowed is the Google Fonts stylesheet (Inter + JetBrains Mono), always behind a system fallback so the page still reads if it fails to load. No other CDN/asset.
- **Terminology is the lesson.** If you mislabel a "language localization" as a "country variant", you've taught the wrong model. Pull the exact terms from the code / the module guide. Have the requester sanity-check the vocabulary.
- **One shared `decide()`.** Don't reimplement the logic per section. Branches drift; a shared pure function can't.
- **You can't run a browser here.** Trace every input combination by hand and say so. Tell the user to load it and report anything off — then iterate.
- **Don't bury the surprise.** Default Act 1 to the counter-intuitive case, not the boring one.
- **Lint noise is fine.** A self-contained `.html` will throw Biome "template literal preferred" / CSS-specificity hints. They don't hit CI (it's not a tracked TS/Go file) — don't churn the file chasing them.

---

## Build checklist

1. **Find the real logic.** Read the actual function(s). Note the file paths + function names for the header's "Source of truth".
2. **Write `decide()`** — the 1:1 port. Get this right before any UI.
3. **Pick the cast** — concrete entities/personas, not abstractions. Choose Act-2 data that contains the real trap, and Act-3 personas that each teach one rule (plus a near-identical pair that diverge).
4. **Lay out three acts** sharing `decide()` and one card renderer.
5. **Drop in the palette + header + logo + favicon.**
6. **Apply the patterns** — chips, gate trail, guess-reveal, randomize, confetti.
7. **Self-audit:** offline? flags replaced with code badges? terms correct? surprise defaulted? logic traced by hand?
8. **Hand off:** tell the user where it lives, that you traced it but didn't run a browser, and invite tweaks.

---

## When NOT to build one

- The concept is genuinely simple — a sentence or a table beats an app.
- The thing is purely visual/spatial — a diagram or screenshot is better.
- It needs live data or a backend — that's a tool, not an explainer; scope it differently.
