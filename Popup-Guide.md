# Popup Guide

Click the **D** icon in the toolbar (or press **Alt + Shift + D**) to open the popup for the current page. The popup is a compact 210px panel with every control for the current site.

From top to bottom:

## On/off and mode

- **Dark / Light toggle** — turns theming on or off for this site. Enabling it saves the site rule using the current mode and settings.
- **Mode buttons** — choose how this site is themed:
  - **Dynamic** (default) — rewrites CSS colors semantically. Best for most sites.
  - **Invert** — applies a color-inversion filter fallback. Useful for canvas-heavy pages or when Dynamic mode misses something.
  - **Light** — turns a dark site into a light theme.
- **Skip if already dark** / **Skip if already light** — when on, the extension detects pages that already match the target theme and leaves them untouched. Turn it off if you want to force the theme anyway. In Options this appears as a site's **Skip if already themed** toggle, and the card shows an **Always apply** badge when it is off.

See [Modes and Clarity](Modes-and-Clarity) for when to use each mode.

## Clarity (contrast guard)

- **Clarity ratio** — shows the current target (for example `7.0:1`) and the active level. A **Reset** link appears when this site overrides the global default; click it to use the global setting again.
- **Off / AA / AAA buttons** — quick contrast targets:
  - **Off** — no contrast adjustment.
  - **AA** — 4.5:1 normal text, 3:1 large text.
  - **AAA** — 7:1 normal text, 4.5:1 large text (default).
- **Slider (3 to Max)** — sets a custom target ratio from 3:1 to 18:1 in 0.5 steps.
- **Clarity preview** — shows a muted sample in its **Base** color and the **Clarity** color the guard would produce for the selected ratio, so you can see the effect before applying it.

The contrast guard only adjusts colors in **Dynamic** mode, and it never lowers an element's existing contrast.

## Status lines

When there is something to look at, status lines appear below the preview:

- **“N problems need attention”** — opens **Options → Problems**. Clicking it goes straight to the Problems tab.
- **“Update vX.Y.Z available”** — opens **Options → Updates** with the release notes. The tooltip tells you whether automatic update checks are on or off.

Info-level entries do not count as “needs attention”. See [Problems and Updates](Problems-and-Updates).

## Site details and rules

- **Site rule hint** — if the current URL is covered by a pattern rule (wildcard path, subdomain, etc.), the popup shows `Rule: <pattern>`.
- **Already-themed hint** — if the page was left untouched because it already matches the target theme, the popup says so (for example `Page is already dark, so it was left unchanged`).
- **Overrides summary** — when the current site has element overrides, the popup shows how many elements matched and how many rules are active (for example `Overrides: 1 element (2/2 rules)`).
- **Unavailable pages** — on browser pages and other non-HTTP(S) tabs, the controls are disabled and the popup shows **“Unavailable on this page”**.

## Actions

- **Pick element** — closes the popup, injects an element picker into the page, and lets you save an override for a specific element. See [Element Picker and Overrides](Element-Picker-and-Overrides).
- **Copy diagnostic log** — copies a plain-text report of the current page's settings, engine state, and picked/overridden elements to the clipboard. It is intended for bug reports and AI chats and contains no page text (only tag/selector details). See [Reporting Issues](Reporting-Issues).
- **Manage sites** — opens **Options → Library**.

## Keyboard shortcut

**Alt + Shift + D** toggles Dark Inverter on the current page. You can change the shortcut at `brave://extensions/shortcuts` or `chrome://extensions/shortcuts`.
