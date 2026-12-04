---
name: make-a-design
description: Create a full-screen Screenbird design, such as a menu, an announcement or an event poster, change its texts, images and colors, check it with a preview, and optionally show it on a screen. Use when the user wants a new or changed menu, announcement or poster for their screens.
---

# Make or change a design

## A new design

1. Collect everything that must be on the design: the title and every line of text, with prices, dates, times and names exactly as the user gives them. Ask for anything that is missing instead of making it up.
2. Ask whether the screen is landscape or portrait if that is not clear.
3. Call `create_design` once, with a `brief` that holds all texts in the user's words, the `orientation`, the `language` of the texts and a short `name`. Each design uses the account's AI budget (at most 20 per hour; `get_usage` shows what is left).
4. Check it with `preview_design` (a PNG of how it looks on a screen; at most 6 renders per minute) and show the user the result.

## Changing a design

Prefer fields over a new design:

1. `get_design_fields` lists the editable fields (text, image, QR, video, color) with their key, current value and limits such as maximum characters.
2. `update_design_fields` with `{"<key>": "<new value>"}`. Text is fitted like the designer does; an image or video is a file id of the team (add a new image first with `import_file` or `upload_file`); a QR code is a URL or text; a color is hex.
3. For a change in plain words that fields do not cover, use `edit_design_with_ai` (uses the AI budget). `get_design` and `update_design` work on the full design JSON for exact layout changes.
4. Check again with `preview_design`. Screens that show the design update right away.

Field changes and AI edits cannot be undone, so read the fields first if the user may want the old values back.

If the user wants the design on a screen, use the show-on-screen skill. For values that change often, such as prices or opening hours, use the keep-a-screen-up-to-date skill.
