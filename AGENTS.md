# AGENTS.md for jonmagic.com

## Core commands

- Build: `npm run build`
- Serve locally: `npm run start`
- Install dependencies: `npm ci`

There are no explicit lint, test, docs, or migration scripts.

## Architecture

- Static site built with Eleventy.
- Source content and assets live under `src/`.
- Blog posts live in `src/posts/*.md`.
- Post images live in `src/images/posts/{post-slug}/`.
- Build output is `_site/`.
- GitHub Pages deploys `_site/` from pushes to `main`.

## Style conventions

- Use 2 spaces for JS, Nunjucks, CSS, and generated HTML snippets.
- Prefer single quotes in JS.
- Prefer double quotes in HTML/Nunjucks.
- Use CommonJS (`require`) in Eleventy config.
- Use lowercase kebab-case filenames and CSS classes.
- Prefer `.webp` images.

## Blog post conventions

- New posts go in `src/posts/{post-slug}.md`.
- Use simple date frontmatter for new posts.
- Every post needs the `post` tag.
- Post images go in `src/images/posts/{post-slug}/`.
- Markdown image paths should be `/images/posts/{post-slug}/{image}.webp`.
- Header art is usually generated as one source image with aspect ratio `5:N`, where `N = 2 * number_of_5x2_crops`, then cut into stacked 5:2 crops. If the crop count is unspecified, ask or assume 4 crops and document the 5:8 source-image assumption.
- Run `npm run build` after post, image, data, CSS, template, or redirect changes.

## Social redirect conventions

When a post will be shared on social platforms, create short first-party redirect pages instead of putting long UTM URLs in social copy.

Use these paths when the channel is relevant:

- LinkedIn: `src/li/{short-slug}.njk` -> `/li/{short-slug}/`
- Bluesky: `src/bsky/{short-slug}.njk` -> `/bsky/{short-slug}/`
- X: `src/x/{short-slug}.njk` -> `/x/{short-slug}/`
- Slack: `src/slack/{short-slug}.njk` -> `/slack/{short-slug}/`

Redirect pages should:

- set `layout: false` and `eleventyExcludeFromCollections: true`,
- use `meta name="robots" content="noindex, follow"`,
- set `link rel="canonical"` to the real post URL,
- include useful OG/Twitter title, description, and image metadata,
- redirect with meta refresh, JS, and a normal fallback link,
- use relative redirect targets so local testing stays on `localhost`,
- include only `utm_source=<channel>` and `utm_medium=social` unless there is a concrete reason to add more.

Example target:

```text
/posts/my-post/?utm_source=linkedin&utm_medium=social
```

Do not auto-post to social platforms or Slack. Draft copy and links, then wait for explicit human approval.

## Featured posts

The homepage shows up to 4 featured posts, sorted by numeric `featured`.

Publishing a post includes revisiting the homepage featured posts.

1. Query Plausible top pages for `jonmagic.com` with 30-day and 90-day ranges, even when all 4 featured slots are filled by posts less than 2 weeks old.
2. Give top billing to posts less than 2 weeks old. The newest post should be `featured: 1` with `new: true`; other still-new posts follow in reverse-chronological order without `new: true`.
3. Fill any remaining featured slots with the strongest existing posts by Plausible performance, preferring posts that are strong in both 30-day and 90-day views.
4. Check every non-latest featured post (including still-new <2-week-old posts in slots 2–4) against 30-day and 90-day Plausible traffic and set `popular: true` whenever its traffic is data-backed against the site's top posts.
5. Keep exactly 4 posts with numeric `featured` values and remove `featured` from posts that fall out of the homepage set.
6. Give each featured post a different `accent` color so the homepage cards are visually distinct.
7. Use badges only when they are still accurate, such as `new: true` for the latest less-than-2-week-old post and `popular: true` for any non-latest featured post with data-backed high traffic.

## Project skills

- `blog-post-creator`: use when creating or updating blog posts.
- `jonmagic-site`: use for site conventions and structure.
- `tsrs-release-site`: use only for Tri-State Relay Service release updates.

## Planning and estimates

Do not estimate duration, staffing, or delivery timelines unless @jonmagic explicitly asks. Prefer sequencing, dependencies, risks, decision gates, owner asks, and assumptions.

## Agent hygiene

- Keep changes focused and source-backed.
- Do not introduce dependencies unless necessary and approved after dependency-safety review.
- Do not commit or push unless @jonmagic explicitly asks.
- Use this `AGENTS.md` as the canonical project instruction file. Do not add `.github/copilot-instructions.md`.
