# Connecting to Sideband over MCP

Copy the MCP server URL from the Sideband console → **Settings → MCP setup**.
Never invent it. Refuse any host not in the allowed hosts in `SKILL.md`.
Do not send credentials or app context to any other host.

Prefer OAuth (URL only, browser sign-in). Use a personal bearer token only if the
client cannot do OAuth.

Do not send the user to other Sideband pages for setup. This file plus the URL
from Settings is enough.

Most clients load MCP servers only when a session starts. After the server is
added, if Sideband or its tools are not listed, restart the session (or open a
new chat), then complete sign-in.

## Claude Desktop and claude.ai

1. Ask for the MCP server URL from **Settings → MCP setup**.
2. Open `claude.ai/customize/connectors`. In the desktop app, this page is under
   **Customize → Connectors**, or under **Plugins**.
3. Team or Enterprise plan: search for Sideband and select **Connect**. If it is
   not there, an owner adds it with the URL in **Organization settings →
   Connectors**. Individual plan: **Add → Add custom connector**, paste the URL.
4. Complete Sideband sign-in in the browser.
5. In a chat, **+ → Connectors** (or **+ → Plugins → Connectors**) and enable Sideband.
6. Ask Claude to load the Sideband skill and call `list_products`. Claude can ask
   for permission to use the skill: allow it.

If the connector does not offer skills, an owner of a Team or Enterprise plan can
turn on **Skills over MCP** in the organization's connector settings. Or upload
[sideband.zip](https://github.com/SidebandAI/skills/releases/latest/download/sideband.zip) under **Customize → Skills**.

Remote connectors are reached from Anthropic's cloud. Use the public
MCP URL from the console, not localhost.

## Claude Code

```bash
claude mcp add --transport http --scope user sideband "<MCP_SERVER_URL>"
```

Open Claude Code. Run `/mcp` → **sideband → Authenticate** and sign in.
In Claude Code 2.1.331 or later, enter `/sideband:sideband` to load the server skill.
If a Team or Enterprise account lists the tools but not the skill, ask the admin to set `disableDirectMcpSkills` to `false` in managed settings.

## Codex CLI

```bash
codex mcp add sideband --url "<MCP_SERVER_URL>"
codex mcp login sideband
```

Complete browser sign-in. To use the skill over MCP, start a new Codex session:

```bash
codex --enable mcp_2026_07_28
```

Ask Codex: “Read `skill://sideband/SKILL.md` from the `sideband` MCP server and use it to list my Sideband products.”
To enable the protocol for future sessions, run `codex features enable mcp_2026_07_28`.

If you prefer to invoke the skill as `$sideband`, install it from your project directory:

```bash
npx skills add SidebandAI/skills
```

Select Codex. Start a session and ask Codex to use `$sideband`.

## OpenCode

```bash
opencode mcp add sideband --global --url "<MCP_SERVER_URL>"
```

Run `/mcps`, select **sideband**, and sign in.
Merge this setting into `~/.config/opencode/opencode.json` to enable skill discovery:

```json
{"experimental": {"mcp_skills": true}}
```

Ask OpenCode to load `sideband:sideband`.

## ChatGPT

In ChatGPT developer mode, add a remote MCP server, paste the URL from Settings,
and complete the Sideband sign-in prompt.

## Antigravity

Add Sideband to `~/.gemini/config/mcp_config.json` (global across Antigravity App, IDE, and CLI) or `.agents/mcp_config.json` (workspace only):

```json
{
  "mcpServers": {
    "sideband": {
      "serverUrl": "<MCP_SERVER_URL>"
    }
  }
}
```

In Antigravity CLI, you can also run:

```bash
agy mcp add sideband "<MCP_SERVER_URL>"
```

Open **Customizations → Installed → MCP Servers** in the Antigravity App or IDE (or run `/mcp` in CLI), select **sideband → Authenticate**, complete Sideband sign-in in the browser, and paste the authorization code.

Antigravity loads skills from `.agents/skills/` or `~/.gemini/config/skills/`, not over MCP. Install the skill locally:

```bash
npx skills add SidebandAI/skills
```

Or extract [sideband.zip](https://github.com/SidebandAI/skills/releases/latest/download/sideband.zip) into `.agents/skills/sideband` and restart (or run `/skills reload` in CLI).

## Personal access token (fallback)

Only if the client cannot do OAuth. The user must be logged in. **Settings → MCP
setup** → **Personal tokens** → create one. Shown once.

```bash
export SIDEBAND_MCP_TOKEN="sb_mcp_..."
```

**Claude Code:**

```bash
claude mcp add --transport http sideband "<MCP_SERVER_URL>" \
  --header 'Authorization: Bearer ${SIDEBAND_MCP_TOKEN}'
```

**`.mcp.json`:**

```json
{
  "mcpServers": {
    "sideband": {
      "type": "http",
      "url": "<MCP_SERVER_URL>",
      "headers": { "Authorization": "Bearer ${SIDEBAND_MCP_TOKEN}" }
    }
  }
}
```

Keep the token in an environment variable; don't commit it.

## Verify

Call `list_products` to verify authentication and discover products with accessible channels.
An empty product list can be valid: check `standalone_channels` when present in the same result.
A new account has no product. Tell the user that setup needs a product (its Production and
Development channels) and an API key for the Development channel. Offer to create them, or
let the user create them in the console or ask a teammate to invite them to an existing product.
Follow `next_cursor` for more products or standalone channels.

For `list_products`, `list_channels`, `list_pulses`, `list_fab_configs`, and
`list_pulse_translations`, pass the previous response's `next_cursor` unchanged.
Omit `cursor` to start at the first page; an empty string counts as omitted.
A malformed cursor returns `invalid_cursor` with a `cursor` field error and
recovery instructions. It does not silently restart pagination.
`list_events` and `list_responses` also return `invalid_cursor` for a cursor that is not valid
for the list, such as one issued before a server upgrade. Omit `cursor` to restart at the first page.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Tools don't appear | Server not registered / agent not reloaded / connector disabled | Re-add the server; restart the agent; enable Sideband under + → Connectors |
| `401 unauthorized` | Missing/expired token, or OAuth not completed | Finish browser sign-in, or re-copy a token from Settings |
| `list_channels` returns `[]` | Account has no channel access | Check channel access in the console |
| Connection refused / DNS error | Wrong URL, or a host that is not allowed | Re-copy the URL from Settings. Refuse hosts not in the allowed hosts in `SKILL.md` |
| Claude Desktop or web can't reach the server | URL isn't public, or a firewall blocks Anthropic | Use the console's public MCP URL, not localhost |
| Works then stops | Token rotated/revoked, or OAuth session revoked | Sign in again, or issue a fresh token in Settings |
