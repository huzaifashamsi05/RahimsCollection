# Rahim's Collection

A full-stack e-commerce storefront for an unstitched fabric and suit brand (Chiffon, Georgette, Net, Organza, Raw Silk, Velvet), built with Next.js and Supabase — with a WhatsApp-based checkout instead of a cart, and a custom admin panel for managing the catalog.

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React_19-000000?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-000000?style=flat-square&logo=typescript&logoColor=3178C6)
![Supabase](https://img.shields.io/badge/Supabase-000000?style=flat-square&logo=supabase&logoColor=3FCF8E)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-000000?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
[![Live Site](https://img.shields.io/badge/Live_Site-000000?style=flat-square&logo=vercel&logoColor=white)](https://rahimscollection.vercel.app)

**Live site:** https://rahimscollection.vercel.app

## Why WhatsApp instead of a cart?

Rather than a traditional cart/checkout flow, every "Order Now" action builds a pre-filled WhatsApp message (product, color, size, quantity) and opens it via a `wa.me` link (`lib/whatsapp.ts`), so the actual sale closes in a conversation with the seller — a common and trusted pattern for this market. A floating WhatsApp button (`components/layout/FloatingWhatsApp.tsx`) is also available site-wide for general inquiries.

## Features

- **Storefront** — home page with a hero, category showcase, and a curated "New Arrivals" showcase; a filterable shop page (`/shop`); product detail pages with a color-swatch gallery, size selection, stock-type badges ("Ready to Ship" vs. made-to-order with a 15-day lead time), sale pricing, and scarcity labels
- **Bulk orders page** and a **reviews page**, backed by their own Supabase tables and admin moderation
- **Admin panel** (`/admin`, behind its own login) for creating/editing products, moderating reviews, and editing site-wide settings — all as Next.js Server Actions (`lib/actions/`) rather than a separate API
- **Supabase backend**: Postgres schema + Row Level Security policies (`supabase/schema.sql`, `scripts/03_fix_rls.sql`), Supabase Storage for product images (`scripts/05_storage_rls.sql`, `scripts/06_make_bucket_public.sql`), and `@supabase/ssr` for session-aware server/client Supabase instances
- SEO basics: `app/sitemap.ts` and `app/robots.ts`

## Tech stack

Next.js 16 (App Router, Server Actions) · React 19 · TypeScript · Supabase (Postgres, Auth, Storage, RLS) · Tailwind CSS 4 · Framer Motion

## Project structure

```
rahimscollection/
├── app/
│   ├── (storefront)/     # Home, shop, product detail, about, bulk-orders, reviews
│   └── admin/             # Admin login, dashboard, product/review/settings management
├── components/            # product/, shop/, admin/, home/, layout/, sections/, ui/
├── lib/
│   ├── actions/            # Server Actions: auth, products, reviews, settings, inquiries
│   ├── queries/             # Data-fetching helpers
│   ├── supabase/            # Server/client Supabase instances
│   └── whatsapp.ts          # WhatsApp deep-link builder
├── supabase/               # schema.sql, seed.sql, config.toml
├── scripts/                # Numbered SQL migrations + setup scripts (admin creation, storage)
└── types/                  # Product, review, filter types
```

## Run it locally

```bash
git clone https://github.com/huzaifashamsi05/RahimsCollection.git
cd RahimsCollection
npm install
```

Create a `.env.local` with your own Supabase project:

```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
NEXT_PUBLIC_WHATSAPP_NUMBER=your_whatsapp_number
```

Then run the SQL files in `scripts/` against your Supabase project in numeric order (`01_site_settings.sql` → `06_make_bucket_public.sql`), or start from `supabase/schema.sql` + `supabase/seed.sql`. `scripts/create-admin.ts` creates the first admin user.

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

---
More of my work: [github.com/huzaifashamsi05](https://github.com/huzaifashamsi05) · [Portfolio](https://portfolio-showcase-api-server-gilt.vercel.app)
