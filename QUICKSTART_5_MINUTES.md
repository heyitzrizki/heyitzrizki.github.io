# 5-Minute Quickstart — MCP Monetize Kit

Get a monetized, multi-tenant MCP server running locally or in Docker in five minutes.

---

## Minute 1–2: Start the Server

### Option A — Local (Node.js 24+)
```powershell
Copy-Item .env.example .env
npm.cmd install
npm.cmd run build
$env:ADMIN_SECRET="replace-with-strong-secret-min-16-chars"
$env:ENABLE_DEMO_MODE="true"
npm.cmd run dev:server
```
*(Use `npm` instead of `npm.cmd` on macOS/Linux.)*

### Option B — One-Command Docker
```bash
docker compose up -d --build
```

---

## Minute 3: Explore the Landing Page, Sandbox & Customer Portal
1. **Landing Page:** `http://127.0.0.1:3000/`
2. **Interactive Live Demo:** `http://127.0.0.1:3000/demo`
   - Click **Create Demo Account (1 Click)** to provision a tenant (`3` credits) and API Key.
   - Invoke **Analyze Text (1 Credit)** and **Calculate Invoice (2 Credits)** until credits hit `0` and the server blocks further calls.
   - Click **Simulate Payment +10 Credits** to watch an HMAC-signed Creem webhook replenish the balance.
3. **White-Label Customer Portal:** `http://127.0.0.1:3000/portal`
   - View remaining credits, active plan, rate limits, usage history, and ready-to-copy Claude/Cursor JSON configuration.

---

## Minute 4: Connect Claude Desktop or Cursor

```json
{
  "mcpServers": {
    "my-paid-mcp": {
      "url": "http://127.0.0.1:3000/mcp",
      "headers": {
        "Authorization": "Bearer PASTE_YOUR_API_KEY_HERE"
      }
    }
  }
}
```

---

## Minute 5: Connect Billing Webhooks & Deploy
1. Point your **Creem.io** webhook to `https://<your-domain>/webhooks/creem` (or **Polar.sh** to `/webhooks/polar`).
2. Add `CREEM_WEBHOOK_SECRET` / `POLAR_WEBHOOK_SECRET` to `.env`.
3. Set `ENABLE_DEMO_MODE=false` before going live with real customer payments.
4. Host the static landing page (`docs/index.html`) for **$0** on GitHub Pages or Cloudflare Pages.
