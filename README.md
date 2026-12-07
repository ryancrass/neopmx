<!-- README.md is generated from README.Rmd. Please edit that file -->

# NeoPMx <a href="https://neopmx.com/"><img src="assets/logo.png" align="right" height="138" alt="NeoPMx hex sticker" /></a>

**Automate the Code. Free Your Mind.**

**NeoPMx** is an open-source collection of interactive Quarto Reveal.js presentations, architecture diagrams, and worked examples exploring **pharmacometrics + agentic AI**.

- **Live site:** <https://neopmx.com/>

## Why NeoPMx?

Agentic AI is an inflection point in pharmacometrics. Technical coding ability has historically been the bottleneck — and the moat — in the field. As AI agents automate routine syntax and boilerplate, scientific impact shifts toward study design, modeling strategy, quantitative judgment, and communication.

NeoPMx focuses on three core pillars:

- **Scientist-in-the-Loop Workflows:** Treating AI agents as high-functioning interns operating inside governed environments (`Context`, `Hooks`, `Permissions`, and version-controlled `SKILL.md` standards) while scientists retain ownership of objectives, assumptions, and interpretation.
- **Deterministic & Regulated Systems:** Separating probabilistic code generation from deterministic execution — private VPC LLMs authoring transparent R and NONMEM scripts that execute on validated engines for traceable, QC-ready outputs aligned with FDA AI Guidance, ICH M15, GAMP 5, and ALCOA+.
- **Open-Source PMx Toolchain:** End-to-end worked examples across data assembly, exploratory data analysis, population PK model development, model evaluation (VPC/pcVPC), and covariate forest simulations using open-source tools including `pmxhelpr`, `hyperion`, `mrgsolve`, `yspec`, `pointblank`, `dvs`, `scicalc`, and `rv`.

## Presentations

| Deck | Subtitle | Category | Links |
| :--- | :--- | :--- | :--- |
| **01 · Pharmacometrics + AI** | *Scientists thrive while technicians struggle to survive.* | Agentic Workflows | [Slides](https://neopmx.com/talks/01-agentic-pmx/01-agentic-pmx.html) · [Source](talks/01-agentic-pmx/01-agentic-pmx.qmd) |

## Repository Structure

```text
neopmx/
├── _quarto.yml                 # Site config, navbar, favicon, footer
├── index.qmd                   # Landing page & presentation listing
├── assets/
│   ├── logo.png                # NeoPMx hex sticker (transparent RGBA PNG)
│   ├── logo.svg                # Vector source for hex sticker
│   ├── site.css                # Website landing page styling
│   └── custom.scss             # Shared Reveal.js theme & title-slide badge
├── talks/
│   ├── _metadata.yml           # Shared deck metadata (back-to-home navigation)
│   └── 01-agentic-pmx/         # Presentation source & generated figures
└── R/                          # Shared R helper utilities
```

## Quick Start

### 1. Sync R packages with `rv`

```bash
rv sync
```

### 2. Preview or render slides

If `quarto` is not already on your `PATH`, you can use RStudio's bundled Quarto binary:

```bash
export PATH="/Applications/RStudio.app/Contents/Resources/app/quarto/bin:$PATH"
```

Preview locally:

```bash
quarto preview
```

Render the full site:

```bash
quarto render
```

### 3. Add a new presentation

1. Copy `talks/01-agentic-pmx/` to `talks/NN-your-topic/` and rename the `.qmd` file to match (e.g., `02-your-topic.qmd`).
2. Update the YAML frontmatter (`title`, `subtitle`, `categories`) and slide content.
3. `assets/custom.scss` and `talks/_metadata.yml` automatically apply the NeoPMx title-slide hex badge and back-to-home navigation, and `index.qmd` automatically lists the new deck.

### 4. Publishing to GitHub Pages (`neopmx.com`)

The site is automatically rendered and deployed to GitHub Pages (`https://neopmx.com/`) via GitHub Actions (`.github/workflows/publish.yml`) on every push to `main`. Requests to the legacy `https://ryancrass.github.io/neopmx/` URL automatically redirect to `https://neopmx.com/`. See [DEPLOYMENT.md](DEPLOYMENT.md) for Cloudflare DNS and custom domain setup details.

New R packages added to `rproject.toml` for rendering should also be reflected in the `Install R dependencies` step in `.github/workflows/publish.yml`.
