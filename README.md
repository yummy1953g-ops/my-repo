# GitHub SEO Guide — make your repositories discoverable

A practical guide to getting GitHub repositories found: in GitHub's own search, in Google, and in the places developers actually look. Covers repository names, descriptions, topics, README structure, social previews, GitHub Pages, and how to measure whether any of it worked.

This repository is also the worked example. Every technique documented here is applied to this project — the metadata, the topics, the README structure, the Pages site with `sitemap.xml` and `robots.txt`, and the social preview image.

**[Read the guide](https://yummy1953g-ops.github.io/my-repo/)** · [Checklist](https://yummy1953g-ops.github.io/my-repo/docs/checklist.html) · [Metadata](https://yummy1953g-ops.github.io/my-repo/docs/metadata.html) · [Indexing & measurement](https://yummy1953g-ops.github.io/my-repo/docs/indexing.html)

---

## What "GitHub SEO" actually means

Nobody controls ranking. GitHub's search and Google's index are both driven by relevance signals and by authority signals, and the authority ones — stars, forks, backlinks, sustained activity — cannot be manufactured. What you *can* control is relevance: the words and structure that tell both engines what a repository is about, plus the technical hygiene that makes a page indexable at all.

So this guide is deliberately split into two halves:

| You control directly | You can only earn |
| --- | --- |
| Repository name | Stars and forks |
| Description (used as the page's meta description) | Backlinks from other sites |
| Topics (each one is an indexable topic page) | Mentions in issues, blog posts, newsletters |
| README content and structure | Time in the index |
| License, homepage URL | Domain authority (for Pages sites) |
| Social preview image | — |
| `sitemap.xml`, `robots.txt`, canonical URLs | — |

The left column is a day of work. The right column is months. Anyone promising you the right column on demand is selling something.

## The short version

If you only do five things:

1. **Write a description that names the problem, not the vibe.** `"Zero-dependency CLI that converts CSV to JSON"` beats `"A cool tool I made"`. GitHub uses this text as the page's `og:description`, so it is literally your search snippet.
2. **Add topics.** They are not decoration — each topic (`csv`, `cli`, `data-conversion`) has its own browsable, indexable page on GitHub, and they are among the strongest relevance signals you control.
3. **Make your README's first paragraph a summary.** Search engines and GitHub both weight the opening text. Lead with what it does and who it's for, not a banner image or a table of contents.
4. **Ship a GitHub Pages site if you want Google traffic.** A README is indexed, but a real page with a title, canonical URL, `sitemap.xml` and structured data gives you control over the snippet and opens up queries GitHub itself won't rank for.
5. **Don't keyword-stuff.** Repeated keyword blocks read as spam to both GitHub's abuse systems and Google's ranking. Every technique here is about describing the project accurately — that is also what ranks.

## Repository layout

```
.
├── index.html            # Landing page served by GitHub Pages
├── docs/                 # In-depth guide pages (also the site's inner pages)
│   ├── checklist.html
│   ├── metadata.html
│   └── indexing.html
├── robots.txt            # Crawl directives + sitemap pointer
├── sitemap.xml           # All indexable URLs
├── assets/
│   └── social-preview.png
├── profile/README.md     # Profile README, to be copied to the <user>/<user> repo
└── CONTRIBUTING.md
```

## Quick checklist

- [ ] Repository name contains a real search term
- [ ] Description is one sentence, specific, and under ~160 characters
- [ ] 5–15 topics, all genuinely relevant
- [ ] README first paragraph summarizes the project
- [ ] README has an H1, sensible H2s, and descriptive link text
- [ ] License present (affects trust and reuse)
- [ ] Homepage URL points at the live site
- [ ] Social preview image set (1280×640)
- [ ] Pages site has unique `<title>`, meta description, and canonical URL
- [ ] `sitemap.xml` lists every page and is referenced in `robots.txt`
- [ ] Site submitted to Google Search Console
- [ ] Outbound links to the site from where your audience already is

Full version: [docs/checklist.html](docs/checklist.html).

## Honest expectations

- **Indexing is not instant.** A new site can take days to weeks to appear; a new repo's ranking for a competitive term may take months or never happen.
- **You will not rank for terms you didn't describe.** Target specific phrases your audience searches, not broad ones like "AI" or "tools".
- **Stars compound; nothing else does quite as much.** The best "SEO" for a repository is being genuinely useful to a specific group of people.
- **There is no setting anywhere that guarantees a ranking.** Not in GitHub, not in Search Console, not in any service.

## Contributing

Corrections and additions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
