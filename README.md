![Screenbird](https://screenbird.app/logo.svg)

# Screenbird plugin

Manage your [Screenbird](https://screenbird.app) digital signage from Claude Code, Cursor and other AI apps: see what is live, put content on a screen, upload files, make and change designs, keep screens current with data feeds, and plan content with playlists and schedules.

## What's included

- **Connector**: the Screenbird MCP server at `https://mcp.screenbird.app/mcp`.
- **`show-on-screen`**: show content on a screen or sub-screen, now, until a set time or permanently, and check it with a screenshot.
- **`make-a-design`**: create a menu, announcement or poster, change its texts, images and colors, and check it with a preview.
- **`keep-a-screen-up-to-date`**: keep prices, menus, opening hours or scores current with a data feed or design fields.
- **`plan-content`**: upload or import files, build playlists and schedules, and put them on screens.
- **`check-screens`**: see which screens are offline, what each one shows and its uptime, and set up a new screen.

The connector has 73 tools. Reference: [api.screenbird.app/v1/llms.txt](https://api.screenbird.app/v1/llms.txt).

## Installation

### Claude Code

```
/plugin marketplace add screenbird-app/screenbird-plugin
/plugin install screenbird@screenbird
```

### Cursor

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=screenbird&config=eyJ1cmwiOiJodHRwczovL21jcC5zY3JlZW5iaXJkLmFwcC9tY3AifQ==)

### Claude.ai and ChatGPT

Add a connector with the address `https://mcp.screenbird.app/mcp`. See [Use Screenbird in Claude and ChatGPT](https://screenbird.app/en/help/getting-started/claude-chatgpt) for step-by-step instructions.

## Signing in

The first time a request needs your account, you are asked to sign in to Screenbird. You then choose a team and review what the app may do. You need a Screenbird account with an active subscription.

You can disconnect at any time in Screenbird under **Settings**, then **Connections**. You receive an email whenever an app is connected to your account.

## Permissions

Without signing in, the assistant can search the Screenbird help center, give installation steps for a device and check whether a device works with Screenbird.

After you connect, it can do what you allowed for the team you chose, such as:

- See your screens, whether they are online, what they show and their uptime, and take a screenshot.
- Upload and import files, and find your files, designs, apps, playlists and schedules.
- Create designs and change their texts, images and colors. A design is made by putting your text into a template and adding stock photos; no images, video or audio are generated. At most 20 designs per hour.
- Create and update data feeds that designs show live.
- Build playlists and schedules and set what a screen shows.
- Show content on a screen or sub-screen for a while and switch it back.

Every change is written to the Screenbird activity log, and most changes can be undone (the assistant can do that for you). You can also let a connection propose changes that a person approves in Screenbird first. Permanent deletes are not available to apps, and billing is managed in Screenbird only.

## Data

Everything goes through the Screenbird MCP server and the account you signed in with. Nothing is sent to other services by this plugin.

What is sent to Screenbird:

- Text you give for designs, data feeds, playlists and schedules.
- Files you upload: the assistant asks Screenbird for an upload URL and sends the file to that URL, which belongs to Screenbird.
- Files you import by URL: you give a public https address and Screenbird downloads the file from it.
- Screenshots of your own screens: Screenbird takes them from your paired screens and returns them to the assistant on request.

Designs use stock photos from a public library. Screenbird does not generate images, video or audio for them.

## AI processing

Two tools pass your request to an AI model that writes the result:

- `create_design`: the description you give is passed to an AI model that writes the design (template choice, texts and layout).
- `edit_design_with_ai`: the instruction you give, together with the existing design, is passed to the same model, which rewrites the design.

The model is Claude Haiku 5.5, made by Anthropic. Screenbird runs it through its own Anthropic account (via Cloudflare AI Gateway); your text is not sent to a model under your own account. Each design uses the Screenbird account's monthly AI budget.

All other tools, including `search_help`, do not use an AI model: they read, search or change your Screenbird account directly.

## Support

- Help center: [screenbird.app/en/help](https://screenbird.app/en/help)
- Privacy policy: [screenbird.app/en/privacy](https://screenbird.app/en/privacy)
- Terms of service: [screenbird.app/en/terms](https://screenbird.app/en/terms)

## License

[MIT](LICENSE)
