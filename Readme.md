# AIMARTS — Website + Admin Dashboard (Prototype)

This repo contains two **completely separate** front-ends, as required:

| Folder | Purpose | Deployed URL (example) |
|---|---|---|
| `/site` | Customer-facing booking & shopping website. No admin links anywhere. | `aimarts.in` |
| `/admin` | Private, password-gated admin dashboard. Manages products, orders, bookings, services, customers, photos, website content. | `admin.aimarts.in` (separate subdomain — recommended) |

Both are currently static HTML/CSS/JS prototypes with mock data, meant to lock down UI/UX and structure before the real Next.js + database build (see `docs/architecture.md`).

## ⚠️ Before going live

- **`/admin` login is a front-end demo only** — the password is visible in the page source and there is no real session/auth. Do NOT deploy `/admin` publicly as-is. It must be rebuilt with server-side authentication (NextAuth, Clerk, or similar) and a protected API before it touches real customer data.
- Treat everything in this repo as a **UI/UX reference**, not production code.

## Recommended real deployment separation

- Customer site → `aimarts.in` (public, indexed by search engines)
- Admin dashboard → `admin.aimarts.in` (separate subdomain, `noindex`, IP-restricted or SSO-gated, never linked from the public site)

Keeping admin on its own subdomain (rather than `aimarts.in/admin`) is the cleanest way to guarantee customers never stumble onto it, and lets you apply different security rules (e.g. Vercel password protection, Cloudflare Access) at the infrastructure level.

## Quick local preview

No build step needed — these are plain HTML files.

```bash
# Customer site
open site/index.html

# Admin dashboard (demo login: admin@aimarts.in / aimarts@123)
open admin/index.html
```

## Deploying to Vercel (two separate projects)

1. Push this repo to GitHub (see steps below).
2. In Vercel, create **two** projects from the same repo:
   - Project 1 → Root Directory: `site` → assign domain `aimarts.in`
   - Project 2 → Root Directory: `admin` → assign domain `admin.aimarts.in`
3. This keeps the two apps fully isolated — different domains, different deploy pipelines, no shared code path a customer could stumble into.

## Next step: real backend

See `docs/architecture.md` for the planned Next.js + Prisma + PostgreSQL structure (products, orders, bookings, customers, services, GST handling) that this UI will eventually be wired to.
