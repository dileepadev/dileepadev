# Changelog

All notable changes to this project are documented in this file.

Changes are organized into the following categories:

- **Added:** New features or functionality introduced to the project.
- **Changed:** Modifications to existing functionality that do not add new features.
- **Fixed:** Bug fixes that resolve issues or correct unintended behavior.
- **Removed:** Features or components that have been removed from the project.

## [Unreleased]

- Changes for the next release are available in development branches.

## [v2.1.1] - 2026-12-31

> [!NOTE]
> A documentation update for the platform's v2.1.1 maintenance release. The brand stays at v2.1.0. See
> [issue #6](https://github.com/dileepadev/dileepadev/issues/6).

### Changed - v2.1.1

- `docs/architecture/content-pipeline.md` describes the new publishing flow: a post that reaches `main`
  is validated, synced and built into the site, with no content ref to change by hand.
- `TODO.md` lists the v2.1.1 work in each repository, with its tracking issue.

## [v2.1.0] - 2026-11-03

> [!NOTE]
> **Brand v2.1.0** replaces the emerald brand with the monochrome system built on `dileepa-dev`:
> the accent is the text colour, the logo is `@dileepadev`, and colour appears only to report a
> state. The website is the source: every brand file here is either copied from its `v2.1.0` tag
> exactly or redrawn from it (refs #4).
>
> - The other repositories released v2.1.0 against the same brand: `dileepa-dev`,
>   `dileepadev.github.io`, `links-dileepa-dev` and `admin-dileepa-dev` adopt it, and
>   `api-dileepa-dev` adds one public route, `GET /stats`. `blog-dileepa-dev` has no v2.1.0 work.
> - The version stays 2.1.0 by the owner's decision, although `VERSIONING.md` would call a
>   reversed brand rule major. See [`docs/brand/README.md`](docs/brand/README.md#the-decision).

### Added - v2.1.0

- **An animated profile README cover**, `docs/brand/github-readme.svg`: the `@dileepadev` lockup,
  a link to dileepa.dev, and "I develop" followed by agentic AI systems, LLM applications, RAG
  pipelines, MCP servers and tools, eval suites and production AI backends, typed one at a time
  with a detail line under each while the matching one of six tiles lights. Text is outlined, the
  animation is CSS only, and it holds the first phrase for reduced motion.
- **Generators**, so each drawn asset is rebuilt rather than edited: `logo/generate.py`,
  `icons/generate.mjs` and `github-readme.py`. The icons folder gains a README.
- `docs/brand/README.md`, which maps every imported file to its source tag and commit and records
  the settled option B decision.
- `docs/brand/og2.png`, the wide link-preview card, beside `og.png`.
- `docs/brand/social-cover-guide.md`: the rules and current platform sizes for making a social
  cover, now that the covers themselves are not kept here.

### Changed - v2.1.0

- **The brand files are the website's**, copied byte for byte from its `v2.1.0` tag (commit
  `7c484f3`): the brand guide, design-system contract, token sheet, `DESIGN.md`, the OG card, the
  favicon and app-icon set, `manifest.json` and `browserconfig.xml` (theme colour `#050505`, not
  `#0D0D0D`). The portraits already matched. `DESIGN.md` stays at 2.1.0.
- **The logo is redrawn as `@dileepadev`**: the `@` in the muted ink and the wordmark at full
  contrast, both Manrope 500, as live-text and outlined SVGs for Carbon and Paper. The reduced
  mark is the `@` on its field, replacing the `/.`.
- **The six pillar icons are black and white.** The geometry is unchanged and matches the
  website's component; the 512px PNGs are on a Carbon field and a transparent badge, where they
  were on white.
- **The profile README is rewritten around the cover**: the cover as the heading, one line on what
  I build, a "What I do" list of four areas, "How I work" as a short agent-run trace (evals before
  features, least-privilege agents, traces as tests, cost per task, regressions caught by re-run
  evals), an "After hours" line linking the website's projects, blog, events, videos and
  communities pages, and an "Elsewhere" row (website, links page, build log, email). Every link
  is marked as leaving the page, and there is no emoji.
- The API contract records the API at v2.1.0 and its one new route, the public `GET /stats`; the
  platform overview mentions it. Both say they are current as of v2.1.0 and no longer carry a
  `— v2.0.0` title.
- Stale claims are corrected: the dropped `legacy` blog field and its rollback script are no
  longer described as live, photographs are in three places, not two, and the v2.0.0 migration
  checklist is marked as the plan as written.
- `AGENTS.md`, `VERSIONING.md`, the documentation index and `TODO.md` describe exact copying, the
  generated assets and issue-based tracking. `AGENTS.md` lists each repository's v2.1.0 issue, and
  `TODO.md` keeps only the scope, each repository's release status and the issue links.

### Removed - v2.1.0

- `docs/brand/covers/` and `docs/brand/banners/`. Social platform covers change too often to keep
  in the repository; `docs/brand/social-cover-guide.md` says how to make one.
- The emerald `dileepadev /.` lockup and `/.` mark, the emerald pillar icons, and the old
  text-led and v2.0 cover sets with their `export.py`, master SVG and animated header.
- The stale `docs/brand/icons/index.html` gallery, which still used the emerald accent.

## [v2.0.0] - 2026-09-03

> [!NOTE]
> This repository stops being a profile README and becomes the **platform root**: the single
> place that holds the brand guidelines, the design system, the architecture documentation, and
> the cross-repository roadmap that the other six repositories implement against.
>
> - v2.0.0 is not a version bump. It is the move from six independently versioned projects to one
>   platform with a shared brand, a shared design system, and a single aligned baseline. All
>   seven repositories ship `2.0.0` together — the full roadmap is in [TODO.md](TODO.md).
> - **This repository is the only home for brand assets.** There is no mirror and no CDN.
>   Consuming repositories vendor what they need and record the source; hot-linking does not work,
>   because `raw.githubusercontent.com` serves CSS as `text/plain` and browsers refuse to apply it.
> - It still ships no application. There is no build, no test suite, and no dependencies.

### Added - v2.0.0

- **The brand system** under `docs/brand/` — `brand-guide.md` (marked Final and authoritative),
  `brand-tokens.css` as the canonical token sheet for the whole platform, and `design-system.md`
  as the component contract every frontend implements.
- **Brand assets** — the `dileepadev /.` lockup and the reduced `/.` mark in SVG for light and
  dark surfaces, a full favicon set, banners, covers, icons, and profile portraits. The portrait
  field was added to the guide and the portrait assets regenerated against it.
- **Platform architecture documentation** under `docs/architecture/` — `platform-overview.md`
  (the target architecture across all seven repositories, with the naming key in §2.0),
  `api-contract.md` (the canonical endpoint list and data models, including engagement, comments
  and comment reactions), `content-pipeline.md` (the blog-repo-to-site rendering path), and
  `redirects.md` (the single source of truth for URL changes on `dileepa.dev`).
- **Migration documentation** under `docs/migration/` — `v2.0.0-migration.md` for the
  cross-repository plan, sequencing and rollback, and `versioning-policy.md` for how each
  repository is versioned after the release.
- **[TODO.md](TODO.md)** — the cross-repository v2.0.0 roadmap, nine phases across seven
  repositories, plus the risk register.
- **[docs/README.md](docs/README.md)** — the platform documentation index. The repository table
  and doc map live here rather than in the profile README.
- **[AGENTS.md](AGENTS.md)** — canonical instructions for AI coding agents, and the single source
  of truth for this repository's rules. `CLAUDE.md` and `.github/copilot-instructions.md` carry
  only tool-specific notes and point back to it.
- **[DESIGN.md](DESIGN.md)** — the machine-readable design token and UI contract, for agents that
  need the values rather than the prose.
- **`.github/agents/pr-preparer.agent.md`** — a Copilot custom agent that opens pull requests
  against whatever conventions a repository actually documents, and refuses when the branch is
  not clean. Routed to request `dileepadev` as reviewer.
- **Community standards** — [CONTRIBUTING.md](CONTRIBUTING.md),
  [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) (Contributor Covenant 2.0),
  [SECURITY.md](SECURITY.md), [VERSIONING.md](VERSIONING.md), this `CHANGELOG.md`,
  [BRANCH_NAMING_GUIDELINES.md](BRANCH_NAMING_GUIDELINES.md),
  [COMMIT_MESSAGE_GUIDELINES.md](COMMIT_MESSAGE_GUIDELINES.md),
  [PULL_REQUEST_GUIDELINES.md](PULL_REQUEST_GUIDELINES.md), the five issue templates, and the
  pull request template. Adapted to this repository rather than copied — it has no build, no
  tests, and no credentials, and the documents say so.
- An extended cSpell dictionary in `.vscode/settings.json`.

### Changed - v2.0.0

- **The profile README is rewritten in the v2.0.0 voice** and is personal only — no platform
  table, no migration status. GitHub's profile page already surfaces links and pinned
  repositories, and the repository table now lives in [docs/README.md](docs/README.md). The
  "passionate about" opening is gone — `DESIGN.md` §17.2 bans it without exception.
- **The six token conflicts between the source documents were resolved before any application
  implemented them**, and the resolution is recorded in `design-system.md`: the second accent
  (`--cyan`, `--gold`, `--gold-deep`, `--signal-tech`) stripped, the neutral ramp taken from
  `brand-tokens.css` because the published contrast ratios were measured against it, JetBrains
  Mono actually loaded for code and data, weights restricted to 400/500/700, Emerald Deep taken
  off Carbon, and the lockup's slash set at weight 700 with the dot spaced by `margin-left` so it
  reads `/.` rather than `/ .`.
- **`blog.dileepa.dev` is recorded as retired, not redirected.** `redirects.md` §1 states the
  decision and what it costs — indexed and third-party links to the old host will 404 — so the
  absence of a redirect table is not mistaken for an oversight. Two same-site slug rules survive.
  The change was propagated across the architecture docs and the roadmap, and the gate on the
  blog decommission was lifted.
- The brand documentation was reconciled against what actually shipped, rather than against what
  was planned.
- The roadmap was rewritten as each phase closed, including the host retirement in Phase 4 and
  the post-contract work.

### Fixed - v2.0.0

- The redirect status code is recorded as **308**, not 301 — the distinction matters to the
  implementation in `dileepa-dev`.
- The posts directory path in the content pipeline was wrong and is corrected.
- The data-flow and image claims in the architecture documentation described a pipeline that was
  never built; they now describe the one that was.
- The image items in the redirect map were left open after the work was done, and are closed.
- A `txt` code fence was missing its language tag in `design-system.md`.
- An MD028 lint warning between the two header alerts in `TODO.md`.

### Removed - v2.0.0

- **`assets/cover.png`** and the cover image from the profile README. The banner it was doing the
  job of now lives under `docs/brand/covers/`, and the profile README carries an SVG header
  instead.
- The three untracked working files at the repository root
  (`dileepa-brand-guide-v2.0.0.md`, `brand-tokens.css`, `index.html`) were never committed as-is.
  Reconciled versions were published under `docs/` instead, and `index.html` survives only as a
  layout reference — every colour, type and token value comes from `brand-tokens.css`.

## [v1.0] - 2026-08-23

### Changed - v1.0

- The profile README was cut back to a two-line introduction. The "What you'll find here",
  "Currently exploring", and remaining list sections were removed, taking the file from 29 lines
  to 3.
- `assets/cover.png` was replaced with a smaller export — 718 KB down to 448 KB.

### Removed - v1.0

- The cover image was dropped from the README. The file stayed in `assets/`, unreferenced, until
  v2.0.0.

## [v0.2] - 2026-08-06

### Added - v0.2

- `assets/cover.png` — the cover image, committed to the repository instead of being hot-linked
  from GitHub user-attachments as it was in v0.1.
- `.gitignore`, covering `*.code-workspace`.
- `.vscode/settings.json`.
- The README gained "What you'll find here" and "Currently exploring" sections listing the
  areas of work — AI agents, LLM applications, MCP integrations, cloud and backend engineering.

### Changed - v0.2

- The README heading became `# Hi there 👋`, and the introduction was expanded from three bullets
  to prose naming the kind of work.

## [v0.1] - 2026-02-28

### Added - v0.1

- The initial GitHub profile README, with a cover image hot-linked from GitHub
  user-attachments.
- The MIT `LICENSE`.

<!-- e.g., -->
<!-- Unreleased -->
<!-- v2.0.0 -->
<!-- v2.1.1 -->
<!-- v2.1.0 -->
<!-- v1.0 -->
<!-- v0.2 -->
<!-- v0.1 -->
<!-- v0.0.1 -->

[Unreleased]: https://github.com/dileepadev/dileepadev/branches
[v0.1]: https://github.com/dileepadev/dileepadev/releases/tag/v0.1
[v0.2]: https://github.com/dileepadev/dileepadev/releases/tag/v0.2
[v1.0]: https://github.com/dileepadev/dileepadev/releases/tag/v1.0
[v2.0.0]: https://github.com/dileepadev/dileepadev/releases/tag/v2.0.0
[v2.1.0]: https://github.com/dileepadev/dileepadev/releases/tag/v2.1.0
[v2.1.1]: https://github.com/dileepadev/dileepadev/releases/tag/v2.1.1
