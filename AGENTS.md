# AGENTS.md

Personal static blog for Aaron Michael Roy (Astro + Tailwind + Vercel, live at `aaronroy.com`). Read `package.json`, `src/config.ts`, `src/content/config.ts`, and `tests/smoke.spec.ts` directly for stack, schema, and test coverage — this file holds only non-obvious rules, traps, and workflow boundaries.

## Commands & Local Gotchas

- `npm run dev` — local dev server (shows `draft: true` posts; RSS always excludes drafts).
- `npm run test` — production build + Playwright suite (`tests/smoke.spec.ts`, `tests/related.spec.ts`). `npm run test:quick` skips the build. `.github/workflows/test.yml` runs the full suite on every pull request (so `blog-publish` posts are covered too, now that they go through a pull request).
- **Port 4321 must be free** for `npm run test`: Playwright starts its own preview server and refuses to reuse `npm run dev` so drafts aren't tested.
- **Local dates render a day early**: `toLocaleDateString` formats UTC-midnight `pubDate`s in local time while Vercel builds in UTC. Use `TZ=UTC npm run build` (or `TZ=UTC npm run dev`) when verifying dates locally.
- **`overrides` in `package.json`:** `@tailwindcss/typography` pins a vulnerable `postcss-selector-parser`; drop the override only once the plugin ships a patched pin or is removed (0.5.20 supports Tailwind 4 and still has the bad pin).
- **Playwright browser install hangs on the mini:** `npx playwright install` (1.57.0, Node 26) downloads the browser, then stalls at "extracting archive", and tests fail with "Executable doesn't exist". Workaround: stop it, `unzip` the archive it left in `$TMPDIR/playwright-download-*/` into `~/Library/Caches/ms-playwright/chromium_headless_shell-<build>/`, and `touch INSTALLATION_COMPLETE` there. Needed again after each Playwright bump until the installer is fixed.
- **Node 22.22.1 or later:** `sitemap` 10 (via `@astrojs/sitemap`) requires it. Not in `engines`, because Vercel would let that override the project's Node setting.

## Skills & Git Boundary

| Need | Skill | Location |
|---|---|---|
| Decide what to write / plan promotion | `content-plan` | `~/.agents/skills/` |
| Editorial feedback on a draft | `blog-review` | `~/.claude/skills/` |
| Scaffold a draft or publish live | `blog-publish` | `.agents/skills/blog-publish/` (symlinked at `.claude/skills/`) |
| Build or update `/cx/` course flyovers | `cx-flyover` | `~/.agents/skills/` (repo: `~/repos/cx-flyover`) |

- **Git boundary:** `main` only accepts pull requests (repository rule; a direct push is rejected). Publishing via `blog-publish` is one commit on a `publish/<slug>` branch and a PR, squash-merged once the `test` check passes: gate approval covers that merge, with no second-agent review for a content-only post (Vercel auto-deploys `main`; don't also run `/send-it`). Code, config, and infra changes use a branch + PR + review before merging. Rationale for `blog-publish` is in `docs/decisions/005-blog-publish-skill.md` (written when posts were pushed straight to `main`).

## Content & External Ownership

- **Obsidian vault symlinks:** Edit published posts directly in `src/content/blog/` (vault `_areas/blog/` symlinks here; vault `images/` symlinks to `public/images/`). **Never rename `public/images/`** (dangles the vault) and never copy a live post back to a vault draft.
- **Competitive Analysis plugin pages:** Copy lives in `src/content/competitive-analysis/{index,privacy,terms}.md` (edited via vault symlink `_areas/competitive-analysis/site`). **Keep the `## Support` heading** — plugin manifests link to `#support`.
- **Course flyovers (`public/cx/*.html`):** Owned by `~/repos/cx-flyover` and deployed via its `scripts/deploy.py --yes`. **Never hand-edit copies here.** Shared by direct link only: `noindex`, out of sitemap, unlinked from nav/posts.
- **Videos:** YouTube embeds (`@aaron_wa`) only — no self-hosted MP4s.
- **`/about/` copy:** Hand-written in `src/pages/about.astro`. The vault note `_areas/content/aaronroy.com/About Me.md` is the draft, not a symlink, so port changes by hand, and expand any `lnkd.in` shortlinks to the direct URL (review blocks opaque shortlinks).
- **Draft fixture:** Keep `src/content/blog/example-draft-post.md` (`draft: true`) — it is the sole draft exercising draft exclusion in builds and smoke tests.
- **Site config (`src/config.ts`):** Single source of truth for `LATEST_COUNT` (homepage latest posts), `BUTTONDOWN_USERNAME`, and `SITE`/`AUTHOR` JSON-LD entity `@id`s (`#website`, `#person`). Post `description` renders visibly as the dek under H1 (must be non-empty).

## SEO, Sitemap, Robots & Redirects

- **Category indexability (`src/utils/seo-categories.mjs`):** Only `INDEXABLE_CATEGORIES` are indexable; thin archives carry `noindex` (**never `noindex, nofollow`**) and stay out of the sitemap. The list must **exactly mirror** "Browse by topic" in `public/llms.txt` — change both together (enforced as set equality by `tests/smoke.spec.ts`).
- **Sitemap `<lastmod>` (`astro.config.mjs`):** Built from `updatedDate ?? pubDate`, never `new Date()`. Hard-fails on future dates or unparsed `categories:` (at config load) and on missing `<lastmod>` via an `astro:build:done` hook — keep that guard in `astro:build:done`, not `serialize()`, because `@astrojs/sitemap` swallows throws from `serialize()`, omits the sitemap, and exits 0.
- **`public/robots.txt`:** Blocks legacy WordPress/Elementor query-string crawl traps (`?lid=`, `*_page=`, `elementor_`). Rules are **duplicated into the AI-crawler stanza on purpose** (`robots.txt` is most-specific-user-agent-wins — don't "tidy" or split vendors into separate blocks; smoke tests assert per-group coverage). Cannot be a Vercel redirect (Vercel forwards query strings → infinite loop).
- **`vercel.json` redirects:** `permanent: true` emits **308** (not 301 — expected; don't write "301" in commits or "fix" it). `trailingSlash: 'always'` runs first, so unslashed sources take two hops. Add a slashed + unslashed redirect pair whenever renaming a category (see `/category/ai` → `/category/agents/`).
- **Related reading (`src/utils/related.ts`):** Slots 1–2 = weighted category relevance, slot 3 = coverage. **Relevance beats coverage deliberately** — don't weaken it for orphans.
- **`public/llms.txt`:** Static and hand-curated (the only place editorial curation lives); update when shipping a notable evergreen post.
- **Indexing & analysis scripts:**
  - `node scripts/indexnow-submit.js [/slug/ ...]` — submits to IndexNow (public key in `public/<32-hex>.txt`; run by `blog-publish` after live verify, no CI).
  - `node scripts/gsc-index-report.mjs [--post] [--dry-run]` — sweeps sitemap via GSC URL Inspection API (GCP service account in `~/.config/aaronroy-indexing/env`, state in `~/.config/aaronroy-indexing/gsc-state.json`).
  - `node scripts/count-categories.js` — current category counts (includes drafts/new posts; don't use alone to verify pre-existing categories).

## Email Notifications (`src/components/EmailNotify.astro`)

- Notification layer ("Notify me", never "Subscribe") rendered **only** on blog posts and `/about/` (never homepage, archives, footer, or popups).
- In `BlogPost.astro`, it sits directly after the article (`-mt-7` tucks into article bottom padding — inserting anything between them overlaps).
- Native form POST to `https://buttondown.com/api/emails/embed-subscribe/${BUTTONDOWN_USERNAME}` — keep `.com` (legacy `.email` 301s and downgrades POST). Free plan = manual sends per post. `/subscribed/` and `/confirmed/` must stay `noindex` and sitemap-excluded.
- Fires PostHog `email_notify_submitted` via `sendBeacon` when present, but never depends on PostHog.

## Analytics (`src/components/PostHogAnalytics.astro` + Vercel Analytics)

- Emits nothing when `PUBLIC_POSTHOG_KEY` is unset (see `.env.example`). Anonymous (`person_profiles: 'identified_only'`), no session recording, honors `respect_dnt`.
- **Reverse proxy (`/zuko/*` in `vercel.json`):** Same-origin proxy resists adblockers (`/zuko` is intentionally non-obvious — don't rename to `/ingest` or `/analytics`). Because `trailingSlash: 'always'` conflicts with `:path*` on trailing-slash POST paths, each trailing-slash endpoint (`/zuko/e/`, `/zuko/i/v0/e/`, `/zuko/flags/`, `/zuko/decide/`) **must have an explicit literal rewrite** or captures silently 404.
- **Querying:** Project `491375` (dashboard `1782625`). Query through `content-plan`'s `scripts/posthog-dashboard` (key in `~/.config/posthog/personal-api-key`), **not** the PostHog MCP (disabled for token cost; defaults to another project). Ad-hoc queries must exclude legacy `/hynews/*` scanners (they spoof browser UAs and bypass `$virt_is_bot`) and cannot use lifecycle insights (no anonymous person profiles under `identified_only`).

## Where we left off

As of 2026-12-31:
- **Buttondown send is batched:** no email went out for the 2026 CX post (`/spills-thrills-and-mud-2026-cx-season/`, #20). Aaron plans another post in January 2027 and one Buttondown send at the end of January covering both, so don't prompt for a send when the January post is published.
- Major upgrade planned for January 2027: Astro 5 → latest and Tailwind 3 → 4. The remaining `npm audit` findings can only be cleared by it. Until then, don't run `npm audit fix --force`.
