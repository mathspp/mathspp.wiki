# Newsletter subscription plugins

I have a custom plugin called `newsletter-subscriber` that can be used as a form action to subscribe someone to one of my Beehiiv newsletters.

The plugin reads a logical `publication` key from the form, resolves its publication ID and the bearer token from the private `newsletter-publications` configuration, and calls Beehiiv's subscriptions API. It also supports optional automation IDs and UTM source data and stores the subscriber email in the Grav session.

The companion `beehiiv-custom-field-updater` action uses that session email and updates fields marked with `attributes.custom_field` in the form definition. Action order therefore matters.

The private configuration lives on the server and is not in this repository. Restore it separately during migration without committing its values. See [Custom plugins](Custom-plugins) and [Site configuration and external services](Site-configuration-and-external-services) for the complete contract and checklist.
