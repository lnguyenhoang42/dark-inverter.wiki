# Modes and Clarity

Dark Inverter offers three theme modes and a contrast guard ("Clarity"). You can set a global default for Clarity in **Options → Settings**, and override it per site in the popup or the site editor.

## Theme modes

### Dynamic (default, recommended)

Dynamic mode parses and rewrites page CSS colors semantically instead of slapping a filter on the page. It rewrites hex, `rgb()`, `hsl()`, modern CSS Color 4 formats, custom properties, inline styles, SVG `fill`/`stroke`/`stop-color`/`flood-color` attributes, and colors inside Shadow DOM and constructable/adopted stylesheets.

Because it works with colors rather than pixels:

- Fixed sidebars, modals, and dialogs stay properly positioned.
- Videos, images, thumbnails, avatars, and colorful brand logos keep their original colors.
- Native emoji stay untouched.
- Pages that change after load (CSS-in-JS, class/style toggles, new posts, nested Shadow DOM) are tracked and re-themed.

Dynamic mode is the best choice for most sites. If a page still has an unreachable canvas or unusual widget, use an [element override](Element-Picker-and-Overrides) or switch that site to Invert.

### Invert (fallback)

Invert mode applies `filter: invert(100%) hue-rotate(180deg)` to the page and counter-inverts media, video players and their controls, `url()` backgrounds, and emoji wrappers. It is a reliable fallback for pages whose visual content is painted on a `<canvas>` or for sites where dynamic CSS cannot reach an element.

Use Invert when:
- a site renders its whole interface in canvas or images;
- Dynamic mode leaves large sections with wrong colors and overrides would be tedious.

Keep in mind that filter inversion can affect colors of non-media images or graphics that are not recognized as media; use **Keep original** overrides if needed.

### Light

Light mode recolors a **dark** site to a light theme. It is the opposite direction of the default dark mode. Use it on sites that are already dark, such as native-dark pages, when you prefer a light interface.

### Skip if already themed

When **Skip if already dark** (or **Skip if already light**) is on, Dark Inverter detects whether the page is already in the target theme and leaves it unchanged. Detection uses bundled site hints, page theme attributes/classes, `<meta name="color-scheme">`, computed `color-scheme`, and a visual luminance check.

Turn it off to force the theme:
- In the popup: toggle **Skip if already dark / light** off.
- In Options: edit the site and untick **Leave the page unchanged if it already has this theme** (the card then shows an **Always apply** badge).

## Clarity (contrast guard)

The contrast guard finds text, links, and inputs that would be hard to read after theming and adjusts their lightness while keeping their hue.

| Level | Normal text | Large text |
| --- | --- | --- |
| **AAA** (default) | 7:1 | 4.5:1 |
| **AA** | 4.5:1 | 3:1 |
| Custom slider | 3:1 to 18:1 | derived from the target |
| **Off** | no adjustment | no adjustment |

- **It never lowers an existing element's contrast** — if a color already meets the target, it is left alone.
- When changing text alone cannot reach the target, the guard also adjusts a button or badge background to keep the text readable.
- The guard works in **Dynamic** mode only.
- It uses media-aware hit-testing so text painted directly over images or video is left alone.
- The **Clarity preview** in the popup uses the real engine's calculation, so the **Base** and **Clarity** rows show the actual color the guard would produce for the selected ratio.

### Setting Clarity

- **Global default:** Options → Settings → **Contrast guard**. Pick **Off**, **AA**, or **AAA**, or drag the slider from **3:1** to **18:1** for a custom ratio. The readout shows the active target (for example `7.0:1 · AAA`), and the slider marks the AA and AAA positions.
- **Per site:** popup **Clarity** buttons or slider, or the site editor's **Clarity for this site** control — the same **Global / Off / AA / AAA** presets, slider, readout, and AA/AAA marks as Settings. **Global** inherits the Settings value; dragging the slider saves a custom ratio. A per-site value overrides the global default; click **Reset** in the popup to go back to the global default.
- **Per element:** choose **High contrast** in the [element picker](Element-Picker-and-Overrides).

## Smart icon inversion (experimental)

In Dynamic mode, small dark monochrome icons, sprites, and logos can become invisible on a dark background. Smart Icon inversion samples small images (at most 64×64 pixels or thin lines up to 8 px) and inverts dark monochrome glyphs; photos, avatars, and colorful logos are left unchanged. Images must have loaded on the page (broken or blocked images are skipped); loaded same-origin and CORS-enabled cross-origin images are sampled in-page without any extra request.

This feature is **on by default**. Turn it off in **Options → Settings → Smart icon inversion (experimental)** if it misclassifies an icon. You can always override an individual element with the picker.

If an icon image cannot be sampled (for example the image is not readable locally and its cross-origin fetch fails or is blocked), the extension leaves the icon in its original colors and records an **Info** entry in Problems (`image-fetch-failed`). No action is needed; see [Problems and Updates](Problems-and-Updates).
