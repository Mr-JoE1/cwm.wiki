Register an MCP server once with cwm and it is available in every session, under
every account, on every paired device.

## How it works

cwm keeps MCP servers in the workspace file **`~/.cwm/workspace/mcp.json`**.
Because it lives in the workspace, it syncs to your other devices
([Device Sync](Device-Sync)). Every time cwm launches Claude Code, it adds
`--mcp-config <path to mcp.json>`, as long as the file isn't empty. cwm never
rewrites an account's own `.claude.json`.

## Add a server

```sh
cwm mcp add <name> -- <command> [args...]
```

Everything after `--` is the server's command line, stored as given:

```sh
cwm mcp add fetch -- npx -y @modelcontextprotocol/server-fetch
```

```text
✓ added mcp server fetch
```

Adding a name that already exists replaces its entry. Add `--dry-run` to see
what would change.

## List and remove

```sh
cwm mcp list
```

```text
name   command  args
fetch  npx      -y @modelcontextprotocol/server-fetch
```

```sh
cwm mcp remove fetch
```

## The file format

`mcp.json` uses the standard `mcpServers` shape that `claude --mcp-config`
reads:

```json
{
  "mcpServers": {
    "fetch": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-fetch"]
    }
  }
}
```

Writes are atomic, and other entries are kept when you add or remove one.

> [!WARNING]
> `cwm mcp` manages **`command` and `args` only**. If you edit `mcp.json` by
> hand and add other fields (for example `env`, or a remote server's `url`),
> the next `cwm mcp add` or `remove` rewrites the file without them. Either
> manage the file only by hand, or only with `cwm mcp`.

## Tips

- **The command must exist on every device.** `npx`, `uvx`, `docker` or a
  local script path has to resolve on each machine where you launch Claude
  Code. Prefer commands on `PATH` over absolute paths that differ per OS.
- **Secrets:** `mcp.json` syncs to all your devices. Don't put API keys
  directly in `args`. Let the server read them from the environment or its own
  config instead.
- Servers you add with `claude mcp add` inside a session are stored in that
  account's own config. They stay per account and per machine, and cwm leaves
  them alone.
- MCP management in the dashboard is planned for v0.8 ([Roadmap](Roadmap)).

---

**See also:** [Sessions & Resume](Sessions-and-Resume) · [Device Sync](Device-Sync) · [CLI Reference](CLI-Reference)
