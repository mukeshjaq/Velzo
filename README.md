# Velzo by CreativeBerg Tech • Multi-Tenant QR POS & SaaS Fleet

Ready-to-deploy multi-portal web bundle for GitHub & Vercel.

## Included Files & Live URLs
1. **`index.html`** (`/` on Vercel) — **Velzo Customer QR Ordering & Live Queue Web App** (No app download required; supports `?shop=SHOP_ID`).
2. **`owner.html`** (`/owner` on Vercel) — **Velzo Shop Owner POS Command Center** (Default PIN: `1234`; supports `?shop=SHOP_ID`).
3. **`admin.html`** (`/admin` on Vercel) — **Velzo Super-Admin Master HQ (CreativeBerg Tech)** (Master API Key: `velzo_live_master_99x7`).
4. **`vercel.json`** — Clean URL routing so `/`, `/owner`, and `/admin` work automatically without `.html` extensions.

## Quick Deploy to GitHub & Vercel
1. Unzip this folder and upload all 5 files directly to the **root** of your GitHub repository (do not put them inside a subfolder).
2. Open **Vercel** -> **Add New Project** -> Import your GitHub repository -> Click **Deploy**.
3. Your 3 live links will be ready immediately:
   - Customer QR Link: `https://your-project.vercel.app/`
   - Shop Owner Portal: `https://your-project.vercel.app/owner`
   - Velzo Master HQ: `https://your-project.vercel.app/admin`
