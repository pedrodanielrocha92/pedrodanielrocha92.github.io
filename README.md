# Pedro Daniel Rocha

[![Live site](https://img.shields.io/badge/🌐%20Live%20Site-pedrodanielrocha92.github.io-181717?style=for-the-badge)](https://pedrodanielrocha92.github.io/)

[![Deploy](https://github.com/pedrodanielrocha92/pedrodanielrocha92.github.io/actions/workflows/deploy.yml/badge.svg)](https://github.com/pedrodanielrocha92/pedrodanielrocha92.github.io/actions/workflows/deploy.yml)

Personal academic website of **Pedro Daniel Rocha, MSc, Eng** — computer vision researcher and Ph.D. candidate at the University of Coimbra (Portugal), affiliated with the [Instituto de Telecomunicações](https://www.it.pt/).

> **Live site:** [https://pedrodanielrocha92.github.io/](https://pedrodanielrocha92.github.io/)

Applied research on computer vision for automated inspection: deep learning for electrical grid asset inspection, active learning, data-centric AI, and embedded vision for on-site deployment.

**Interests:** Computer Vision · Automated Inspection · Data-Centric AI · Multimodal Datasets · Deep Learning · Embedded Vision · Efficient Sensing · Intelligent Systems

## Site sections

| Section | URL | Contents |
| :--- | :--- | :--- |
| Home | [/](https://pedrodanielrocha92.github.io/) | Biography, CV download, research, papers, presentations, and events at a glance |
| Experience | [/experience/](https://pedrodanielrocha92.github.io/experience/) | Research, industrial, and teaching experience |
| Publications | [/#papers](https://pedrodanielrocha92.github.io/#papers) | Papers (conferences & journals) with abstracts, figures, BibTeX, PDFs — and, for selected works, embedded slide decks and presentation videos |
| Events | [/#events](https://pedrodanielrocha92.github.io/#events) | Conference talks, workshops, and teaching events (e.g. ICIP 2026, ISPA 2025, JPEG, Jornadas IT) |
| Projects | [/projects/](https://pedrodanielrocha92.github.io/projects/) | Research and applied projects |
| Slides | [/slides/](https://pedrodanielrocha92.github.io/slides/) | Presentation decks published as interactive HTML slides |
| CV & documents | [/uploads/](https://pedrodanielrocha92.github.io/uploads/resume.pdf) | [CV (PDF)](https://pedrodanielrocha92.github.io/uploads/resume.pdf) plus theses and final-project reports under `/uploads/docs/` |

## Profile

- [Google Scholar](https://scholar.google.com/citations?user=o2Ggia8AAAAJ)
- [ORCID](https://orcid.org/0009-0004-8184-7779)
- [ResearchGate](https://www.researchgate.net/profile/Pedro-Daniel-Rocha)
- [GitHub](https://github.com/pedrodanielrocha92)
- [Kaggle](https://www.kaggle.com/pedrodanielrocha)
- [LinkedIn](https://www.linkedin.com/in/pedrodanielrocha/)

## Technology

This site is a static website built with [Hugo](https://gohugo.io/) on top of the [HugoBlox](https://github.com/HugoBlox/kit) *Academic CV* template (MIT licensed).

- **Hosting** — [GitHub Pages](https://pages.github.com/), deployed automatically by [GitHub Actions](.github/workflows/deploy.yml) on every push to `main` (deployment host configured in [`hugoblox.yaml`](hugoblox.yaml)).
- **Search** — [Pagefind](https://pagefind.app/) full-text search, generated at build time.
- **Slides** — Markdown slides with an HTML/reveal.js presentation output.
- **Images** — processed by Hugo (responsive `webp` srcsets).

## Local development

Requires [Hugo Extended](https://gohugo.io/installation/) (version `0.165.0`, pinned in [`hugoblox.yaml`](hugoblox.yaml)) and [Node.js](https://nodejs.org/) with [pnpm](https://pnpm.io/).

```bash
pnpm install        # JS dependencies (preact, tailwind, pagefind)
hugo server         # dev server with live reload → http://127.0.0.1:1313
hugo --minify       # production build → public/
```

Or use the npm scripts from [`package.json`](package.json):

```bash
pnpm run dev        # hugo server --disableFastRender
pnpm run build      # hugo --minify + pagefind index
```

## Repository structure

```
content/
  _index.md          # homepage (block-based landing page)
  authors/           # author section (profile data lives in data/authors/)
  events/            # talks, workshops, teaching events
  publications/      # one folder per paper (front matter + figures + PDF + slides/)
  projects/          # project cards
  slides/            # HTML slide decks
  uploads/           # documents and images referenced by the homepage
  .demo/             # HugoBlox template demo content (not built; kept for reference)
data/authors/        # structured author profile (bio, education, experience, skills)
config/_default/     # Hugo config (hugo.yaml, menus.yaml, params.yaml)
assets/              # site assets (CSS, media, and the gallery Preact client)
layouts/shortcodes/  # custom shortcodes (e.g. the inline gallery)
.github/workflows/   # build, deploy, and publication-import automation
```

## License

Released under the [MIT License](./LICENSE.md).
Built with [HugoBlox](https://github.com/HugoBlox/kit) — thanks to [Lore Labs](https://lore.tech/) and the Hugo community.
