# Install GoMind in Cline (for agents)

GoMind is a **remote** MCP server. There is no source to compile and no package to install.

## Do

1. Add an MCP server named `gomind`.
2. Transport: Streamable HTTP (sometimes labelled HTTP or remote). Not stdio, not SSE-only, not a shell command.
3. URL: `https://mcp.gominddb.com`
4. Do not set an API key, bearer token, or env var. Auth is browser OAuth on first tool use.
5. After the server is saved, call a cheap read tool such as `list_collections`. Cline should open a browser. The user signs in at GoMind, picks an organization, and approves `facts:read` (and `facts:write` / files scopes if they want writes, `collections:write` to manage collections).
6. Confirm the tool list appears (23 tools: remember, remember_many, get_job, recall, recall_connections, update, list_collections, get_collection_schema, create_collection, get_collection, update_collection, publish_collection_schema, get_collection_index, mutate_collection_index, forget, forget_many, forget_entity, file_create, file_create_many, file_get, file_list, file_update, file_delete).

Equivalent `mcp.json`:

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

## Do not

- Do not clone this repository in order to run a server from it. The hosted endpoint is the server.
- Do not run `npm install`, `pnpm`, `yarn`, `pip`, `uv`, `go run`, `cargo`, or Docker.
- Do not search for `index.ts`, `main.py`, or a Dockerfile and start a local process.
- Do not ask the user to paste an API key.
- Do not point at any GitHub repository other than this public pack, and never at a private application repo.
- Do not use `https://api.gominddb.com/sse` or `https://sse.gominddb.com` (legacy SSE).

## If OAuth fails

- Check that the URL is exactly `https://mcp.gominddb.com` with no path suffix.
- An unauthenticated request correctly returns 401 with `WWW-Authenticate` metadata. That is not a misconfiguration.
- The user must complete the browser consent screen. If the popup is blocked, ask them to allow it and retry the tool.

Docs: https://gominddb.ai/en/docs/mcp
