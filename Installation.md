# Installation

Dark Inverter is installed as an **unpacked Manifest V3 extension** in Brave or Chrome. There is no build step and no dependencies: the files in the repository are loaded directly.

## Requirements

- A Chromium-based browser with Manifest V3 support (Brave, Google Chrome, Microsoft Edge, etc.; minimum Chrome version 102 as declared in `manifest.json`).
- **Developer mode** enabled on the extensions page.

## Install from source

1. Go to the repository: <https://github.com/lnguyenhoang42/dark-inverter>.
2. Click **Code → Download ZIP**, then extract it to a permanent folder (for example `Documents\dark-inverter`). Keep the folder in place; the browser loads files from it.
   - Alternative: `git clone https://github.com/lnguyenhoang42/dark-inverter.git` and update with `git pull`.
3. Open `brave://extensions` or `chrome://extensions`.
4. Turn on **Developer mode** (top right).
5. Click **Load unpacked** and select the folder that contains `manifest.json` (the repository root).
6. The **Dark Inverter** icon now appears in the toolbar (or in the extensions menu — pin it for quick access).

## First run

1. Open any website.
2. Click the **D** toolbar icon or press **Alt + Shift + D**.
3. The site is saved automatically when you enable it or change a setting for that site.
4. Open **Manage sites** in the popup to edit rules, folders, and overrides in Options.

## Updating

1. Download the latest source or run `git pull` in the extension folder.
2. Open `brave://extensions` or `chrome://extensions`.
3. Click the **Reload** button on the Dark Inverter card.
4. Reload any open tabs so the new content scripts apply.

Saved sites, folders, overrides, and settings are preserved across updates. Version 2.3.0 and later automatically migrate older storage to the v3 format.

## Permissions explained

Dark Inverter requests these permissions in `manifest.json`:

| Permission | Why it is used |
| --- | --- |
| `storage` | Saves your sites, folders, element overrides, diagnostics, update preferences, and global settings locally in the browser. |
| `scripting` | Registers the Dark Inverter content scripts at runtime only for your saved rules (the extension declares no static content scripts). |
| `tabs` | Reads the active tab's URL so the popup can show and edit settings for the site you are on, and opens/manages Options tabs. |
| `alarms` | Runs **automatic update checks** on a schedule, only if you choose to enable them. |
| `<all_urls>` | Lets the extension apply themes to the sites you save, and fetch cross-origin stylesheets and small icon images needed by Dynamic mode and Smart Icon sampling. |

You can review the network behavior in [Backup and Privacy](Backup-and-Privacy).

## Uninstall or reset

- **Remove the extension:** extensions page → **Remove** on the Dark Inverter card.
- **Clear all saved sites:** Options → Library → **Clear all sites**.
- **Clear diagnostics:** Options → Problems → **Clear log**.
- **Reset preferences:** clear the extension's site data from the extension details page, or export your settings first with **Options → Backup & share → Export…**.
