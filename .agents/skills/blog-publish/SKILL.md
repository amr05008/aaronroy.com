---
name: blog-publish
description: Use when a post for aaronroy.com should go live or a new draft file is needed — "publish this", "ship this post", "put this on the site", "new blog post", a finished draft handed over as a Notion URL, repo file, or pasted text. For editorial feedback on the words, use blog-review instead; this skill handles the mechanics of getting a post onto the site.
argument-hint: <slug | file-path | notion-url | "new post about X">
---

# blog-publish

Get a post onto aaronroy.com in **one commit** — no nit-fix tail, no forgotten
curation steps. Editorial quality is blog-review's job; ideation and promotion
are content-plan's. This skill owns everything between "draft is done" and
"post is live and verified".

## Mode detection

- **No draft exists yet** ("new post about X") → **Scaffold**
- **Draft exists** (repo file, Notion URL, or pasted text) → **Publish**

## Scaffold mode

Create `src/content/blog/<kebab-slug>.md`:

```markdown
---
title: "<Title>"
description: "TODO-DESCRIPTION — replace before publish (120-160 chars, handcrafted)"
pubDate: <today>
categories: [<from the existing set only — see category rule below>]
draft: true
---
```

Tell Aaron the post's images belong in `public/images/<kebab-slug>/` and stop.
Writing happens outside this skill.

## Publish mode

### 1. Ingest

- Notion URL → fetch via Notion MCP (`notion-fetch`); download any images to
  `public/images/<slug>/`
- Pasted text → write to `src/content/blog/<kebab-slug>.md`
- Repo file → use as-is

If the post hasn't been through blog-review, offer it once; proceed either way.

### 2. Pre-publish checklist

Run every row. Each row's procedure is the check — "looks fine" is not a result.

| # | Check | Procedure |
|---|-------|-----------|
| 1 | Frontmatter schema | Parses as YAML; has title, description, pubDate; matches `src/content/config.ts`. `categories` must be the inline form (`categories: ["Bikes"]`): Obsidian rewrites it to a YAML list when Aaron edits properties, and the smoke test rejects that, so re-check right before committing |
| 2 | Description quality | 120–160 chars, specific and handcrafted. "Present" is not the bar — a placeholder or generic sentence fails this row |
| 3 | pubDate | Equals today's date. **Never a future date** — the build hard-fails on one (it would poison the sitemap's `<lastmod>`, including the homepage's) |
| 3b | updatedDate (edits only) | Republishing a post that's already live after a **material** content change? Add `updatedDate: <today>`. It drives the sitemap's `<lastmod>`, which is Google's signal to re-crawl — without it an edited post looks unchanged and may not be re-indexed for months. Typo fixes don't count; don't touch it for those, an inaccurate `<lastmod>` gets the whole site's discounted. Alternative Aaron uses when re-sharing a revised post: move `pubDate` to today instead (done for the LLM-costs post, 08-19 → 08-24); `<lastmod>` follows `pubDate`, so no `updatedDate`. His call, not the default |
| 4 | Categories pre-exist | A category is valid only if **another published post already uses it**. Check with `grep -l '<category>' src/content/blog/*.md*` excluding this post (`node scripts/count-categories.js` counts this post too, so its output self-confirms — don't trust a count of 1). Any new category → stop and ask Aaron |
| 5 | Image location + naming | Every post image lives in `public/images/<kebab-slug>/` with kebab-case filenames. No spaces anywhere in the path. Older folders with spaces (e.g. `Experiments with Strava MCP/`) are legacy warts, not precedent — move/rename and update references. Images pasted in Obsidian land in the gitignored `public/images/attachments/` as `![[...]]` embeds, which neither deploy nor render: move the file and rewrite it as a standard `![alt](/images/<slug>/<file>)` |
| 6 | Image weight | Each image ≤ 300 KB. Over → downscale to ≤ 1600px wide (`sips --resampleWidth 1600`) and/or `pngquant --quality=65-85` |
| 7 | Image references resolve | Every `![...]` path maps to a real file |
| 7b | Image captions | A visible caption is an italic line directly under the image (no blank line between): `![alt](...)` then `*caption*` — `.prose img + em` in `src/styles/global.css` styles it. Don't hand-write `<figure>/<figcaption>` HTML in new posts. Every post image already gets a 1px gray border from `.prose img` — don't add one to the image file |
| 7c | Embeds | Leave a blank line between an HTML embed (an Instagram `<blockquote>` and its `<script>`) and the next Markdown heading or paragraph, or it renders as literal text. Wrap each landscape YouTube `<iframe class="w-full h-full">` in `<div class="aspect-video my-6">` (Shorts: `aspect-[9/16] max-w-xs mx-auto`) and drop the pasted `width`/`height`, which overflow on mobile |
| 8 | OG image | If Aaron supplied one: resize/crop to 1200×630 → `public/og-images/<slug>-og.png`, set `heroImage`. If not: publish with the site default, and the gate report's Follow-ups section MUST contain "custom OG image". Never block on this row |
| 9 | External links | Fetch each once; non-200 → flag (fix or ask, don't silently delete Aaron's sentences — content edits get listed in the gate report) |
| 10 | Internal links | **Absolute, with a trailing slash**: `https://aaronroy.com/<slug>/`. Not root-relative — `src/pages/rss.xml.ts` only absolutizes `/images/`, `/og-images/` and `/videos/`, so a root-relative post link ships to feed readers as `href="/<slug>/"` and resolves against *their* domain. Missing the trailing slash costs a 308 and wastes the crawl signal |
| 10b | Link back into the archive | Does this post naturally reference something Aaron wrote before? If so, link it — and prefer an **older** post. As of 2026-08-08, 29 of 38 published posts had zero inbound links from any other post, and posts reachable only via the sitemap are measurably likelier to go uncrawled. Recent posts already link to each other; the pre-2024 archive is what's stranded. Suggest, never invent: verify the target exists before linking it. No natural fit → record "skipped: no natural link" in the gate report |
| 11 | llms.txt | Explicit decision: is this post evergreen/notable? Yes → add an entry to `public/llms.txt`. No → record "skipped: <reason>" in the gate report. Silence fails this row |
| 12 | Publish flip | Remove `draft: true` |
| 13 | Tests | `npm run test` passes. This is also the crawler-file guard: it verifies every post's `<lastmod>` matches its frontmatter, that none is future-dated, and that robots.txt's crawl-trap rules cover every user-agent group. A red run here is usually frontmatter, not the site |

### 3. Gate

Present, then **stop and wait for Aaron's go**:

1. The checklist as a table with per-row results
2. Any content edits made (changed sentences, removed links)
3. Diff summary (`git diff --stat`)
4. **Follow-ups** — deferred items (OG image, llms.txt reasoning)

### 4. Publish (only after "go")

`main` only accepts pull requests, so a direct push is rejected. Publish through one:

```bash
git fetch origin main && git switch -c publish/<slug> origin/main   # never from the current HEAD
git add <post + images> && git commit -m "Publish: <title>" && git push -u origin publish/<slug>
git diff --stat origin/main...HEAD   # must list only the post and its images
gh pr create --title "Publish: <title>" --body "<what, tests run, follow-ups>"
gh pr checks --watch && gh pr merge --squash --delete-branch
```

Branch from `origin/main` so commits sitting on whatever branch was checked out
can't ride along. `gh pr checks --watch` exits with "no checks reported" until
GitHub registers the `test` run: wait and rerun it, and never merge on that
message or on a failed check.

Aaron's "go" at the gate covers the merge of a content-only post; if the
`origin/main...HEAD` diff holds anything else (code, config), stop: that needs the
usual review first. Single commit; don't also run
/send-it for the post. Then verify live:
`curl -sI https://aaronroy.com/<slug>/` returns 200 (Vercel takes ~1 min) and
the post appears in `https://aaronroy.com/rss.xml`.

Once live-verified, ping IndexNow so Bing-family engines pick it up fast:

```bash
node scripts/indexnow-submit.js /<slug>/
```

(It fails loud if the key file or URL isn't live — rerun after the deploy
settles rather than skipping.)

Then remind Aaron to **send the Buttondown email notification** — the bottom-of-post
form promises subscribers "an email when I post something new", and on the Free plan
the send is manual (no RSS-to-email). A 2-line email in Buttondown (title, one
sentence, link to the live URL) keeps the promise; skipping it silently breaks it.
Agents can't send it — Aaron does this at buttondown.com/emails. Skip only if the
subscriber count is zero (check the Buttondown dashboard).

Report the live URL, follow-ups (including whether the Buttondown send happened
or is on Aaron), and point at content-plan for promotion.

## Common mistakes

- **Category self-confirmation** — validating categories against a list that
  includes the post being checked. The baseline test shipped a brand-new
  category this way.
- **Treating legacy files as convention** — the repo contains pre-cleanup
  warts (folders with spaces, heavy images). The rules above override
  whatever git history suggests.
- **"Description present" ≠ "description done"** — row 2 is a quality bar,
  not an existence check.
- **Silent OG fallback** — publishing with the default image is fine;
  publishing without *saying so* is not.
- **Inventing a category** — `blog-review` used to recommend "AI" and "Product
  Management", neither of which exists (they're **Agents** and **Product**). A
  suggested category is not a verified one; row 4 is the check, and the dead
  `/category/ai/` URL in Search Console is what skipping it costs.
- **Editing robots.txt casually** — the crawl-trap `Disallow` rules are
  duplicated across user-agent groups deliberately (robots.txt is
  most-specific-user-agent-wins, so a named group ignores the `*` group entirely). Adding a
  new crawler as its own block silently exempts it. A smoke test catches this;
  don't "tidy" the duplication away.
- **Non-standard aspect ratio source image (row 8)** — Don't stretch or
  hard-crop a screenshot far from 1200×630 down to a sliver. Letterbox it:
  composite onto a 1200×630 canvas filled with the screenshot's own background
  color, scaled to keep text legible, and crop on a full clause/word rather
  than mid-word. `sips` can resize/crop but not paste onto a canvas, and this
  machine has no ImageMagick — use a throwaway `python3 -m venv` +
  `pip install pillow` for the compositing.
