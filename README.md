# Hamro SAN: Restaurant & Retail — MCP Server

Connect your AI assistant (Claude Mobile, Claude Desktop, Claude Web, ChatGPT, VS Code, or Cursor) directly to your **Hamro SAN** store to ask questions about daily sales, top-selling items, low stock alerts, and customer/supplier credit balances.

- **MCP Endpoint:** `https://api.hamrosan.com/mcp`
- **Transport:** Streamable HTTP (`streamable-http`)
- **Authentication:** OAuth 2.1 (PKCE + Dynamic Client Registration) — just sign in with your Hamro SAN username and password. No JSON editing or Node.js required.
- **Access Scope:** Read-only (cannot create, edit, or delete invoices, stock, or accounting entries).

---

## Quick Connect (Mobile, Web & Desktop)

### Claude (iOS, Android, Web & Desktop)
1. Open **Claude** → **Settings** → **Connectors**.
2. Tap **Add custom connector**.
3. Enter:
   - **Name:** `Hamro SAN`
   - **Remote MCP server URL:** `https://api.hamrosan.com/mcp`
4. Tap **Add**, then **Connect** and sign in with your Hamro SAN account.
   *(If your account manages multiple stores, pick the store you want to connect.)*

Once connected on any device, the connector automatically syncs across **Claude Mobile (iOS/Android)**, **claude.ai**, and **Claude Desktop**.

### Claude Code (CLI)
```bash
claude mcp add --transport http hamrosan https://api.hamrosan.com/mcp
```

### VS Code (GitHub Copilot)
Add to `.vscode/mcp.json` (or run **MCP: Add Server** → **HTTP**):
```json
{
  "servers": {
    "hamrosan": {
      "type": "http",
      "url": "https://api.hamrosan.com/mcp"
    }
  }
}
```

### Cursor
Add to `.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "hamrosan": {
      "url": "https://api.hamrosan.com/mcp"
    }
  }
}
```

---

## Available Read-Only Tools

| Tool | Description |
| :--- | :--- |
| `dashboard_summary` | Today, yesterday, and month-to-date sales, purchases, payment split, AR/AP, customer counts, top items, and low-stock count. |
| `today_sales_summary` | Today's sales summary for the store or a specific outlet. |
| `sales_summary` | Sales summary for any custom date range. |
| `top_selling_items` | Best-selling items ranked by quantity or revenue over a date range. |
| `search_items` | Search products/menu items by name, barcode, or category. |
| `low_stock_items` | Items currently below their minimum stock threshold. |
| `search_party` | Search customers or suppliers (parties) by name, phone, or type. |
| `credit_parties` | Customers with receivables or suppliers with payables. |
| `party_statement` | Ledger statement and balance summary for a specific customer or supplier. |

---

## Support & Security

- All connections use HTTPS and OAuth 2.1 with PKCE (`S256`).
- Access is strictly scoped to the authenticated user and selected store.
- Support: [https://hamrosan.com](https://hamrosan.com)
