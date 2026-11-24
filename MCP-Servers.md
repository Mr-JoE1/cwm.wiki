Register an MCP server once with cwm and it is available in every session, under
every account, on every paired device.

## How it works

cwm keeps MCP servers in **`mcp.json` in the workspace root**: `~/.claude/mcp.json`
in capture mode, `~/.cwm/workspace/mcp.json` in isolated mode
([Capture vs. Isolated](Capture-vs-Isolated)). It syncs to your other devices
with `sync.mcp` ([Device Sync](Device-Sync)).

*v0.8: the MCP bridge.* Claude Code reads user-scope servers from
`.claude.json`, so cwm keeps the `mcpServers` of **every live `.claude.json`**
on the machine equal to `mcp.json`: the default account's (`~/.claude.json`
in capture mode) and the one in each parallel account's login-only dir. The
agent does it on every tick, and every cwm launch does it first.

- It is a **3-way merge** against the last synced state (kept in
  `~/.cwm/state/`, never synced), so changes flow both ways: a server
  removed from `mcp.json` leaves every `.claude.json`, and a server you add
  with `claude mcp add --scope user` is written back to `mcp.json` and so
  reaches your other devices and accounts.
- When both sides changed the same server differently, `mcp.json` wins and
  the conflict is logged.
- No other key of `.claude.json` is ever touched.
- Plain `claude`, the IDE extensions and the desktop app see the servers too,
  not only sessions started through cwm. cwm passes `--mcp-config` only as a
  fallback, when it could not update the account's `.claude.json`.

The Health check **mcp-bridge** says when a `.claude.json` lacks the
workspace servers; `cwm doctor --fix` syncs them now.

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
and `.claude.json` use:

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
- Servers you add with `claude mcp add --scope user` are picked up into
  `mcp.json` (*v0.8*). Servers added with `--scope project` (a `.mcp.json` in
  the repo) or `--scope local` stay with that project, and cwm leaves them
  alone.
- claude.ai connectors are configured in your Claude account, in Anthropic's
  cloud. They follow the account, not `mcp.json`, and cwm doesn't sync them.

---

**See also:** [Sessions & Resume](Sessions-and-Resume) · [Device Sync](Device-Sync) · [CLI Reference](CLI-Reference)
