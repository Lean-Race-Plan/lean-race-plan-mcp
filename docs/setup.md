# Setup

The Lean Race Plan MCP server is hosted. You connect your AI client to a personal URL;
there is nothing to install.

## 1. Get your connector URL

1. Create a free account at [leanraceplan.com](https://www.leanraceplan.com/signup) and build
   your plan (or start with an empty one).
2. Open **[Settings → Claude & ChatGPT connector](https://www.leanraceplan.com/settings?setup=ai)**.
3. Click **Generate my connector URL** and copy it:

   ```
   https://www.leanraceplan.com/api/mcp/lrp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```

The part after `/api/mcp/` is your secret key. Treat the whole URL like a password: anyone
who has it can read and change your training plan. **Regenerate URL** in Settings issues a
new one and disables the old one straight away.

Optional, in the same Settings page:

- **Strava**: imports your completed rides, so your AI can analyse them and your training
  load is complete.
- **Zwift & Wahoo** (through Intervals.icu): pushes every planned workout to Zwift or your
  Wahoo as a structured workout. See [Send your plan to Zwift & Wahoo](https://www.leanraceplan.com/zwift-wahoo-sync).

## 2. Add it to your client

### Claude (claude.ai, desktop and mobile apps)

Custom connectors require Claude Pro, Max or Team.

1. Open [claude.ai](https://claude.ai) → **Settings → Connectors**.
2. Click **Add custom connector**.
3. Name it `Lean Race Plan` and paste your connector URL. Leave the advanced (OAuth) settings empty.
4. In a chat, make sure the connector is switched on in the tools menu.

A connector added on claude.ai is also available in the Claude desktop and mobile apps.

### ChatGPT

Custom connectors require ChatGPT Plus, Pro or Team.

1. Open [chatgpt.com](https://chatgpt.com) → **Settings → Apps & Connectors**.
2. Under **Advanced**, switch on **Developer mode**.
3. Click **Create**, name it `Lean Race Plan`, paste your connector URL and choose
   **No authentication**.
4. In a chat, enable the connector from the tools menu.

### Claude Code

```bash
claude mcp add --transport http leanraceplan https://www.leanraceplan.com/api/mcp/<your-token>
```

### Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "leanraceplan": {
      "url": "https://www.leanraceplan.com/api/mcp/<your-token>"
    }
  }
}
```

### VS Code (GitHub Copilot agent mode)

Run **MCP: Open User Configuration** and add:

```json
{
  "servers": {
    "leanraceplan": {
      "type": "http",
      "url": "https://www.leanraceplan.com/api/mcp/<your-token>"
    }
  }
}
```

Use the user configuration rather than a workspace `.vscode/mcp.json`, so your secret URL
never ends up in a repository.

### Clients that only support local (stdio) servers

Bridge the remote server with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "leanraceplan": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.leanraceplan.com/api/mcp/<your-token>"]
    }
  }
}
```

## 3. Test the connection

Ask your AI:

> What's on my training plan this week?

The first time, your client may ask permission to use the connector. Allow it. The Settings
page shows a confirmation as soon as your AI has called the server.

## Technical details

| | |
|---|---|
| Transport | Streamable HTTP, stateless: each `POST` is handled on its own, JSON responses, no SSE stream (`GET` returns 405) |
| Protocol versions | `2025-06-18`, `2025-03-26`, `2024-11-05` |
| Authentication | Personal secret in the URL path (no OAuth, no headers needed) |
| Capabilities | Tools only, with `readOnlyHint` / `destructiveHint` annotations |
| Dates | `YYYY-MM-DD` |

## Troubleshooting

- **401 "Invalid or revoked MCP token"**: the URL was regenerated or revoked in Settings.
  Copy the current one and update the connector.
- **The AI doesn't use the tools**: make sure the connector is switched on for that chat, and
  mention your training plan explicitly in the first message.
- **A workout doesn't appear on Zwift or Wahoo**: check that Intervals.icu is connected in
  Settings and that workout upload is switched on for your device in Intervals.icu.

Still stuck? [Contact us](https://www.leanraceplan.com/contact).
