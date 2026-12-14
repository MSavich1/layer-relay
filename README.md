# Layer Relay

Connect an AI coding agent to your open Figma Design file. The agent can inspect layers, read Auto Layout settings and design tokens, and export SVG icons or PNG previews. You control editing access in the plugin.

**[Download the Figma plugin for macOS and Windows](https://github.com/MSavich1/layer-relay/releases/latest/download/layer-relay-figma.zip)** · [MCP server on npm](https://www.npmjs.com/package/@astarothqq/layer-relay) · [Releases](https://github.com/MSavich1/layer-relay/releases)

## 1. Install the plugin

You need Figma Desktop, [Node.js 22 or later](https://nodejs.org/) and an MCP client on the same computer.

1. Download **layer-relay-figma.zip** using the link above. The two **Source code** downloads on GitHub contain only the guide.
2. Extract the ZIP to a folder you can leave in place. Keep `manifest.json`, `code.js` and `ui.html` together.
3. Open a design file in **Figma Desktop**. Choose **Plugins → Development → Import plugin from manifest…** and select `manifest.json` from the extracted folder.

**Updating from 0.1.0?** Close Layer Relay in Figma. Replace the three files in the folder you originally imported, then reopen the plugin. Your MCP configuration stays the same.

## 2. Configure one MCP client

Choose **one** example below. The client starts the local MCP server over stdio and downloads it from npm on first use. You don't need to start a separate terminal process.

For a new config file, copy the entire example. If you already have a config, add only the `figma` entry under the indicated key. Keep your other settings and avoid duplicate keys.

### Kilo Code

Open or create `kilo.jsonc` in your project root. Add `figma` under `mcp`. To use it across projects, edit `~/.config/kilo/kilo.jsonc` instead. [Kilo Code setup guide](https://kilo.ai/docs/automate/mcp/using-in-kilo-code)

~~~json
{
  "mcp": {
    "figma": {
      "type": "local",
      "command": ["npx", "-y", "@astarothqq/layer-relay@latest"],
      "enabled": true
    }
  }
}
~~~

### OpenCode

Open or create `opencode.jsonc` in your project root. If you already use `opencode.json`, edit that file. Add `figma` under `mcp.servers`. [OpenCode setup guide](https://opencode.ai/docs/mcp-servers/)

~~~json
{
  "mcp": {
    "servers": {
      "figma": {
        "type": "local",
        "command": ["npx", "-y", "@astarothqq/layer-relay@latest"]
      }
    }
  }
}
~~~

If an older version of OpenCode rejects the `servers` key, use the [Kilo Code example](#kilo-code) in your OpenCode config. It puts `figma` directly under `mcp`.

### Other clients using mcpServers

In your client's MCP settings, add `figma` under `mcpServers`.

~~~json
{
  "mcpServers": {
    "figma": {
      "command": "npx",
      "args": ["-y", "@astarothqq/layer-relay@latest"]
    }
  }
}
~~~

**Windows** — If your client cannot run `npx` directly, use the following values for your config format.

- **Kilo Code or OpenCode** — Set `command` to `["cmd", "/c", "npx", "-y", "@astarothqq/layer-relay@latest"]`.
- **Clients with separate arguments** — Set `command` to `"cmd"` and `args` to `["/c", "npx", "-y", "@astarothqq/layer-relay@latest"]`.

## 3. Connect and test

1. Save your config and restart the MCP client. Keep it open.
2. In your Figma file, choose **Plugins → Development → Layer Relay**. Turn on the switch at the top left and wait for **Connected**.
3. Select a frame and ask your agent to try this prompt.

> Use the figma MCP server to call get_context. Tell me the name of the selected frame and describe its layout using get_tree.

**Read-Only** is the default on first use. **Read & Write** lets the agent create, edit and delete layers. The plugin remembers your choice when it reconnects or reopens. Switch back to Read-Only when you're done editing.

## Everyday use

- **Minimize** leaves the connection active. Click the status dot to restore the window. Green means connected, amber means waiting, and gray means off.
- **Waiting for server** means the plugin is retrying. Check that the `figma` server is enabled in your client. Only one MCP server can use port 3055 at a time. If your client starts servers on demand, ask the agent to call `get_context`.
- **Multiple files** — Open Layer Relay in up to four files and enable the connection in each. Ask the agent to list the documents with `get_context` and use the correct `documentId` for each request.

## Privacy and support

The server listens only on this computer at `127.0.0.1:3055`. The bridge does not authenticate local processes individually. Use a trusted computer and MCP client. Your client may send requested design data to its AI provider.

[Report an issue](https://github.com/MSavich1/layer-relay/issues) with your operating system, MCP client and error message. Remove confidential design details and credentials before posting.
