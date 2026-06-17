# Full-Stack E-commerce Starter Kit

### NestJS API · Next.js 16 Storefront · TypeScript · PostgreSQL

> **Skip 3–4 weeks of boilerplate.** Production-ready full-stack e-commerce with clean Domain-Driven Design, a swappable plugin architecture, and safe-by-default checkout.

<div align="center">

[![Purchase on Upwork](https://img.shields.io/badge/Purchase%20on%20Upwork-6FDA44?style=for-the-badge&logo=upwork&logoColor=white)](UPWORK_LISTING_URL)
&nbsp;
[![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com)
[![Next.js](https://img.shields.io/badge/Next.js%2016-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org)

</div>

---

## Demo

<!-- Add demo video embed here once recorded -->
> 📹 **[Watch the demo →](DEMO_VIDEO_URL)**
>
> *3-min walkthrough: storefront browse → discount code at checkout → order confirmation → admin panel → Swagger UI*

---

## Screenshots

<table>
  <tr>
    <td><img src="screenshots/storefront-home.png" alt="Storefront" width="400"/></td>
    <td><img src="screenshots/product-detail.png" alt="Product Detail" width="400"/></td>
  </tr>
  <tr>
    <td align="center"><b>Storefront — product listing</b></td>
    <td align="center"><b>Product detail + add to cart</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/checkout.png" alt="Checkout" width="400"/></td>
    <td><img src="screenshots/admin-orders.png" alt="Admin" width="400"/></td>
  </tr>
  <tr>
    <td align="center"><b>Checkout with discount codes</b></td>
    <td align="center"><b>Admin — order management</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/swagger.png" alt="Swagger UI" width="400"/></td>
    <td><img src="screenshots/admin-products.png" alt="Admin Products" width="400"/></td>
  </tr>
  <tr>
    <td align="center"><b>Swagger / OpenAPI UI at <code>/api/docs</code></b></td>
    <td align="center"><b>Admin — product management</b></td>
  </tr>
</table>

---

## What's Included

### Backend — NestJS 10 API
| Feature | Details |
|---|---|
| Auth | JWT register/login, role-based access control (`admin` + `customer`) |
| Product Catalog | Products, variants, categories — paginated, filterable, full CRUD |
| Shopping Cart | Server-side price validation — client can never manipulate prices |
| Checkout | Idempotency + no-oversell inventory reservation with automatic rollback |
| Orders | User order history + admin list/detail/status management |
| Discount Codes | DB-driven — percentage, fixed amount, free shipping; expiry + redemption caps |
| Shipping | Configurable flat-rate plugin (`FLAT_RATE_SHIPPING_AMOUNT` env var) |
| Tax | Configurable rate plugin (`TAX_RATE_PERCENT` env var) |
| Payments | Manual provider wired end-to-end; Stripe extension point documented |
| Swagger UI | Full OpenAPI docs at `/api/docs` with bearer auth |

### Frontend — Next.js 16 Storefront
| Feature | Details |
|---|---|
| Product Pages | SSG + ISR — fast, SEO-friendly, auto-revalidates |
| Cart | Guest cart (localStorage) replays into authed cart on login |
| Checkout Flow | Pluggable payment method selector |
| Account | Order history for authenticated users |
| Admin UI | Product management + order management with status updates |
| Auth | BFF cookie pattern — HttpOnly `ecom_session` cookie, no JWT in localStorage |
| White-label | Re-skin for a new client by editing one config file + one token stylesheet |

### Architecture
```
apps/
  api/          NestJS 10 (port 3001) — business logic, REST API
  storefront/   Next.js 16 App Router (port 3000) — buyer-facing + admin UI
packages/
  domain/       Shared TypeScript types
  core/         Framework-agnostic business logic
  api-client/   Typed HTTP client
  db/           Prisma 7 schema + PostgreSQL migrations
  plugins/      Swappable: payments · shipping · tax · promotions · inventory
```

---

## What You Get

| Tier | Price | Includes |
|---|---|---|
| **Basic** | $149 | Full repo access + README + quickstart guide |
| **Standard** | $349 | Repo + 1-hour setup/walkthrough call + Stripe wiring guide |
| **Premium** | $599 | Repo + white-label customization for your brand (colors, logo, fonts, nav) |

**Add-ons available:** Fast Delivery · Design Customization · Stripe Integration

<div align="center">

### [→ Purchase on Upwork](UPWORK_LISTING_URL)

</div>

---

## Tech Stack

| Layer | Technology |
|---|---|
| API Framework | NestJS 10 |
| Frontend | Next.js 16 (App Router) |
| Language | TypeScript 5 (strict mode) |
| Database | PostgreSQL + Prisma 7 |
| Auth | JWT + HttpOnly cookie (BFF pattern) |
| Styling | Tailwind CSS + CSS variable tokens |
| State | TanStack Query |
| Monorepo | pnpm workspaces + Turborepo |
| API Docs | Swagger / OpenAPI |

---

## Getting Started (for buyers)

After purchase you'll receive access to the private source repository. Then:

```bash
git clone <your-access-url> my-store
cd my-store
pnpm install
cp packages/db/.env.example packages/db/.env
# Set DATABASE_URL and JWT_SECRET in packages/db/.env
pnpm --filter @ecom/db exec prisma migrate deploy
pnpm --filter @ecom/db exec prisma db seed
pnpm dev
# → API at http://localhost:3001/api
# → Storefront at http://localhost:3000
# → Swagger at http://localhost:3001/api/docs
```

---

## Questions?

Open an issue in this repo or message via the Upwork listing.

[![Purchase on Upwork](https://img.shields.io/badge/Purchase%20on%20Upwork-6FDA44?style=for-the-badge&logo=upwork&logoColor=white)](UPWORK_LISTING_URL)
