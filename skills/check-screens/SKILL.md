---
name: check-screens
description: Show which of the user's Screenbird screens are offline, what each one is showing and how reliable they have been, and help set up a new screen. Use for questions like "which screens are offline?", "what is on the lobby screen right now?" or "how do I add a screen?".
---

# Check screens

For an overview, call `list_screens`. When the result has a `next_cursor`, pass it as `cursor` to get the next page, until there are no more pages. Report:

- screens that are offline or have no player paired;
- what each screen shows now: its own content, pushed content or screen mirroring, with the end time if there is one.

Keep the answer short and name the screens that need attention first.

For one screen:

- `get_screen` gives all settings: orientation, brightness, volume, on/off schedule, idle screen and sub-screens.
- `take_screenshot` shows what an online screen really displays. If it returns a pending id, call it again with `screenshot_id`.
- `get_uptime` gives online and offline periods with an uptime percentage, for one screen or all screens.
- `send_screen_command` (restart, reload content, clear cache) can fix a stuck player. Ask the user first: it interrupts what people see.

For a new screen or device:

- `check_device` tells whether a device, for example "Samsung TV" or "Fire TV Stick", works with Screenbird.
- `get_install_steps` gives the installation steps for a device type, ending with a pairing code.
- `pair_screen` adds the screen with that code (uses one screen licence; `get_account` shows how many are in use).
- `search_help` searches the Screenbird help center for anything else. Answer from the articles it returns.
