# Site Rules and Folders

Everything you save for a site lives in **Options → Library**. Open Options from the popup with **Manage sites**, or from the extensions details page.

## Library tour

- **Rail (left side, or the dropdown on narrow screens):**
  - **All sites** — every saved site, grouped by folder order.
  - **Recently changed** — sites edited in the last 30 days.
  - **Folders** — your custom folders, plus **Uncategorised** for sites with no folder. Use **+** next to **Folders** (or **New folder** on mobile) to create one.
  - **Unmatched overrides** — element overrides saved for an origin or pattern that has no matching saved site.
  - The rail legend explains the status dots (**no problems** vs **! needs a look**); the **Problems** tab shows the full list.
- **Folder actions** — select a folder in the rail to show **Rename folder**, move up/down (`↑` / `↓`), and **Delete folder**.
  - On desktop, drag a folder by the grip that appears on hover at the left of its row to reorder it.
  - Deleting a folder **never deletes the sites inside it**; they become Uncategorised.
  - Options remembers the last selected view or folder. If a remembered folder was deleted, Options falls back to **All sites**.
- **Search sites…** — filters the visible list by site pattern (including Include patterns), tag, folder, override origin, or override selector.
- **List / Cards** — switches the site list layout. **List** (default) is compact, one row per site; **Cards** gives more room to tags and overrides. Your choice is remembered.
- **Add site** — the form at the top adds a new site rule.
- **Tag chips** — filter the visible sites by tag. The **All** chip clears the filter.
- **Add an element override by hand** — collapsible form above the site list for adding an override without using the picker.

## Adding a site rule

Fill in the form and press **Add site**:

| Field | Description |
| --- | --- |
| **Site pattern** | A domain, URL, or wildcard pattern (see below). |
| **Folder** | Where to organise the site. Optional. |
| **Theme mode** | `Dynamic`, `Invert`, or `Light`. |
| **Tags** | Labels used to filter in the Library (for example `docs`, `reading`). Type one and press `Enter` or comma to add it as a chip, or paste a comma-separated list; click `×` to remove a chip. |
| **Include** | Optional extra patterns or subdomains covered by the same rule (for example `docs.google.com`, `translate.google.com`, or `*.google.com/path/*`). Add each as a chip, or click `×` to remove it. |
| **Exclude** | Patterns that keep matching pages out of the whole rule (primary and Include patterns). Add each as a chip. |

### Pattern examples

| Pattern | Matches |
| --- | --- |
| `example.com` | Every page on `example.com` (use `*.example.com` to also match its subdomains). |
| `https://example.com` | Only that HTTPS origin. |
| `*.example.com` | `example.com` and subdomains such as `docs.example.com` and `www.example.com`. |
| `example.com/docs/*` | Pages under the `/docs/` path. |
| `example.com?tab=code` | Pages with that query value. |
| `example.com/#settings` | Pages with that hash fragment. |
| `http://192.168.1.10:8080` | A specific host and port. |

- The pattern editor accepts full URLs and normalizes them; patterns can be validated in Options and the popup uses the same matcher.
- **Include** adds other patterns or subdomains to the same saved rule. For example, save `https://drive.google.com` as the main pattern and add `docs.google.com` and `translate.google.com` under **Include**: one card covers all three with the same mode, skip-if-themed toggle, clarity override, and **Exclude** list. Up to 20 Include patterns are allowed per rule.
- **Include** and **Exclude** values use chips: type one and press `Enter` or comma to add it (pasted comma-separated lists split into chips), and click `×` to remove one.
- **Exclude** supports paths (`/private/*`, `/admin/*`), subdomains (`admin.example.com`), wildcard subdomains (`*.example.com`), query parameters (`?param=val`), and hash fragments (`#hash`). Excluded pages are left untouched by that rule.
- **Hidden `https://` in Library:** if a saved pattern starts with `https://`, Library cards, Include chips, and unmatched override keys display it without the scheme to keep the row compact. The stored pattern is unchanged: edit fields show the full URL, exports keep it, and selecting and copying the displayed text still copies the full `https://…` value. Patterns saved without a scheme still match both `http://` and `https://`.

### Editing a site

Click **Edit** on a site card (or click **Open** to visit the site, **Move…** to change folder, **Delete** to remove the rule). The editor lets you change:

- pattern, tags, Include patterns, folder, mode, and excludes;
- **Clarity for this site** — **Global** (use the Settings default), **Off**, **AA**, **AAA**, or drag the slider for a custom ratio. It uses the same segmented presets, slider, readout, and AA/AAA marks as Settings → Contrast guard;
- **Leave the page unchanged if it already has this theme** (equivalent to the popup's **Skip if already dark/light** toggle).

Deleting a site keeps its element overrides under **Unmatched overrides** so they are not silently lost. The **Clear all sites** button (with a confirmation step) removes every saved site.

## Folders, tags, and drag-and-drop

- **Create a folder:** click **+** next to **Folders** in the rail, type a name, and press **Create** (or Enter).
- **Reorder folders:** on desktop, drag a folder by the grip that appears on hover at the left of its rail row and drop it above or below another folder. Use the folder `↑` / `↓` actions for keyboard or touch; on narrow screens the rail becomes the folder dropdown.
- **Move a site with the mouse:** hover a site row/card to reveal its left-side drag handle, then drag it onto a folder in the rail or onto **Uncategorised**. The target highlights while you drag. Dropping onto the folder the site is already in is rejected.
- **Move a site with the keyboard or touch:** click **Move…** on the card, choose a folder in the form, and press **Move**. Native drag-and-drop is not available on touch screens.
- **Tags** are free-form labels; they do not change whether a site matches, only how you organise and filter it.

Site-level changes record a `changedAt` time used by **Recently changed**.

## Site cards at a glance

Each card shows the site pattern, mode badge, per-site clarity badge (if set), **Always apply** badge when skipping is off, problem badges (`! N problems`), and a status dot. Below the main row, Include patterns appear as **also** chips, tags as tag chips, and exclusions as **except** chips. A leading `https://` on the main pattern and Include chips is visually hidden without changing the stored value. Its actions are **Open**, **Edit**, **Move…**, and **Delete**. The switch on the card is **Skip if already themed** (its knob carries a skip icon): on means leave pages unchanged when they already match the target theme; off forces the theme and shows **Always apply**. If the site has overrides, a collapsible pill shows the count (`View N overrides` / `Hide N overrides` in List layout) and how many are not working; expand it to manage them. See [Element Picker and Overrides](Element-Picker-and-Overrides).
