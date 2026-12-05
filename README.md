# Newspaper Layout

A CSS Grid newspaper layout built as part of the **FreeCodeCamp** lab *"Design a Newspaper Layout"*.

This project was done with Qwen4.

## Overview

The page arranges a fictional newspaper — *The Daily Chronicle* — into a three-column grid:

```
┌───────────────────────────────────────────────┐
│                  .title (h1)                  │  row 1: auto
├─────────────────────────────┬─────────────────┤
│      .feature-article       │   .cover-image  │  row 2: 1fr
│        (h2 + p)             │     (img)       │
├─────────────────────────────┼─────────────────┤
│     .secondary-article      │                 │  row 3: 1fr
│        (h2 + p)             │                 │
├──────────┬──────────────────┬─────────────────┤
│.small-1  │   .small-article2│   .small-3      │  row 4: 1fr
└──────────┴──────────────────┴─────────────────┘
```

> The `cover-image` figure spans rows 2–3 in the right column, as defined by the grid template areas.

## Structure

```
newspaper-layout/
├── index.html    # Page structure: main > header + articles + figure
├── styles.css    # Reset, Grid layout, and newspaper styling
├── AGENTS.md     # Lab requirements and test list
└── README.md     # You're here
```

### HTML (index.html)

- `<main class="newspaper-layout">` — the grid container
- `<header class="title">` — masthead with the newspaper's name (`h1`)
- `<article class="feature-article">` — lead story (`h2` + `p`), spans two columns
- `<figure class="cover-image">` — cover image that spans rows 2–3 in the right column
- `<article class="secondary-article">` — secondary news section, spans two columns
- `<article class="small-article1/2/3">` — three short stories (`h3` + `p`) in the fourth row

### CSS (styles.css)

The layout is driven by `grid-template-areas`:

```css
grid-template-areas:
    "title title title"
    "feature-article feature-article cover-image"
    "secondary-article secondary-article cover-image"
    "small-article1 small-article2 small-article3";

grid-template-columns: repeat(3, 1fr);   /* three equal columns */
grid-template-rows: auto 1fr 1fr 1fr;   /* masthead + three equal rows */
gap: 16px;                              /* spacing between grid items */
```

Each section is placed via a matching `grid-area` property (`.title { grid-area: title; }`, etc.), and the cover image is constrained with `.cover-image img { max-width: 100%; }` so it fits its cell. Styling adds a warm paper-toned palette, serif typography, and card borders to give it a print-newspaper feel.

## Requirements Covered (FreeCodeCamp Tests)

All 27 lab user stories / tests are satisfied:

- Correct semantic elements with the required classes
- `display: grid` on `.newspaper-layout`
- Four-row template areas with title spanning three columns, feature and secondary articles spanning two columns each, cover image in the third column across rows 2–3, and three small articles in row 4
- Three equal fractional columns (`repeat(3, 1fr)`)
- Rows of `auto 1fr 1fr 1fr`
- Gap between grid items, per-section `grid-area`, and `max-width: 100%` on the image

## Getting Started

No build steps or dependencies are required — this is a static page. Open it in any browser:

```bash
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```
