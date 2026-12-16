# Importable n8n & Make.com Workflows for `aiboom.ai/mcp`

Production-ready, zero-dependency automation blueprints calling the official **`aiboom.ai`** Streamable HTTP MCP server (`https://aiboom.ai/mcp`) across **59 live AI video, photo, and music models** (`Kling 4.5 Preview`, `Vivix W1.2`, `Nano Banana 3`, `Seedance 2.5`, `MAGI-2`, `HappyWan`, `Suno V6`, and more).

> **Inspect & test live tools first:** [Glama MCP Connector (`ai.aiboom/aiboom`)](https://glama.ai/mcp/connectors/ai.aiboom/aiboom) · [Open Pricing Feed (`prices.json`)](https://aiboom.ai/prices.json) · [Free Calculator](https://aiboom.ai/calculator)

---

## Included Blueprints

| Platform | File | Pipeline | Best Models Used |
|---|---|---|---|
| **n8n** | [`n8n/01_product_photo_to_kling45_ad.json`](n8n/01_product_photo_to_kling45_ad.json) | Webhook / Google Drive product photo → **Nano Banana 3** (2K studio keyframe) → **Kling 4.5 Preview** or **Vivix W1.2** (5s `9:16` video ad) → Slack + Telegram + Webhook receipt | `nano_banana_3`, `kling45`, `vivix_w12` |
| **n8n** | [`n8n/02_daily_ai_video_shorts_pipeline.json`](n8n/02_daily_ai_video_shorts_pipeline.json) | Daily Cron → Google Sheet prompt queue → hard `max_credits` budget guard (`quote`) → `start` + `status` polling → Google Drive & Cloudflare R2 (S3) MP4 archive | `vivix_w12`, `kling45`, `magi2`, `happywan` |
| **n8n** | [`n8n/03_batch_2k_nanobanana3_thumbnails.json`](n8n/03_batch_2k_nanobanana3_thumbnails.json) | Airtable / CSV batch rows → **Nano Banana 3** (2K stills) → non-crashing `onError` + `100%` auto-refund audit trail per row | `nano_banana_3` |
| **Make.com** | [`make/01_aiboom_mcp_video_generator_blueprint.json`](make/01_aiboom_mcp_video_generator_blueprint.json) | Custom Webhook → HTTP `quote` → HTTP `start` → Repeater + Sleep + `status` polling → Router (`done` 200 MP4 vs `failed` 502 auto-refund notice) | `vivix_w12`, `kling45` (any of 59 models) |

---

## Honest Pricing & Fair-Use Rules (No Fake "Unlimited")

All `aiboom.ai` channels share **one eternal USD wallet** (`$15 / $30 / $50 / $100` — balances **never expire**, and **100% auto-refund** applies automatically whenever an upstream provider fails).

| Channel | Pricing Formula | Monthly Cap | Notes |
|---|---|---|---|
| **Web Studio — Wholesale Club** (`$9/mo` or `$69/yr`) | **Wholesale Club** (60–80% off retail) | `$25/mo` wholesale volume (`$150/mo` on Agency `$49/mo` / `$390/yr`) | Interactive web studio + 150-lesson Academy + 4-track editor + `@Avatars`. Seamless retail overflow above cap. |
| **Mobile App IAP** (Android / iOS) | `API × 1.45` | Same tier caps | Covers App Store / Play Store billing fees. |
| **Automated MCP / n8n / Make Runs** | **Retail PAYG (`API × 2.2`)** | Wallet balance + fair rate limits | Transparently billed at retail so bot farms cannot abuse creator wholesale rates. |

### Reference Per-Run Costs (Live USD — Verified `aiboom.ai/prices.json`)

| Model ID | Engine | Unit | Direct API | Web Club (Wholesale) | Automated MCP / Retail (`×2.2`) |
|---|---|---|---:|---:|---:|
| `nano_banana_3` | Nano Banana 3 | 1 × 2K image | `$0.063` | **`$0.085`** | `$0.14` |
| `vivix_w12` | Vivix W1.2 (720p) | 5s video | `$0.050` | **`$0.068`** | `$0.11` |
| `vivix_w12` | Vivix W1.2 (1080p) | 5s video | `$0.100` | **`$0.12`** | `$0.22` |
| `kling45` | Kling 4.5 Preview (480p) | 5s video (3–45s) | `$0.25` | **`$0.33`** | `$0.54` |
| `kling45` | Kling 4.5 Preview (1080p) | 5s video (3–45s) | `$0.98` | **`$1.33`** | `$2.16` |
| `suno-v6` | Suno V6 | 2 full tracks | `$0.068` | **`$0.081`** | `$0.13` |

> **45 free starter credits:** Verified sign-ins (Google, Apple ID, Telegram, or phone) receive 45 starter credits once per person/device — enough to run a live end-to-end test before topping up.

---

## Quick Import Instructions

### 1. Get Your Permanent, 1-Click-Revocable MCP Bearer Token
1. Sign in at **[aiboom.ai](https://aiboom.ai/)**.
2. Open **MCP** in the top navigation bar and create a token with `read` + `generate` scopes (`mcp_...`).
3. Keep the token in your n8n Credentials store or Make Connection — **never hardcode tokens in exported JSON files**.

### 2. Import into n8n
1. Open n8n → **Workflows** → **Add workflow** → menu (`⋮`) → **Import from File...** → select any file from `workflows/n8n/`.
2. Create one **Header Auth** credential named **`aiboom MCP Bearer Auth`**:
   - **Header Name:** `Authorization`
   - **Header Value:** `Bearer mcp_YOUR_TOKEN_HERE`
3. Attach that credential to each `aiboom MCP:` HTTP Request node, bind your Slack / Telegram / Sheets / Airtable / Drive / R2 credentials, and run a test execution.

### 3. Import into Make.com
1. Open Make → **Scenarios** → **Create a new scenario** → bottom toolbar (`⋯`) → **Import Blueprint** → upload `workflows/make/01_aiboom_mcp_video_generator_blueprint.json`.
2. Create a Custom Webhook on Module 1, replace `REPLACE_WITH_AIBOOM_MCP_TOKEN` in Modules 2, 3, and 6 (or bind a Make Team Variable), and click **Run once**.

---

## Direct MCP JSON-RPC 2.0 Contract (`POST https://aiboom.ai/mcp`)

Every paid run follows the server-enforced **`quote` → `start` → `status`** safety loop so an agent or automation can never silently drain your wallet:

```bash
# 1. Server-locked quote (returns quoteToken valid for 10 minutes)
curl -sS -X POST https://aiboom.ai/mcp \
  -H "Authorization: Bearer $AIBOOM_MCP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":"1","method":"tools/call","params":{"name":"quote","arguments":{"modelId":"kling45","seconds":5,"aspect":"9:16","resolution":"480p"}}}'

# 2. Start job using quoteToken (idempotent; fails cleanly with 0 credits lost on invalid input/429)
curl -sS -X POST https://aiboom.ai/mcp \
  -H "Authorization: Bearer $AIBOOM_MCP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":"2","method":"tools/call","params":{"name":"start","arguments":{"quoteToken":"QUOTE_TOKEN_HERE","prompt":"Cinematic product hero reveal, warm studio light"}}}'

# 3. Poll job status until status == "done" (returns temporary signed urls[]) or "failed" (100% auto-refunded)
curl -sS -X POST https://aiboom.ai/mcp \
  -H "Authorization: Bearer $AIBOOM_MCP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":"3","method":"tools/call","params":{"name":"status","arguments":{"jobId":"JOB_ID_HERE"}}}'
```

---

## License

All workflow JSON blueprints in `workflows/` are released under the **MIT License** — fork, customize, and embed in client pipelines freely.
