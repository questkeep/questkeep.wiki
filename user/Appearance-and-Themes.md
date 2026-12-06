# Appearance and themes

Everything about Questkeep's look is in **Settings → Appearance**.

![Settings → Appearance](https://raw.githubusercontent.com/wiki/questkeep/questkeep/images/settings-appearance.png)

## Mode

**System** (follows Windows' or your desktop's light/dark setting), **Light** or **Dark**. Every
theme has a light and a dark version.

## Themes

| Theme | Look |
|---|---|
| **Questkeep** | The default look, with the most options: accent, corners, spacing, text size, tint, font |
| **Midnight** | True black for OLED screens, paper white in light mode, gold accent |
| **Fjord** | Cool blue-grey with an icy blue accent |
| **Ember** | Warm charcoal with an orange glow; cream paper in light mode |
| **Forest** | Deep greens; pale moss in light mode |
| **Orchid** | Plum surfaces with a pink accent |
| **High contrast** | Pure black and white, strong borders, a thick focus ring |
| **Console** | Larger text, taller controls, a wider sidebar and bigger cards; good for a TV or a big screen |

Themes from [plugins](Using-Plugins) appear in the same list, marked "Plugin: {name}"; your own
are marked "Custom".

### Theme options

Below the theme cards, **{theme} options** lets you adjust the chosen theme. The default theme
offers:

| Option | Choices |
|---|---|
| Accent color | Any color (a different default for light and dark) |
| Corners | Sharp, Default, Round |
| Density | Compact, Comfortable, Spacious |
| Text size (%) | 100 by default |
| Background tint, Tint strength | A color mixed into the surfaces |
| Font | System default, Serif, Monospace, Rounded |
| Reduce transparency and shadows (Advanced) | Flatter look |

Other themes have their own options (Midnight: separator lines; High contrast: focus ring width;
Console: sidebar width, pill-shaped buttons). **Reset** puts one option back, **Reset all to
theme defaults** all of them. Options are remembered per theme.

## Making your own theme

**Create theme…** (or **Customize…** on any theme) opens the **theme editor**, a panel next to
the app. The app stays usable while it's open, and every change shows at once.

<!-- SCREENSHOT: images/theme-editor.png — the theme editor with the new dev tools button -->
![The theme editor](https://raw.githubusercontent.com/wiki/questkeep/questkeep/images/theme-editor.png)

- **Developer tools** (in the editor's title bar) opens the web inspector in its own window: pick
  elements to find the selectors and variables that style them, and try CSS before copying it into
  your theme.
- **Name** and **Based on**: your theme starts as a copy of another theme, options included.
- **Mode being edited**: Light or Dark. By default, colors and shadows change in that mode only and
  everything else in both; **Changes apply to** overrides this.
- The **variables** are grouped: Surfaces, Text, Accent, Status, Charts, Game cards and overlays,
  Typography, Shape and spacing, Shadows, Motion, and Component sizes (advanced). **Search
  variables** finds them by name. Changed ones are marked and have **Reset**. Values are any CSS
  that fits: `#aabbcc`, `rgb(…)`, `12px`, `calc(…)`; in number fields, Arrow Up/Down step the
  value.
- **Custom CSS** is for anything variables can't do. It only applies while your theme is active.
- **Save**, **Save as copy** or **Discard changes**. Nothing is saved until you save; closing the
  editor puts the previous look back.
- Drag the editor by its header, or dock it left or right.

Your themes appear in the theme list with **Edit**, **Duplicate**, **Delete** and **Export…**. They
are stored as files in the `themes` folder of Questkeep's data folder.

### Sharing a theme

**Export…** (or **Export as plugin…** in the editor) saves your theme as a **theme plugin**: a
folder with a `plugin.json` and a CSS file. Zip it and share it; others install it under Settings →
Plugins. The exported theme no longer needs the theme it was based on.

Want to go further, with your own options, fonts or a different layout? The
[theme tutorial](Tutorial-Theme-Plugin) in the developer manual shows how to write a theme plugin
by hand.
