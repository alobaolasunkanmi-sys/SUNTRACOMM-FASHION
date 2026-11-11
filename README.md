# FDL Solution — TailorSync & WashFlow Management Platform

Full-stack bespoke tailoring & laundry management platform with multi-tenant business dashboards, role-based access control, interactive tape-rule customer measurements, order lifecycle tracking, real-time ledger accounting, click-to-contact communications (Call, SMS, WhatsApp), and offline PWA synchronization.

---

## Live Deployment & Traffic Routing

All frontend navigation and backend API requests (`/api/*`) are configured to route to the primary production endpoint:

* **Primary Application Host**: [`https://fash-laund.ai.studio/`](https://fash-laund.ai.studio/)
* **Backend API Base**: [`https://fash-laund.ai.studio/api`](https://fash-laund.ai.studio/api)
* **Database**: Managed PostgreSQL (with Supabase / Cloud SQL pool support)

---

## Vercel Proxy Configuration (`vercel.json`)

The repository includes a root `vercel.json` rewrite configuration that proxies all incoming requests on Vercel to `https://fash-laund.ai.studio/`:

```json
{
  "version": 2,
  "rewrites": [
    {
      "source": "/api/(.*)",
      "destination": "https://fash-laund.ai.studio/api/$1"
    },
    {
      "source": "/(.*)",
      "destination": "https://fash-laund.ai.studio/$1"
    }
  ]
}
```

### How this works:
1. **API Requests (`/api/*`)**: Any request to `https://<your-vercel-domain>/api/...` is transparently forwarded to `https://fash-laund.ai.studio/api/...` preserving query parameters, headers, and request bodies.
2. **Frontend Routes (`/*`)**: All page routes (e.g., `/business/customers`, `/business/orders`, `/superadmin`, etc.) route directly to `https://fash-laund.ai.studio/` ensuring synchronized application state and asset delivery.

---

## Key Features

- **Multi-Tenant Architecture**: Super Admin control room with tenant business isolation.
- **Interactive Tape-Rule Measurements**: Editable drop-down tape rule numbers for bespoke garment measurements.
- **Direct Click-to-Contact**: 1-click Call, SMS, WhatsApp, and Email triggers on customer, order, and payment records.
- **PWA & Offline Capability**: Phone portrait navigation layout with local offline queueing and automatic cloud synchronization.
- **High-Performance Image Handling**: Client-side canvas compression for logos and file uploads up to 15MB.
