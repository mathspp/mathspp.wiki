# MyQuark theme modifications

A changelog of some of the changes I made to the Quark theme.

## Images in `text.md` modular pages

By default, Quark picks the first image in the modular page folder as the image to display on the side.
I [modified the template](https://github.com/mathspp/mathspp/blob/e4091dcd91bda22fdf08dd0885e281e069b178ff/themes/myquark/templates/modular/text.html.twig#L2-L6) so that the image can be specified as a `user://...` URL in the page header as the `image: ...` header.

[Example usage](https://github.com/mathspp/mathspp/blob/5577a5d79846433b9bbe5a6f0dfd7aeb6f7f64c4/pages/05.training/advanced-iteration/_08.instructor-info/text.md?plain=1#L1-L3).