<div align="center">

[![English](https://img.shields.io/badge/English-blue?style=for-the-badge)](README.md) [![简体中文](https://img.shields.io/badge/简体中文-gray?style=for-the-badge)](README_CN.md)

</div>

---

# GDPM Website

> Official website for [GDPM](https://github.com/Abyss-PlayerEG/godot-gdpm) — Godot Dependency Package Manager.

---

## Features

- **Full-page scroll** — GSAP animations with Lenis smooth scrolling
- **Versioned docs browser** — sidebar TOC with sliding indicator, version selector, prev/next pager, and a mobile drawer
- **GitHub integration** — version list, downloads, and release notes rendered as Markdown
- **Copy buttons** — one-click copy on install commands and docs code blocks
- **API proxy** — Cloudflare Functions with edge caching for GitHub & docs traffic
- **Internationalization** — EN/ZH throughout; the docs language is synced to the URL
- **Dark theme** — Godot blue (#478CBF) accent
- **Responsive + 404** — mobile-first layout with a custom not-found page

## Tech Stack

- **Vue 3** + **TypeScript** + **Vite**
- **vue-router** / **vue-i18n** — routing & internationalization
- **GSAP** + **Lenis** — animations & smooth scrolling
- **marked** — Markdown rendering (docs pages & release notes)
- **Tailwind CSS** — styling
- **Cloudflare Pages** — hosting & Functions

## Routes

| Route | Page |
|-------|------|
| `/` | Home |
| `/version/list` | All releases |
| `/version/:version` | Release detail & downloads |
| `/docs/:version?/:lang?/:page?` | Documentation |
| `*` | Custom 404 |

## Development

```bash
pnpm install          # Install dependencies

pnpm dev              # Vite dev server (proxies mirror the Functions)
pnpm dev:wrangler     # Local Cloudflare Pages + Functions

pnpm lint             # ESLint
pnpm typecheck        # vue-tsc
pnpm build            # Type-check + production build
pnpm run deploy       # Build + wrangler pages deploy
```

Notes for local dev:

- The docs proxy fetches the network through Node; run `pnpm dev` with
  `NODE_USE_ENV_PROXY=1` when docs pages come back empty.
- Put a GitHub token in `.dev.vars` (copy `.dev.vars.example`) to avoid
  anonymous rate limits on the `Latest` badges. It is gitignored.

## Documentation Content

Docs pages are **not stored in this repository**. The Markdown lives in the
[godot-gdpm repository](https://github.com/Abyss-PlayerEG/godot-gdpm/tree/main/docs)
(`docs/<tag>/<lang>/*.md` plus `docs.json` manifests) and reaches the
browser through the same-origin `/api/docs` proxy: `raw.githubusercontent.com`
first — it is the source of truth on the `main` ref — with the jsDelivr CDN
as an availability fallback. To change docs content, open a PR against gdpm;
this site only renders it.

## API Proxy

Both proxies run as Cloudflare Functions and are mirrored by the Vite dev server:

| Route | Upstream | Cache |
|-------|----------|-------|
| `/api/releases` | GitHub Releases API | browser 1h / edge 2h |
| `/api/docs` | raw.githubusercontent → jsDelivr CDN fallback | browser 5min / edge 30min |

Benefits:

- Higher rate limit (5000/hour vs 60/hour)
- Token stored securely in environment variables, never shipped to the browser
- Same-origin requests — no CORS, no direct GitHub/jsDelivr calls from clients
- Edge caching reduces upstream traffic

## Environment Variables

| Variable | Description | Where to set |
|----------|-------------|--------------|
| `GITHUB_TOKEN` | GitHub API token (releases + `Latest` badge) | Cloudflare Dashboard; local `.dev.vars` |

## Project Structure

```
├── functions/api/
│   ├── releases.ts       # GitHub releases proxy
│   └── docs.ts           # docs proxy (raw → CDN fallback)
├── src/
│   ├── components/       # Vue components (incl. docs/ sidebar & MarkdownView)
│   ├── composables/      # Composables (docs, releases, scroll, modals…)
│   ├── router/           # Vue Router config (+ dev-only routes)
│   ├── utils/            # Markdown pipeline & docs fetching
│   ├── views/            # Home · Download · Versions · Docs · NotFound
│   └── i18n.ts           # EN/ZH messages
├── vite.config.ts        # Vite config (dev proxies mirror the Functions)
└── wrangler.toml         # Cloudflare Pages config
```

## License

GPL-3.0 License — see [LICENSE](LICENSE) for details.
