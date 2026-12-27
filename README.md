# aaronroy.com

Personal blog for Aaron Michael Roy, built with Astro, Tailwind CSS, MDX, Expressive Code, and Playwright smoke tests. Hosted on Vercel at [aaronroy.com](https://aaronroy.com).

## Quick Start

```bash
npm install
npm run dev        # http://localhost:4321 (includes draft: true posts)
npm run build      # production build → dist/
npm run preview    # preview production build
npm run test       # build + Playwright smoke & unit tests (port 4321 must be free)
npm run test:quick # tests only, using existing dist/
```

First-time test setup requires Chromium: `npx playwright install chromium`.

## Structure

- `src/content/blog/` — Markdown/MDX posts (schema in `src/content/config.ts`)
- `src/content/competitive-analysis/` — Markdown copy for `/competitive-analysis/*`
- `src/pages/`, `src/layouts/`, `src/components/`, `src/utils/` — Astro routes, layouts, UI, and ranking/SEO helpers
- `src/config.ts` — Site metadata, author entity schema, `LATEST_COUNT`, `BUTTONDOWN_USERNAME`
- `public/` — Static assets (`images/`, `og-images/`, `cx/`, `robots.txt`, `llms.txt`)
- `scripts/` — Category counter, IndexNow submitter, and GSC URL Inspection report
- `tests/` — Playwright smoke tests (`smoke.spec.ts`) and related-reading unit tests (`related.spec.ts`)
- `.agents/skills/blog-publish/` — Repo-local skill for scaffolding drafts and publishing posts in one commit

## Agent & Contributor Guide

See [AGENTS.md](AGENTS.md) for architecture invariants, SEO/sitemap rules, analytics wiring, and publishing conventions.

## License

Content copyright © Aaron Roy. Code is MIT licensed — see [LICENSE](LICENSE).
