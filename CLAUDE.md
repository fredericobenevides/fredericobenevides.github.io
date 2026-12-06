# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal one-page site for Frederico Benevides, built with Hugo and served at https://www.fredericobenevides.com (custom domain set by `static/CNAME`). Bilingual: English at `/`, Brazilian Portuguese at `/pt/`.

## Commands

- `hugo server` — local dev server with live reload.
- `hugo --minify --gc` — production build into `public/` (same command CI runs). `public/` and `resources/` are gitignored.

There are no tests or linters. A clean `hugo --minify --gc` build (no WARN/ERROR) is the check. Standard Hugo is enough (no SCSS, so extended is not required). Minimum Hugo is 0.158 (`locale`/`label` language keys, `hugo.Data`, `_partials/`).

## Deployment

`.github/workflows/gh-pages.yml` builds on every push and PR. On pushes to `main` (plus a yearly cron and manual runs) it uploads `public/` as a Pages artifact and deploys it with `actions/deploy-pages`; Pages source is "GitHub Actions", so there is no `gh-pages` branch. Hugo is pinned with `HUGO_VERSION` there; bump it on purpose.

## Architecture

- `hugo.toml` — site config, languages (`en`, `pt`) and `[params]` (email, GitHub, LinkedIn, photo).
- `data/resume/{en,pt}.yaml` — all CV content (about, profile, jobs, earlier career, skills, education, certifications). Read with `index hugo.Data.resume site.Language.Lang`. Keep both files in sync; the source is the CV in `~/org` (`*curriculo_enxuto*.org`).
- `i18n/{en,pt}.toml` — UI strings.
- `content/` — `_index.md` (home) and `blog/_index.md` per language. The blog is ready but has no posts; its nav link appears only once `blog` has regular pages. New post: `hugo new blog/my-post.md` (and `my-post.pt.md` for the translation).
- `themes/fred/` — the theme (vendored, written from scratch):
  - `layouts/baseof.html`, `home.html`, `list.html`, `single.html`, `404.html`
  - `layouts/_partials/` — `head`, `header` (nav, language switch, theme toggle), `section-title`, and `sections/{hero,about,experience,skills,education,certifications,contact}.html`
  - `assets/css/main.css` — plain CSS with custom properties; Dracula-inspired dark palette and an Alucard-like light palette under `[data-theme]`
  - `assets/js/main.js` — theme toggle (saved in localStorage) and active-section nav highlight. The page works without JS.

## Accessibility rules

Accessibility is a requirement. Keep: skip link, landmarks, one `h1`, `lang`/`hreflang`, visible `:focus-visible`, `prefers-reduced-motion` and `forced-colors` support. Decorative "code" tokens in headings and prompts are `aria-hidden`. Every text color must pass WCAG AA (4.5:1) on `--bg` and `--surface` in both themes; the stock Dracula comment color fails, so `--comment` is lighter.

## Future (not done yet)

Three.js, blog posts, analytics, contact form (Formspree).

## Commits

Do not add `Co-Authored-By: Claude` (or any Claude attribution) to commit messages. Commits are authored by Frederico only.
