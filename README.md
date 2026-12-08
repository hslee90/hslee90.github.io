# Hyunsoo Lee homepage redesign

This package turns the previous single-page Jekyll site into a five-page research portfolio.

## Install

Copy these files into the root of the existing `hslee90.github.io` repository:

- `index.md`
- `research.md`
- `publications.md`
- `teaching.md`
- `about.md`
- `_includes/site-nav.html`
- `_includes/profile-sidebar.html`
- `assets/css/portfolio.css`

The existing `assets/img`, `assets/pdf`, and `assets/cv` files are referenced in place and do not need to be moved.

## Before publishing

1. Replace the contact email when the Berkeley address is ready.
2. Replace the CV link when a newer CV file is uploaded.
3. If the existing layout has a fixed header, remove that older header or adjust `.site-nav` in `portfolio.css` to avoid duplicate navigation.
4. Run the site locally with `bundle exec jekyll serve`, then open each page and check PDF links.
