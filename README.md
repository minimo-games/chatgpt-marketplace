# Minimo Games for ChatGPT

How to add Minimo Games to ChatGPT, and the plugin marketplace that installs it with Codex.

## Install

In ChatGPT on the web, at [chatgpt.com](https://chatgpt.com):

1. Open **Plugins**, then **Add** > **Add custom MCP server**.
2. Enter `Minimo Games` as the **Name** and `https://minimo.games/mcp` as the **Server URL**. Leave
   **Authentication** on **OAuth**, which ChatGPT detects. For Minimo's icon, add
   [`minimo-games/assets/icon.png`](minimo-games/assets/icon.png) under **Icon (optional)**.
3. Check **I understand and want to continue**, and select **Create as a plugin**.
4. Select **Continue to Minimo Games**, sign in with your Minimo Games account, and select **Allow**.
5. In a new chat, type **@** and pick **Minimo Games**, then describe the game you want.

Added once, Minimo Games is also in the ChatGPT apps on your computer and your phone, signed in to
the same ChatGPT account. ChatGPT on the web no longer offers **Add a marketplace**, so this
marketplace is for Codex.

With Codex, in a terminal or through the ChatGPT desktop app:

```bash
codex plugin marketplace add minimo-games/chatgpt-marketplace
codex plugin add minimo-games@minimo-games
```

Sign in afterwards with `codex mcp login minimo-games`: a plugin installed from the terminal is not
signed in by its install.

## Layout

```text
.agents/plugins/marketplace.json   catalog: one plugin, signed in on install
minimo-games/
  plugin.json                      manifest, with the listing and its icons
  mcp.json                         the remote MCP server, https://minimo.games/mcp
  assets/                          icon.png and logo.png
```

This repository is published from `plugin/chatgpt/` in the MinimoJS Framework repository, which is
its source.
