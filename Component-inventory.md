# Component inventory

This is the audited Grav 1.7 baseline to compare with the Grav 2 staging installation. Versions describe the committed snapshot; they are not a compatibility claim or an instruction to reinstall an old release.

## Core and themes

| Component | Audited state | Restoration significance |
| --- | --- | --- |
| Grav core | `config/versions.yaml` records `1.7.52`; core itself is not in this repository | Keep a complete live backup for the reference renderer. |
| MyQuark | Custom theme version `1`, active in `config/system.yaml` | Port all source; it is the main customization boundary. |
| Quark | Committed parent theme; MyQuark extends its PHP class and uses a two-prefix `theme://` stream | Install a clean compatible parent, then rebase overrides. Do not make MyQuark standalone accidentally. |

## Bespoke plugins

All four report version `0.1.0`: `newsletter-subscriber`, `beehiiv-custom-field-updater`, `review-saver`, and `use-bricklayer`. Their source, blueprints, default YAML, and Composer metadata are part of the custom application and must be ported. See [Custom plugins](Custom-plugins).

## Committed third-party plugin baseline

| Plugin | Version | User config in `config/plugins/` |
| --- | ---: | :---: |
| admin | 1.10.51 | no |
| archives | 2.0.4 | yes |
| breadcrumbs | 1.6.3 | yes |
| devtools | 1.9.1 | no |
| email | 5.0.1 | no |
| error | 2.0.0 | no |
| external_links | 1.6.5 | yes |
| feed | 1.10.1 | yes |
| flex-objects | 1.3.8 | no |
| form | 8.2.1 | no; contains a local Twig edit |
| git-sync | 3.4.1 | yes; committed secrets must be rotated |
| highlight | 1.5.1 | yes; locally patched for Flexoki |
| image-captions | 2.1.1 | yes |
| jscomments | 2.2.1 | yes |
| login | 3.8.3 | no |
| markdown-details | 2.0.0 | no |
| markdown-notices | 1.2.0 | no |
| mathjax | 1.6.0 | yes |
| page-inject | 2.2.1 | no |
| page-toc | 3.2.5 | no |
| pagination | 1.4.7 | yes |
| random | 1.5.1 | yes |
| shortcode-core | 5.3.2 | no |
| shortcode-ui | 3.1.1 | no |
| simplesearch | 2.3.1 | yes |
| sitemap | 5.1.0 | yes |
| social-seo-metatags | 3.0.2 | yes |
| taxonomylist | 1.4.1 | yes |

Do not copy these directories wholesale into Grav 2. Record the replacement version and disposition (installed, replaced, retired, or custom-ported) in a migration log.

## Configuration without matching committed code

User configuration exists for `anchors`, `langswitcher`, `language-selector`, `languages`, `problems`, and `themer`, but no matching plugin directory is committed. These are unresolved until the live server is inventoried. A restore must classify each as live-server-only, stale, or replaced; the absence of code in this repository is not proof that the production feature is unused.

## Code without a user configuration file

Several committed packages have no `config/plugins/<name>.yaml` and therefore rely on defaults, are disabled, or are enabled elsewhere. Notable examples are Admin, Email, Form, Login, markdown/shortcode helpers, page injection/TOC, DevTools, and Flex Objects. Check effective configuration on the running 1.7 site before deciding their Grav 2 disposition.

## Local modifications to vendor packages

- Form's `templates/forms/default/form.html.twig` registers `theme://js/form_auto_fill.js`.
- Highlight adds a `flexoki` blueprint choice and stylesheet.
- The committed plugin files, theme vendor assets, and Composer `vendor/` directories are historical artifacts; compare checksums or clean upstream packages before assuming there are no other edits.

The last point matters because the repository does not record an upstream manifest or lockfile for the complete Grav installation. During migration, diff each old package against its exact tagged upstream release when available.

## Runtime and external inventory

The repository does not pin the old PHP runtime, PHP extensions, web server, Composer, cron, mail transport, or filesystem ownership. Capture these from production before cutover. At minimum record PHP and extensions (`curl`, image driver, `intl`, `mbstring`, `openssl`, `zip` as applicable), Grav CLI diagnostics, virtual-host rules, TLS/proxy headers, upload limits, scheduled jobs, writable paths, and outbound connectivity to Beehiiv and mail services.
