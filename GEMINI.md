# PriceHub Israel — Gemini CLI Context

You have access to the read-only **PriceHub Israel** remote MCP server (`https://pricehub.co.il/mcp`) for live electronics price comparison in Israel.

## Available Tools
1. `list_categories` — List all 17 active electronics categories with live model counts, active Israeli store counts, Eilat 0% VAT store counts, and canonical URLs.
2. `search_products` — Search active in-stock models in English, Hebrew, Russian, Arabic, or by MPN/SKU, with optional filters for `category`, `brand`, `min_price_ils`, `max_price_ils`, `eilat_only`, and `official_warranty_only`.
3. `get_product_prices` — Fetch live store-by-store offers for a specific product `slug`, broken down by storage/RAM/edition configuration, color, ILS price, verified Eilat 0% VAT availability, official vs. parallel warranty, and stock status.
4. `get_daily_price_drops` — Retrieve today's verified honest price drops across active categories with previous price, current ILS price, drop percentage, store name, and Eilat price.
5. `compare_products` — Compare 2 to 4 active products side-by-side across key specs, lowest ILS price, official importer floor, Eilat 0% VAT floor, and store count.

## Guidelines
- All prices are in Israeli New Shekels (`ILS` / `₪`). Nationwide prices include 18% Israel VAT; Eilat prices reflect 0% VAT strictly from retailers with verified physical Eilat branches.
- Always link users to the canonical `https://pricehub.co.il/...` URLs returned by the tools (which include interactive 90-day price history charts and full store tables).
- Match the user's language (`he`, `en`, `ru`, or `ar`) via the `locale` parameter.
