# Syntax highlighting in code blocks

Syntax highlighting uses the committed `highlight` plugin with `config/plugins/highlight.yaml` selecting `theme: flexoki` and line mode disabled.

Flexoki is a local customization of the plugin: its blueprint was extended with a `flexoki` choice and a custom Flexoki stylesheet was added alongside the plugin's built-in themes. Reinstalling/upgrading Highlight can remove both changes.

For Grav 2, install a compatible highlighting plugin first, then move the Flexoki stylesheet and configuration into a maintainable override if the plugin supports one. If it does not, keep a clearly recorded patch or load an equivalent theme stylesheet from MyQuark. Test fenced blocks with and without a language, inline code, unknown languages, long lines, copy buttons, dark/light mode, and any line-number/line-highlight syntax used by articles.
