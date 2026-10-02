# MyQuark custom theme

`themes/myquark` is the active theme and declares `streams.schemes.theme.type: ReadOnlyStream` with prefixes `myquark` then `quark`. `Myquark` extends the parent `Quark` PHP class. The parent theme must therefore be installed and compatible; MyQuark is not standalone.

The theme is the site's largest custom component. Port it by rebasing each override onto the Grav 2 Quark version, not by assuming the copied Grav 1 templates remain correct.

## PHP and Twig extension

`myquark.php` inherits Quark events and registers `PythonVaultTwigExtension` on `onTwigExtensions`. The extension exposes `python_vault_snippet_code(source, filename='snippet.py')`. It resolves a filesystem path from a Grav `Medium`, a `Page` plus filename, or a literal string path and returns that file's contents (or an empty string when it is absent/unreadable). It does **not** parse a fenced block from Markdown. Retest extension registration, the replacement for `$this->grav['twig']->twig()->addExtension(...)`, `Medium`/`Page` path access, and unreadable-file behavior in Grav 2.

## Full-page templates

| Template | Purpose |
| --- | --- |
| `item` | Blog article with optional hero, breadcrumbs, article body, sidebar, CTA, references, comments, and sharing/clipboard behavior. |
| `blog`, `alt-blog` | Bricklayer-based blog collections; alternate listing uses a custom child card. |
| `blog-graph` | Static JSON/Cytoscape article graph. |
| `link-blog`, `link-blog-feed`, `link-item` | Link-blog homepage, feed view, and outbound-link entry. |
| `insider-archive` | Paginated card archive for newsletter issues. |
| `talk-full-page`, `talks-modular` | Talk detail and modular talks landing pages. |
| `testimonials-wall`, `testimonials-api.json` | Testimonial wall and JSON response. |
| `python-vault`, `python-vault-snippet` | Snippet index/detail with filtering, copy/edit links, and extracted code. |

`partials/base.html.twig` is critical: it defines the page shell, metadata, navigation, theme initialization before paint, global styles/scripts, clipboard support, and footer. Compare it carefully with new Quark's base contract.

## Custom modular templates

- `hero-landing` and `hero-sales`: sales/landing hero layouts with CTA and media fields.
- `features`: modified feature grid.
- `filtered-testimonial-wall`: selects testimonial pages by configured criteria.
- `form`: renders a page-local Grav form.
- `modular-talk-blog-listing`, `talk`, and `split-talk`: talk/course listing blocks.
- `text`: Quark text block extended with explicit `header.image` selection.
- `text-no-image`: text-only section.
- `two-columns`: splits rendered content using a configurable delimiter and per-column classes.

Keep the filename-to-template contract: Grav selects these from content filenames such as `hero-sales.md`, `split-talk.md`, and `two-columns.md`.

## Important partial systems

- Blog partials add announcement, subtitle, dates/last-edited, taxonomy, references, CTA resolution, custom summaries, and link-item snippets.
- Sidebar integrates search, related pages, archives, feeds, and a two-stage tag list (top tags and a collapsible remaining set).
- Footer renders translation-backed random sentences and custom social/newsletter icons.
- Review cards render headshots, rating stars, testimonial metadata, filters, and optional links.
- Python Vault partials render snippet cards and add/edit actions.
- Talk partials expose event, watch, main-reference, slides, and resources links.

## Browser assets

Global custom behavior includes `custom.css`, light/dark variables and switcher, navigation/site JS, and code-block copy buttons. Feature assets include:

- blog graph (`blog-graph.css/js`, local Cytoscape);
- link blog, quiz, reviews, Python Vault CSS/JS;
- testimonial lazy loader;
- form query-parameter auto-fill;
- Pako compression and feature-specific scripts;
- Font Awesome bundles;
- inherited/copied Bricklayer, tree menu, smooth scroll, and selector shim assets.

There are also theme images/fonts and local third-party minified bundles. Inventory licenses and versions before replacing them. Do not edit a minified vendor file to make a migration fix; update its source/version or isolate a compatibility shim.

Because the theme stream falls back from `myquark` to `quark`, references to Bricklayer, the selector shim, `jquery.treemenu.js`, and `site.js` currently resolve from the parent theme. Keep that fallback or copy/register replacement assets deliberately. The article partial also requests `theme://js/share_scrollable_buttons.js`, but neither MyQuark nor the committed Quark directory contains that file; treat this as an existing missing asset to remove or restore during migration. The base template's Anchor CSS/JS references are commented out and are not runtime dependencies.

## Frontmatter consumed by the theme

In addition to standard Quark fields, templates consume fields including `hero_image`, `hero_align`, `hero_classes`, `subtitle`, `updated`, `cta`, `references`, link-blog `link`/`author`/`via`, talk `event`/`event_link`/`watch`/`main_reference`/`slides_pdf`/`resources`, modular image/alignment/class fields, sales hero content, testimonial metadata, and Python Vault fields/taxonomies. See [Content models and special features](Content-models-and-special-features) and inspect the relevant template before renaming frontmatter.

## Porting method

1. Install new Quark and make a clean child theme that boots.
2. Port `myquark.php`, the Twig extension, and base shell.
3. Diff every same-named MyQuark template with both the old and new Quark versions; merge intentional behavior into the new markup.
4. Port custom-only templates/partials and their content contracts.
5. Port CSS variables/global styles, then feature styles and JS.
6. Test every template family, both languages, responsive layouts, caching, asset order, and dark mode.

The older [MyQuark theme modifications](MyQuark-theme-modifications) and feature pages explain individual decisions, but this page is the complete migration boundary.
