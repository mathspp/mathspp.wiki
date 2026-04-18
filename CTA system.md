# CTA System Wiki

This document explains how the blog CTA system works in this repository, how it is wired into the theme, how authors select a CTA for a specific article, and what to watch out for if the system is changed later.

The system is intentionally simple:

- every blog post renders the CTA include at a fixed point in the article template
- a resolver partial decides which CTA to render for the current page
- each CTA is implemented as a reusable partial under a dedicated CTA folder
- a post can pick a CTA by name in frontmatter
- a post can disable the CTA entirely with `cta: none`
- if no CTA is specified, the current default CTA is rendered

## Current Files

These files are the core of the CTA system:

- [themes/myquark/templates/partials/blog-item.html.twig](/Users/rodrigogs/Documents/mathspp/mathspp/themes/myquark/templates/partials/blog-item.html.twig:1)
- [themes/myquark/templates/partials/blog/call-to-action.html.twig](/Users/rodrigogs/Documents/mathspp/mathspp/themes/myquark/templates/partials/blog/call-to-action.html.twig:1)
- [themes/myquark/templates/partials/blog/ctas/default.html.twig](/Users/rodrigogs/Documents/mathspp/mathspp/themes/myquark/templates/partials/blog/ctas/default.html.twig:1)

The injection point is in `blog-item.html.twig`. That template renders:

1. announcement
2. article body
3. CTA
4. references

So the CTA appears after the main article content and before the references section.

## High-Level Flow

When a blog article page is rendered:

1. `themes/myquark/templates/item.html.twig` includes `partials/blog-item.html.twig`.
2. `partials/blog-item.html.twig` renders the article content.
3. Immediately after the content, it includes `partials/blog/call-to-action.html.twig`.
4. `call-to-action.html.twig` reads the page frontmatter field `cta`.
5. Based on that value, it chooses one reusable CTA partial from `partials/blog/ctas/`.
6. The chosen CTA is rendered either as Markdown-backed content or as HTML/Twig content.

The CTA system does not do anything more complicated than template selection. There is no plugin logic, no separate config registry, and no admin-side blueprint support at this stage.

## Frontmatter Contract

CTA selection is controlled per article using the page frontmatter field `cta`.

### Default Behavior

If `cta` is omitted, the system behaves as if:

```yaml
cta: default
```

That means the default CTA is always used unless the post explicitly opts into a different CTA or disables the CTA.

### Disable the CTA

To show no CTA for a specific article:

```yaml
cta: none
```

This is a special sentinel value. It does not map to a file. It means “render no CTA”.

### Select a Named CTA

To pick a specific CTA:

```yaml
cta: insider
```

This tells the resolver to look for:

- `partials/blog/ctas/insider.md.twig`
- then `partials/blog/ctas/insider.html.twig`

If neither exists, the resolver falls back to the default CTA.

## Resolver Behavior

The resolver lives in `themes/myquark/templates/partials/blog/call-to-action.html.twig`.

Its job is to:

- read the current page’s `cta` frontmatter
- normalize a missing value to `default`
- skip output when the value is `none`
- try Markdown CTA files first
- then try HTML/Twig CTA files
- fall back to the default CTA if the requested CTA file does not exist

### Effective Resolution Logic

The current logic is equivalent to:

1. Read `page.header.cta`.
2. If it is missing, use `default`.
3. If it equals `none`, stop and render nothing.
4. Try to include `partials/blog/ctas/<cta_name>.md.twig`.
5. If that does not exist, try `partials/blog/ctas/default.md.twig`.
6. If a Markdown CTA produced non-empty output, run that output through the Twig `markdown` filter and render the result.
7. Otherwise, try to include `partials/blog/ctas/<cta_name>.html.twig`.
8. If that does not exist, try `partials/blog/ctas/default.html.twig`.

This design keeps fallback logic centralized in one file.

## CTA File Types

There are two supported CTA formats:

- Markdown-backed CTAs: `*.md.twig`
- HTML/Twig CTAs: `*.html.twig`

The resolver prefers Markdown-backed CTAs first.

### Markdown CTA Files

A Markdown CTA file is a Twig template whose output is expected to be Markdown text.

Example filename:

- `themes/myquark/templates/partials/blog/ctas/newsletter.md.twig`

Typical use cases:

- simple headings
- paragraphs
- lists
- links
- light Twig interpolation inside otherwise Markdown content

Important detail:

The file is not automatically treated as Markdown just because it ends with `.md.twig`.
The resolver explicitly captures the template output and passes it through the `markdown` filter:

- include template
- capture rendered text
- run `|markdown`

That means `.md.twig` is a convention implemented by the resolver, not a native Grav magic behavior in this theme.

### HTML/Twig CTA Files

An HTML/Twig CTA file is a normal Twig partial that renders HTML directly.

Example filename:

- `themes/myquark/templates/partials/blog/ctas/default.html.twig`

Typical use cases:

- embedded forms
- custom layout markup
- CTA blocks that need more than Markdown can express cleanly

The current default CTA is an HTML/Twig CTA because it includes a Grav form:

- heading rendered via `add_anchors(...)`
- short explanatory copy inside a Twig `{% markdown %}` block
- `forms/form.html.twig` include

This is a good example of when `*.html.twig` is more appropriate than `*.md.twig`.

## Why Markdown Is Supported This Way

The system does not rely on native inclusion of standalone Markdown partials.

Instead, it uses Twig templates that emit Markdown and then explicitly converts that emitted Markdown to HTML. This is safer because the repository already clearly uses:

- Twig `{% markdown %}` blocks
- Twig `|markdown` filters

What is not established in the current codebase is a separate, native mechanism for “include this Markdown file as a theme partial and auto-render it as Markdown”. The current system therefore avoids depending on undocumented or unverified behavior.

## Naming Conventions

CTA names map directly to file names.

Examples:

- `cta: default` -> `default.md.twig` or `default.html.twig`
- `cta: insider` -> `insider.md.twig` or `insider.html.twig`
- `cta: book` -> `book.md.twig` or `book.html.twig`

There is no slugification or normalization layer in the resolver.

That means:

- `cta: Insider` is different from `cta: insider`
- `cta: python-newsletter` looks for `python-newsletter.*.twig`
- any typo in frontmatter silently falls back to the default CTA

Because fallback is silent, incorrect names are easy to miss.

## Silent Fallback Behavior

This is one of the biggest gotchas in the current design.

If a post uses:

```yaml
cta: insdier
```

and there is no matching CTA file, the resolver does not error. It falls back to the default CTA.

This is good for resilience in production, but it makes authoring mistakes harder to detect.

Practical consequence:

- an invalid CTA name usually does not break the page
- it also usually does not make the mistake obvious
- the page simply shows the default CTA

If someone later wants stricter behavior, they would need to change the resolver to:

- log missing CTA names
- render a visible development warning
- or disable fallback in non-production environments

None of that exists today.

## Precedence Rules

The current precedence is:

1. `cta: none` disables CTA rendering.
2. A named Markdown CTA is preferred over an HTML CTA of the same name.
3. If no named CTA exists, the default CTA is used.
4. If no Markdown CTA produced output, HTML fallback is attempted.

The most important detail here is this:

If both `insider.md.twig` and `insider.html.twig` exist, the Markdown one wins.

That is intentional based on the current resolver order.

If someone later changes the order, they change the meaning of existing CTA names.

## Important Edge Cases

### Edge Case: Missing `cta`

If `cta` is absent from frontmatter, the resolver uses `default`.

This is the normal case for most posts.

### Edge Case: `cta: none`

The value `none` is reserved by behavior.

If someone creates a CTA file named:

- `none.md.twig`
- `none.html.twig`

it will never be used through frontmatter because `none` means “disable CTA”.

Do not use `none` as a real CTA name.

### Edge Case: Empty `cta`

If frontmatter sets an empty value, behavior depends on how Grav parses it and what `page.header.cta|default("default")` treats as default-worthy.

In practice, blank or missing values should be assumed to resolve to `default`.

If someone wants different behavior for blank values versus missing values, the resolver would need to be made more explicit.

### Edge Case: Both Markdown and HTML Default Files Exist

The current resolver tries `default.md.twig` before `default.html.twig`.

That means:

- if `default.md.twig` exists and renders content, it will be used
- `default.html.twig` will be ignored in that case

Right now only `default.html.twig` exists, so this is not ambiguous.

But if someone later adds `default.md.twig`, they will unintentionally replace the current default CTA unless that is exactly what they want.

### Edge Case: Markdown Template Renders Empty Content

The resolver checks `markdown_cta|trim`.

This means a Markdown CTA file can exist but still be treated as empty if it only outputs whitespace.

In that case the resolver falls through to the HTML branch.

That is useful, but it also means:

- empty Markdown output is semantically significant
- a mistaken empty template can cause unexpected HTML fallback

### Edge Case: HTML-Only CTA with Missing HTML File

If no Markdown CTA exists and no HTML CTA exists for that name, the resolver falls back to the default files.

So a typo in an HTML-only CTA name behaves the same as any other typo: the default CTA appears.

### Edge Case: Case Sensitivity

The mapping is file-name based.

Depending on the deployment filesystem:

- local development may be case-insensitive
- production may be case-sensitive

To avoid environment-specific surprises, CTA names and filenames should be treated as case-sensitive and written in lowercase with hyphens only.

That is not enforced by code. It is just the safest convention.

## Current Default CTA

The current default CTA lives in:

- `themes/myquark/templates/partials/blog/ctas/default.html.twig`

It renders:

- an anchored heading via `add_anchors("<h2>...</h2>")`
- Markdown-formatted explanatory copy
- a Grav form include bound to route `"/insider/_hero"`

Because of the form include, moving the current default CTA to a plain Markdown file would not be a direct 1:1 conversion. A Markdown CTA cannot, by itself, express the same embedded form behavior cleanly. It would require either:

- raw HTML inside Markdown
- Twig logic inside the Markdown template
- or a different CTA design

That is why the current default CTA was kept as `default.html.twig`.

## How to Add a New CTA

### Option 1: Markdown CTA

Create:

- `themes/myquark/templates/partials/blog/ctas/my-cta.md.twig`

Then set in a post:

```yaml
cta: my-cta
```

Use this for simple content-focused CTAs.

### Option 2: HTML/Twig CTA

Create:

- `themes/myquark/templates/partials/blog/ctas/my-cta.html.twig`

Then set in a post:

```yaml
cta: my-cta
```

Use this when the CTA needs:

- forms
- custom classes
- structured markup
- non-Markdown layout

## How to Replace the Default CTA

There are two ways to change the default behavior:

### Replace the Existing Default File

Edit:

- `themes/myquark/templates/partials/blog/ctas/default.html.twig`

This is the simplest option and preserves the current resolver behavior.

### Add a Markdown Default

Create:

- `themes/myquark/templates/partials/blog/ctas/default.md.twig`

Important:

This will take precedence over `default.html.twig` because the resolver checks Markdown files first.

If someone does this accidentally, the current HTML default CTA will stop rendering.

## How to Disable the CTA for One Post

In the target post frontmatter:

```yaml
cta: none
```

That is the only built-in opt-out mechanism.

The older `show_call_to_action` switch is not part of the current system anymore.

If someone adds it back later, they must define precedence very carefully or they will create multiple overlapping opt-out mechanisms.

## Maintenance Risks

### Risk: Adding More Selection Logic

Right now the selector is intentionally small and predictable.

If someone later adds:

- taxonomy-based CTA selection
- category defaults
- date-based campaign switching
- theme-config CTA mapping
- A/B testing

they should avoid mixing that logic directly into article templates.

If the system grows, the resolver partial should remain the single point that decides “which CTA name should render for this page”.

Otherwise the selection rules will become fragmented and hard to reason about.

### Risk: Overloading Markdown CTAs

Markdown CTAs are convenient, but they are best for content.

If someone starts putting heavy Twig logic, forms, and HTML fragments into `*.md.twig` files, they lose the simplicity that made Markdown CTAs useful in the first place.

A good rule of thumb:

- use `*.md.twig` for copy-first CTAs
- use `*.html.twig` for structure-first CTAs

### Risk: Changing Fallback Order

The current order is meaningful.

If someone changes:

- Markdown before HTML
- named CTA before default CTA
- silent fallback versus strict failure

they are changing public authoring behavior, even if they only touched the resolver.

That kind of change should be treated as a behavioral change, not a refactor.

### Risk: Moving the Injection Point

The CTA currently renders before references.

If someone moves the CTA include:

- above the article content
- after references
- below comments

that changes the reading flow and potentially the conversion behavior.

Any such change should be considered a content/UX change, not merely a template cleanup.

## Recommended Authoring Conventions

These are not enforced by code, but they reduce mistakes:

- use lowercase CTA names
- use hyphens instead of spaces or underscores
- reserve `none` and do not use it as a CTA filename
- prefer `*.md.twig` for simple text CTAs
- prefer `*.html.twig` for form-based or layout-heavy CTAs
- test a new CTA on at least one real blog post before assuming the file name is correct

## Suggested Manual Test Checklist

When modifying the CTA system, manually verify all of the following:

- a post with no `cta` still renders the default CTA
- a post with `cta: none` renders no CTA
- a post with a valid Markdown CTA name renders the correct CTA
- a post with a valid HTML CTA name renders the correct CTA
- a post with an invalid CTA name falls back to the default CTA
- the CTA still appears between article content and references
- the default CTA form still renders and submits correctly

## If You Need Stronger Guarantees Later

The current implementation favors resilience and simplicity over strict validation.

If later you need stronger guarantees, possible extensions include:

- a blueprint field for `cta` in the admin
- a central list of allowed CTA names
- a development-only warning when a requested CTA file does not exist
- tests or lint checks that validate CTA names against files

None of those exist right now. Any future addition should preserve the core idea that CTA rendering stays centralized and predictable.

## Summary

The CTA system is driven by one frontmatter field, one resolver partial, and a folder of reusable CTA partials.

The important design decisions are:

- default CTA if unspecified
- `none` disables CTA
- named CTA files are reusable across posts
- Markdown CTAs are supported via explicit Markdown rendering
- HTML/Twig CTAs remain available for richer behavior
- missing CTA names fail soft by falling back to the default CTA

If someone changes the resolver, they are changing the behavior of the entire CTA system. That file is the real source of truth.
