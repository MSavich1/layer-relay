# Layer Relay

Connect your AI coding agent to Figma Desktop through a local MCP server. Inspect layers, text, Auto Layout and design tokens, export SVG or PNG, and optionally edit the design.

**[Download the Figma plugin for macOS and Windows](https://github.com/MSavich1/layer-relay/releases/latest/download/layer-relay-figma.zip)** · [MCP server on npm](https://www.npmjs.com/package/@astarothqq/layer-relay) · [Releases](https://github.com/MSavich1/layer-relay/releases)

## 1. Install the plugin

1. Install [Node.js](https://nodejs.org/) 22 or newer and Figma Desktop on the same computer as your MCP client.
2. Download **layer-relay-figma.zip** above. Extract it into a permanent folder. Keep `manifest.json`, `code.js` and `ui.html` together.
3. Open a Figma Design file in the desktop app. Choose **Plugins → Development → Import plugin from manifest…** and select the extracted **manifest.json**.

GitHub's automatic source archives contain only this guide. Use the plugin ZIP linked above.

## 2. Configure one MCP client

Use a local **stdio** server. Your client runs `npx -y @astarothqq/layer-relay@latest`. Merge the entry into your existing settings and keep your other servers. The first launch needs internet access to download the package.

### Kilo Code

In `kilo.jsonc`, add the following entry.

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

For clients with an `mcp.servers` section, add the entry below to `opencode.json` or `opencode.jsonc`. For versions that store local servers directly under `mcp`, use the Kilo Code example above.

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

### Other clients using mcpServers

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

**Windows** — If the client cannot launch npx directly, use `["cmd", "/c", "npx", "-y", "@astarothqq/layer-relay@latest"]`. For separate fields, use `cmd` as the command and `["/c", "npx", "-y", "@astarothqq/layer-relay@latest"]` as arguments.

## 3. Connect and test

1. Restart the MCP server in your client. In Figma, open **Plugins → Development → Layer Relay**.
2. Turn on the switch and wait for **Подключено** (Connected). Leave the plugin open. **Minimize** keeps it connected. Click the indicator to restore the window.
3. Select a frame and ask your agent to run `get_context` and describe the selection.

**Read-Only** is the initial mode. **Read & Write** also permits edits and deletions. The plugin remembers your choice across sessions. Switch back to Read-Only when done editing.

## Connection and privacy

- Run one MCP server on port 3055. The plugin automatically reconnects after a restart. For up to four files, open the plugin in each and use the document IDs from `get_context`.
- The bridge listens on local IPv4 loopback. It trusts local peers on this computer. Use a trusted client and machine. Your client may send requested design data to its model provider.
- To report a problem, [open an issue](https://github.com/MSavich1/layer-relay/issues) with your OS, client and error message. Remove confidential design details and credentials first.
