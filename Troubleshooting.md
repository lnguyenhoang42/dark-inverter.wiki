# Troubleshooting

## The page is not themed at all

- **Is the extension on for this site?** Click the **D** toolbar icon (or press **Alt + Shift + D**) and check the toggle. The toolbar badge shows `ON` on themed tabs.
- **Does the site rule match?** Check the site pattern and any **Exclude** entries in **Options → Library**. An exclude like `/admin/*` or `admin.example.com` leaves those pages untouched.
- **Is the page already dark (or light)?** By default, Dark Inverter skips pages that already match the target theme. The popup shows **“Page is already dark/light, so it was left unchanged”**. Turn off **Skip if already dark / light** in the popup, or untick **Leave the page unchanged if it already has this theme** in the site editor, to force theming.
- **Wrong mode?** Try **Dynamic** first. For dark-only sites you want light, choose **Light** mode.
- **Just installed or updated?** Reload open tabs so the content scripts attach to them.
- **Not an HTTP(S) page?** Browser pages (`chrome://`, `brave://`, extension pages) and local files cannot be themed and the popup shows **“Unavailable on this page”**.

## Some elements look wrong in Dynamic mode

Dynamic mode recolors CSS; it cannot always reach unusual canvases, custom widgets, or images.

- **Text hard to read:** the **Clarity** contrast guard only runs in Dynamic mode. Raise it in the popup (slider 3:1 to 18:1, or **AA** / **AAA**), or set the global default in **Options → Settings → Contrast guard**. If a site overrides the global value, click **Reset** in the popup.
- **Dark icon or logo vanishes on a dark background:** with **Smart icon inversion** on, small monochrome images should be detected automatically. If one is missed, use **Pick element → 1 · Invert**.
- **Photo, avatar, colorful logo, or color swatch was recolored:** use **Pick element → 2 · Keep original** to protect it.
- **Whole section or app has unreachable colors (canvas/PDF/custom paint):** switch that site to **Invert** mode in the popup or site editor. Invert is a filter fallback and protects videos, players, and common media, but may need a few **Keep original** overrides for images.
- **An icon was inverted when it should not be:** use **Keep original** on it, or turn off **Smart icon inversion (experimental)** in Options → Settings if it misclassifies many icons.

## The element picker will not start or cannot save

- The picker only works on regular `http://` and `https://` pages in a tab. It cannot pick on browser pages, the New Tab page, or `file://` URLs.
- If the popup says **“Cannot pick elements on this page”**, reload the tab and try again. Make sure the tab is the active tab when you press **Pick element**.
- **“Could not build a stable selector for that element.”** — the element was too generic or changed while picking. Try picking a more specific child element, or add an override by hand in **Options → Library → Add an element override by hand**.
- **“Could not save override: …”** — the page notice shows the error. Reload the extension/tab and retry; if storage is unavailable, restart the browser.
- Picking inside a web component / Shadow DOM produces a selector joined with ` >>> `. Keep that separator if you rename it.

## An override stopped working

The site probably renamed its classes or changed its markup.

1. Open **Options → Problems**. Look for the `! Not found` entry (or the `!` badge on the site card / folder).
2. With the site open in a tab, press **Re-test**. If no tab is open, Options opens the site — press **Re-test** again after it loads.
3. If it still does not match, re-pick the element with **Pick element**, rename the selector inline in the Library, or press **Remove override**.

Also check that the override's switch is on. Turned-off overrides show **Not checked** and are not applied.

## A saved site or override disappeared

- **Deleted a folder?** Its sites are kept and moved to **Uncategorised**.
- **Deleted a site?** Its element overrides are kept under **Unmatched overrides** (rail in Library, and Problems). Use **Add as site** there if you want to recreate the rule.
- **Cleared all sites?** Overrides remain under **Unmatched overrides** until you remove them.
- **After importing a file:** existing entries are never overwritten, and only new entries are added. Check the status line for how many were added, kept, or skipped.

## Problems tab shows entries

- **`image-fetch-failed` (Info):** an icon could not be sampled for Smart Icon inversion. It keeps its original colors; **no action is needed**.
- **`stylesheet-fetch-failed`:** a cross-origin stylesheet could not be read, so its colors stay as authored. Reload the page; if the stylesheet blocks fetching, try Invert mode for that site.
- **`unmatched-overrides` (Info):** you have overrides for an origin with no matching saved site. Use **Review them** to add the origin as a site or remove the overrides.
- **`override-not-found`:** see [An override stopped working](#an-override-stopped-working).
- **Other sync/registration errors:** follow the hint on the card, usually reload the tab, then reload the extension or restart the browser. If your settings are at risk, export them first from **Options → Settings → Backup & share**.

**Clear log** only clears problem history; it does not remove sites or overrides.

## Copy diagnostic log does not work

- The site must be active and loaded in the tab: turn it on in the popup and reload the tab first.
- The report is built by the page's content script. If the tab is a discarded tab, browser page, or was open before the extension was installed/updated, reload it and try again.
- Copying uses the clipboard; if the browser blocks clipboard access, focus the page/popup and retry.

## Updates tab shows no result or cannot reach GitHub

- **“No update check has run yet.”** — this is normal until you press **Check now** or enable automatic checks.
- **“Could not reach GitHub”** — check your internet connection, firewall/proxy, or GitHub availability. GitHub may temporarily rate-limit unauthenticated API requests; the next check retries.
- **No pre-release offered** — GitHub's latest-release endpoint only returns full releases. Pre-releases are listed on the [Releases page](https://github.com/lnguyenhoang42/dark-inverter/releases).
- **Automatic checks seem slow** — the first check runs within about a minute of enabling, then daily or weekly according to your setting. Results are cached for several hours.

## Importing settings fails

- Make sure the file is a `dark-inverter-settings.json` export, valid JSON, and **no larger than 1 MB**.
- Files made by a newer version are refused with a message; update Dark Inverter first.
- Importing only adds missing entries. If the message says everything is already saved, remove/rename the existing entry first if you want the imported version.

## Keyboard shortcut does not work

Open `brave://extensions/shortcuts` or `chrome://extensions/shortcuts` and check the shortcut assigned to **Dark Inverter**. Assign another combination if it conflicts with a browser or site shortcut.

## Still stuck?

Report the problem with logs and screenshots: see [Reporting Issues](Reporting-Issues).
