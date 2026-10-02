# Grav 2 migration checklist

This is the ordered acceptance checklist for rebuilding mathspp on Grav 2. It documents what must survive; it does not claim that the current PHP and Twig are already Grav 2 compatible.

## 1. Freeze and back up

- Record the current core version (`config/versions.yaml` says 1.7.52), PHP version, enabled PHP extensions, web-server rules, cron jobs, file ownership, and deployment path.
- Back up the complete live Grav installation, not only this repository: `accounts/`, non-repository configuration, logs needed for diagnosis, and any runtime-created content or uploads.
- Export/record secrets outside Git: Git Sync credentials, Beehiiv token/publication IDs, webhook secrets, mail transport credentials, admin accounts, and server environment settings.
- Rotate the Git Sync credentials and security salt currently committed in the repository. Never copy their literal values into this wiki or a new public repository.
- Keep the 1.7 installation available for side-by-side rendering and URL comparisons.

## 2. Build a clean Grav 2 installation

- Install Grav 2 and a supported PHP version in a staging environment.
- Install fresh Grav-2-compatible releases of third-party plugins. Do not blindly copy the vendored Grav 1 plugin directories.
- Install a fresh Grav-2-compatible Quark parent theme, then port `themes/myquark` against that version.
- Copy `pages/`, `languages/`, the custom theme source, custom plugins, and repository tools only after the clean install works.
- Reapply configuration by meaning, comparing Grav 2 schemas, rather than overwriting all defaults with old `config/system.yaml`.

## 3. Port custom code

- Review `themes/myquark/myquark.php`, its Twig extension, every Twig template, and asset registration call against Grav 2 APIs.
- Rebase overridden MyQuark templates against the new Quark templates. Parent markup and partial contracts are likely migration hotspots.
- Port and test all plugins listed in [Custom plugins](Custom-plugins), especially event subscription signatures, session access, form events, page creation, Twig lookup, and asset APIs.
- Reimplement Form auto-fill in the custom theme or a custom plugin, removing the patch from the vendored Form plugin.
- Verify Twig compatibility with strict compatibility flags disabled where possible; the old system explicitly enables `twig.undefined_functions`, `twig.undefined_filters`, and Grav compatibility modes.
- Replace or upgrade old browser dependencies where appropriate, particularly MathJax 2.7, Cytoscape, Bricklayer, Font Awesome bundles, Pako, and any PyScript assets.
- Resolve the existing missing `share_scrollable_buttons.js` reference in the blog article partial and confirm every `theme://` asset through MyQuark's parent-theme fallback.

## 4. Restore external services

- Restore the uncommitted `newsletter-publications` configuration containing the Beehiiv bearer token and publication/automation identifiers.
- Configure outbound email and test every form action and redirect.
- Reconfigure Git Sync with a new credential and webhook secret, or replace it with the new deployment workflow.
- Confirm Disqus (`mathspp` shortname), sitemap, feeds, social metadata, external-link rewriting, search, and `/random` behavior.
- Recreate web-server redirects and proxy/HTTPS behavior not represented by Grav configuration.

## 5. Validate content contracts

- Render every distinct page template listed in [Content models and special features](Content-models-and-special-features), including `.en.md` pages and Portuguese fallbacks.
- Test modular pages, page-local forms, uploaded testimonial headshots, Twig-in-Markdown pages, and `frontmatter.yaml` overlays.
- Confirm the custom taxonomies `topic` and `snippet-tags`, plus category/tag archive and search behavior.
- Generate and validate derived data with the commands in [Repository automation](Repository-automation).
- Check media URLs, user-stream paths, downloadable files, redirects, aliases, canonical URLs, summaries split by `===`, and scheduled publication dates.

## 6. Route and UI acceptance tests

At minimum, test:

- `/`, `/blog`, an article with code/MathJax/images/references/CTA, `/blog/tags/python`, `/blog/graph`, `/random`, `/search`, `/sitemap`;
- `/link-blog` and its feed;
- `/talks` and a full talk page;
- `/python-vault` and an individual snippet;
- `/testimonials`, `/api/testimonials`, and the testimonial submission flow;
- `/insider`, its archive, successful subscription, custom-field update, wait, and confirmation pages;
- `/books`, `/trainings`, `/courses`, `/about`, `/contact-me`, `/texpaste`, games, error pages, and feeds;
- desktop/mobile navigation, light/dark preference before paint, clipboard buttons, forms prefilled from query parameters, and accessibility basics.

Compare a crawl of staging to the 1.7 site for status codes, canonical URLs, titles, descriptions, redirects, images, internal links, and feed entries. Clear Grav caches between configuration/template tests.

## 7. Cutover

- Put the old site into a content freeze or synchronize the final delta.
- Run all repository checks and the route/UI suite on the release candidate.
- Back up both installations, switch traffic, then monitor PHP/web-server logs, form delivery, Beehiiv requests, search, feeds, and 404s.
- Keep a tested rollback procedure until production has been stable long enough to cover scheduled posts, automation, and newsletter flows.

## Definition of done

The migration is complete only when every custom page type renders, every external write path works, generated assets are current, sensitive configuration is outside Git, important URLs retain their behavior, and no feature relies on an unexplained edit inside a third-party package.
