# Full-Stack E-commerce Starter Kit

### NestJS API · Next.js 16 Storefront · TypeScript · PostgreSQL

A customizable storefront and order API built with Next.js, NestJS, TypeScript and PostgreSQL. Acme Supply Co. is a fictional demo store.

[Discuss your store with Michael on Contra](https://contra.com/mikegoat1_l8kc4h75/work)

![Desktop product selection and mobile receipt](showcase/cover.png)

## Shopping on desktop and mobile

| Step | Desktop | Mobile |
|---|---|---|
| Choose a product variant | [Product page](showcase/desktop-product.png) | [Product page](showcase/mobile-product.png) |
| Review the discounted total | [Checkout](showcase/desktop-checkout.png) | [Checkout](showcase/mobile-checkout.png) |
| Confirm the order | [Receipt](showcase/desktop-receipt.png) | [Receipt](showcase/mobile-receipt.png) |

I tested cart changes across reloads and checked that the discounted total matched the receipt. These examples use fictional data and manual payment in a local test environment.

## What's Included

### Backend — NestJS 10 API
| Feature | Details |
|---|---|
| Auth | JWT register/login, role-based access control (`admin` + `customer`) |
| Product Catalog | Products, variants, categories — paginated, filterable, full CRUD |
| Shopping Cart | Server-side price validation — prices come from the catalog |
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
| Product Pages | Request-time rendering with product metadata |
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

[Ask about a package on Contra](https://contra.com/mikegoat1_l8kc4h75/work)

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

[Contact Michael on Contra](https://contra.com/mikegoat1_l8kc4h75/work) to discuss setup, customization or integration work. Please keep private store information out of public issues.
