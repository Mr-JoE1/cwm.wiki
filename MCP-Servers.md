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

### Environment variables

*v0.7.1.* `--env KEY=VALUE` (repeatable, before the `--`) gives a command
server its environment:

```sh
cwm mcp add search --env SEARCH_API_KEY=example-key -- npx -y example-search-mcp
```

### Remote servers

*v0.7.1.* A server that runs elsewhere is added by URL instead of a command:

```sh
cwm mcp add docs --url https://mcp.example.com/mcp --header 'Authorization: Bearer example-token'
cwm mcp add events --url https://mcp.example.com/sse --type sse
```

| Flag | Meaning |
|---|---|
| `--url <url>` | The server's `http://` or `https://` address |
| `--type http\|sse` | The transport; `http` when not given |
| `--header 'K: V'` | An HTTP header sent to the server; repeatable |

Give either `--url` or `-- <command>`, not both. `--env` is for command
servers only; `--type` and `--header` are for `--url` servers only.

## List and remove

```sh
cwm mcp list
```

```text
name    type   command / url                args
docs    http   https://mcp.example.com/mcp
events  sse    https://mcp.example.com/sse
fetch   stdio  npx                          -y @modelcontextprotocol/server-fetch
search  stdio  npx                          -y example-search-mcp
```

Command servers show as `stdio`; remote servers show their URL (*v0.7.1*).

```sh
cwm mcp remove fetch
```

## The file format

`mcp.json` uses the standard `mcpServers` shape that `claude --mcp-config`
reads:

```json
{
  "mcpServers": {
    "docs": {
      "headers": {
        "Authorization": "Bearer example-token"
      },
      "type": "http",
      "url": "https://mcp.example.com/mcp"
    },
    "fetch": {
      "args": [
        "-y",
        "@modelcontextprotocol/server-fetch"
      ],
      "command": "npx"
    },
    "search": {
      "args": [
        "-y",
        "example-search-mcp"
      ],
      "command": "npx",
      "env": {
        "SEARCH_API_KEY": "example-key"
      }
    }
  }
}
```

Writes are atomic, and other entries are kept when you add or remove one.

**Hand edits are safe** (*v0.7.1*). `cwm mcp add` and `remove` change only the
one server entry they are asked about. Every other top-level key in the file
and every field of every server, including ones cwm doesn't set itself (for
example `cwd`, `timeout`, an `oauth` block, or anything Claude Code adds
later), is kept as it is. The file is
written with sorted keys and a 2-space indent, so the first write after a hand
edit may reorder keys, but nothing is dropped. (Before v0.7.1, cwm kept only
`command` and `args` and rewrote the file without other fields.)

## Tips

- **The command must exist on every device.** `npx`, `uvx`, `docker` or a
  local script path has to resolve on each machine where you launch Claude
  Code. Prefer commands on `PATH` over absolute paths that differ per OS.
- **Secrets:** `mcp.json` syncs to all your devices, and `--env` values and
  `--header` values are stored in it as plain text. Don't put API keys there
  (or in `args`) unless you are fine with them on every paired device. Prefer a
  server that reads its key from your shell environment or its own config.
- Servers you add with `claude mcp add` inside a session are stored in that
  account's own config. They stay per account and per machine, and cwm leaves
  them alone.
- MCP management in the dashboard is planned for v0.8 ([Roadmap](Roadmap)).

---

**See also:** [Sessions & Resume](Sessions-and-Resume) · [Device Sync](Device-Sync) · [CLI Reference](CLI-Reference)
