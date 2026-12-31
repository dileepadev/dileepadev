# Content pipeline

How blog content gets from `blog-dileepa-dev` onto `dileepa.dev/blog`.

## 1. The shape of it

> Diagram nodes are **repository names**; anything else is an external service. See the naming
> key in [`platform-overview.md`](platform-overview.md) §2.0.

```text
  blog-dileepa-dev            Git is the source of truth
  └── posts/2026/08/2026-08-21-what-is-microsoft-agent-framework.md
            │
            │  push to main (a merge or a direct commit)
            ▼
  ┌─────────────────────────────────────────────────────────┐
  │  workflow: sync                                         │
  │  1. validate every post                                 │
  │  2. front matter ──▶ POST /blogs/sync                   │
  │  3. Vercel deploy hook ──▶ dileepa-dev build            │
  └─────────────────────────────────────────────────────────┘
            │
            ▼
     api-dileepa-dev                          Cloudinary
     metadata index only                      images a post links to
            │                                    │
            │  GET /blogs at build time          │  <img src> at runtime
            ▼                                    │
  ┌─────────────────────────────────────────────────────────┐
  │  dileepa-dev  build                                     │
  │  • post bodies  ◀── GitHub API, one commit per build    │
  │  • post list    ◀── api-dileepa-dev                     │
  │  → /blog and /blog/[slug] as static pages               │
  └─────────────────────────────────────────────────────────┘
```

Three stores, each holding what it is good at: **Git** holds the words, **Cloudinary** holds the
images, **MongoDB** holds the index.

MongoDB also holds the one part of a post that readers write rather than the author: view counts,
reactions, and comments. Those are outside this pipeline — nothing about them is synced, built, or
pinned to a ref, and they are fetched in the browser rather than at build time. See
[`api-contract.md`](api-contract.md). The rule the pipeline cares about is unchanged: **the words
stay in Git.** If post bodies ever appear in the database, the source of truth has quietly moved.

Posts are grouped `posts/<year>/<month>/<slug>.md`. The directories are grouping only —
they were never part of the URL and are stripped when the id becomes a slug. **The file name is
the slug, and the slug is the URL.**

## 2. Why this split

The alternative — pushing rendered post bodies into MongoDB and reading everything from the API
— was rejected. It would take content out of Git, make the most static pages on the site depend
on a database at build time, and turn a post revision into a database write with no diff.

The alternative of a Git submodule was also rejected: every content change would cost two
commits, one in the blog repo and one bumping the pointer in the site repo.

Build-time fetch keeps the properties that matter. Content is reviewable as a diff, the blog is
a directory of Markdown that survives any framework change, and once a build ships, nothing at
runtime can take the blog down.

**The trade-off, stated plainly:** publishing a post requires a rebuild of the main site. That
is a webhook, called by the sync workflow after a successful sync, and for a blog that publishes a
few times a month it is the right cost.

## 3. Fetching post bodies

The main site reads Markdown from GitHub at build time, from **one commit per build**. In production
`BLOG_CONTENT_REF` is `main`. When a build starts, the site resolves it to the latest commit, logs
the SHA, and reads the tree and every post from that commit, so one build never mixes two.

Up to v2.1.0 the ref was a SHA in Vercel, changed by hand for each post. A post whose ref was not
changed was listed on `/blog`, because the list comes from the API, while its own page returned 404.

Set `BLOG_CONTENT_REF` to a SHA only to hold the site at an earlier commit, and set it back to `main`
afterwards. If GitHub cannot resolve the ref the build fails, and the previous deployment stays live.

```http
GET https://api.github.com/repos/dileepadev/blog-dileepa-dev/git/trees/<sha>?recursive=1
GET https://raw.githubusercontent.com/dileepadev/blog-dileepa-dev/<sha>/posts/<year>/<month>/<slug>.md
```

The Git trees API rather than the contents API: posts are nested under year and month, and
`recursive=1` returns the whole tree in one request instead of one per month. Check the response's
`truncated` flag rather than assuming — a silently short list looks exactly like posts having been
deleted.

The repo is public, so unauthenticated requests work. Use a token anyway in CI — the
unauthenticated rate limit is low enough that a build fetching 18 posts plus a directory listing
can hit it on a busy day, and the failure looks like a content bug rather than a rate limit.

**Cache the fetch.** A build that pulls 18 files over the network on every hot reload is
unusable locally. Cache by commit, since a commit's content cannot change. The site also sends the
commit as a header on its blog requests to the API: Next.js keeps its fetch cache between
deployments, and without a key that changes, a rebuild can reuse the old post list.

## 4. Images

### Posts hold no images

**A post carries no image of its own.** No banner, no `content/images/` directory, nothing in the
repository but words. Anything a post shows is an ordinary Markdown image in the body pointing at
a URL:

```md
![The Foundry project overview](https://res.cloudinary.com/dileepadev/image/upload/blog/foundry-overview.png)
```

This is what an author writes anyway, and it removes a whole moving part: there is no image sync
step, no deterministic-public-id rule to keep two repositories agreeing on, and no way for a
post's images to be out of step with its words.

Upload an image through `POST /uploads` — the admin's media screen, or the endpoint directly with
the `BLOG_SYNC_API_KEY` — and paste the URL it returns. **The blog repo never holds Cloudinary
credentials.** It has one key, the one it already had.

### Photographs on the platform

Photographs appear in exactly three places on `dileepa.dev`: the hero portrait, the event
gallery composed from `events[].photos`, and video thumbnails. That is the whole image budget, and it is what makes a
page of photographs read as a deliberate section rather than decoration sprayed across the site.

Blog post images are not photographs in this sense — they are screenshots and diagrams inside an
article, and they are the article's business.

### The old image URLs are not redirected

`blog.dileepa.dev` is retired rather than redirected — see [`redirects.md`](redirects.md) §1 —
so the 19 already-indexed banner URLs simply stop resolving. They were retired going forward
anyway, and nothing on the platform references them.

**The three inline screenshots that used to be an exception are gone.** The post
`2026-02-12-personalize-your-vs-code-ai-with-custom-agents` embedded them as root-relative
`/images/posts/**` paths that the Astro app served; they now point at Cloudinary like every other
image, and `public/images/posts/` is deleted. No post in the repository depends on a file the
repository holds.

## 5. Metadata sync

The workflow syncs front matter to `POST /blogs/sync`, upsert-by-slug and idempotent — the
property `scripts/sync-blogs.mjs` already had and keeps. With images out of the pipeline this is
now the whole of it.

### What changed in the sync script

The v1 script wrote absolute URLs built from `SITE_URL`, defaulting to `https://blog.dileepa.dev`:

```js
link: `${SITE_URL}/blog/${slug}`,
bannerUrl: frontmatter.banner ? `${SITE_URL}${frontmatter.banner}` : "",
```

Both were wrong after consolidation, and both are still in the database on all 18 rows until the
rewrite runs. The v2 script sends:

```js
path: `/blog/${slug}`,                       // relative
publishedDate, updatedDate, tags, series, readingTimeMinutes,
draft, featured, order, sourcePath, contentHash,
```

`canonicalUrl` is composed by the API from `path` and its own `SITE_URL`, so the blog repo does
not need to know where the site lives. There is no `banner`.

`SITE_URL` is removed entirely.

### One more fix worth making

The v1 script **skipped** any post whose slug already existed, so an edited post never updated in
the index. Since the endpoint is an upsert, the skip was never needed. The v2 script sends every
post and lets the upsert decide; `contentHash` is stored so a change is visible in the record
rather than inferred.

## 6. Front matter

The contract. Field names are load-bearing — the main site renders from them and the API keys
off them.

| Field | Type | Required |
| --- | --- | --- |
| `title` | string | yes |
| `description` | string | yes |
| `publishedDate` | ISO date | yes |
| `updatedDate` | ISO date | no |
| `tags` | string[] | defaults to `[]` |
| `draft` | boolean | defaults to `false` |
| `series` | string | no |
| `seriesOrder` | number | no |

**Validate in CI in the blog repo.** A malformed post should fail there, where the author sees
it, rather than in the main site's build where it looks like a site bug.

## 7. Rendering parity

The Astro blog has features the Next reader must match, or the migration is a downgrade:

| Feature | Astro | Next equivalent |
| --- | --- | --- |
| Code highlighting | Shiki, `github-light` / `github-dark` | Shiki via the MDX pipeline, same themes |
| Code block chrome | `components/mdx/Pre.astro` | Custom `pre` component |
| Table of contents | `TocFab.astro` from `headings` | `rehype-slug` + heading extraction |
| Share | `Share.astro` | Equivalent component |
| Series navigation | `SeriesBox.astro` | From `series` / `seriesOrder` |
| Read next | Latest + tag-related, at build | Same logic over the fetched post set |
| Sitemap | `@astrojs/sitemap` | Next sitemap, including `/blog/*` |
| RSS | — | New: `/blog/rss.xml` |

**Audited, and done.** The only MDX-only syntax was a `SeriesBox` import in eight posts. The
series box is a rendering concern, so it is rendered from the `series` and `seriesOrder` front
matter by both readers, and the posts are plain `.md` — a materially simpler build, and content
that survives any change of framework.

## 8. Publishing a post, end to end

1. Write `posts/<year>/<month>/YYYY-MM-DD-slug.md` in the blog repo. **The file name is
   the URL**; the directories are grouping.
2. If the post needs an image, upload it through `POST /uploads` and paste the URL into the body.
3. Merge it into `main`, or commit to `main` directly. The workflow validates the posts, syncs the
   metadata and starts a site build.
4. The post is live at `dileepa.dev/blog/<slug>` when the build finishes.

If the post is listed but its page returns 404, the build did not run or did not finish. Check the
workflow's last step, which warns when `VERCEL_DEPLOY_HOOK_URL` is not set, then the build in Vercel.

## 9. Constraints

- **Never rename a published slug.** It is the URL. There is no way to notice the break from
  inside the blog repo.
- **Read one commit per build.** Resolve the ref once, at the start. The build log names the SHA, which
  is what makes a build reproducible.
- **The blog repo holds two credentials** — `BLOG_SYNC_API_KEY`, and `VERCEL_DEPLOY_HOOK_URL`, which
  can only start a site build. If it ever needs a Cloudinary key, the design has gone wrong.
- **Front-matter field names are an interface.** Renaming one breaks rendering in one repo and
  data in another.
- **The API stores metadata, never bodies.** If post content starts appearing in MongoDB, the
  source of truth has quietly moved.
