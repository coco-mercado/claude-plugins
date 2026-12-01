<img src=".claude-plugin/icon.png" alt="" width="72" />

# Coco Mini Apps (deprecated)

> [!IMPORTANT]
> This plugin is deprecated: use the Coco connector instead. It now brings the skills itself (through the MCP Skills extension and its `get_skill` tool), so the plugin only adds the same connector.

## Use the connector

You need a Coco Wallet account. You sign in with it, and previews open in the app.

- **claude.ai and Cowork:** Customize → Connectors → **Add custom connector**, with the URL `https://mcp.cocowallet.app/mcp`. Approve access from your Coco Wallet.
- **Claude Code:**

  ```bash
  claude mcp add --transport http -s user coco-mini-apps https://mcp.cocowallet.app/mcp
  ```

  The first time Claude uses a connector tool, Claude Code opens the Coco Wallet sign-in.

Once the connector works, uninstall the plugin (`claude plugin uninstall coco-mini-apps@coco-plugins`, or remove it in Customize → Plugins).

## Data and privacy

The connector sends Coco your mini app's code, its configuration (title, icon, notifications, emails, events), its knowledge base (read by Coco's support team; the FAQ is shown to users), and your wallet address to identify you. The plugin stores nothing on its own and ships no keys or secrets. See the [privacy policy](https://cocowallet.app/politica-de-privacidad) and [terms](https://cocowallet.app/terminos-y-condiciones).

## Support

- [Documentation](https://cocowallet.mintlify.app/mini-apps/instalar-plugin)
- [Contact Coco](https://cocowallet.app/contacto)

[MIT](LICENSE) © Coco Mercado
