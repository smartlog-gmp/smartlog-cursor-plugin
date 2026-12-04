# smartlog

Cursor team plugin for the Smartlog MCP.

The server URL is `https://api.${INTEGRATOR}.production.app.smartlog.com/mcp`. After install, set `INTEGRATOR` under Plugins → Configure. The first connection opens a browser login.

## Team marketplace

1. Open [cursor.com/dashboard/plugins](https://cursor.com/dashboard/plugins).
2. Team Marketplaces → Default → Add to Marketplace.
3. Paste `https://github.com/smartlog-gmp/smartlog-cursor-plugin` and save.
4. Set the plugin to Default Off.

The repo is a marketplace with one plugin, `plugins/smartlog`. Teammates install it from Customize. This repo is public, so the marketplace import does not need a private GitHub App grant. After a push, open the marketplace and click Refresh. If the plugin list stays empty, remove the marketplace entry and add the repo URL again.
