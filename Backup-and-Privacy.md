# Backup and Privacy

Dark Inverter keeps your settings local to the browser and only makes network requests required to theme pages or check for updates. Nothing is uploaded automatically.

## Exporting your settings

Go to **Options → Settings → Backup & share** and press **Export…**. The browser downloads `dark-inverter-settings.json` containing:

- `folders` — folder names and order;
- `darkSites` — every saved site rule: pattern, Include patterns (`includes`), mode, tags, folder, excludes, skip-if-themed (`detect`), and per-site clarity override;
- `overrides` — element overrides grouped by scope key (`selector`, `action`, `enabled` flag, and optional `tag`/`excludes` exceptions);

The file also carries a format marker, schema version, and export timestamp. **Preferences are not included:** global contrast guard, Smart icon inversion, update preferences, health/problem logs, update logs/caches, and override status are left out.

Export runs entirely in your browser using a local download. Review the file before sharing it — it contains the site patterns and CSS selectors you saved.

## Importing settings

Press **Import…**, choose a previously exported `.json` file, and wait for the status message. Rules:

- Files must be Dark Inverter exports, valid JSON, and **1 MB or smaller**. Files made by a newer extension version are refused.
- Importing **only adds** entries you do not already have. It never changes or overwrites existing sites, folders, or overrides.
  - Sites are matched by their pattern.
  - Folders are matched by name (case-insensitive).
  - Overrides are matched by origin and selector.
- New imported sites are placed in the matching imported folder when one exists; otherwise they start uncategorised.
- Unusable entries are skipped and counted in the result message. The status tells you what was added, kept unchanged, or skipped.
- Import is local: the chosen file is read in the browser and never uploaded.

To replace an entry instead of keeping yours, remove the existing one first (or rename it), then import again.

## Local storage

Settings live in `chrome.storage.local` inside your browser profile:

- saved sites and their folder/tag metadata;
- element overrides and their last-checked status;
- global preferences (`contrastLevel`, `smartIcons`, `updatePrefs`);
- recent problem records (kept 7 days) and update-check results/log (plus a few cached values).

Version 2.3.0 and later automatically migrate older storage to the v3 layout on first use and keeps existing sites and overrides.

Uninstalling the extension removes its local storage and saved settings. Keep an export if you want to restore them later.

## Network requests

Beyond the pages you open, the extension makes only these network requests:

### 1. Cross-origin stylesheets (Dynamic and Light mode only)

Dynamic mode reads a site's same-origin `<style>`/`<link>` stylesheets directly. If a stylesheet is on another origin and the browser blocks reading its CSS rules, the content script asks the background worker to fetch it so its colors can also be rewritten.

- Only allowed from the top frame of a saved site currently in **Dynamic** or **Light** mode, and the sender page must match its tab URL.
- Requests are made **without cookies or credentials**.
- Redirects are refused, responses with a `Cross-Origin-Resource-Policy` that forbids the read are refused, and requests from public pages to private, loopback, link-local, multicast, reserved, or known wildcard-DNS loopback addresses are blocked.
- Responses must be CSS, are capped at 1.5 MB with a 5-second timeout, and public stylesheets may be cached in memory (up to 40 entries) to avoid duplicate fetches.
- The background worker rewrites the colors itself and applies the transformed rules with `chrome.scripting.insertCSS` in the user origin, with forced `!important` so they win over the linked sheet. The cross-origin CSS text never enters the content script, the page DOM, or page-readable CSSOM; only an opaque handle returns to the content script so teardown can remove the injected rules.

### 2. Small images for Smart Icon inversion (Dynamic and Light mode only)

When **Smart icon inversion** is enabled, the extension samples small images to decide whether they are dark monochrome icons.

- Images that have already loaded on the page (including same-origin and CORS-enabled cross-origin images) are sampled directly in the page with an `OffscreenCanvas` — **no extra network request** is made.
- The background fetch proxy is only used when local sampling is blocked (tainted cross-origin canvas, CSS background images, or SVG source fetched for parsing). It uses the same top-frame, saved-site, no-credentials, no-redirect, CORP, and private-address protections as stylesheet fetches.
- Only small image types are allowed (PNG, JPEG, GIF, WebP, AVIF, BMP, ICO, SVG), capped at 512 KB with a 5-second timeout.
- Image bytes are decoded and sampled locally; they are never inserted into the page. If a fetch fails, the icon stays unchanged and an informational `image-fetch-failed` entry is logged.

### 3. Update checks (optional)

Only when you press **Check now** or enable **Check automatically** in Options → Updates, the background worker requests:

`https://api.github.com/repos/lnguyenhoang42/dark-inverter/releases/latest`

The request sends no page content, browsing addresses, or extension settings. GitHub receives standard request data such as your IP address and user agent. Results are stored locally (and cached for several hours) so the update view and toolbar dot can be shown. The extension never downloads or installs an update by itself.

### What is never sent

- No analytics, telemetry, or crash reporting.
- No browsing history, page text, form values, cookies, or saved settings.
- Built-in site fixes ship inside the extension; they are never fetched remotely.

## Diagnostic logs and reports

These stay local unless you choose to share them:

- **Copy diagnostic log** (popup, or **Copy diagnostic log** on a site's override group in Options) builds a plain-text report in the page and copies it to your clipboard. It contains the extension version, page origin and path (query strings and fragments are stripped), browser user agent, viewport/theme preferences, site rule/excludes, contrast and Smart Icon settings, engine stats, override selectors and match counts, and details of up to 12 matched/picked elements (opening tag, computed colors, contrast, image/form/style markers). It does **not** include page text nodes or form values. Attribute values and selectors can still be identifying — read the report before pasting it into a public issue.
- **Problems → Copy all / Download .json / Copy details** copies or downloads the problem log and override status. These contain site origins, paths, selectors, error messages/hints, and timestamps — no page content.
- **Settings export** contains your saved site patterns, folders/tags, and override selectors/actions.

See [Installation](Installation) for the permission list and [Problems and Updates](Problems-and-Updates) for the update check UI.
