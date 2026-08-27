# nthbouncer for Grok

Connect **Grok Build** and **Grok.com** to [nthbouncer](https://nthbouncer.com)
so Grok can call rate-limited origins through a concurrency-governed pool.
Short-lived session keys. No origin credentials in chat. No API token to paste.

## Grok.com (bot / connectors) — primary path

1. Open [grok.com/connectors](https://grok.com/connectors).
2. Click **New Connector** → **Custom**.
3. Name: `nthbouncer`.
4. Server URL:

   ```
   https://nthbouncer.com/mcp
   ```

5. Complete the nthbouncer OAuth screen (org, pools, create/adopt flags).
   There is no token to paste.

Grok discovers the MCP tools and can use them in chat like any other connector.

For Grok Business / Enterprise, a team admin must provision the connector in the
[cloud console](https://docs.x.ai/grok/connector-management) before members see
it.

## Grok Build (CLI / plugins)

Add this marketplace, then install:

```bash
grok plugin marketplace add nthbouncer/grok-plugin
grok plugin install nthbouncer --trust
```

Or point a local checkout with `--plugin-dir`.

Grok Build also reads Claude-compatible plugin layouts, so
`nthbouncer/claude-plugin` works as a fallback.

## What you get

| Component | Purpose |
|-----------|---------|
| MCP `nthbouncer` | Pool discovery, create, adopt, session keys, usage |
| Skill `use-nthbouncer-pools` | On a 429, recommend a pool and swap the client |
| Skill `find-nthbouncer-candidates` | Repo review for origins that should sit behind a pool |

Review or disconnect under **Settings → Connected agents** on nthbouncer.

## What it does not need

No Control API token. That path is for CI — see
[Control API docs](https://nthbouncer.com/docs/api/control). You do not need it
for this plugin.

## Try

- "List my nthbouncer pools and start a read-only session for the origin returning 429."
- "Review this repo for HTTPS origins that should sit behind an nthbouncer pool."
