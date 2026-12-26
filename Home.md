# Dark Inverter Wiki

Welcome! **Dark Inverter** switches any website to a dark theme (or a dark site to light) with one click. It uses a semantic **Dynamic CSS Color Engine** by default, with an optional **Invert** filter fallback.

> **Note:** This extension was generated using AI-assisted tools. It is functional, but please review the code and test it in your environment before relying on it. See the [README](https://github.com/lnguyenhoang42/dark-inverter#readme) for the full disclaimer.

## Quick start

1. **Install the extension** — see [Installation](Installation).
2. Open any website and click the **D** icon in the toolbar (or press **Alt + Shift + D**).
3. Pick a mode in the popup: **Dynamic** (recommended), **Invert** (fallback), or **Light** (turn a dark site light).
4. If text is hard to read, adjust **Clarity** in the popup or choose a global default in **Options → Settings**.
5. If one element looks wrong, use **Pick element** in the popup and save an override for it.

The first time you use a site, the popup shows a toggle for that site. Once enabled, the site is saved with the current mode and settings. Manage everything in **Options → Library** (open it with **Manage sites** in the popup).

## Wiki guide

| Page | What you will find |
| --- | --- |
| [Installation](Installation) | Install, pin the toolbar icon, update, and understand permissions |
| [Popup Guide](Popup-Guide) | Every control in the popup explained |
| [Site Rules and Folders](Site-Rules-and-Folders) | URL patterns, Include patterns for one rule, excludes, folders, tags, List/Cards layouts, drag-and-drop |
| [Modes and Clarity](Modes-and-Clarity) | Dynamic vs. Invert vs. Light, skip-if-themed, contrast guard, slider, Smart Icons |
| [Element Picker and Overrides](Element-Picker-and-Overrides) | Fix individual elements, nested Shadow DOM selectors, manage overrides |
| [Problems and Updates](Problems-and-Updates) | Read the Problems log, what Info entries mean, optional update checks |
| [Backup and Privacy](Backup-and-Privacy) | Export/import settings, network use, and privacy |
| [Troubleshooting](Troubleshooting) | Common questions and fixes |
| [Reporting Issues](Reporting-Issues) | What to include in a bug report and how to collect diagnostics |

## Core ideas at a glance

- **Dynamic mode** rewrites CSS colors semantically. It keeps videos, photos, fixed dialogs, and native emoji intact, and tracks pages that change after loading.
- **Invert mode** applies a classic `invert(100%) hue-rotate(180deg)` filter with protections for media and video players. Use it when Dynamic mode cannot reach a canvas or unusual UI.
- **Light mode** turns a site that is already dark into a light theme.
- **Skip if already dark / light** leaves pages that already match the target theme unchanged. Turn it off (or untick **Leave the page unchanged if it already has this theme** in the site editor) to always apply the theme.
- **Clarity** is the contrast guard. **AAA** targets 7:1 for normal text (4.5:1 large), **AA** targets 4.5:1 (3:1 large), and the slider lets you set any target from 3:1 to 18:1. Configure it globally in **Options → Settings**, or per site in the popup / site editor. It never lowers existing contrast.
- **Element overrides** fix specific elements: **Invert** for dark monochrome icons/canvases, **Keep original** for logos/photos/color swatches, or **High contrast** for hard-to-read text. Each override can have its own scope pattern and exceptions.
- **Site rules** can match a domain, subdomain wildcard (`*.example.com`), path (`/docs/*`), query string (`?tab=code`), or `#hash`, include additional patterns or subdomains in the same rule, and exclude specific paths or subdomains. Library cards hide a leading `https://` for compact display while stored values, edit fields, exports, and copied text keep the full URL.

## Need help?

- Check [Troubleshooting](Troubleshooting) first.
- Report a bug using the guide in [Reporting Issues](Reporting-Issues) or open an issue on GitHub: <https://github.com/lnguyenhoang42/dark-inverter/issues>.
- Source code and releases: <https://github.com/lnguyenhoang42/dark-inverter>.
