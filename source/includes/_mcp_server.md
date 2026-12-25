# MCP Server<span class="tag-new"></span>

> Server URL

```plaintext
https://mcp.delta.exchange/mcp
```

> Add it to Claude Code, then type /mcp in Claude Code to sign in

```plaintext
claude mcp add --transport http \
  --scope user delta-exchange \
  https://mcp.delta.exchange/mcp
```

> Add it to Codex, which opens the browser to sign in

```plaintext
codex mcp add delta-exchange \
  --url https://mcp.delta.exchange/mcp
```

The Delta Exchange MCP server connects an AI app to Delta Exchange over the Model Context Protocol. The app can read the markets and your account, and can trade when you allow it.

Delta Exchange hosts the server. You sign in with your Delta Exchange login in the browser, so there is no API key to create, no IP address to whitelist and nothing to install.

It works with Claude, Claude Code, ChatGPT, Codex, Grok, Grok Build (the new name of the Cursor editor), Grok Bot and Antigravity. Each app has a setup page at [mcp.delta.exchange/docs](https://mcp.delta.exchange/docs).

| Access | What the AI app can do |
| --- | --- |
| Read-only | Read products, tickers, order books, candles, funding rates and option chains. Read your balances, positions, orders, fills and wallet history. |
| With **Trade with real funds** on | Also place, edit and cancel orders, close positions, and set leverage and margin. |

You choose the access when you sign in. Trading places real orders, and there is no testnet. The app can never withdraw or transfer funds.

Once connected, ask in plain language:

- "What is my unrealized PnL on BTCUSD?"
- "Show the BTC option chain expiring this Friday."
- "Cancel my open orders on ETHUSD." (with trading on)

<aside class="notice">
The local <code>delta-exchange-mcp</code> package, which runs with <code>uvx</code> and an API key, is deprecated. It will reach end of support in the coming weeks. Move to the hosted server above.
</aside>

For setup, the full tool reference and security, see [mcp.delta.exchange/docs](https://mcp.delta.exchange/docs).
