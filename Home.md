# mathspp Grav customization handbook

This wiki is the reconstruction guide for the custom Grav installation in the `mathspp` repository. It was audited against the Grav 1.7.52 tree on 5 August 2026 in preparation for Grav 2.0.

Start with these pages:

- [Grav 2 migration checklist](Grav-2-migration-checklist)
- [Site configuration and external services](Site-configuration-and-external-services)
- [Custom plugins](Custom-plugins)
- [MyQuark custom theme](MyQuark-custom-theme)
- [Content models and special features](Content-models-and-special-features)
- [Repository automation](Repository-automation)
- [Component inventory](Component-inventory)
- [Restoration runbook](Restoration-runbook)

Feature-specific references:

- [Blog graph](Blog-graph)
- [CTA system](CTA-system)
- [Form auto-fill with URL query parameters](Form-auto‐fill-with-URL-query-parameters)
- [Light and dark themes](Light-and-dark-themes)
- [Link blog](Link-blog)
- [Newsletter subscription plugin](Newsletter-subscription-plugin)
- [Syntax highlighting in code blocks](Syntax-highlighting-in-code-blocks)
- [Testimonials](Testimonials)

## What is authoritative

The site repository is the source of truth. The key paths are:

| Path | Purpose |
| --- | --- |
| `config/` | Site, system, plugin, theme, scheduler, security, and backup settings. |
| `languages/en.yaml` | Site-specific UI strings, footer sentences, and tag descriptions. |
| `pages/` | Content plus page-local forms, routes, templates, and feature data. |
| `themes/myquark/` | Active custom theme. |
| `themes/quark/` | Vendored parent theme required by MyQuark. |
| `plugins/` | Installed plugins, including bespoke plugins and locally modified packages. |
| `tools/` | Content validation and generated-asset scripts. |
| `.pre-commit-config.yaml` | Automatic validation and generated-file updates. |

The repository is a Grav `user/` directory, not a complete Grav installation. A fresh server must place these folders under the new installation's `user/` directory and separately restore secrets, accounts, runtime dependencies, web-server configuration, and writable permissions.

## Custom versus installed

Do not treat every committed plugin as custom code. Most of `plugins/` is vendored Grav/GPM software. The bespoke plugins are `newsletter-subscriber`, `beehiiv-custom-field-updater`, `review-saver`, and `use-bricklayer`. `random` and `social-seo-metatags` are locally important code that must be compatibility-tested. The Form plugin is a standard plugin with a local template edit. See [Custom plugins](Custom-plugins) for the exact boundary.

## Audit caveat

Grav 2 compatibility cannot be inferred from the 1.7 tree. PHP event signatures, parent-theme templates, Twig behavior, plugin APIs, and configuration schemas all need testing in a disposable Grav 2 installation. Preserve this 1.7 site until the checklist passes.
