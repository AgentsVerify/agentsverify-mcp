# AgentsVerify MCP server

<img src="assets/logo.png" alt="AgentsVerify" width="72" align="right">

Verify email addresses and prospect lists from your AI assistant, including addresses on catch-all domains and behind secure email gateways. AgentsVerify checks each address without sending an email and returns a clear result with a reason code, so you can send to fewer bounces and keep more usable leads.

- **Remote MCP server:** `https://api.agentsverify.dev/mcp` (Streamable HTTP, OAuth sign-in)
- **Results:** `valid`, `invalid`, `catch_all` or `unknown`, with `reason_code` and the `is_disposable`, `is_accept_all` and `is_role` properties
- See how AgentsVerify and other email verifiers classified the same test list: [Email verification benchmark](https://agentsverify.dev/leaderboard)

Sign in to your AgentsVerify workspace when your client prompts you. New verifications use your workspace credits; reading saved results is free. [Pricing](https://agentsverify.dev/pricing)

## Install

### Claude

Add AgentsVerify from the [Claude directory](https://claude.ai/directory/agentsverify), or in Claude Code:

```bash
claude mcp add --transport http agentsverify https://api.agentsverify.dev/mcp
```

### Cursor

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=agentsverify&config=eyJ1cmwiOiJodHRwczovL2FwaS5hZ2VudHN2ZXJpZnkuZGV2L21jcCJ9), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "agentsverify": { "url": "https://api.agentsverify.dev/mcp" }
  }
}
```

### VS Code

```bash
code --add-mcp '{"name":"agentsverify","type":"http","url":"https://api.agentsverify.dev/mcp"}'
```

### Codex CLI

```bash
codex mcp add agentsverify --url https://api.agentsverify.dev/mcp
```

### Gemini CLI

```bash
gemini extensions install https://github.com/AgentsVerify/agentsverify-mcp
```

### Windsurf

Add this to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "agentsverify": { "serverUrl": "https://api.agentsverify.dev/mcp" }
  }
}
```

### Other MCP clients

Connect to `https://api.agentsverify.dev/mcp` over Streamable HTTP. Clients that support MCP authorization sign you in through your browser.

## Tools

| Tool | What it does |
| --- | --- |
| `verify_emails` | Verifies one address or a list of up to 100,000 and returns a saved verification id |
| `inspect_verifications` | Reads progress, result pages, credits and history without using credits |
| `show_verification` | Opens the inline results card for a saved verification, in clients that support MCP Apps |
| `cancel_verification` | Stops the remaining work of a bulk verification |

## Agent skill

[`skills/email-verification/SKILL.md`](skills/email-verification/SKILL.md) tells an agent how to verify lists, read results and prepare a send list. It works with the MCP tools or, without them, with the [REST API](https://docs.agentsverify.dev/api-reference).

```bash
npx skills add AgentsVerify/agentsverify-mcp
```

## Try it

- Verify this prospect list before my next outbound campaign.
- Recheck these catch-all leads and show me which addresses are valid.
- Prepare a send list from my last verification and tell me what you held back.

## Links

[Documentation](https://docs.agentsverify.dev/integrations/mcp) · [API reference](https://docs.agentsverify.dev/api-reference) · [Privacy](https://agentsverify.dev/privacy) · [Terms](https://agentsverify.dev/terms) · [Support](mailto:support@agentsverify.dev)

This repository holds client configuration and agent instructions. The verification service runs at agentsverify.dev.
