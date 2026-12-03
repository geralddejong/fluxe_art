# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The source of **fluxe.art** — a Jekyll site about tensegrity (push-and-pull structures), deployed via GitHub Pages from the `main` branch. `CNAME` pins the custom domain. No CI workflows; GH Pages builds automatically on push.

The site has two coexisting things in the same repo:

1. **Jekyll site** — top-level `*.md` pages, `_posts/`, `_layouts/`, `_includes/`. Driven by `_config.yml` (theme `jekyll-theme-midnight`, plugin `jekyll-feed`).
2. **The gallery, a pre-built app, at `/gallery/`:** its files in `gallery/` (Rust + WGPU + WASM, ~5 MB), the tensegrity pieces swaying in a room you walk through. The home page, `index.html`, links to it from its hero and the nav. If the browser can't run it, or it fails to start, it sends the visitor back to the home page; its Homepage button goes there too. This is a **build artifact checked into the repo**. Do not try to rebuild it here — it has no source in this repo. It is deployed from tensegrity-lab with `scripts/deploy-gallery.sh`, which builds it and mirrors it in. (It replaced the `/lab/` physics sandbox in November 2026, and was the front page from 27 November to 3 December 2026.)

(A `/fluxe/` folder of standalone HTML design mockups existed until August 2026; the design was migrated into the Jekyll site proper and the folder was deleted.)

## Commands

```sh
bundle install                 # first-time / after Gemfile change
bundle exec jekyll serve       # local dev at http://localhost:4000 with live reload
bundle exec jekyll build       # static build to _site/ (gitignored)
```

Ruby version is pinned in `.ruby-version`. The `github-pages` gem controls Jekyll / plugin versions to match what GH Pages itself runs.

## Layout architecture (the non-obvious bit)

There is exactly **one layout**: `_layouts/default.html`. It overrides the midnight theme's default layout. Two things to know about it:

- **Navigation is hard-coded as HTML** inside the layout, not driven by `_data/` or front matter. Every link (Home, Code, Lab, App, Physical, Video Podcast) lives directly in `_layouts/default.html`. Editing the nav means editing that file.
- **Every page renders a footer listing of all posts** via a Liquid loop over `site.categories.construction` at the bottom of the layout. Posts are categorized via `categories: construction` in their front matter — that's the only categorization mechanism in use.

`_includes/head-custom.html` exists but is empty (placeholder hook for the midnight theme's custom head injection).

## Content conventions

- **Pages** are markdown at the repo root with YAML front matter (no `layout:` key — they get `default` automatically). Examples: `index.md`, `process.md`, `tenscript.md`.
- **Posts** live in `_posts/YYYY-MM-DD-slug.md` with front matter including `title`, `description`, `date`, and `categories: construction`. Drop the `construction` category and the post will not appear in the per-page footer listing.
- **Drafts** in `_drafts/` are excluded from builds by default; serve with `--drafts` to preview.
- **Images** live under `/images/`, mostly organized by post date (`/images/2020-06/`, etc.). The directory is **large (~341 MB, 500+ files)** — avoid bulk operations like `find` over the whole tree without a constraint, and don't `git add -A` blindly.
- **No collections, no `_data/`, no custom plugins** beyond `jekyll-feed`.

## Tone of the site

The current site reads as a technical-poetic manifesto for open-source tensegrity — mixes engineering, philosophy, mathematical detail (golden ratio, eigenvalues), and build-log narrative. References Snelson, Fuller, Flemons. Useful context when editing copy: terse marketing voice is not the house style.
