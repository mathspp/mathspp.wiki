# Content models and special features

Grav template selection is encoded in Markdown filenames. Preserve these models and their frontmatter contracts when moving content.

## Main content families

| Family | Location/templates | Custom behavior |
| --- | --- | --- |
| Home and landing pages | `pages/01.home`, books, trainings, courses, about; `modular(.en).md` plus underscore-prefixed modules | Ordered modular composition, custom heroes, columns, course blocks, forms, feature grids, testimonials. |
| Blog | `pages/02.blog`; `blog.md`, `item.md`, `alt-blog` where selected | Categories/tags, summaries, heroes, announcements, CTA, references, code, MathJax, comments, related/archive/sidebar. Some articles merge adjacent `frontmatter.yaml` with inline frontmatter. |
| Talks | `pages/04.talks`; `talks-modular.md`, `talk-full-page.md`, modular talk templates | Structured event/resource fields and listing/detail variants. |
| Link blog | `pages/link-blog`; `link-blog.md`, `link-blog-feed.md`, `link-item.md` | External primary link with optional author/via and internal commentary; custom feed/list rendering. |
| Insider/Drops | `pages/insider`, `pages/drops`; modular landing/confirmation pages and archive blog | Beehiiv forms, wait/success flows, card archive. Form action order and hidden publication values are functional data. |
| Testimonials | `pages/testimonials`, `/api/testimonials`; default pages, wall/modular wall, JSON template | Pages can be created by `review-saver`; metadata includes identity, company/title, object/filter, social/link, headshot, testimonial, and star rating. |
| Python Vault | `pages/python-vault`; `python-vault.md`, `python-vault-snippet.md` | Uses `snippet-tags`, a Twig function that reads a snippet file from page media/disk, browser filtering/copying, and add/edit links. |
| Blog graph | `pages/02.blog/graph`; `blog-graph` | Generated `blog-graph.json` consumed by Cytoscape. See [Blog graph](Blog-graph). |
| API/error/tools/games | `pages/api`, `error`, `texpaste`, `games`, `random-sentences` | JSON output, custom error content, Twig/JS tools, and standalone interactive pages. Test individually. |

## Template filenames currently in use

The audit found these custom or behaviorally significant filenames: `alt-blog`, `blog-graph`, `blog`, `features`, `filtered-testimonial-wall`, `form`, `hero-landing`, `hero-sales`, `hero`, `insider-archive`, `item`, `link-blog-feed`, `link-blog`, `link-item`, `modular-talk-blog-listing`, `modular`, `python-vault-snippet`, `python-vault`, `split-talk`, `talk-full-page`, `talks-modular`, `testimonials-api`, `testimonials-wall`, `text-no-image`, `text`, and `two-columns`. Language suffixes such as `.en.md` are part of Grav's multilingual behavior.

## Content conventions that are code contracts

- Numeric folder prefixes order pages/modules and are omitted from routes.
- Folders beginning `_` are modular children or otherwise non-routable; the blog graph deliberately excludes them.
- `===` is both the configured summary delimiter and, where explicitly configured, can be a content delimiter for layouts. Do not globally rewrite it.
- `published: false`, publish dates, routes, aliases, canonical paths, `slug`, and taxonomy determine visibility and URL compatibility.
- Page-local `form` definitions contain action names, hidden Beehiiv publication identifiers, field annotations, redirects, upload rules, and messages. They are executable configuration.
- `process.twig: true` or equivalent page settings enable content-level Twig used by some interactive/special pages.
- Media filenames referenced in frontmatter, Twig, CSS, or Markdown cannot be safely renamed without updating consumers.
- Translation keys in `languages/en.yaml` are consumed by Twig. Tag descriptions depend on exact taxonomy spellings.

## Feature dependencies

The CTA system is injected only by the blog item partial. Its `cta` field defaults to the default form CTA, supports named templates, and reserves `none`; see [CTA system](CTA-system).

Testimonials span forms, the Form plugin, `review-saver`, writable storage, Twig templates, CSS, JS loading, and the JSON endpoint. See [Testimonials](Testimonials).

The link blog and Python Vault are not ordinary blogs: both have unique templates, metadata, and browser behavior. Build explicit fixtures for each during migration.

## Audit commands

After copying content, use these to discover contracts that may have changed since this audit:

```sh
find pages -type f -name '*.md' | sed 's#^.*/##' | sort | uniq -c | sort -nr
rg -n '^\s*(template|slug|routes|published|process|taxonomy|form|cta|references):' pages
rg -n 'newsletter-subscriber|beehiiv-custom-field-updater|review-saver|use-bricklayer' pages
```

Do not bulk-normalize YAML until the Grav 2 parser has been tested against representative pages; the tree contains years of valid content variants.
