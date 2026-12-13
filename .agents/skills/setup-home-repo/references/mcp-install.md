# Installing MCP servers

Open in Step 6 before installing an approved MCP server. Install them one at a time.

## Mechanism

Use the harness's own mechanism: its CLI command where it has one, otherwise its config file.

## Credentials

Keep credentials out of tracked files. Prefer OAuth. For a token, use the credential source chosen in Step 4:

- Secrets manager: the config holds a reference to the secret, never its value, and the secret is resolved when the server starts. Use the manager's own way of doing that (for example launching the server through its run command, or a secret reference in an environment variable). The user stores the token in the manager themselves; never ask them to paste it into the session.
- Environment variable: reference it by name and tell the user where to set it.
- If the harness or the server cannot resolve a reference at start-up, fall back to an environment variable the user fills from their manager, and say so.
- If a server's config cannot avoid an inline secret, configure it at user level instead and say why.

## Steps only the user can do

Signing in through a browser, creating a token, approving an app in an admin console: walk them through one step at a time. Give the exact URL or command, say what to choose, wait for them to confirm, then carry on.

## Verify

The server connects and lists its tools. If the harness only loads new servers in a new session, say so and tell the user how to check.
