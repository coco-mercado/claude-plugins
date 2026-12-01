<img src="plugins/coco-mini-apps/.claude-plugin/icon.png" alt="" width="72" />

# Coco plugins for Claude

Official [Coco Wallet](https://cocowallet.app) plugins for Claude. Build, preview, and publish Coco Wallet mini apps from a conversation in claude.ai, Cowork, or Claude Code.

> [!NOTE]
> This repo is published automatically from Coco's internal platform repo, so pull requests here are overwritten. For help, go to [cocowallet.app/contacto](https://cocowallet.app/contacto).

## Plugins

| Plugin | What it includes |
|---|---|
| [`coco-mini-apps`](plugins/coco-mini-apps) | **Deprecated.** Only adds the Coco connector, which now serves the Coco skills itself. Use the connector directly. |

## Install

Use the Coco connector instead of the plugin. It brings the skills itself (through the MCP Skills extension and its `get_skill` tool).

**claude.ai and Cowork:** go to **Customize → Connectors → Add custom connector**, enter `https://mcp.cocowallet.app/mcp`, and approve access from your Coco Wallet.

**Claude Code:**

```bash
claude mcp add --transport http -s user coco-mini-apps https://mcp.cocowallet.app/mcp
```

If you already have the plugin, uninstall it once the connector works: `claude plugin uninstall coco-mini-apps@coco-plugins`, or remove it in Customize → Plugins.

The connector updates on Coco's side: there's nothing to update on your machine.
