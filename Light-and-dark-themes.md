# Light and dark themes

MyQuark implements themes with CSS custom properties and a `data-theme` attribute on `<html>`.

`themes/myquark/templates/partials/base.html.twig` runs a small inline script at the beginning of `<head>`. It reads the `theme` local-storage key and otherwise uses `prefers-color-scheme: dark`, then sets `document.documentElement.dataset.theme` before styles render. Keeping this code early prevents a light-theme flash.

The same base template adds desktop and mobile toggle buttons. `themes/myquark/js/theme_switcher.js` updates `data-theme`, icons, and local storage when either button is used. `themes/myquark/css/custom.css` defines the light/dark variables and consumes them throughout the site.

Theme-specific content can use `.light-theme-only` and `.dark-theme-only`; CSS hides the class that does not match the current `data-theme`.

During migration, preserve the inline-before-CSS ordering, storage key, both toggle IDs, system-preference fallback, and CSS variable names. Test first visit, saved preferences, both buttons, keyboard/accessible names, and pages with feature-specific styles.
