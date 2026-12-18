# Reporting Issues

Found a bug or a site that still renders poorly? Issues are tracked at:

<https://github.com/lnguyenhoang42/dark-inverter/issues>

The issue tracker also has a short guide issue: [How to report an issue: bug report guide](https://github.com/lnguyenhoang42/dark-inverter/issues/1). This page summarizes the same workflow.

## Before you report

1. **Update and reload.** Make sure you have the latest version (Options → Updates → **Check now**), then reload the extension card and the affected tab.
2. **Check Problems.** Open **Options → Problems**. Entries under **Needs attention** are real; **Info** entries such as `image-fetch-failed` need no action. Still include the full list if relevant.
3. **Try another mode.** If **Dynamic** leaves an element wrong, try **Invert** or add an element override. If a page was skipped, check **Skip if already dark/light**. This tells you whether the issue is specific to Dynamic mode.
4. **Search existing issues.** Someone may have reported the same site behavior or workaround.

## What to include

A helpful report usually has:

- **Extension version** (shown in Options → Updates or the browser extensions page, e.g. `2.3.0`).
- **Browser and version** (Brave / Chrome / Edge, version number).
- **Exact page URL or site rule pattern**, for example `https://example.com/docs/article` or `example.com/docs/*`. If the page is private, a minimal public demo page is even better.
- **Which feature is affected:** Dynamic, Invert, Light, Clarity/contrast, Smart Icon inversion, element picker/override, import/export, Options UI, updates, etc.
- **Reproduction steps:** what you clicked or changed, in order.
- **Expected vs. actual result.**
- **Before/after screenshots.** A screenshot of the original site state and one with Dark Inverter enabled helps a lot, especially for visual issues.
- **Diagnostic logs** (see below).
- **Optional settings export** if the issue involves saved rules, folders, or overrides. You can import the file into a clean browser profile to reproduce.

## Collecting diagnostic logs

### From the popup

1. Open the affected site in a tab and turn Dark Inverter on for it.
2. Open the popup → **Copy diagnostic log**.
3. Paste the text into your issue.

The log includes the extension version, page origin/path (query strings and fragments removed), browser user agent, viewport, site rule, settings, engine state, override match counts, and details (opening tag, computed colors/contrast) of up to 12 picked/overridden elements. It does **not** include page text or form values.

### From Problems

- **Copy all** or **Download .json** in **Options → Problems** exports the problem log, override status, and current problem cards.
- **Copy details** on a single problem card copies just that problem's message, code, origin/path/selector, hint, and time.

### Service worker console (advanced)

If the problem may come from the background worker:

1. Open `brave://extensions` or `chrome://extensions`, enable **Developer mode**, and find **Dark Inverter**.
2. Click **Inspect views: service worker** (or **service worker**) to open its console.
3. Copy any error lines and include them.

### Optional settings export

**Options → Settings → Backup & share → Export…** downloads `dark-inverter-settings.json`. It contains your site rules, folders, and override selectors (not preferences). Attach it only if you are comfortable sharing those entries.

## Privacy before posting

Diagnostic logs and exports can contain:

- site origins and paths;
- CSS selectors and element opening tags/attribute values;
- your browser user agent and screen/theme details.

Review them and redact anything private (account names, internal hostnames, tokens in selectors or URLs) before posting publicly. Never paste passwords, cookies, or private page text. A minimal public reproduction page is the safest way to demonstrate a bug.

## Testing workflow and follow-up

- When manually testing a change or release, list what you verified in a **comment** on the relevant issue/PR rather than only in chat.
- Open **one issue per distinct problem** so each can be triaged and fixed independently.
- If a problem is intermittent or cannot be reproduced from steps alone, include **before/after screenshots** and note that it is non-reproducible so others know what to look for.
- Attach new findings to the same issue as a comment; start a new issue only for a new distinct bug.

## Where to get other help

- [Troubleshooting](Troubleshooting) covers common fixes.
- [Installation](Installation) explains setup and updates.
- Source code, releases, and changes: <https://github.com/lnguyenhoang42/dark-inverter>.
