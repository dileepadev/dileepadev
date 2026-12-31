# TODO

## v2.1.1 — maintenance release

A small fix or update in every repository. The one change a reader sees: a new blog post goes live
when it reaches `main`.

| Repository             | Version | Work                                                                    | Tracking issue |
| ---------------------- | ------- | ----------------------------------------------------------------------- | -------------- |
| `dileepadev`           | v2.1.1  | Record the publishing flow and this roadmap                             | [#6](https://github.com/dileepadev/dileepadev/issues/6) |
| `dileepa-dev`          | v2.1.1  | Read the latest blog commit at build time; update Next.js               | [#36](https://github.com/dileepadev/dileepa-dev/issues/36), [#37](https://github.com/dileepadev/dileepa-dev/issues/37) |
| `blog-dileepa-dev`     | v2.1.0  | Rebuild the site after each sync                                        | [#14](https://github.com/dileepadev/blog-dileepa-dev/issues/14) |
| `api-dileepa-dev`      | v2.1.1  | Move the API reference to the monochrome brand                          | [#32](https://github.com/dileepadev/api-dileepa-dev/issues/32) |
| `admin-dileepa-dev`    | v2.1.1  | Update Next.js                                                          | [#13](https://github.com/dileepadev/admin-dileepa-dev/issues/13) |
| `links-dileepa-dev`    | v2.1.1  | List the social profiles in the structured data; update Astro           | [#9](https://github.com/dileepadev/links-dileepa-dev/issues/9) |
| `dileepadev.github.io` | v2.1.1  | Update Astro                                                            | [#10](https://github.com/dileepadev/dileepadev.github.io/issues/10) |
| `dileepadev-npm`       | v0.1.1  | Correct the install command and the profile text                        | [#2](https://github.com/dileepadev/dileepadev-npm/issues/2) |

The brand itself does not change and stays at v2.1.0.

## v2.1.0 — monochrome brand

The completed `dileepa-dev` brand, copied into the platform root and adopted across the frontends.
The API ships one small addition, `GET /stats`, to keep the platform on one version; the
content-only blog has no v2.1.0 work.

Detailed tasks, progress and release criteria live in
[dileepadev#4](https://github.com/dileepadev/dileepadev/issues/4) and the application issues
below. Follow-up work becomes a sub-issue of the release issue; this file records the scope only.

| Repository             | Work                                                                                                                                                             | Status    | Tracking issue                                                    |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ----------------------------------------------------------------- |
| `dileepadev`           | Import the website's brand exactly, redraw the logo and pillar icons, add the profile README cover, align the documentation and publish the canonical v2.1.0 tag | This repo | [#4](https://github.com/dileepadev/dileepadev/issues/4)           |
| `dileepa-dev`          | Source of the completed monochrome design and approved OG exports                                                                                                | Released  | [#27](https://github.com/dileepadev/dileepa-dev/issues/27)        |
| `api-dileepa-dev`      | Add the public `GET /stats` route and align the version                                                                                                          | Released  | [#29](https://github.com/dileepadev/api-dileepa-dev/issues/29)    |
| `dileepadev.github.io` | Adopt the brand and complete the dashboard UI polish                                                                                                             | Released  | [#7](https://github.com/dileepadev/dileepadev.github.io/issues/7) |
| `links-dileepa-dev`    | Adopt the brand on the links page                                                                                                                                | Released  | [#5](https://github.com/dileepadev/links-dileepa-dev/issues/5)    |
| `admin-dileepa-dev`    | Adopt the brand in the admin app                                                                                                                                 | Released  | [#10](https://github.com/dileepadev/admin-dileepa-dev/issues/10)  |

The [source import record](docs/brand/README.md) identifies the exact files and their provenance.
