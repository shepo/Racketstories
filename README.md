# Racket Stories

A light-hearted group blog about club racket sports (tennis, padel, squash, pickleball) told from the court, the clubhouse and the car park. It's styled like an old Blogspot blog on purpose: dated header, sidebar archive tree, label cloud, hit counter, "Older Posts" paging and a "Next Blog»" button that takes you somewhere random.

The stories are the posts from the Rallio blog, rewritten as personal first-person accounts by club contributors. Jake is real; everyone else (Bev, Dan, Priya, Graham, Coach Terry, Coach Mel and Malcolm) is a composite character. A new post is drafted every Thursday morning as a draft PR (see [Publishing a story](#publishing-a-story)). The About page and the footer say so.

## How it's built

- `build.mjs` is a static site generator with no dependencies (Node 18+). It reads `content/` and writes plain HTML to `dist/`.
- CSS is inlined into every page (about 9 KB). The only JavaScript is a few small inline scripts: the "Next Blog»" randomiser, the search page and, on the live site only, analytics and the cookie banner. Fonts are system fonts.
- Images are served as WebP at 400 and 800 pixels wide, with an 800-pixel JPEG fallback. Each one has a width and height set, and every image except the first is lazy-loaded.
- For SEO the build adds a canonical URL, meta description, Open Graph and Twitter tags to every page. Posts carry `BlogPosting` and `BreadcrumbList` JSON-LD, the home page carries `WebSite` and `Blog`, and author pages carry `ProfilePage`. It also writes `sitemap.xml`, `robots.txt`, an Atom feed at `/feeds/posts/default.xml` and a 404 page.
- Every outbound link to rallio.io gets UTM tags at build time (`utm_source=racketstories`, `utm_medium=referral`, `utm_campaign=blog`, `utm_content=<page>`, or `feed` in the Atom feed). Google Play links carry the same tags in their `referrer` parameter. Write plain Rallio links in posts and the build tags them.
- Analytics: PostHog (EU cloud, project RacketStories), cookieless unless the visitor accepts cookies in the cookie banner. Session recording and surveys are off. The token and hosts are in `content/site.json` (`posthog`). It's only added to Cloudflare's master build (`WORKERS_CI` set, not a preview), or a local build with `POSTHOG=1`, so previews and local builds send nothing. It goes through PostHog's managed reverse proxy at `p.racketstories.com` (a CNAME in Cloudflare DNS to PostHog's EU proxy), so the script and events come from our own subdomain and ad blockers don't drop them. The CSP allows that one host and nothing else.
- URLs follow the Blogspot pattern, minus the `.html`: `/2026/10/post-slug`, `/search/label/padel/`, `/2026/10/`, `/p/about` and `/profile/bev`.

```bash
npm run build                      # writes dist/ and runs the security check (SITE_URL defaults to https://racketstories.com)
SITE_URL=http://localhost:8080 npm run serve   # build and preview at localhost:8080 (Cloudflare-style URLs)
```

## Writing a post

Add `content/posts/<slug>.md`:

```markdown
---
title: My post title
seoTitle: Plain searchable topic first   # used in <title> only, 43 characters at most
date: 2026-11-02T20:15        # UK local time
author: bev                   # a key from content/authors.json
labels: Tennis, Mixers
description: One or two sentences for search results and link previews, 160 characters at most.
image: night-courts           # a name from static/images (used for og:image)
imageAlt: What the image shows
---

The first paragraphs appear on the home page.

![Alt text](night-courts "Optional caption")

<!--more-->

The rest of the post. Supported markdown: ## and ### headings, **bold**, *italic*, [links](https://...), - and 1. lists, > quotes, --- and a "P.S." paragraph.
```

The build stops if a page's title is over 60 characters (including the " | Racket Stories" the site adds, which leaves 43 for `seoTitle`), if a description is over 160, or if a label has no entry in `content/labels.json`. Without a `seoTitle` the post's `title` is used, and the same limit applies. `content/WRITING.md` is the full house guide: who writes, how it should sound, and what to check before opening a PR.

Comments for a post go in `content/comments/<slug>.json`, an array of comments with the same name as the post file. One file per post means post PRs never edit the same file, so merging one doesn't make the others conflict. The build stops if a comments file doesn't match a post. There's no comment form: every post's comment box points readers to the [Facebook group](https://www.facebook.com/groups/2578495509243593/), where the conversation actually happens. The group link lives in `content/site.json` (`links.facebook`).

To add photos, put full-size JPEGs in a folder and run `scripts/optimise-images.sh <folder>` (needs ImageMagick).

## Publishing a story

A scheduled Claude task drafts one story a week, on Thursday at 08:54 UK time. It follows `content/WRITING.md`, works on a `claude/post-YYYY-MM-DD` branch and opens a draft PR, which gets its own Cloudflare preview. Drafts can wait as long as they like, and they can go out in any order.

Jake reviews every draft, and nothing is merged until Jake says so. To publish one:

1. Bring the branch up to date with `master`.
2. Set the post's `date` to the day it goes live. The date is part of the URL (`/2026/12/post-slug`) and decides where the post sits on the home page, so an old draft date buries it.
3. Move the comment dates so they follow the new post date.
4. Check that `npm run build` passes. An older draft can fail on a rule that was added after it was written.
5. Mark the PR ready and squash-merge it. The push to `master` deploys it.

## Deploying

The site is hosted on **Cloudflare Workers** (static assets only, no Worker code) at **https://racketstories.com**.

- `wrangler.jsonc` points Cloudflare at `dist/`, attaches the `racketstories.com` custom domain, serves `dist/404.html` for unknown URLs, and serves `a/b.html` at `/a/b`. That is why pages are linked without `.html`.
- `build.mjs` writes `dist/_headers`: a Content Security Policy that only lets the build's own inline scripts run (by hash) and loads nothing from other sites, plus HSTS, `X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy` and image caching. PR preview builds (any `WORKERS_CI_BRANCH` other than `master`) also get `X-Robots-Tag: noindex` and a `Disallow: /` robots.txt, so drafts stay out of Google.
- `npm run build` runs `scripts/security-check.mjs` after the build: headers and CSP, no inline handlers or `javascript:` links, nothing external, `rel=noopener` on outbound links, no broken internal links, no secrets. A failure stops the Cloudflare deploy. `/pentest` (`.claude/skills/pentest/SKILL.md`) is the fuller review for code changes.
- The repo is connected to the Worker through **Workers Builds**. Every push to `master` runs `npm run build` and then `npx wrangler deploy`. Other branches (every PR) run `npx wrangler preview` and get a preview link on the PR. Previews need the `previews` block in `wrangler.jsonc` and Wrangler 4.135+, which is pinned in `package.json`.
- `SITE_URL` defaults to `https://racketstories.com`, so canonicals, the feed, the sitemap and `robots.txt` use it.

To deploy by hand instead: `npm run deploy` (needs `npx wrangler login` first).

`npm run serve` builds the site and previews it at http://localhost:8080 with the same URL rules as Cloudflare.
