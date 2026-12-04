---
name: plan-content
description: Build Screenbird playlists and schedules, add files to them, and put them on screens, for example "rotate these five images in the lobby" or "show the lunch menu every weekday from 11:00 to 14:00". Use when the user wants content to rotate or change at set times.
---

# Plan content with playlists and schedules

Changes here affect real screens. Confirm the plan with the user before you change anything a screen already shows.

## Get the files in

- `search_content` finds what is already in Screenbird.
- `import_file` downloads an image, video or PDF from a public https URL; call it again with `import_id` until it is done.
- `upload_file` for a local file: `start` (filename and size) returns an upload URL; PUT the bytes to it, then `complete`. A PDF becomes one image per page; check with `status` until it is completed.

## A playlist (content that rotates)

1. `list_playlists` and `get_playlist` show what exists. `create_playlist` makes a new one.
2. `edit_playlist_items` with `action: "add"` and `items` (each a `content_id` with an optional `duration` in seconds and `live_from` / `live_until` in local time). Other actions: `update`, `remove`, `reorder`, `set_duration`.

## A schedule (content at set times)

1. `create_schedule`, optionally with a `default_content_id` that shows when no event runs.
2. `edit_schedule_events` with `action: "add"` and an `event`: `content_id` or `playlist_id`, `start` and `end` in the account's local time (`YYYY-MM-DDTHH:MM`), and `repeat` (daily, weekly with `repeat_days` 0 = Sunday to 6 = Saturday, biweekly, monthly, yearly).
3. `get_schedule` with `from` and `to` shows what will play in a period.

## Put it on a screen and check

1. `set_screen_content` with the playlist or schedule as `content_id` makes it the screen's normal content.
2. `take_screenshot` shows what the screen displays now.

## Undo and approval

- Every playlist change and `set_screen_content` can be undone: find the change with `list_activity` and call `undo_activity`. Deleted items go to the trash (`list_trash`, `restore_items`).
- To let a person approve first, bundle the steps with `create_proposal` (up to 20 REST requests; a later request can use the id of an earlier one as `$N.id`). Nothing changes until someone approves it in Screenbird under Settings > Activity. `list_proposals` shows the status.
