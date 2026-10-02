# MyQuark theme modifications

This older topic page is retained for incoming wiki links. The comprehensive theme inventory and Grav 2 porting guide is now [MyQuark custom theme](MyQuark-custom-theme).

## Explicit images in `text.md` modular pages

Quark normally selects the first image in a modular page folder. MyQuark's `templates/modular/text.html.twig` first checks `page.header.image` and resolves that name from page media, falling back to the first image. Preserve this behavior when rebasing the override onto Grav 2 Quark.

Example:

```yaml
image: portrait.webp
image_align: right
```

The value is a page-media key in the current template, not an arbitrary `user://` stream URL. Test any historical pages that used stream URLs before relying on that older convention.
