# Contributing

The website for Northbridge Capital: an Eleventy static site published to GitHub Pages. The
README covers the layout, the editing guide and how deployment works; this file adds the checks
and the shipping rules.

## Verification

- `npm ci`, then `npm run build`: the site builds into `_site/` without errors.
- `npm start` for a local preview; check the pages you changed, including on a narrow window
  and with reduced motion.
- `pre-commit run --all-files` (whitespace and file checks; `uvx pre-commit` works without
  installing it).
- CI (`.github/workflows/ci.yml`) runs both on every pull request.

## How changes ship

Merging to `main` publishes the site: `.github/workflows/static.yml` builds and deploys it to
GitHub Pages. There is no staging copy, so check the local preview before merging. The
coming-soon switch and the parked branches (`detail-pages`, `people-section`) are described in
the README's "Deployment" section.

## Editing content

Text, sections, cards and links live in `src/_data/`; see the README's "Editing guide" before
changing a page.
