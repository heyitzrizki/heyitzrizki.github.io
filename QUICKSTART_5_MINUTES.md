# Panduan 5 Menit Langsung Jalan — MCP Monetize Kit

Panduan praktis tanpa jargon rumit untuk menyalakan server MCP berbayar, mencoba dasbor demo interaktif, menghubungkannya ke Claude/Cursor, dan menaruh halaman landing page secara gratis (\$0).

---

## Menit 1–2: Nyalakan Server (Pilih Salah Satu Cara)

### Cara A — Langsung di Laptop (Node 24+)
```powershell
Copy-Item .env.example .env
npm.cmd install
npm.cmd run build
$env:ADMIN_SECRET="ganti-dengan-rahasia-minimal-16-karakter"
$env:ENABLE_DEMO_MODE="true"
npm.cmd run dev:server
```

### Cara B — Sekali Klik via Docker
```powershell
docker compose up -d --build
```

---

## Menit 3: Buka Landing Page & Dasbor Demo Interaktif
1. Buka browser ke **`http://127.0.0.1:3000`** untuk melihat **Landing Page** produk.
2. Klik **"Coba Live Demo Interaktif"** atau buka **`http://127.0.0.1:3000/demo`**:
   - Klik **Buat Akun Demo (1 Klik)** → otomatis dapat tenant + API Key + **3 kredit**.
   - Klik **Analisis Teks (1 Kredit)** dan **Hitung Invoice (2 Kredit)** sampai kredit habis → lihat server otomatis memblokir pemanggilan berikutnya dengan pesan *Insufficient credits*.
   - Klik **Simulasikan Bayar +10 Kredit** → lihat saldo langsung bertambah dan riwayat pemakaian ter-update.

---

## Menit 4: Pasang ke Claude Desktop / Cursor
Tambahkan MCP server berbayar Anda ke konfigurasi client MCP (contoh via `mcp-remote` atau HTTP client yang mendukung Streamable HTTP + header `Authorization`):

```json
{
  "mcpServers": {
    "my-paid-mcp": {
      "url": "http://127.0.0.1:3000/mcp",
      "headers": {
        "Authorization": "Bearer PASTE_API_KEY_DARI_DEMO_DI_SINI"
      }
    }
  }
}
```

---

## Menit 5: Pasang Kasir Pembayaran & Hosting Gratis (\$0 Domain)
1. **Kasir (Creem.io / Polar.sh):**
   - Arahkan Webhook URL di dashboard Creem ke `https://<server-anda>/webhooks/creem` (atau `/webhooks/polar` untuk Polar.sh).
   - Simpan *Webhook Secret* ke `.env` (`CREEM_WEBHOOK_SECRET` / `POLAR_WEBHOOK_SECRET`).
   - Matikan mode demo (`ENABLE_DEMO_MODE=false`) saat siap menerima transaksi nyata.
2. **Hosting Landing Page Gratis (\$0):**
   - File statis `docs/index.html` bisa langsung di-host **100% gratis** di **GitHub Pages** (Settings → Pages → Deploy from branch `main` folder `/docs`) atau **Cloudflare Pages**, tanpa perlu beli domain baru.
