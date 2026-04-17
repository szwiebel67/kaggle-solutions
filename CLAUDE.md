# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A Jekyll-based static website that catalogs links to Kaggle competition solutions shared by top performers. It does **not** contain ML/data science code — it is a curated reference index hosted at GitHub Pages. The published site lives on the `gh-pages` branch.

## Development Commands

```bash
# Install Ruby dependencies
bundle install

# Serve locally with live reload
bundle exec jekyll serve

# Build static site to _site/
bundle exec jekyll build
```

Python maintenance scripts (no `requirements.txt` — install manually: `selenium`, `beautifulsoup4`, `pyyaml`, `kaggle`):

```bash
# Download competition logos from Kaggle
python _scripts/download.py

# Extract competition metadata via Kaggle API
python _scripts/extract.py
```

## Architecture

### Single Source of Truth

`_data/competitions.yml` (~19,700 lines, 624 competitions) is the only data file. All site content is generated from it. Each competition entry looks like:

```yaml
- number: 42
  title: "Competition Title"
  description: "Short description"
  kind: Featured          # Playground | Research | Featured | Getting Started | Analytics
  prize: 100000
  teams: 1234
  metric: AUC
  year: 2023
  done: true              # solutions have been reviewed/added
  isHot: false            # featured on homepage
  logo: /assets/logos/42.png
  solutions:
    - rank: 1
      links:
        - label: "Solution writeup"
          url: "https://kaggle.com/..."
          kind: code      # code | description | kernel
```

### Frontend

- `index.html` — single-page app with embedded vanilla JS for client-side search and filtering of the competition table
- `_layouts/` and `_includes/` — standard Jekyll templating
- `assets/css/style.css` — main stylesheet; `bootstrap.css` is vendored
- `assets/logos/` — 613+ competition logo PNGs named by competition ID (e.g., `42.png`)

### Configuration

`_config.yml` sets `baseurl: /kaggle-solutions` for GitHub Pages. Badge image paths (gold/silver/bronze medals) are defined there as site variables and referenced in templates.

## Key Conventions

- **Adding competitions**: Append entries to `_data/competitions.yml`. Newest competitions go at the top (reverse chronological).
- **Solution `kind` values**: `code` = has implementation, `description` = strategy writeup only, `kernel` = Kaggle notebook. This drives the badge icons displayed in the UI.
- **`done` flag**: Set to `true` once solutions have been researched and added for a competition. Untouched entries default to `false`.
- **Logos**: Stored as `/assets/logos/{competition_id}.png`. Use `_scripts/download.py` to fetch them from Kaggle.
- **No build CI**: Updates to `competitions.yml` are committed manually; GitHub Pages builds automatically on push to `gh-pages`.
