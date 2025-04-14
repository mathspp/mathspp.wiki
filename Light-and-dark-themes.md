# Implementation

To implement light and dark themes in my website I needed to do a couple of things:

1. add CSS variables for both themes in my `custom.css` stylesheet;
2. rewrite the CSS to use the variables by default instead of hardcoded colours; (e.g., the background of the website is now `var(--bg)`, which flips for the two themes.)
3. add a theme-switcher button to the nav portion of the header;
4. add a short JS file `theme_switcher.js` that listens for clicks on that button; and
5. add a short JS snippet in the `<head>` of the `base.html.twig` template that checks the local storage and the system preferences to determine what theme the user wants (this was done in the `theme_switcher.js` file but that was too late into the page-loading process and pages would flicker when applying the dark theme).

When we click the button, the JS code in `theme_switcher.js` runs, flips the `data-theme` variable, and saves it to the local storage.
When the value of `data-theme` flips, the variables that apply from the CSS swap and the theme changes.

# Theme-specific content

To create theme-specific content, use the CSS classes `.light-theme-only` and `.dark-theme-only`.
In my file `custom.css`, these classes set `display: none` on the objects they're applied to.