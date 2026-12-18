# Element Picker and Overrides

Element overrides fix individual elements that do not look right after theming. Use the **element picker** in the popup, or add an override by hand in Options.

## Picking an element

1. Open the site in a tab and click the **D** toolbar icon.
2. Click **Pick element**. The popup closes and the page shows a hint bar: **“Click to select · Esc to cancel”**.
3. Move the mouse over the page. A blue outline highlights the element under the cursor.
4. Click the element. A dark bar appears at the top of the page: **“Fix element:”** with these choices:

| Button | Shortcut | What it does |
| --- | --- | --- |
| **1 · Invert** | `1` | Filter-inverts the element. Best for dark icons, wordmarks, and canvases that stay dark in Dynamic mode. Media inside the element is counter-filtered so photos/videos are not double-inverted. |
| **2 · Keep original** | `2` | Leaves the element's original colors untouched. Best for photos, colorful logos, and color swatches. |
| **3 · High contrast** | `3` | Boosts text clarity on the element without inverting its colors. |
| **4 · Log only** | `4` | Saves nothing. The currently highlighted element is kept as the last picked element and appears under **Elements** in the diagnostic log. |
| **Cancel** | `Esc` | Closes the picker without saving. |

- The page shows a brief notice when saving finishes: **“Override saved.”** or **“Could not save override: …”** with the reason.
- Pressing `Escape`, clicking **Cancel**, or choosing **Log only** removes the outline, hint bar, action bar, and crosshair cursor.
- Picking happens before the page's own click handlers, so clicking a link or button in picker mode selects it instead of activating it.

### How the selector is built

The picker prefers a short, stable selector:

- a unique `id` or stable attribute (`data-testid`, `data-test-id`, `data-qa`, `data-cy`, `aria-label`, `name`, `role`);
- otherwise a tag name with a stable class (hashed/state classes such as `css-…`, `sc-…`, `is-active`, or `hover` are avoided), using `:nth-of-type()` when needed to stay unique;
- inside web components / Shadow DOM, the selector for each shadow root is joined to its host with ` >>> ` (for example `#host >>> button.primary`).

Selectors are limited to 512 characters. If the picker cannot build a unique selector, it reports **“Could not build a stable selector for that element.”** and closes. If saving fails, the error stays visible at the bottom of the page for a few seconds so you can retry or copy the message.

## Where overrides are saved

Overrides are stored **per page origin** (for example `https://example.com`), not per rule pattern. A saved site rule still decides whether the page is themed at all.

- If a saved site rule covers that origin, the overrides appear under that site card in **Options → Library**.
- If no saved site covers it (for example you deleted the site rule, or only picked on a new origin), the overrides stay under **Unmatched overrides** in the rail and in **Options → Problems**, so they are not lost. From there you can **Add as site** / **Add as sites**, open the origin, or remove them.
- Deleting a site rule never deletes its overrides; they move to **Unmatched overrides**.

## Managing overrides in Options

Each site card with overrides has an expandable control:

- In **List** layout it shows `▶ N overrides` (plus `N not working` when any fail to match) and starts collapsed.
- In **Cards** layout it shows `▶ N element overrides` and starts expanded.

Each override row contains:

- **Selector** — click the selector (or **Rename**) to edit it inline. `Enter` or leaving the field saves; `Escape` cancels. Invalid CSS syntax or an empty/unchanged value keeps the field open with an error beside it. Join Shadow DOM parts with ` >>> `.
- **Status chip**
  - `● Applied` — last checked on an open tab and matched.
  - `! Not found` — was not found on the last check. A note explains how to re-pick or remove it.
  - `Not checked` — the override is turned off, or the site has not been opened since the override was saved.
- **Action** — `Invert`, `Keep original`, or `High contrast`.
- **Enable switch** — turn the override off without deleting it. Turned-off overrides show a note and do not count as not found.
- **Remove** — deletes that override.

For each origin group under a site, **Copy diagnostic log** builds a report from an open tab on that site and copies it. It is available from the group header (and from Problems cards as **Copy details**).

## Adding an override by hand

At the bottom of **Options → Library**, expand **“Add an element override by hand”** and fill in:

- **Site origin or pattern** — for example `https://example.com` or `example.com`;
- **CSS selector** — a normal selector or a deep shadow selector like `host >>> inner`;
- **Action** — `Invert`, `Keep original`, or `High contrast`.

Press **Add override**. Manual overrides use the same storage and management rows as picked overrides.

## Handling “Not found” overrides

Overrides break when a site renames its classes or changes its markup. When that happens:

1. Open **Options → Problems** (or look for the `!` badge on the site card / folder rail).
2. Press **Re-test** while the site is open in a tab. If no matching tab is open, Options opens the site and asks you to press **Re-test** once it loads.
3. If the element is gone, use **Remove override**. If it is still there with a new selector, use **Pick element** on the page again (or rename the selector inline) and reload.

The picker itself cannot run on browser pages, `chrome://`/`brave://` pages, the New Tab page, or non-HTTP(S) URLs.
