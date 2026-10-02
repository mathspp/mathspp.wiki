# Form auto-fill with URL query parameters

A link to a page containing a Grav form can prefill fields from its query string. For example, `?name=Rodrigo` finds the first form field named `data[name]` and sets its value to `Rodrigo` after `DOMContentLoaded`.

The implementation is `themes/myquark/js/form_auto_fill.js`. It loops over `new URLSearchParams(window.location.search)` and uses this selector:

```js
const selector = `form [name="data[${key}]"]`;
```

Select fields work when the query value is the HTML option key, not its visible label. For example, a testimonial category may use `?object=conference-lt`.

## Current integration and migration warning

The script is loaded by a local edit to the third-party file `plugins/form/templates/forms/default/form.html.twig`. A Form plugin reinstall or upgrade will overwrite that edit. During the Grav 2 migration, register the script from MyQuark or a tiny custom plugin and leave the vendor package unmodified.

The selector only targets the first matching field and assigning `.value` does not dispatch `input` or `change`. It does not provide special handling for radio groups, checkboxes, multi-selects, repeated forms, or plugin-enhanced widgets. Query keys are interpolated into a CSS selector without escaping. Add fixtures for the actual forms before generalizing it.

A URL may legally contain both query and fragment (`?name=Rodrigo#form`), and `window.location.search` should still contain the query. The old wiki reported a fragment-related failure; reproduce it against the exact redirected URL in staging, since Grav/web-server redirects may be dropping or reordering the query rather than the browser API doing so.
