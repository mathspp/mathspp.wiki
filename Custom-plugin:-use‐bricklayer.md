This basic plugin can be activated on a page-by-page basis when the bricklayer assets are required.
This is useful in modular pages that want to use bricklayer because bricklayer needs to be included at the right time and in the right place, otherwise Grav caching will make sure you don't get bricklayer.

If a modular page has a section that requires bricklayer, activate the plugin in the “main” modular page with

```yaml
use-bricklayer:
    active: true
```