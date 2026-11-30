
<!-- README.md is generated from README.Rmd. Please edit that file -->

# NeoPMx

Interactive Quarto Reveal.js presentations, workflow diagrams, and
worked examples for pharmacometrics + AI.

## Quick Start

### 1. Sync R packages with `rv`

``` bash
rv sync
```

### 2. Preview or render slides

If `quarto` is not already on your `PATH`, you can use RStudio’s bundled
Quarto binary:

``` bash
export PATH="/Applications/RStudio.app/Contents/Resources/app/quarto/bin:$PATH"
```

Preview locally:

``` bash
quarto preview
```

Render the full site:

``` bash
quarto render
```

### 3. Add a new presentation

1.  Copy `talks/01-agentic-pmx/` to `talks/NN-your-topic/` and rename
    the `.qmd` file to match (e.g., `02-your-topic.qmd`).
2.  Update the YAML frontmatter (`title`, `subtitle`, `date`,
    `categories`) and slides.
3.  `index.qmd` at the repo root automatically picks up the new deck.

### 4. Publishing to GitHub Pages

The site is automatically rendered and deployed to GitHub Pages via
GitHub Actions (`.github/workflows/publish.yml`) on every push to
`main`.

- **Live site:** <https://ryancrass.github.io/neopmx/>

New R packages added to the `rproject.toml` used during rendering are
also added to the `Install R dependencies` step in
`.github/workflows/publish.yml`.
