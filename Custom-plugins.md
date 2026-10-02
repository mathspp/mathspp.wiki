# Custom plugins

The repository contains 32 plugin directories. Most are vendored third-party packages and should be freshly installed in Grav 2. The components below require special handling.

## Bespoke plugins

| Plugin | Trigger and behavior | Dependencies/state | Migration risks |
| --- | --- | --- | --- |
| `newsletter-subscriber` | Handles the `newsletter-subscriber` Form action, reads `email`, `publication`, optional `automation_ids` and `utm_source`, creates a Beehiiv subscription, and stores the email in the Grav session. | cURL; Form plugin; session; private `newsletter-publications` config with token and IDs. | Form event contract, session API, HTTP error handling, secret restoration. |
| `beehiiv-custom-field-updater` | Handles the later `beehiiv-custom-field-updater` Form action. Recursively finds form fields with `attributes.custom_field`, maps option keys to labels, and updates the Beehiiv subscriber selected by the session email. | Must run after the subscriber action; same private config; cURL and session. | Action ordering, missing session email, Beehiiv field names/value types. |
| `review-saver` | Handles `review-saver`, renders `forms/review.md.twig`, creates `user/pages/testimonials/<timestamp>-<name>/default.md`, and moves uploaded headshots into that folder. | Form plugin; writable `pages/testimonials`; MyQuark review template. | Page API/Twig API, upload representation, permissions, path sanitization, duplicate timestamps, cache invalidation. |
| `use-bricklayer` | Merges page-level config on `onPageInitialized`; when `use-bricklayer.active: true`, adds Bricklayer CSS plus the scoped-query-selector shim and Bricklayer JS from the active theme. | MyQuark/Quark assets. | Event timing and cache behavior are the reason this plugin exists; retest with modular-page caching. |

Each custom plugin includes boilerplate files (`blueprints.yaml`, plugin YAML, `composer.json`, and committed Composer autoload files). In Grav 2, regenerate dependencies with the supported Composer/PHP stack rather than assuming these vendor files remain valid.

### Beehiiv action chain

Forms can use both actions in sequence:

1. `newsletter-subscriber` creates/updates the subscription and writes `newsletter_subscriber_email` to the session.
2. `beehiiv-custom-field-updater` reads that email and sends fields annotated with `attributes.custom_field`.
3. Other normal Form actions (message, email, redirect, etc.) continue according to the page form definition.

The shared private configuration is read as `newsletter-publications.token` and `newsletter-publications.<publication-key>`. The subscriber plugin also resolves configured automation identifiers. Search page YAML for these action names before changing the schema:

```sh
rg -n 'newsletter-subscriber|beehiiv-custom-field-updater|automation_ids|custom_field' pages
```

## Locally important plugin code

`random` serves the configured `/random` route. In the committed effective configuration (`config/plugins/random.yaml`) it asks Grav's taxonomy service for pages matching category `blog` and redirects to a random result. The package default file under the plugin uses a different filter, so preserve the user configuration and test taxonomy collection APIs and redirect semantics in Grav 2.

`social-seo-metatags` is a committed third-party-style plugin whose output is central to SEO. It derives descriptions and keyword metadata, Twitter cards, Open Graph data, and optional breadcrumb JSON-LD. Install a supported replacement or audit this exact code; do not assume it is compatible merely because it is committed.

## Modified third-party package

The standard `form` plugin has a site-specific edit in `plugins/form/templates/forms/default/form.html.twig`: it loads `theme://js/form_auto_fill.js`. That script maps URL query parameters to fields named `data[<key>]`. This patch will disappear when Form is freshly installed or upgraded.

For Grav 2, move this asset registration into MyQuark or a small custom plugin and restore the behavior without editing vendor code. See [Form auto-fill with URL query parameters](Form-auto‐fill-with-URL-query-parameters).

## Installed third-party inventory

Install compatible versions of these from GPM/their maintained source and then reapply the settings documented in [Site configuration and external services](Site-configuration-and-external-services):

`admin`, `archives`, `breadcrumbs`, `devtools`, `email`, `error`, `external_links`, `feed`, `flex-objects`, `form`, `git-sync`, `highlight`, `image-captions`, `jscomments`, `login`, `markdown-details`, `markdown-notices`, `mathjax`, `page-inject`, `page-toc`, `pagination`, `shortcode-core`, `shortcode-ui`, `simplesearch`, `sitemap`, and `taxonomylist`.

Some configured plugins have no directory in this repository (`anchors`, `langswitcher`, `language-selector`, `languages`, `problems`, and `themer`). Determine whether they exist only on the live server, are stale configuration, or were removed. Conversely, some committed plugins have no user config file and may be using package defaults. Resolve both lists during staging rather than silently discarding them.

The exact audited versions and configuration state are recorded in [Component inventory](Component-inventory). Treat versions as evidence for reproducing the old side of a comparison, not as recommendations for Grav 2.

## Compatibility test for every plugin

For each plugin, record the Grav-2-supported release, enable it individually, clear cache, exercise its route/event/output, inspect logs, and only then enable the next plugin. Compare generated HTML for plugins that alter Markdown, images, links, metadata, or Twig.
