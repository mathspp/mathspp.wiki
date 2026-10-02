# Restoration runbook

This runbook turns the feature documentation into an executable migration sequence. Perform it in staging first and retain the Grav 1.7 installation as a read-only behavioral oracle.

## 1. Capture the reference installation

Back up the full live tree and database-like state (this is primarily files), including uncommitted pages/uploads, accounts, server-only configuration, logs, caches only if useful for diagnosis, web-server configuration, cron, PHP configuration, and deployment hooks. Record core/plugin/theme versions and export secrets into an approved secret store. Crawl the public site and save representative HTML, JSON, feeds, redirects, headers, screenshots, and form behavior.

The Git Sync credential, webhook secret, and Grav security salt found in the repository must be considered exposed and replaced. Do not put replacement values in this wiki or repository.

## 2. Establish a clean Grav 2 baseline

Install Grav 2 with its supported PHP version. Verify Admin, CLI, cache, logs, media processing, sessions, email, scheduled publishing, and a plain Quark page before adding repository code. Put the installation under the same URL/base-path and proxy conditions that staging will use; URL and cookie bugs are otherwise easy to miss.

Create a migration ledger with one row per entry in [Component inventory](Component-inventory): old version, new version, decision, configuration mapping, test, result, and owner. Install third-party packages fresh. Never use the committed Grav 1 plugin `vendor/` trees as the new dependency installation.

## 3. Restore data and configuration by layer

1. Copy `pages/` and `languages/`, preserving filenames, language suffixes, timestamps where operationally relevant, media, and permissions.
2. Translate `site.yaml` and `system.yaml` setting-by-setting into Grav 2 defaults. Preserve behavior, not obsolete keys.
3. Restore plugin configuration only after its replacement plugin is installed and its new schema inspected.
4. Restore accounts, Beehiiv publication IDs/token, mail settings, and deployment credentials from the secret store.
5. Configure writable cache/log/tmp/session/upload paths and `pages/testimonials`.

Do not carry `versions.yaml` forward as desired configuration. Empty YAML files and config whose plugin is missing require an explicit keep/remove decision.

## 4. Port the application code

Port MyQuark against the new Quark rather than copying it over and debugging the result. Start with the child-theme class/stream, base template, and `PythonVaultTwigExtension`; then rebase same-named overrides; then add custom-only templates, CSS, JS, fonts, and images. Verify every `theme://` asset resolves and resolve the known missing `share_scrollable_buttons.js` request.

Port each bespoke plugin independently and add a minimal fixture for its event/action. Re-home the Form auto-fill registration outside the third-party Form package. Reapply Flexoki without an undocumented vendor edit. For PHP, pay particular attention to event types/signatures, service-container access, session methods, page discovery/cache invalidation, `Medium`/`Page` path APIs, cURL failures, filesystem errors, and deprecated dynamic properties. For Twig, test removed/renamed filters, stricter argument handling, truthiness, autoescape, macros/includes, object method access, template return types, and asset registration.

Disable the old compatibility flags once the port is healthy, or document each flag that remains and the exact template requiring it.

## 5. Restore feature chains

Test dependencies as chains, not isolated pages:

- newsletter form → Beehiiv subscription → session email → custom-field update → email/message → redirect;
- testimonial form → upload → Markdown rendering → unpublished page creation → moderation → wall → JSON API → lazy loading/Bricklayer;
- article frontmatter/content → summary/announcement/hero → highlighting/MathJax → references → CTA → comments/SEO/feed;
- blog content → metadata validation → stats/thumbnails/graph generation → committed artifacts → graph UI;
- Python Vault page/media → Twig file reader → filtering/copy/edit UI;
- language selection/fallback → routes → navigation/footer strings → forms and feeds.

Use non-production Beehiiv/email targets during destructive integration tests.

## 6. Acceptance evidence

Run the route list in [Grav 2 migration checklist](Grav-2-migration-checklist) on both installations. Compare status and redirect chains, canonical/hreflang/SEO metadata, response content types, titles, visible content, asset failures, console errors, mobile/desktop screenshots, light/dark rendering, forms, feeds, JSON, search, and 404 behavior. Test anonymous and Admin sessions and clear cache between configuration changes.

For each discrepancy, record whether it is an intended Grav 2 change, a port defect, or an old-site defect deliberately retained/removed. A page merely returning HTTP 200 is not sufficient evidence.

## 7. Cutover and rollback

Freeze authoring or capture a final pages/media delta, run repository generators/checks, back up both sides, rotate live credentials, and switch traffic. Monitor PHP and web-server logs, 404s, asset failures, form/email/Beehiiv activity, Git Sync or its replacement, feeds, search, cache jobs, and scheduled posts.

Rollback means restoring traffic to the preserved 1.7 installation and reconciling any content/form submissions received after cutover. Document the routing/DNS reversal and data-reconciliation steps before migration day; a backup alone is not a rollback procedure.
