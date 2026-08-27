---
name: find-nthbouncer-candidates
description: >-
  When reviewing a repo, onboarding a project, or deciding which HTTP
  origins and databases should sit behind nthbouncer. Not for a live 429
  (use use-nthbouncer-pools). Not for swapping a client mid-task.
---

# Finding connections that should sit behind nthbouncer

Walk the repo. Do not swap a client. Do not POST a secret. Report what you
found and wait for the human to agree before any adopt.

## Look here

1. **`.env`, `.env.example`, `.env.local`, and siblings.** HTTP base URLs,
   `*_API_KEY` / `*_TOKEN` / `*_SECRET`, and any `DATABASE_URL` /
   `POSTGRES_*` / `DB_*` pair.
2. **HTTP clients.** `fetch`, axios, Stripe/Printful/OpenAI SDKs, anything
   with a hardcoded `https://` host.
3. **`DATABASE_URL` and ORM configs.** Split host, port, and database
   locally. Never send the URL string to MCP.

## Verdicts

For each host, pick one:

- **Adopt HTTP** — public HTTPS origin the project already calls, and a
  pool would help (shared key, rate limits, or many callers).
- **Adopt DB** — public Postgres hostname. Not an IP. Not a URL.
- **Keep local** — `localhost`, `127.0.0.1`, `*.local`, `*.internal`,
  docker service names, private RFC1918 hosts. The edge cannot open a
  socket there.
- **Skip** — first-party app URL, docs host, or a key that is not an
  origin credential.

Do not move a secret until the human agrees.

## After they agree

1. Add the MCP server if this session cannot call nthbouncer tools. URL:
   `https://nthbouncer.com/mcp`.
2. **`list_pools`.** Reuse a pool that already fronts the host.
3. **HTTP, no pool yet:** `create_pool` with the https origin (needs
   **This agent may create pools**). Then `adopt_connection` with
   `pool_id` and `auth_method`.
4. **Database, no pool yet:** `adopt_connection` with `db_host` +
   `db_name` (needs create *and* adopt). Localhost is a Keep local, not
   a failed adopt.
5. **Existing pool, move the key:** `adopt_connection` with `pool_id`
   only needs **This agent may move origin keys onto pools**.
6. If process env has the origin key, POST `required_fields` to
   `intake_url` with `Authorization: Bearer <intake_token>`. Never as an
   MCP argument. Never in chat. If env is empty, give the human
   `dashboard_url`.

Creating a pool uses a plan seat. Prefer reuse.
