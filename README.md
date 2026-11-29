# my-repo

A zero-dependency GitHub Pages starter built with hand-written HTML5 and CSS — and the four-page **GitHub SEO guide** that explains how to make a repository like this one findable.

**Live site:** [yummy1953g-ops.github.io/my-repo](https://yummy1953g-ops.github.io/my-repo/) · **Guide:** [/docs/](https://yummy1953g-ops.github.io/my-repo/docs/)

## What's here

| Path | What it is |
| --- | --- |
| `index.html` | The starter homepage — semantic HTML5, skip link, JSON-LD `WebSite` |
| `styles.css` | One stylesheet for the whole site, light and dark by `prefers-color-scheme` |
| `docs/` | The GitHub SEO guide: overview, metadata, checklist, indexing |
| `robots.txt`, `sitemap.xml` | Crawl directives and all five indexable URLs |
| `assets/social-preview.png` | 1280×640 social preview, upload it in Settings → Social preview |
| `profile/README.md` | Profile README, staged for the `yummy1953g-ops/yummy1953g-ops` repo |
| `PROJECT.md` | One-page project brief: purpose, audience, stack, status |

## The guide

- **[Overview](docs/index.html)** — what "GitHub SEO" actually means, and what you can only earn
- **[Names, descriptions and topics](docs/metadata.html)** — the three fields GitHub search weighs most, with before/after examples
- **[Checklist](docs/checklist.html)** — twelve changes in order of impact
- **[Pages, indexing and measurement](docs/indexing.html)** — sitemaps, canonicals, Search Console, honest expectations

## Features

- Semantic HTML5 structure
- Responsive, accessible CSS, keyboard accessible, skip link
- Automatic dark mode via `prefers-color-scheme`
- No frameworks, no build step, no JavaScript
- Search metadata, Open Graph, Twitter cards and JSON-LD structured data
- GitHub Pages compatible with Jekyll disabled (`.nojekyll`)
- MIT licensed

## Preview locally

```bash
python3 -m http.server 8000
```

Visit `http://localhost:8000`.

## Deploy

Push to the `main` branch. In repository settings, enable **Pages** and select **Deploy from a branch** → `main` → `/ (root)`.

## A note on rankings

Nothing here guarantees a search position. The site applies every relevance signal a maintainer controls — names, descriptions, topics, structured content, sitemap — because those are the parts that can be done properly. Authority signals (stars, backlinks, time) cannot be manufactured [and are what actually decide competitive rankings](docs/indexing.html).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT License](LICENSE).
