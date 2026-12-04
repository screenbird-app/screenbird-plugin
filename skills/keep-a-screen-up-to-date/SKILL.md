---
name: keep-a-screen-up-to-date
description: Keep changing information on Screenbird screens current, such as prices, menus, opening hours, queue numbers or scores, with a data feed or design fields instead of new designs. Use when the user wants a screen to show values that change, or asks to update a price, text or image on a screen.
---

# Keep a screen up to date

Pick the lightest way that fits.

## A data feed (values that change often)

A data feed is a JSON document (an object or array, at most 256 KB). Texts, images and visibility in a design can be bound to a path in the feed, such as `$.items[0].price`. When the feed changes, screens that show the design update within seconds and keep the last value while offline.

1. `list_feeds` and `get_feed` show the existing feeds and their data.
2. No feed yet: `create_feed` with a `name` and the `data`. Binding a design to the feed is done once by a person in the Screenbird designer (Data panel); tell the user which paths to bind.
3. Change values with `update_feed`. Use `mode: "merge"` to send only what changed (JSON Merge Patch: `null` removes a key) and `if_version` when more than one system writes to the same feed. At most 60 writes per minute per feed.
4. Only the latest change of a feed can be undone, with `undo_activity`.

## Design fields (a change now and then)

1. `get_design_fields` lists the named fields of a design with their key, type, current value and limits.
2. `update_design_fields` with `{"<key>": "<new value>"}`: text, an image or video as a file id of the team, a QR code as a URL or text, a color as hex. Bring a new image in first with `import_file` (public https URL) or `upload_file`.
3. Check with `preview_design` or `take_screenshot` on a screen that shows it. Field changes cannot be undone, so note the old values first.

## Information from another system

If the values come from a system that keeps running (a POS, a booking system, a sports score), write a small script or automation that calls the Screenbird REST API to update the feed. Docs: https://api.screenbird.app/v1/llms.txt.
