# Link blog

The link blog lives in `pages/link-blog`. Each bookmark is a `link-item.md` page with an external `link`, a title, and optional commentary in the Markdown body. The main `/link-blog` listing shows snippets, `/link-blog/feed` shows a condensed list, and each bookmark has its own standalone page.

## Frontmatter

```yaml
---
title: Three problems
link: https://example.com/article
date: 29-01-2025 23:14
taxonomy:
    category: link
dead: true
---
```

Set `dead: true` when the original URL no longer works. Keep the `link` value: it records the original address even though visitors can no longer follow it. Leave `dead` out (or set it to `false`) for a working link.

## Rendering

For a working link, the title is an anchor to the external URL. For a dead link, the title is plain text, followed by `(dead link: https://example.com/article)`. The URL inside the cue is also plain text, with no external anchor. The cue uses half the surrounding font size, with a 10pt minimum, and long URLs can wrap.

This behavior applies to the main listing, condensed feed, and standalone bookmark page. Links to the internal bookmark page still work, so its commentary remains available. Optional `author` and `via` metadata render as before.

The shared decision is in `themes/myquark/templates/partials/blog/link-item-title.html.twig`; `themes/myquark/css/link-blog-custom.css` styles the cue. The listing, feed, and standalone templates all use that partial.
