# Testimonials

Testimonials are a cross-cutting feature involving content pages, forms, a custom writer plugin, MyQuark templates, Bricklayer, browser-side pagination, email, uploads, and a JSON endpoint.


## Testimonial templates

To render testimonials on my website I'm using a couple of different templates:

 - `partials/review-card.html.twig` – renders a single testimonial as a card with info from the page header
 - `testimonials-wall.html.twig` – renders a wall of testimonials with a masonry layout
 - `modular/filtered-testimonial-wall.html.twig` – like `testimonials-wall`, but for modular pages and with an optional filter
 - `testimonials-api.json.twig` – used for the JSON API

### Review card metadata

A review is a file `default.md` with the metadata `taxonomy/category` set to `review`.
To allow for proper rendering, the header contains:

 - `name` – the name of the reviewer
 - `company_and_title` – where the reviewer is from (optional)
 - `social` – link to a social profile of the reviewer (optional)
 - `link` – link to the review if imported from another website (e.g., social media) (optional)
 - `star_rating` – optional rating from 0 to 5 in half-star increments; invalid values are not rendered

Additionally, pages may contain the following metadata:

 - `date` – the date of the review for bookkeeping purposes
 - `taxonomy/review-tag` – a list of tags to categorise the review (the form dropdown assigns one based on the value picked); see [testimonial tags](#testimonial-tags) below
 - `published` – whether the review is visible or not

The folder that contains the review may also contain a profile picture that the user can upload.
When the user doesn't upload one, use the `truchet` CLI to generate a random image.

### Testimonial wall

The template `testimonials-wall.html.twig` works by traversing all the folders in `testimonials` and rendering them with the `review-card.html.twig` template.

### Modular testimonial wall

The template `modular/filtered-testimonial-wall.html.twig` can be used to insert a testimonial wall in a modular page.
This template accepts an optional header `review-tags` which is a list of tags.
If set, the testimonial wall only shows reviews whose tags have a non-empty intersection with the list of tags specified.
If not set, the testimonial wall will show all reviews.


## Testimonial JSON endpoint

The template `testimonials-api.json.twig` is used in the page `/api/testimonials` to provide a JSON endpoint to fetch testimonials.
From the URL query parameters `limit`, `offset`, and `review-tags` (comma-separated list of tags to filter by), the template renders (as HTML) a number of templates that match the given filter and returns them as a JSON payload.

In turn, the template `modular/filtered-testimonial-wall.html.twig` uses a JavaScript script (`/themes/myquark/js/testimonial-loader.js`) that fetches data from the API, adds them to the wall by using the bricklayer API, and then uses a short animation to make the new testimonials show up on the page.


## Testimonial form

The testimonial form uses a custom action to trigger a custom plugin that takes the form data and writes the data to the directory `testimonials` under a page with `published: false` so that I can manually review it.
The `review-saver` plugin renders `themes/myquark/templates/forms/review.md.twig`, creates `user/pages/testimonials/<YYYYMMDD-HHMM>-<name>/default.md`, moves uploaded headshots from the Form upload area, and filters empty testimonials. The generated template sets `published: false` for manual review.
The form submission also triggers an email confirmation, so that both the submitter and I get notified when a testimonial is written.


## Testimonial tags

Testimonials have `review-tag` tags that I use to organise and filter testimonials in different places.
The submission form has some tags and I add others manually:

Tags in use:

 - favourite
 - book
   - book-pydonts
   - book-comprehending-comprehensions
   - book-nnfwp
   - book-python-drops
 - newsletter
   - newsletter-insider
   - newsletter-drops
 - pedagogy
 - course (for courses, webinars, tutorials, etc)
   - intermediate-python-course
 - problem-solving-bootcamp
 - blog
 - talk
 - other
 - tips (for the tips I share on social media and similar things)
 - conference

## Grav 2 migration checks

- Restore write permissions for `pages/testimonials` and the form upload destination (`user/data/testimonial`).
- Retest Form upload values, Twig template lookup, filesystem writes/moves, cache discovery of the new page, both notification emails, and the confirmation redirect.
- Test API `limit`, `offset`, and comma-separated `review-tags`, including malformed and empty values.
- Test Bricklayer layout and the load-more script, whose API URL is currently hard-coded as `https://mathspp.com/api/testimonials.json`.
- Preserve unpublished moderation, profile-image fallback, half-star rendering, external links, and all existing `review-tag` spellings.

See [Custom plugins](Custom-plugins) and [Content models and special features](Content-models-and-special-features) for the broader migration boundary.
