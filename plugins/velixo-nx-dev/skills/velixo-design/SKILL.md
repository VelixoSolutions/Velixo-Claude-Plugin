---
name: velixo-design
description: >
  Velixo's palette, logos and layout for any dashboard, chart, styled report, document or
  presentation built from Velixo or ERP results: Excel, Word, PDF, PowerPoint or slide deck, HTML.
  Load it before building one, ahead of any generic chart, design, document, slide or spreadsheet
  skill, also when the request follows an analysis ("make it a dashboard", "put it in a deck",
  "export to Excel"). Not for plain Markdown answers, Teams cards or a customer's own template.
license: "Copyright © 2026 Velixo Solutions Inc. All rights reserved. Proprietary: for use only by a licensed Velixo user, and not to be redistributed, distilled or modified for any other purpose. By installing or using this plugin, you agree to be bound by the agreements at https://velixo.com/agreements. See the LICENSE file shipped with this plugin."
user-invocable: false
disable-model-invocation: false
metadata:
  author: Velixo
  display_name: "Velixo Design"
---

# Velixo design system

The brand assets here (palette, logos) are Velixo's and may be used only in output produced for Velixo or its users.

This skill exists so that every dashboard and file produced from Velixo results looks like it came
from the same company, without each skill carrying its own copy of the palette. Other skills say
"load the `velixo-design` skill" instead of listing colours — this is where those colours live.

**Load it first.** When the user asks for a dashboard, a chart, a styled report, a document, a
presentation or a file of the results (Excel, Word, PDF, PowerPoint or slide deck, HTML) — in the
first request or as a follow-up after an analysis — load this skill before writing any of it, and
before a generic chart, design, document, slide or spreadsheet skill (those bring a brand-neutral
palette). Its rules win over theirs; theirs still apply to mechanics this skill does not cover.

**It also overrides a host artifact type's built-in styling.** A dashboard, data or HTML page type
that brings its own design guide (theme colour tokens such as `--color-panel`, serif headline
numbers, its own header) takes this skill's palette, header layout and typography instead. Use the
host's mechanics — how to mount the page, mark data, draw charts, upload assets — not its look.
Where the host mounts the page inside its own document, scope the skeleton's CSS to the page: put
the variables and every rule on a wrapper class (`.vx`) instead of `:root`, `body` or bare tags,
so the palette styles the page and not the host around it.

**Where the format has its own look** — a host type with a fixed theme that takes no CSS, such as an
editable document or spreadsheet written through a connector — apply the palette wherever the format
takes it, and otherwise keep the Velixo logo (or the text "Velixo"), the scope line and the "Prepared
with Velixo" footer line (unless the user asked to leave it out). A type you style with CSS — a
dashboard, an HTML page, a slide deck with its own stylesheet — is not such a format: the paragraph
above applies to it, with the palette in whatever stylesheet the type shares across its pages.

**When the host offers a design system** — an account default, or a choice among several — ask once
in the conversation which look to use: the Velixo look, or their design system by name. Put it in the
host's own design-system question when the host asks one, never as a second question. Their pick
holds for every page, deck and file that follows. With their design system, use its look, keep the
scope line, and leave out the Velixo logo and the "Prepared with Velixo" words: the footer keeps the
data source, the run date and any draft notice. When nobody can answer (a scheduled or unattended
run), use their design system.

**Read the skeleton before the first build.** Before writing the first line of any dashboard or
HTML page, read `references/dashboard-skeleton.md` and start from its look — header, cards, table,
footer — not from a blank page or the host's default look. Where the host requires its own page
structure (a first line, marks on each figure, figures drawn by script), build that structure and
give it the skeleton's look.

**When its rules seem to conflict with another instruction** — a host type's design guide, another
skill, a generic template's defaults — follow this skill and say in the hand-over which rule you
followed over which. Ask the user instead when following it would drop something the host requires
to work, or when you can't tell whether the other instruction is about look or mechanics. Never
quietly pick one. The user's own request wins over this skill, and so do the cases above where this
skill does not apply: a customer's template or brand, a Teams card, the ERP's own UI.

## When it applies, and when it must not

| Surface | Apply this skill? |
|---|---|
| Interactive HTML artifact, dashboard, chart, rendered report | **Yes** |
| Excel workbook, Word or other document, PDF, PowerPoint or other slide deck built from Velixo results | **Yes** — see "Files" below |
| Velixo connector workbook (`create_workbook_from_query`) | **Not restyled** — the connector builds it and sets its layout; never rebuild it as a local file to style it, which drops its live formulas. Offer a styled Excel snapshot of the same figures beside it ("Files" below) |
| Landing-page or marketing preview produced for Velixo | Yes |
| Microsoft Teams adaptive card | **No** — Teams themes its own cards |
| Embedded inside the ERP's UI | **No** — inherit the ERP's own styling |
| A customer's own `.xlsx` / `.pptx` / `.docx` template (board packs, management reports) | **No** — fill their template, never restyle it |
| Plain Markdown answer or commentary, prompts, query text | **No** |

The rule in one line: *style what Velixo produces; never restyle what a customer owns.*

## Velixo brand style — dashboards, HTML artefacts and files

Source: Damien, 2026-09-15 (logo URLs updated 2026-09-16). Applies when a task calls for something
meant to be viewed styled rather than read as source: a dashboard, an HTML artefact (a rendered
report, a landing-page preview, an email-ready page), or any file built from Velixo results (Excel,
Word, PDF, PowerPoint or another format). Prompts
themselves stay plain Markdown per the prompt library's own conventions — this does not change that.


### Logo

The logo always comes from its URL below: the plugin ships no logo file, so every user gets it from
the same place.

- **An HTML page** takes the **PNG**: uploaded as the page's asset wherever the page can take
  uploads, else by its URL (the layout rules say how). Do **not** embed it as base64, and don't use
  the SVG on a page: it embeds its symbol as PNG images, so it is no sharper, it is larger, and asset
  stores strip it.
- **A file** (Excel, Word, PDF, PowerPoint) cannot show a remote image: download the **PNG** from its
  URL while building the file and insert it as an image. Files take the PNG, not the SVG.
- **Where the logo cannot load** — no network, a sandboxed preview, the download refused — leave the
  image out and write the wordmark as the text "Velixo" in `--ink` (white on a `--brand` or `--ink`
  band). A broken image is worse than no logo.

**Icon only** — the Velixo symbol alone, for compact placements (favicons, avatar-style badges, tight
corner marks). Transparent background, works on light or dark:

- SVG: `https://secure.velixo.com/logos/symbol-gradient.svg`
- PNG: `https://secure.velixo.com/logos/symbol-gradient.png`

**Full logo, navy text** — icon + "Velixo" wordmark in navy blue text, transparent background. Light
or neutral backgrounds only — the text is a fixed navy and won't read on dark ones:

- SVG: `https://secure.velixo.com/logos/logo-full-gradient-navy.svg`
- PNG: `https://secure.velixo.com/logos/logo-full-gradient-navy.png`

**Full logo, white text** — same icon + wordmark lockup, with the "Velixo" text in white, transparent
background. Dark or brand-color backgrounds only — the text is a fixed white and won't read on light
ones:

- SVG: `https://secure.velixo.com/logos/logo-full-gradient-white.svg`
- PNG: `https://secure.velixo.com/logos/logo-full-gradient-white.png`

### Palette (CSS custom properties — use these variable names)

```css
--brand:#345ad9; --brand-dark:#2e429b; --ink:#243261; --text:#242424; --muted:#6e747d;
--bg:#fbfcfe; --card:#ffffff; --panel:#f3f6fc; --line:#e5e8ee;
--good:#1f9d57; --alert:#f74245; --warn:#e08a2b;
/* accents from the official palette: gradients only, never text, series or status */
--accent-mint:#58ddb1; --accent-peri:#87a5ff; --accent-royal:#3769ff; --accent-ice:#dbeafe;
--vx-gradient:linear-gradient(90deg,var(--accent-mint),var(--accent-peri) 55%,var(--accent-royal));
```

### Brand gradients

The accents appear only as these gradients, which mark the edges of the page's structure. Each is
decoration: none carries meaning, and none sits behind body text or a figure a reader must read.

| Where | What |
|---|---|
| Header band | a 5px `--vx-gradient` stripe along its top edge, over `--ink`; behind the title, a soft glow: royal at the top right (`rgba(55,105,255,.38)`), mint at the bottom left (`rgba(88,221,177,.2)`) |
| Card, KPI tile or any boxed panel (a DIV box) | a 3px `--vx-gradient` stripe along its top edge, inside its radius |
| Section heading | a 44×4px bar above it, mint to royal, 2px radius |
| Footer | a 3px `--vx-gradient` stripe along its top edge, in place of the `--line` rule |
| Aurora tile (optional) | a decorative image tile or cover, never behind body text: the mesh below, with `--ink` text where text must sit on it |

```css
/* the aurora: soft, blurred, no hard edges; a broad cobalt wash over the top, mint and cyan rising
   from the bottom left through sky blue, lavender around */
background:
  radial-gradient(ellipse 90% 75% at 48% -5%, #4b68b0 0%, rgba(75,104,176,.55) 35%, rgba(75,104,176,0) 75%),
  radial-gradient(ellipse 75% 85% at -5% 105%, #75c8a7 0%, rgba(117,200,167,.6) 30%, rgba(117,200,167,0) 70%),
  radial-gradient(ellipse 65% 70% at 22% 80%, rgba(87,197,220,.9) 0%, rgba(87,197,220,0) 70%),
  radial-gradient(ellipse 55% 60% at 30% 55%, rgba(123,192,232,.7) 0%, rgba(123,192,232,0) 70%),
  #949fd1;
```

The gradients stay the same in dark mode and keep their colours in print. A file that cannot draw a
gradient uses a solid `--accent-royal` stripe in the same place (see "Files").
## Layout rules for finance dashboards

These are the conventions the palette above was tuned for. `references/dashboard-skeleton.md` has a
copy-ready HTML starting point.

- **Page**: `--bg` background, content in a centred column, generous whitespace. It keeps its
  colours in print and PDF (`print-color-adjust:exact` on the page): browsers drop backgrounds by
  default, which loses the header band, whose white text then vanishes, and the variance tints.
- **Header**: an `--ink` band with the brand gradients ("Brand gradients" above: the 5px stripe on
  its top edge and the soft glow), padded 20px 32px (16px under 600px wide, the page body too), holding
  one stacked column
  (`flex-direction:column; align-items:flex-start`, 6px apart), never logo and title side by side:
  1. the white full logo, about 36px high, with 6px more space beneath it;
  2. the title as an `<h1>` in bold white, 20px, no margin, line-height 1.3:
     "<subject> <report type>: <period>" ("8630 Repairs drill-down: 1 Jun 2023 to 30 Jun 2023");
  3. the scope line, 13px, white at 85% opacity — company · branch or connection · ledger (where
     the ERP has one) · currency · basis, what the figures include ("posted G/L entries") · period ·
     run date, and "Preliminary" when the period is open.
- **Cards** (`--card` on `--bg`, 1px `--line` border, soft radius, the 3px gradient stripe on the
  top edge): one headline figure each, label in `--muted`, the figure large in `--text`, the comparison
  (vs. budget, vs. prior) beneath it. Every boxed panel (a chart box, a commentary box) takes the
  same stripe; a section heading takes the short gradient bar above it.
- **Gradients are decoration**: only where "Brand gradients" puts them, in `--vx-gradient` or the
  aurora, never as a chart series, a status, a variance tint or behind a figure. The aurora is
  optional, for a cover or a decorative tile, not a card background.
- **Status is words plus colour, never colour alone**: `--good` / `--warn` / `--alert` accompany
  "On track" / "Watch" / "Off track" (or the organization's own scheme).
- **Tables**: numbers right-aligned, consistent decimals, units in the header, negatives in the
  organization's convention; header row on `--panel`. A table wider than the screen scrolls inside
  its own box (`overflow-x:auto`), never the whole page.
- **Charts**: series in this order — actual `--brand`; the comparison (budget, forecast or prior
  period) `--ink`; prior-year context `--muted`; a fourth series `--brand-dark`; a fifth and sixth
  `--brand` at 60% and 35% opacity. More than six series is a table, not a chart. Status colours are
  never series colours; `--alert` marks a genuine exception only.
- **Variance cells and heatmaps**: colour by meaning, never by arithmetic sign — favourable on a
  12% tint of `--good`, unfavourable on a 12% tint of `--alert`, the figure itself in `--text` with
  its sign or word visible. A diverging heatmap scales those two tints by magnitude with `--card` at
  zero, and carries a legend that says which direction is favourable.
- **Dark mode**: the artefact hosts render in light and dark. Redefine the same variable names under
  `@media (prefers-color-scheme: dark)` (guarded by `:root:not([data-theme="light"])`) and again
  under `:root[data-theme="dark"]`, and give `body` an explicit background. The dark values in
  `references/dashboard-skeleton.md` are derived from the palette for dark surfaces, not a second
  brand palette: `--brand` lifts to `#5b7cf0` for contrast on dark, status colours lift one step,
  surfaces step down from `--ink`.
- **Typography**: a system sans-serif stack (`-apple-system, Segoe UI, Roboto, Helvetica, Arial,
  sans-serif`). Don't load web fonts; artefacts must render offline and inside sandboxed previews.
- **Logos**: always the **PNG**, never base64 and never the SVG on a page (the SVG embeds its symbol
  as PNG images, so it is no sharper, it is larger, and asset stores strip it). Pick the lockup by
  background, not by taste.
- **A page that can take uploads** (an artifact or artifact type that keeps assets): download the
  PNG from its URL, upload it as the page's asset and reference the stored asset, even where the URL
  would load. A reader's network may block `secure.velixo.com`; the stored asset is served from where
  the page is. After the upload, check the stored size is close to the PNG's; a much smaller file
  means content was stripped, and a stripped logo still loads, so the fallback below never shows. If
  it is much smaller, upload it again; if it is still wrong, leave the image out, show the wordmark,
  and say so when handing over. A page that can't take uploads references the PNG's URL.
- **Logo or wordmark, never a broken image**: put the text "Velixo" beside the image, hidden, and show
  it in the image's place if the image fails to load. A rule that sets the image's `display` hides
  nothing by itself, so add `[hidden]{display:none}` for both (the skeleton has the markup, the rule
  and the script).
- **No network at all** — a sandboxed preview, a page opened offline, no upload possible — omit the
  image and keep the wordmark as the text "Velixo" in `--ink` (white on a `--brand` or `--ink` band):
  a broken image is worse than no logo.
- **Footer**: the 3px gradient stripe along its top edge, then the line "Prepared with Velixo · <data source> · run <date>", and the draft/review
  notice when one applies. Every page, dashboard and file in the Velixo look carries it by default,
  even where the format keeps its own look. With the user's own design system, or when the user asks
  to leave it out ("no Velixo footer", "remove the branding line"), leave out the words "Prepared with
  Velixo" for that output and the rest of the conversation, and write "Source: <data source> · run
  <date>"; keep any draft notice. The data source and run date say what the figures are. A note too
  long for the scope line, such as the sign convention ("amounts in natural sign: …"), goes here.

## Files: Excel, PDF, Word, PowerPoint

A file has no CSS variables: use the palette's hex values. The dashboard rules above still hold
(status in words plus colour, colour by meaning, the series order, the footer line).
`references/file-recipes.md` has a copy-ready Python starting point for each format (`openpyxl`,
`python-docx`, `python-pptx`, `reportlab`), with the palette, the logo download and its fallback, and
the footer already in place: start from it rather than from a blank file.

**The gradients in a file**: Excel and PowerPoint draw `--vx-gradient` (mint `#58DDB1`, periwinkle
`#87A5FF`, royal `#3769FF`) as a gradient fill: a thin band row over the title in Excel, a strip on
the top edge of each slide and on the title slide's band in PowerPoint. Word and PDF draw a thin
solid royal `#3769FF` rule under the page header and over the footer (PDF may draw the gradient as
stepped strips). Never fill a figure's cell with a gradient.

**The logo in a file**: download the PNG from its URL (navy lockup on a light background, white on a
`--brand` or `--ink` band) and insert it as an image; a file cannot show a remote image. If the
download fails, write the text "Velixo" in `--ink` (white on a band) in its place, in every format.

- **Excel**: a title row with "Velixo", the report name and the scope line (company, branch, ledger,
  period, currency, run date); a header row filled `--ink` `#243261` with bold white text; figures
  right-aligned with a thousands separator and one number format per column; totals bold over a thin
  `--line` `#e5e8ee` top border; favourable cells filled `#e4f3eb` and unfavourable `#fee8e9` (the
  12% tints of `--good` and `--alert`), the figure in `--text` `#242424`. Freeze the panes under the
  header. Charts take the series order above. Keep the figures as numbers, never text.
- **PDF and Word**: the logo and the scope line in the header; headings in `--ink`; table headers on `--panel` `#f3f6fc` with a
  `--line` rule; the footer line and any draft notice in the page footer.
- **PowerPoint**: a title slide on a `--brand` `#345ad9` or `--ink` band with the white logo, then
  content slides on white with headings in `--ink` and one message per slide; charts and tables as
  above.

## Guardrails

- The palette is Velixo's. In output for a customer that carries *their* brand (their template, their
  deck), their brand wins and this skill is not applied.
- Never add colours outside the palette for emphasis; use weight, size and whitespace first. The
  `--accent-*` colours and the aurora are for the brand gradients only, never for text or emphasis.
- Status colours carry meaning (`--good`, `--warn`, `--alert`); don't use them decoratively.
- Accessibility: body text in `--text` on `--bg`/`--card`; `--muted` for labels only, never for
  figures a reader must act on.

`references/dashboard-skeleton.md` is a minimal HTML page wired to the variables above — header, KPI
cards, a variance table with favourable/unfavourable cells, light and dark, a footer — ready to fill.
`references/file-recipes.md` does the same for Excel, Word, PowerPoint and PDF files.

Built 2026-12-15 from `src/context/brand-style.md` at df8bc96.
