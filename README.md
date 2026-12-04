# GoMind

Persistent memory and knowledge graph for AI agents, via GoMind's hosted MCP server.

This repository is a public install pack. It does not contain the GoMind server source. There is no local process to clone, build or run, and no API key to paste. Connect any MCP client to the hosted endpoint and sign in with OAuth.

## Connect

MCP URL (Streamable HTTP): `https://mcp.gominddb.com`

On the first tool call, the client opens a browser for OAuth. Sign in, pick the organization, and approve access. Read access stays on; turn on writes if the assistant should save facts or files.

### Claude.ai

Settings → Connectors → add a connector → URL `https://mcp.gominddb.com`. Complete the OAuth prompt.

### ChatGPT

Settings → Connectors → add `https://mcp.gominddb.com`. Complete the OAuth prompt.

### Claude Code

```bash
claude mcp add --transport http gomind https://mcp.gominddb.com
```

### Cursor / VS Code

Add this to `mcp.json`:

```json
{
  "mcpServers": {
    "gomind": {
      "type": "http",
      "url": "https://mcp.gominddb.com"
    }
  }
}
```

### Cline

1. Add a new MCP server of type HTTP / remote, not a command/stdio server.
2. URL: `https://mcp.gominddb.com`
3. Name: `gomind`
4. Save, then invoke any GoMind tool and complete the OAuth prompt.

Agents setting this up from the repo should follow `llms-install.md`. Do not run `npm install`, `pip install`, Docker, or a local binary. Do not look for a source server in this repo.

## What it does

| Tool | Purpose |
|---|---|
| `remember` / `remember_many` | Store facts (namespaced `type:id` entities). `remember_many` is async; poll with `get_job` |
| `get_job` | Check background `remember_many` job progress |
| `recall` | Search memory by meaning |
| `recall_connections` | Walk the graph around an entity |
| `update` | Rewrite an existing fact by subject, predicate, and ref |
| `list_collections` | List collection codes in the signed-in org |
| `get_collection_schema` | Read collection mode and schema |
| `create_collection` / `get_collection` / `update_collection` | Create a collection, read it, or edit its settings (code and mode are immutable) |
| `publish_collection_schema` | Publish a structured schema revision (`if_schema_version`; existing facts must validate) |
| `get_collection_index` / `mutate_collection_index` | Read or edit the collection index (`readme`, `storage_rules`); mutations need `confirm_index_change: true` |
| `forget` / `forget_many` / `forget_entity` | Delete a fact, a batch, or an entity |
| `file_create` / `file_create_many` | Create file records and get upload URLs |
| `file_get` / `file_list` | Read or list files |
| `file_update` / `file_delete` | Rename, replace, or delete a file |

Facts are scoped to the organization. The assistant can use any collection the signed-in user can access. Omit `collection` for the default bucket.

## Network

- MCP: `https://mcp.gominddb.com` (Streamable HTTP)
- OAuth / API: `https://api.gominddb.com`
- Dashboard: `https://app.gominddb.com`

## Credentials

User OAuth (`facts:read`, `facts:write`, `files:read`, `files:write`, `collections:write`). `collections:write` covers creating, editing, publishing schemas, and mutating the index (index mutations also need `facts:write`); these require manage access on the collection. No secrets in this pack. API keys exist for SDKs and are not the default path.

## Docs

- Website: https://gominddb.ai
- Docs: https://gominddb.com/docs (same site as https://gominddb.ai/en/docs/mcp)
- Privacy: https://gominddb.ai/en/privacy
- Terms: https://gominddb.ai/en/terms
- Official MCP Registry: `com.gominddb/gomind`
- Glama: https://glama.ai/mcp/connectors/com.gominddb/gomind

[![GoMind MCP connector](https://glama.ai/mcp/connectors/com.gominddb/gomind/badges/score.svg)](https://glama.ai/mcp/connectors/com.gominddb/gomind)

## License

MIT. This pack is documentation and client config only. The hosted service is a product of GoMind (Limenio).
