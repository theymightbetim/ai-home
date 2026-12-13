# Chrome DevTools MCP Setup

Open when installing the server, choosing connect flags, or deciding whether the agent may attach to a logged-in browser. Flag names, Chrome version requirements and profile paths below are time-sensitive (checked against the chrome-devtools-mcp docs at the time of writing); confirm against the current README before relying on them.

## Installation

Register the server in the harness's MCP configuration (e.g. the project's `.mcp.json`):

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--isolated"]
    }
  }
}
```

`-y` skips the npx install confirmation. The server's tool list (screenshots, DOM, console, network, performance trace, styles, accessibility tree, JavaScript execution) comes from the server itself.

## Profile options

| Mode | What the agent sees | Use when |
|---|---|---|
| Default (no connect flag) | A dedicated profile under `~/.cache/chrome-devtools-mcp/`, separate from the personal browser | Most testing |
| `--isolated` | A temporary profile wiped when the browser closes | Default choice; nothing persists between runs |
| `--autoConnect` | The user's **running** Chrome, default profile — all open windows (Chrome 144+, remote debugging enabled via `chrome://inspect/#remote-debugging`) | Only when the test genuinely needs logged-in state and a separate testing profile won't do |
| `--browser-url` | A Chrome started with a remote debugging port | Chrome requires a non-default user data directory to enable the port; don't defeat that by pointing it at a copy of the real profile |

## Why profile isolation matters

With `--autoConnect` the agent has access to every open window of the user's default profile: logged-in email, banking, GitHub sessions, saved cookies. One page with injected instructions plus an agent holding an authenticated browser is the worst-case combination — the untrusted-content rules become the only line of defence instead of one of two. The profile rules themselves are in the skill's Security boundaries.
