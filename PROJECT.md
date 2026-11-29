# Project brief

A short, factual summary of this repository. Use it for forms, listings, and onboarding.

## Topic and purpose

Two things in one repository:

1. **A GitHub Pages starter** — zero-dependency HTML5 and CSS, no build step, accessible, with SEO metadata and JSON-LD.
2. **A GitHub SEO guide** — four pages of documentation on making a repository discoverable in GitHub search and on Google: names, descriptions, topics, README structure, sitemaps, canonicals, Search Console and honest measurement.

The guide separates **relevance signals** that a maintainer directly controls from **authority signals** — stars, forks, backlinks, sustained activity — which it states plainly cannot be manufactured or guaranteed. The repository applies every technique the guide documents, so it doubles as a worked example.

## Target audience

- **Primary:** open-source maintainers and solo developers who have published a repository and want it found — English-speaking, global.
- **Secondary:** developers who want a minimal, accessible static-site starting point without a toolchain.
- **Not the audience:** SEO agencies, or anyone seeking guaranteed rankings.

## Preferred technologies

| Layer | Choice |
| --- | --- |
| Site | Hand-written HTML5 + CSS, no build step, no framework |
| Styling | Single `styles.css`, custom properties, automatic dark mode, `:focus-visible`, skip link |
| Scripting | None, except `application/ld+json` structured data |
| Hosting | GitHub Pages with `.nojekyll` so files are served verbatim |
| Docs | GitHub-flavoured Markdown |
| Tooling | `gh` CLI |
| Dependencies | Zero — no package manager, no lockfile, no CI required |
| License | MIT |

The stack is deliberately boring: a guide about reliable indexing should not itself depend on a pipeline that can break.

## Existing website, demo, or related repository

- **Live site:** not yet published. GitHub Pages must be enabled manually (Settings → Pages → source `main`, folder `/`). Until then the absolute URLs in `canonical`, `og:image` and `sitemap.xml` do not resolve.
- **Local preview:** `python3 -m http.server 8000 --bind 0.0.0.0` from the repository root.
- **Related repositories:** none. This is the only repository.
- **Profile README:** not published. `profile/README.md` is staged and contains `⟪…⟫` placeholders for personal details; the `yummy1953g-ops/yummy1953g-ops` repository does not exist yet.

## Site structure

```
/                       starter homepage
/styles.css             shared stylesheet
/docs/                  guide overview
/docs/metadata.html     names, descriptions, topics
/docs/checklist.html    ordered checklist
/docs/indexing.html     Pages, indexing, measurement
```

## Non-goals

- Providing or selling ranking guarantees.
- Keyword stuffing, hidden text, star inflation, or any tactic that misrepresents the project.
- Client-side JavaScript, analytics, or tracking of any kind.

## Status

| Item | State |
| --- | --- |
| Content | Complete: starter page, 4 guide pages, checklist, license, contributing |
| Site | Verified locally (all routes 200); not yet hosted |
| Repository metadata | Not set — needs description, topics, homepage via the web UI |
| Social preview | Image ready at `assets/social-preview.png`; needs manual upload |
