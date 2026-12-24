# immich-css

Custom CSS override for the Immich web UI. Soft colors, rounded shapes, glass surfaces and small hover animations.

## Install

Paste into **Administration > Settings > Theme > Custom CSS**:

```css
@import url('https://gerardumbert.github.io/immich-css/custom.css');
```

Served by GitHub Pages: the URL never changes and updates go live about a minute after each push. Browsers may cache the file for up to 10 minutes, so hard-refresh (Ctrl+F5) to see changes sooner.

## Immich 4: the `@import` is blocked until you allow it

Immich 4 turns on a Content Security Policy by default (in 3.x it was off). It only allows styles from your own server, so the `@import` above is silently ignored and Immich looks unstyled. The browser console (F12) shows:

```
Loading the stylesheet 'https://gerardumbert.github.io/immich-css/custom.css' violates the following Content Security Policy directive: "style-src 'self' ...
```

Pick one of these:

- **Allow this one host** (below). You keep the automatic updates.
- **Paste the whole of [`custom.css`](custom.css)** into the Custom CSS box instead of the `@import`. Nothing to change on the server, but you have to paste it again to get updates.
- **Set `IMMICH_HELMET_FILE=false`.** Quickest, but it turns off all of Immich's security headers, so it is not recommended.

### Allow this one host

Make a copy of Immich's policy file with `https://gerardumbert.github.io` added to `style-src`, then point `IMMICH_HELMET_FILE` at the copy.

1. Create the copy. Replace `immich` with your server container's name, and `/path/to/folder` with a folder on the host that the container can read.

   ```bash
   docker exec immich cat /app/immich/server/helmet.json \
     | sed 's#"style-src": \[#&"https://gerardumbert.github.io", #' > /path/to/folder/helmet.json
   grep '"style-src"' /path/to/folder/helmet.json   # must show the host
   ```

   `/app/immich/server/helmet.json` is the path in the imagegenius image. In other images, find the file first.

2. Set the variable `IMMICH_HELMET_FILE` to the file's path **inside the container**, then recreate the container. Create the file before setting the variable: Immich does not start if the file is missing.
   - **Unraid (imagegenius template):** save the file in the folder mapped to `/config`, then add a variable with key `IMMICH_HELMET_FILE` and value `/config/helmet.json`, and click Apply.
   - **Docker Compose:** mount the file, for example `./helmet.json:/config/helmet.json:ro`, and add `IMMICH_HELMET_FILE=/config/helmet.json` to the server's environment.

3. Reload Immich with Ctrl+F5.

This allows stylesheets from that host and nothing else: no scripts. Whoever controls the host controls how your Immich looks, so if you prefer not to depend on it, paste the CSS instead.

### Keeping the copy up to date (Unraid)

Your copy does not change when Immich changes its own policy. To regenerate it automatically, add this to the User Scripts plugin, scheduled daily. It restarts Immich only when the file changes.

```bash
#!/bin/bash
CONTAINER=immich                 # your Immich container
DEST=/path/to/config/helmet.json # in the folder mapped to /config

TMP=$(mktemp)
docker exec "$CONTAINER" cat /app/immich/server/helmet.json \
  | sed 's#"style-src": \[#&"https://gerardumbert.github.io", #' > "$TMP"

# leave the current file alone if anything went wrong
if ! grep -q 'gerardumbert.github.io' "$TMP"; then
  echo "Could not generate helmet.json"
  rm -f "$TMP"
  exit 1
fi

if cmp -s "$TMP" "$DEST"; then
  echo "No changes"
else
  cat "$TMP" > "$DEST"
  chmod 644 "$DEST"
  echo "helmet.json updated, restarting Immich"
  docker restart "$CONTAINER"
fi
rm -f "$TMP"
```

## What it changes

- **Colors.** No pure white or pure black backgrounds anywhere: a soft off-white in light mode and a dark gray in dark mode, including the photo viewer and the page background behind fixed bars.
- **Accent color (optional).** Off by default. A ready-made block in `custom.css` recolors Immich's purple (and the dark-mode pale blue) from a single value, for example a pastel orange. See "accent color" in the file for how to turn it on.
- **Photo grids.** Day groups and photos have rounded corners, and each photo zooms slightly on hover. This applies to the timeline, search results, albums and other galleries.
- **Scrolling.** On the timeline, album, person, partner and shared pages, photos scroll up behind the top bar instead of being cut off below it.
- **Loading placeholder.** While months of the timeline load, the pulsing blocks look like a real justified gallery (rows of the real row height, cells of mixed widths and rounded corners) instead of identical squares. The color comes from the accent scale, so it follows the theme.
- **People.** Cards are circles that grow on hover with a ring. The name is plain text with a box only on hover or focus, the menu button is a glass pill in the corner, and the people grid uses fixed-size cards.
- **Albums.** The menu button on each album card matches the one on people cards, and the date range under the album name is hidden (the item count stays). Albums with no items are hidden from the album list (CSS cannot read the count, so it goes by the missing cover image). A newly created empty album does not show there until it has a photo, but you can still open it from the Albums accordion in the left sidebar, if that option is enabled.
- **Places and explore.** Tiles zoom and un-dim on hover, with the name overlaid on the cover. Explore's person avatars zoom too.
- **Glass surfaces.** The selection bar is translucent and blurred. The account menu is one solid panel with a pill-shaped sign-out button instead of a gray box with white cards.
- **Sidebar.** The user and admin menus look the same: side padding, fully rounded items, and a scrollbar hidden until you hover the menu.
- **Scrollbars.** The page scrollbar is a slim rounded thumb with no track, turning accent-colored on hover. Other scroll areas get a muted thumb.
- **Search filters.** Button borders are softer instead of matching the text color.
- **Map.** Rounded canvas, glass controls, cluster markers with a solid border, and no scale or attribution.

## How it is written

- All tunable values (radii, zoom amount, glass look, sidebar gap, people card size) are variables at the top of `custom.css`.
- Rules hook onto ids, `data-*` attributes and library class names where possible, with a comment naming the upstream file each one depends on.
- A few rules depend on Tailwind classes and break more easily after Immich updates. They are listed under "FRAGILE HOOKS" at the bottom of `custom.css`. Check there first if something stops working.

## After an Immich update

Written and checked against Immich **v3.3.1** and `@immich/ui` **0.90.0**. The rules hook onto the web UI's source, and the HTML the browser ends up with can differ from the templates (scripts in the source add elements at runtime, such as the focus-trap helper `<div>`s in popups), so a rule that looks right in the source can still miss. Inspect the real element when in doubt.

`HOOKS.md` maps every group of rules to its purpose, its selectors and the upstream files they come from. It is generated from `hooks.json`.

### Keeping track of upstream changes

The upstream sources live in two git-ignored folders next to the CSS: `immich/` (the Immich repo) and `ui/<version>/` (the published `@immich/ui` package). Recreate them on any machine with:

```
node tools/hooks.mjs setup
```

After a new release comes out:

```
git -C immich fetch --depth 1 origin tag <newTag>
node tools/hooks.mjs check <oldTag> <newTag>        # Immich files the rules depend on
node tools/hooks.mjs ui-version <newTag>            # which @immich/ui version it pins
node tools/hooks.mjs check-ui <oldVer> <newVer>     # @immich/ui files the rules depend on
```

Changed files don't always mean a broken rule, so there is also a sharper check. Each rule group in `hooks.json` lists **anchors**: assumptions about the upstream source it relies on (for example, "the recently-added item is a button whose only child is an image"). This reports only the ones that stopped being true:

```
node tools/hooks.mjs anchors <ref>      # exit code 2 if any assumption is broken
```

It runs automatically on every push that touches the rules, and the weekly check includes it for the new release. When you add or change a rule, add its anchors to `hooks.json`.

Each of the other commands lists only the rule groups whose files changed, with their selectors, so you know what to re-inspect. Maplibre (map marker markup) isn't covered; compare its version by hand. When everything is checked, update `checkedAgainst` / `uiVersion` in `hooks.json` and run `node tools/hooks.mjs docs`.

### Automatic weekly check

A GitHub Action (`.github/workflows/upstream-check.yml`) runs every Monday. If Immich has published a stable release newer than `checkedAgainst` in `hooks.json`, it runs the checks above.

- **Every assumption holds and no hooked file is missing:** it moves `checkedAgainst` and `uiVersion` in `hooks.json` to the new release, regenerates `HOOKS.md`, and commits both to `main`. It never moves the versions backwards.
- **Something is broken or missing:** it opens an issue titled "Immich <tag> released: review CSS hooks", listing the rule groups to re-check, and leaves the versions alone. It opens at most one issue per release. After fixing the rules, update `checkedAgainst` and `uiVersion` by hand and run `node tools/hooks.mjs docs`.
- **Nothing new:** it does nothing.

You can also run it by hand from the Actions tab (with optional tags to compare, and a dry-run switch that skips both the issue and the commit). It only compares source files, so it can't see runtime-generated markup, and moving the versions is not a promise that nothing looks off; the checklist below still applies.

### When something looks off

1. Open the page, right-click the element, **Inspect**, and compare its markup with the rule's selector in `custom.css`.
2. Check the "FRAGILE HOOKS" list at the bottom of `custom.css` first. Those depend on Tailwind or library class names.
3. Walk through the pages that carry the most rules:
   - timeline (photo grid, hover zoom, scrolling behind the top bar)
   - an album page (menu button, scrolling behind the bar)
   - `/people` (cards, names, grid) and `/explore`
   - the search page and its filter panel (button borders, bar)
   - the account menu and sidebar (user and admin)
   - the map (markers and controls), in light and dark mode

`immich/` and `ui/` are reference copies of upstream code and are not tracked.
