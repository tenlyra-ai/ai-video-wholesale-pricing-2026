# Connect 58 AI Video, Photo & Music Models to Claude, Codex, Cursor, ChatGPT & n8n

## 1. OAuth 2.0 MCP Server (30-Second Setup)
1. Sign in at [aiboom.ai](https://aiboom.ai/) (45 free trial credits after verified sign-in).
2. Open **Connect MCP** in the top navigation bar and copy your personal MCP server URL & OAuth token.
3. Add to Claude Code / Cursor / Codex / ChatGPT MCP config.
4. Before every paid generation, the MCP server exposes `quote` so your agent always displays the exact cost before spending credits.

> **Fair-Use Note:** Direct Web/App studio generations inside the $9 Wholesale Club use wholesale pricing (60–80% off retail, up to `$25/mo`, Agency `$150/mo`). Automated batch API/MCP runs bill transparently at retail PAYG (`API x 2.2`) to prevent bot-farm reseller abuse while keeping creator studio prices unbeatable.

## 2. Live Wholesale Price Feed for n8n / Make / Dashboards
Fetch live auto-synced pricing for all 58 models (JSON, no auth required):

```bash
curl -s https://aiboom.ai/api/v2/wholesale/catalog | jq ".counts, .models[:5]"
```

Use this endpoint in **n8n HTTP Request** or **Make HTTP** nodes to monitor model price drops automatically or route workflows to the cheapest engine per resolution.
