# PriceHub Israel — Public Remote MCP Server

[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-2563EB)](https://pricehub.co.il/mcp)
[![Official MCP Registry](https://img.shields.io/badge/Official%20MCP%20Registry-il.co.pricehub%2Fpricehub-10B981)](https://registry.modelcontextprotocol.io/v0/servers?search=pricehub)
[![Glama MCP Connector](https://img.shields.io/badge/Glama-MCP%20Connector-6366F1)](https://glama.ai/mcp/connectors/il.co.pricehub/pricehub)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-alexmakarovmail-pricehub-mcp-37c1e1d1/badge.svg)](https://www.tensorblock.co/mcp/servers/github-alexmakarovmail-pricehub-mcp-37c1e1d1)


Official documentation and client configurations for the public, read-only remote **Model Context Protocol (MCP)** server of [**PriceHub Israel**](https://pricehub.co.il).

Connect AI assistants directly to live Israeli electronics pricing with zero API keys, zero sign-up, and no local installation required.

- **Remote MCP Endpoint:** `https://pricehub.co.il/mcp` (`streamable-http`, JSON-RPC 2.0)
- **Authentication:** None (free, public, read-only)
- **Website & 90-Day Price History Charts:** [https://pricehub.co.il](https://pricehub.co.il)
- **Glama Directory Listing:** [https://glama.ai/mcp/connectors/il.co.pricehub/pricehub](https://glama.ai/mcp/connectors/il.co.pricehub/pricehub)
- **Official MCP Registry ID:** `il.co.pricehub/pricehub`
- **MCP Server Card:** [https://pricehub.co.il/.well-known/mcp/server-card.json](https://pricehub.co.il/.well-known/mcp/server-card.json)

---

## What Data Is Available

- **17 Active Electronics Categories:** Smartphones, Tablets, Smartwatches, Gaming Consoles, Headphones, Robot Vacuums, Coffee Machines, GPUs, CPUs, Motherboards, RAM, SSDs, Monitors, TVs, Laptops, Action Cameras, and Drones.
- **Live Prices Across 110+ Israeli Retailers:** Real-time in-stock offers in ILS (`₪`) normalized by exact model, storage/RAM/edition configuration, and color.
- **Verified Eilat 0% VAT Pricing:** Dedicated Eilat VAT-free floor prices strictly from active retailers with physical Eilat branches (compared against nationwide 18% VAT prices).
- **Official vs. Parallel Warranty:** Filter and distinguish official Israeli importer warranty (`יבואן רשמי`) from parallel-import offers.
- **Daily Verified Price Drops & 90-Day Price History:** Query honest daily price drops via MCP and link directly to canonical [pricehub.co.il](https://pricehub.co.il) product pages with 90-day historical price charts.
- **4 Languages Supported:** Query in English (`en`), Hebrew (`he`), Russian (`ru`), or Arabic (`ar`), or by manufacturer part number (MPN / SKU).

---

## Available Read-Only Tools

| Tool | Description |
| :--- | :--- |
| `list_categories` | List all 17 active electronics categories with live model counts, store counts, Eilat VAT-free store counts, and canonical URLs. |
| `search_products` | Search active in-stock models by name, brand, category, Hebrew/Russian/Arabic keywords, or MPN, with filters for price range, `eilat_only`, and `official_warranty_only`. |
| `get_product_prices` | Get live store-by-store offers for a specific product `slug` by configuration, color, ILS price, verified Eilat availability, warranty type, and stock status. |
| `get_daily_price_drops` | Fetch today's verified honest price drops across all active categories or a specific category. |
| `compare_products` | Compare 2 to 4 products side-by-side across key specifications, lowest nationwide ILS price, official warranty floor, Eilat 0% VAT floor, and store count. |

---

## Quick Setup

### Claude (Claude.ai / Claude Desktop / Claude Code)

**One-click Custom Connector (Claude.ai / Claude Desktop):**
Open **Settings → Connectors → Add custom connector** and enter:
- **Name:** `PriceHub`
- **Remote MCP server URL:** `https://pricehub.co.il/mcp`

**Claude Code CLI:**
```bash
claude mcp add --transport http pricehub https://pricehub.co.il/mcp
```

**Claude Desktop (`claude_desktop_config.json` via `mcp-remote`):**
```json
{
  "mcpServers": {
    "pricehub": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://pricehub.co.il/mcp"]
    }
  }
}
```

### Cursor

Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "pricehub": {
      "url": "https://pricehub.co.il/mcp"
    }
  }
}
```

### Visual Studio Code (GitHub Copilot / MCP)

Add to `.vscode/mcp.json` (workspace) or your VS Code User `mcp.json`:

```json
{
  "servers": {
    "pricehub": {
      "type": "http",
      "url": "https://pricehub.co.il/mcp"
    }
  }
}
```

### ChatGPT (Custom MCP Connectors)

1. Open **ChatGPT → Settings → Connectors → Advanced settings** (enable Developer Mode if required).
2. Click **Create** and configure:
   - **Name:** `PriceHub Israel`
   - **MCP Server URL:** `https://pricehub.co.il/mcp`
   - **Authentication:** `No authentication`

### Google Gemini CLI (Extension)

Install directly as a Gemini CLI extension from this repository:

```bash
gemini extensions install https://github.com/alexmakarovmail/pricehub-mcp
```

Or add the remote MCP server directly via CLI:

```bash
gemini mcp add --transport http pricehub https://pricehub.co.il/mcp
```

---

## Example Prompts

- *"What is the cheapest iPhone 17 Pro 256GB in Israel today, and how much do I save buying it in Eilat with 0% VAT?"*
- *"Compare Samsung Galaxy S26 Ultra vs Google Pixel 10 Pro prices in Israel with official importer warranty only."*
- *"Show me today's biggest verified price drops on GPUs and monitors in Israel."*
- *"Find Roborock robot vacuums under ₪3,500 available in Eilat."*

---

## Quick Verification (`curl`)

```bash
# Inspect server discovery metadata
curl -sS https://pricehub.co.il/mcp

# Call list_categories over Streamable HTTP (JSON-RPC 2.0)
curl -sS -X POST https://pricehub.co.il/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_categories","arguments":{"locale":"en"}}}'
```

---

## Links & Discovery

- **PriceHub Israel:** [https://pricehub.co.il](https://pricehub.co.il)
- **Glama Connector Page:** [https://glama.ai/mcp/connectors/il.co.pricehub/pricehub](https://glama.ai/mcp/connectors/il.co.pricehub/pricehub)
- **Official MCP Registry:** [https://registry.modelcontextprotocol.io/v0/servers?search=pricehub](https://registry.modelcontextprotocol.io/v0/servers?search=pricehub)
- **MCP Server Card:** [https://pricehub.co.il/.well-known/mcp/server-card.json](https://pricehub.co.il/.well-known/mcp/server-card.json)
- **LLM Documentation:** [https://pricehub.co.il/llms.txt](https://pricehub.co.il/llms.txt)
- **Daily Price Drops Feed (JSON):** [https://pricehub.co.il/daily-drops.json](https://pricehub.co.il/daily-drops.json)
