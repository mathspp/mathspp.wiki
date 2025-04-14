# MyQuark theme modifications

A changelog of some of the changes I made to the Quark theme.

## Images in `text.md` modular pages

By default, Quark picks the first image in the modular page folder as the image to display on the side.
I [modified the template](https://github.com/mathspp/mathspp/blob/e4091dcd91bda22fdf08dd0885e281e069b178ff/themes/myquark/templates/modular/text.html.twig#L2-L6) so that the image can be specified as a `user://...` URL.