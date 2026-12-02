# Setup

The Lean Race Plan MCP server is hosted. Every athlete uses the same URL and signs in with
their own Lean Race Plan account; there is nothing to install.

```
https://www.leanraceplan.com/api/mcp
```

## 1. Before you start

- A free account at [leanraceplan.com](https://www.leanraceplan.com/signup). You can also
  create one during the sign-in step below.
- Optional, under [Settings](https://www.leanraceplan.com/settings):
  - **Strava**: imports your completed rides, so your AI can analyse them and your training
    load is complete.
  - **Zwift & Wahoo** (through Intervals.icu): pushes every planned workout to Zwift or your
    Wahoo as a structured workout. See [Send your plan to Zwift & Wahoo](https://www.leanraceplan.com/zwift-wahoo-sync).

## 2. Add it to your client

When you add the URL, your client sends you to leanraceplan.com. Sign in, check what the app
will be able to do, and choose **Allow**.

### Claude (claude.ai, desktop and mobile apps)

Custom connectors require Claude Pro, Max or Team.

1. Open [claude.ai](https://claude.ai) → **Settings → Connectors**.
2. Click **Add custom connector**, name it `Lean Race Plan` and paste the URL. Leave the
   advanced OAuth fields empty.
3. Click **Connect**, sign in to Lean Race Plan and choose **Allow**.
4. In a chat, make sure the connector is switched on in the tools menu.

A connector added on claude.ai is also available in the Claude desktop and mobile apps.

### ChatGPT

Custom connectors require ChatGPT Plus, Pro or Team.

1. Open [chatgpt.com](https://chatgpt.com) → **Settings → Apps & Connectors**.
2. Under **Advanced**, switch on **Developer mode**.
3. Click **Create**, name it `Lean Race Plan`, paste the URL and choose **OAuth**.
4. Sign in to Lean Race Plan and choose **Allow**, then enable the connector in a chat.

### Claude Code

```bash
claude mcp add --transport http leanraceplan https://www.leanraceplan.com/api/mcp
```

Then run `/mcp` in a session, pick `leanraceplan` and choose **Authenticate**.

### Cursor

Add to `~/.cursor/mcp.json`; Cursor starts the sign-in the first time it connects:

```json
{
  "mcpServers": {
    "leanraceplan": {
      "url": "https://www.leanraceplan.com/api/mcp"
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
      "url": "https://www.leanraceplan.com/api/mcp"
    }
  }
}
```

### Clients that only support local (stdio) servers

Bridge the remote server with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote), which
also handles the sign-in:

```json
{
  "mcpServers": {
    "leanraceplan": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.leanraceplan.com/api/mcp"]
    }
  }
}
```

### Clients that cannot sign in

Open **[Settings → Claude & ChatGPT connector](https://www.leanraceplan.com/settings?setup=ai)**,
expand **Manual connector URL** and generate a personal URL
(`https://www.leanraceplan.com/api/mcp/lrp_…`). It contains a secret key and works without
signing in, so treat it like a password. Regenerating it disables the old one immediately.

## 3. Test the connection

Ask your AI:

> What's on my training plan this week?

The Settings page shows a confirmation as soon as your AI has called the server, and lists
every connected app with a **Disconnect** button.

## Technical details

| | |
|---|---|
| Transport | Streamable HTTP, stateless: each `POST` is handled on its own, JSON responses, no SSE stream (`GET` returns 405) |
| Protocol versions | `2025-06-18`, `2025-03-26`, `2024-11-05` |
| Authentication | OAuth 2.1: authorization code with PKCE (S256), dynamic client registration (RFC 7591), protected resource metadata (RFC 9728), resource indicators (RFC 8707), `iss` in the authorization response (RFC 9207), rotating refresh tokens. Scope `mcp`. |
| Discovery | `https://www.leanraceplan.com/.well-known/oauth-protected-resource/api/mcp` and `https://www.leanraceplan.com/.well-known/oauth-authorization-server` |
| Legacy | `https://www.leanraceplan.com/api/mcp/{token}` with a personal secret in the path |
| Capabilities | Tools only, with `title`, `readOnlyHint` and `destructiveHint` annotations |
| Dates | `YYYY-MM-DD` |

Always use the `www` host: `leanraceplan.com` redirects to it, and tokens are issued for
`https://www.leanraceplan.com/api/mcp` exactly.

## Troubleshooting

- **The connector asks you to sign in again**: the app was disconnected in Settings, or your
  password was reset (that disconnects all apps). Connect it again.
- **401 "Invalid or revoked MCP token"** on a personal URL: it was regenerated or revoked in
  Settings. Copy the current one and update the connector.
- **The AI doesn't use the tools**: make sure the connector is switched on for that chat, and
  mention your training plan explicitly in the first message.
- **A workout doesn't appear on Zwift or Wahoo**: check that Intervals.icu is connected in
  Settings and that workout upload is switched on for your device in Intervals.icu.

Still stuck? [Contact us](https://www.leanraceplan.com/contact).
