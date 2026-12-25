# slack-mcp setup

## 1. Install

```bash
git clone https://github.com/adelaidasofia/slack-mcp.git ~/.claude/slack-mcp
cd ~/.claude/slack-mcp
pip3 install --break-system-packages -r requirements.txt
cp .env.example .env
```

## 2. Create a user key in Slack

Repeat for each workspace. Your Slack admin may need to approve the app. Don't copy a session from your browser: [Slack's developer policy](https://docs.slack.dev/developer-policy/) doesn't allow it.

1. Go to https://api.slack.com/apps → **Create New App** → From scratch.
2. Name your app, pick the workspace.
3. **OAuth & Permissions** → add user-token scopes:
   - `channels:history`, `channels:read`, `channels:write`
   - `groups:history`, `groups:read`, `groups:write`
   - `im:history`, `im:read`, `im:write`
   - `mpim:history`, `mpim:read`, `mpim:write`
   - `chat:write`, `reactions:write`
   - `search:read` (paid Slack plans only)
   - `users:read`, `users:read.email`
4. **Install to Workspace** → approve.
5. Copy the **User OAuth Token** (starts with `xoxp-`).
6. In `.env`:
   ```
   SLACK_WORKSPACE_ACME_TYPE=xoxp
   SLACK_WORKSPACE_ACME_TOKEN=xoxp-...
   ```

## 3. Configure aliases

In `.env`, list every workspace you've configured under `SLACK_WORKSPACES`:

```
SLACK_WORKSPACES=acme,studio
SLACK_PRIMARY_WORKSPACE=acme
```

Only one workspace? Delete the `STUDIO` lines and leave `SLACK_WORKSPACES=acme`.

The alias is what you pass to tools as the `workspace` param. Lowercase, no spaces. Examples: `acme`, `studio`, `personal`.

## 4. Verify

```bash
cd ~/.claude/slack-mcp
python3 -c "from slack_mcp import server; print('OK')"
```

If that prints `OK` and shows your workspaces in the startup log, the config parses cleanly.

## 5. Register in Claude Code

Add to your project `.mcp.json` (or run `claude mcp add -s user slack ...`):

```json
{
  "mcpServers": {
    "slack": {
      "command": "python3",
      "args": ["-m", "slack_mcp.server"],
      "cwd": "/Users/YOU/.claude/slack-mcp"
    }
  }
}
```

Validate the JSON parses (Lesson #14):

```bash
python3 -c "import json; json.load(open('.mcp.json'))" && echo OK
```

Restart Claude Code. Run `claude mcp list` and confirm `slack` shows as connected.

## 6. Smoke test

In a Claude Code session:

```
list workspaces                  # should return your aliases + primary
healthcheck                       # auth.test per workspace, returns user/team
list channels in acme             # paginated channel list
read channel #general in acme     # newest 50 messages, vault-exported
```

## Troubleshooting

- **`invalid_auth` on healthcheck.** Slack no longer accepts the key (it was revoked, or the app was removed). Install the app again and copy the new key (step 2, points 4 to 6).
- **`missing_scope` on a tool.** A permission is missing. Add it to your app and install it again.
- **Channel not found.** Channel names are case-sensitive in Slack. Try `search_channels` to find the right name.
- **`search.messages` errors with auth_type bot.** xoxb tokens cannot search. Switch the workspace to a user key (xoxp).
- **Vault export not appearing.** Check `SLACK_MCP_VAULT_PATH` matches your vault root. Default is `~/Documents/Vault`; override in `.env` if your vault lives elsewhere.
