# Project brief

A short, factual summary of this repository. Use it for forms, listings, and onboarding.

## Topic and purpose

**GitHub SEO Guide** — documentation on making GitHub repositories discoverable in GitHub search and on Google.

It covers the relevance signals a maintainer directly controls: repository names, descriptions, topics, README structure, social previews, GitHub Pages, `sitemap.xml` and `robots.txt`. It separates those from authority signals — stars, forks, backlinks, sustained activity — which it states plainly cannot be manufactured or guaranteed.

Two properties define the project:

1. **It is a worked example.** Every technique it documents is applied to this repository: metadata, topics, structured README, a Pages site with a sitemap and robots.txt, and a social preview image.
2. **It refuses ranking guarantees.** The guide says in four separate places that no technique guarantees a position, because that claim would be false.

## Target audience

- **Primary:** open-source maintainers and solo developers who have published a repository and want it found — English-speaking, global.
- **Secondary:** developers writing their first README, or moving documentation from a README to a Pages site.
- **Not the audience:** SEO agencies, or anyone seeking guaranteed rankings.

## Preferred technologies

| Layer | Choice |
| --- | --- |
| Site | Hand-written HTML5 + CSS, no build step, no framework |
| Scripting | None, except `application/ld+json` structured data |
| Hosting | GitHub Pages with `.nojekyll` so files are served verbatim |
| Docs | GitHub-flavoured Markdown |
| Tooling | `gh` CLI |
| Dependencies | Zero — no package manager, no lockfile, no CI required |
| License | MIT |

The stack is deliberately boring: a guide about reliable indexing should not itself depend on a pipeline that can break.

## Existing website, demo, or related repository

- **Live site:** not yet published. GitHub Pages must be enabled manually (Settings → Pages → source `main`, folder `/`); the token used in this session lacks the settings permission. Until then, the absolute URLs in `canonical`, `og:image` and `sitemap.xml` do not resolve.
- **Local preview:** `python3 -m http.server 8000 --bind 0.0.0.0` from the repository root.
- **Related repositories:** none. This is the only repository.
- **Profile README:** not published. `profile/README.md` is staged and contains `⟪…⟫` placeholders for personal details; the `yummy1953g-ops/yummy1953g-ops` repository does not exist yet.

## Non-goals

- Providing or selling ranking guarantees.
- Keyword stuffing, hidden text, star inflation, or any tactic that misrepresents the project.
- Tracking individual visitors; there is no analytics and no client-side JavaScript.

## Status

| Item | State |
| --- | --- |
| Content | Complete: README, 3 guide pages, checklist, license, contributing |
| Site | Built and verified locally (all routes 200); not yet hosted |
| Repository metadata | Not set — needs description, topics, homepage via the web UI |
| Social preview | Image ready at `assets/social-preview.png`; needs manual upload |
