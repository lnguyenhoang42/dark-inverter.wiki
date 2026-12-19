# Problems and Updates

Two tabs in Options help you see what happened and whether a newer version exists.

## Problems

Open **Options → Problems** (or press the **“N problems need attention”** line in the popup). It collects recent extension problems in one list.

### What appears here

| Entry | Level | Meaning / what to do |
| --- | --- | --- |
| An element override no longer matches anything (`override-not-found`) | Needs attention | The site probably renamed or removed that element. Re-test with the site open, re-pick the element, or remove the override. |
| A stylesheet from another site could not be read (`stylesheet-fetch-failed`) | Needs attention | Its colors stay as authored until that stylesheet loads or can be fetched. Reload the page; check the network or site permissions if it keeps happening. |
| A settings/sync/registration failure (for example `sync-failed`, `register-failed`, `tab-sync-failed`, `migration-failed`, `alarm-schedule-failed`) | Needs attention / error | The extension could not apply or save something. Follow the hint on the card (usually reload the page, then reload or restart the extension/browser). |
| An icon image could not be checked for inversion (`image-fetch-failed`) | **Info** | It keeps its original colors; **no action is needed**. |
| Element overrides have no matching saved site (`unmatched-overrides`) | **Info** | Review them under **Unmatched overrides**, **Add as site(s)**, or remove them. |

- Records are kept for **7 days**; older entries disappear automatically. Logs are capped so they cannot grow without bound.
- **Info** entries do not count as “needs attention” and never produce the popup warning line. Only non-info entries increase the Problems tab count.

### Filters and cards

- **All** — every stored problem (default).
- **Needs attention** — hides `info` entries.
- **By site** — groups cards under their saved site pattern, host, or “Overrides without a saved site”.

Each card shows the message, details (selector, path, host, hint), and a timestamp. Buttons depend on the entry:

- **Re-test** — asks an open tab on that origin to check the override again. If no tab is open, Options opens the site and asks you to press **Re-test** once it loads.
- **Reload and retry** — reloads an open tab for the affected page (shown for non-override failures).
- **Open site** — opens the site or origin in a new tab.
- **Remove override** — removes the override from the stored origin(s).
- **Copy details** — copies the problem text (message, level, area, code, origin/path/selector, hint, time) to the clipboard.
- For unmatched overrides: **Add as site** / **Add as sites**, **Review them**, and **Copy details**.

### Copying and clearing

At the bottom of Problems:

- **Download .json** saves the current problems, raw health log, and override status as `dark-inverter-problems.json`.
- **Copy all** copies the same JSON to the clipboard.
- **Clear log** is a two-step action: the first click changes it to **Confirm clear**; press again within a few seconds to clear the log and missing-selector status. It keeps “applied” statuses and does not change your sites or overrides.
- The footer under the cards states how many problems are showing and reminds you that only site addresses and selectors are stored, never page content.

## Updates

Open **Options → Updates** to see the current version and check GitHub for newer releases. **Update checks are off by default.**

### Manual check

Press **Check now**. The extension asks GitHub for the latest release and shows:

- **Last checked …** with whether a newer version is available, you have the newest version, or GitHub could not be reached;
- the new release card with tag, date, release notes, **Download** (opens the release page), and **Release page**;
- step-by-step update instructions: unzip over your extension folder, reload the extension in the browser's extensions page, and keep your saved sites/settings;
- an **Update log** of recent checks at the bottom.

If GitHub cannot be reached (offline, blocked, or rate-limited), the status says so and the next check retries. Your settings are unaffected.

### Automatic checks

Turn on **Check automatically** and choose **How often**:

- **Daily** (default, 24 hours)
- **Weekly** (168 hours)

The first check runs within about a minute after turning it on. Checks are cached for several hours, so opening Options does not hammer GitHub. When a newer release is found, a dot appears on the toolbar icon and the Options **Updates** tab shows a badge. Clicking the popup's **“Update vX.Y.Z available”** line opens **Options → Updates**.

Pre-release versions are published as GitHub pre-releases. GitHub's “latest release” lookup used by **Check now** only returns full releases, so pre-releases are not offered automatically; visit the [Releases page](https://github.com/lnguyenhoang42/dark-inverter/releases) to see pre-releases.

### What updates do and do not do

- The extension only **notifies** you. It never downloads, replaces, or runs an update by itself.
- Checking contacts GitHub's API: `https://api.github.com/repos/lnguyenhoang42/dark-inverter/releases/latest`. No page content, browsing addresses, or settings are sent.
- Update checks and Dynamic-mode cross-origin stylesheet/icon fetches are the only network requests the extension makes; see [Backup and Privacy](Backup-and-Privacy).
