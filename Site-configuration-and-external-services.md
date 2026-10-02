# Site configuration and external services

This page records intentional settings and non-repository dependencies. Reapply them through Grav 2's schemas; do not copy an old full config over new defaults.

## Core site behavior

- Active theme: `myquark`; parent theme: `quark`.
- Home alias: `/home`; the folder remains visible in URLs according to the old setting.
- Languages: English and Portuguese; English is the site default and is omitted from URLs. Translations and fallback are enabled, including filename extensions such as `default.en.md`.
- Taxonomies: `category`, `tag`, custom `topic`, and custom `snippet-tags`.
- Summaries: enabled, 300-character short format, with `===` as the explicit delimiter.
- Markdown Extra is enabled; raw markup is allowed; page Markdown is processed, page Twig is off globally, and individual pages opt into Twig via frontmatter.
- Scheduled publish dates are honored. Page list size is 20.
- HTTPS and lowercase URLs are forced; trailing slashes redirect; default URL extensions are absent.
- Cache is enabled with a one-week lifetime and scheduled purge/clear times. Twig cache and auto-reload are enabled; Twig debugging and Grav compatibility switches are also on in the old install.
- Asset CSS/JS pipelines are disabled, while minification is enabled.
- Sessions use the name `grav-site`, 30-minute timeout, split storage, `SameSite=Strict`, and are needed by the Beehiiv action chain.
- Debugger and error display are enabled in the repository snapshot. These should be disabled for the new production deployment.

## Site metadata and routing

`config/site.yaml` defines the mathspp title, author, global description, `/blog` route, and redirects. Preserve and test all redirects, especially legacy `/workshops/*`, `/education/*`, `/blog/solutions/*`, and social shortcuts (`/github`, `/twitch`, `/youtube`, `/twitter`). One `/utils` redirect points to localhost and should be deliberately kept, corrected, or removed.

## Theme settings

`config/themes/quark.yaml` enables production mode, `grid-lg`, fixed/animated header, sticky footer, and `/blog` as the blog page. It also contains an old `custom_logo` path under `user/themes/quark`; MyQuark actually supplies its own logo/footer templates and assets, so verify the effective logo rather than copying this field blindly.

## Plugin settings that affect behavior

| Area | Current behavior to preserve/test |
| --- | --- |
| Anchors | Headings `h1`–`h4`, right placement, visible on hover. |
| Archives | Monthly archive, 12 entries, blogpost filter, newest first. |
| Breadcrumbs | All ancestors, no home/current page, Font Awesome divider. |
| External links | Adds behavior to common external schemes, opens `_blank`, applies `nofollow`; built-in CSS enabled. |
| Feed | Ten items, JSON Feed enabled, last-modified included, custom title/description. |
| Git Sync | Syncs pages/themes/plugins/languages on save/delete/media to the `master` branch. Replace exposed credentials. |
| Highlight | Enabled with custom `flexoki` theme, line mode off. See the syntax-highlighting page. |
| Image captions | Processes `img`, custom `image-caption` class, built-in CSS off. |
| Comments | Disqus provider, shortname `mathspp`, count enabled. |
| MathJax | MathJax 2.7 CDN, `$...$`, `\(...\)`, `$$...$$`, and `\[...\]` delimiters. |
| Random | `/random`, redirects to a random page in category `blog` (the user config overrides the plugin package default). |
| Search | `/search`, minimum 3 characters, raw content, accents ignored, newest first. |
| Sitemap | `/sitemap`, daily change frequency, priority 1. |
| Social SEO | Taxonomy-derived keywords, large Twitter card for `mathsppblog`, Open Graph enabled. |
| Taxonomy list | Base route `/blog`. MyQuark splits top and remaining tags. |

Keep `languages/en.yaml`: it is custom data, not merely a translation catalogue. It contains random footer sentences, footer icon tooltips, theme strings, course/talk labels, and the full human-readable tag-description registry.

## Secrets and server-only configuration

The Beehiiv plugins expect a private configuration namespace named `newsletter-publications`. It must contain the bearer token, publication IDs keyed by logical newsletter names, and any automation IDs used by forms. This file intentionally is not described with values.

The new environment also needs:

- outbound email transport and sender settings;
- admin/login accounts and permissions (not present in this repository);
- writable permissions for cache/logs/tmp and for `pages/testimonials` uploads;
- PHP cURL for Beehiiv, plus PHP extensions required by Grav and image processing;
- Git binary/repository permissions if Git Sync remains in use;
- web-server TLS, redirects, upload/body-size limits, cron, backup destinations, and deployment hooks.

The repository currently contains a security salt, Git Sync password/token, webhook path, and webhook secret. Treat them as compromised public values: rotate them and store replacements outside version control.

## Empty and historical config

`config/backups.yaml`, `media.yaml`, `scheduler.yaml`, and `streams.yaml` are empty. `config/versions.yaml` is upgrade history, not desired Grav 2 configuration. `config/plugins/languages.yaml` contains older English/Portuguese plugin strings and may be historical. Audit use before carrying these files forward.
