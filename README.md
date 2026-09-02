# nthbouncer for Grok

This repository is a frozen install pointer. It connects **Grok Build** and
**Grok.com** to [nthbouncer](https://nthbouncer.com) by pointing at
nthbouncer's own remote MCP.

```
https://nthbouncer.com/mcp
```

`tools/list` on that URL is the source of truth for what Grok can call.
This repo does not ship tool schemas or a playbook. Product logic lives
on the MCP, not here.

Short-lived session keys. No origin credentials in chat. No API token to paste.

## Grok.com — custom connector

There is no third-party connector catalog on Grok.com. Add nthbouncer as a
custom MCP connector:

1. Open [grok.com/connectors](https://grok.com/connectors).
2. Click **New Connector** → **Custom**.
3. Name: `nthbouncer`.
4. Server URL: `https://nthbouncer.com/mcp`
5. Complete the nthbouncer OAuth screen.

For Grok Business / Enterprise, a team admin must provision the custom MCP
URL in the [cloud console](https://docs.x.ai/grok/connector-management)
before members see it.

## Grok Build — plugin marketplace

Add this marketplace, then install:

```bash
grok plugin marketplace add nthbouncer/grok-plugin
grok plugin install nthbouncer --trust
```

Or point a local checkout with `--plugin-dir`.

Grok Build also reads Claude-compatible plugin layouts, so
`nthbouncer/claude-plugin` works as a fallback.

## What this plugin is

| Component | Purpose |
|-----------|---------|
| `.mcp.json` | HTTP pointer at `https://nthbouncer.com/mcp` (OAuth) |

The official Grok Build catalog is a separate PR to
`xai-org/plugin-marketplace` that pins a commit SHA of this repo.

Review or disconnect under **Settings → Connected agents** on nthbouncer.

## Network and credentials

- **Endpoint:** `https://nthbouncer.com/mcp`
- **Auth:** nthbouncer OAuth. No Control API token, and no origin secret
  to paste.
- The Control API is a CI path — see
  [Control API docs](https://nthbouncer.com/docs/api/control). You do not
  need it for this plugin.
