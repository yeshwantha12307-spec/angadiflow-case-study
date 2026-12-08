# AngadiFlow — AI Engineering Prompt Playbook

> A clean, reproducible, layer-by-layer prompt playbook showing how an AI coding agent can architect, implement, secure, and polish **AngadiFlow** from zero to production.

---

## Phase 0 — Architectural Brief & Design System Foundation

**Prompt:**
> Architect a multi-tenant Restaurant Operating System called **AngadiFlow** ("One QR. Complete Restaurant Control.") using Next.js 14 App Router, TypeScript, Tailwind CSS, and Supabase PostgreSQL.
>
> Establish two cohesive visual modes under the **Flowspace Design System**:
> - **Flowspace Light** (`#FAFAF9` warm ivory canvas, `#FFFFFF` cards, `#0F172A` slate ink, `#E2E8F0` hairlines) for the public landing page and restaurant admin workspaces.
> - **Flowspace Basalt** (`#0C0D0E` / `#0E1012` canvas, `#141517` cards, `#F6F5F0` parchment ink) for diner QR table menus and the `/design-system` reference page.
> - Primary accent: Signature Cinnabar Saffron (`#E65D2E`), paired with Emerald (`#10B981`), Amber (`#F59E0B`), and Crimson (`#EF4444`) operational semantics.
> - Configure `Plus Jakarta Sans` and `JetBrains Mono` (`tabular-nums`), reusable `.architectural-grid` utilities, `@media print` rules for `#printable-receipt` (380px) and `#printable-qr-standee` (480px), and a shared `lib/motion.ts` token module with reduced-motion and fine-pointer detection helpers.
>
> Design the normalized PostgreSQL schema (`supabase/COMPLETE_SUPABASE_SCHEMA.sql`) covering `profiles`, `restaurants`, `restaurant_members`, `subscriptions`, `subscription_plans`, `categories`, `menu_items`, `restaurant_tables`, `table_qr_codes`, `orders`, `order_items`, `payments`, `service_requests`, `audit_logs`, `website_content`, `invitations`, and `password_reset_tokens` with `SECURITY DEFINER` RLS helpers (`is_super_admin`, `can_manage_restaurant`).

---

## Phase 1 — Multi-Tenant Auth, Edge RBAC & Shop Context Hydration

**Prompt:**
> Implement a strict 3-tier authorization architecture across Edge Middleware (`middleware.ts`), server API guards (`lib/auth/requireAuthorizedShop.ts`), and client state (`lib/hooks/useCurrentShop.ts`):
> 1. Support three distinct identities:
>    - `FOUNDER`: Full platform authority and team management (`/admin/super-admin/team`).
>    - `TEAM_MEMBER`: View-only platform access gated by 12 granular permission keys (`lib/constants/permissions.ts`); automatically reject any mutating HTTP method (`POST`, `PUT`, `PATCH`, `DELETE`) on platform endpoints with `403`.
>    - `SHOP_OWNER` / `STAFF`: Scoped strictly to authorized rows in `restaurant_members` and gated by active subscription feature entitlements.
> 2. Build a two-step `/login` flow (`/api/auth/resolve-account` -> `/api/auth/founder-login` or `/api/auth/shop-login`) that identifies whether an email or shop name belongs to a platform operator or a restaurant owner.
> 3. Enforce a **Founder Hard Route Boundary** inside `useCurrentShop.ts`: hydrate context from `sessionStorage` in 0ms with a 30s singleton cache and promise deduplication, forcibly clear `shop = null` on `/admin/super-admin/*`, and expose `forcePurgeAllClientAuthState()` to scrub auth cookies and storage cleanly on logout or account switch.

---

## Phase 2 — Public Marketing Showcase & 3D Interactive Modules

**Prompt:**
> Build the public marketing site (`app/(public)/layout.tsx` + `app/(public)/page.tsx` + `components/public/LandingPageView.tsx`) using Next.js ISR (`revalidate = 300`) to query verified partner restaurants and leadership profiles in parallel.
>
> Create modular, dynamically imported (`ssr: false`) interactive sections:
> 1. **`Hero3DScene.tsx` (Three.js):** Render a 3D bistro tabletop with a dynamic `512x1024` `CanvasTexture` smartphone cycling across 6 stages (QR Scan, Digital Menu, Kitchen Ticket, Food Pass, Direct UPI, Midnight Ledger), an acrylic QR standee, a live KDS ticket, a revenue chip, and a brass waiter bell. Add mouse parallax, drag rotation with `0.95` decay, harmonic float physics, and an accessible fallback when WebGL is unavailable or `prefers-reduced-motion` is enabled.
> 2. **`HorizontalWorkflow.tsx`:** Snap-scrolling 6-card workflow rail with scroll state detection (`canScrollLeft` / `canScrollRight`).
> 3. **`InteractiveFloorPlan.tsx`:** Click-to-advance table occupancy grid (`Available -> Browsing Menu -> Preparing in KDS -> Courses Plated -> Bill Requested`) paired with a 3D `TiltCard` Live Table Dossier.
> 4. **`LivePaymentSimulator.tsx`:** Interactive Cashfree UPI simulation (`IDLE -> PROCESSING -> SUCCESS`) triggering `canvas-confetti` and live revenue counter updates.
> 5. **`AnalyticsShowcase.tsx` & `StickyProductStory.tsx`:** Viewport-triggered `AnimatedCounter` KPIs, Framer Motion hourly rush histogram, and a sticky 6-step product story with `layoutId` shared-rail animations.

---

## Phase 3 — Zero-App Diner QR, Delivery & Bulk Ordering Flows

**Prompt:**
> Implement public customer ordering routes (`/t/[token]`, `/delivery/[token]`, `/bulk/[token]`, and `/t/[token]/order/[orderId]`) backed by `lib/demoData.ts` fallback support for interactive demos (`agf_table_01_demo`):
> 1. Resolve table QR tokens to active restaurant catalogs with instant search, Veg/Non-Veg filtering, 6-language switcher (`en`, `ta`, `hi`, `te`, `ml`, `kn`), and idempotent **Call Waiter** requests (`/api/service-requests`).
> 2. Build `CartDrawer.tsx` supporting table, doorstep delivery, and bulk catering inputs alongside Cash Desk vs Cashfree UPI selection.
> 3. Implement `POST /api/orders` with **zero client price trust**: validate active outlet/table/QR-token bindings, look up live item prices, `tax_rate`, `delivery_charge`, and `parcel_charge` from PostgreSQL, deduplicate concurrent submissions via `inFlightOrderCreations` + `[IDEMPOTENCY:...]` keys, and auto-create a `CASH_COLLECTION` service request for table cash orders.
> 4. Build the live Order Tracker polling page with celebratory confetti upon confirmation, manual S2S verification trigger, and printable GST receipt dialog.

---

## Phase 4 — Dual Payment Orchestration (Cashfree PG & Razorpay)

**Prompt:**
> Enforce strict separation between customer food payments and restaurant SaaS subscriptions:
> - **Customer Food Orders (`lib/cashfree/index.ts`, `/api/payments/cashfree/*`):**
>   - `POST /api/payments/cashfree/create`: Read authoritative `total_amount` from `orders` in Supabase, initialize a Cashfree PG v3 order session, and return `payment_session_id`.
>   - `POST /api/payments/cashfree/verify` & `POST /api/payments/cashfree/webhook`: Verify via Cashfree S2S payments API or timing-safe `HMAC-SHA256(timestamp + rawBody)` webhook signature. Confirm `orders.payment_status = "PAID"` idempotently while **never regressing** active kitchen statuses (`TAKEN`, `PREPARING`, `READY`, `COMPLETED`).
> - **Restaurant SaaS Subscriptions (`lib/subscriptions/config.ts`, `/api/subscriptions/*`, `/api/webhooks/razorpay`):**
>   - Define 4 canonical plans (`STARTER`, `GROWTH`, `GROWTH_PRO`, `SCALE_ENTERPRISE`) with active-table quotas (`3`, `15`, `20`, `30`) and granular feature entitlements.
>   - Verify Razorpay payment signatures + capture status before activating subscriptions, and ensure `/api/webhooks/razorpay` explicitly ignores any `FOOD_ORDER` payload.
> - **Mobile Checkout Recovery (`lib/razorpay/checkout-lifecycle.ts`):** Implement `forceUnlockDocumentScroll()` on every checkout exit, dismiss, failure, and unmount path to purge stuck body scroll locks and orphaned payment iframes.

---

## Phase 5 — Owner Command Center, Kitchen KDS & Founder Tower

**Prompt:**
> Build the authenticated multi-tenant admin workspace (`app/admin/*`) and Founder platform console (`app/admin/super-admin/*`):
> 1. **Shop Overview & Kitchen KDS (`/admin`, `/admin/orders`):** Subscribe to Supabase Realtime `postgres_changes` filtered by `restaurant_id` with a 14s polling fallback; synthesize a Web Audio API chime (D5 &rarr; A5) on new ticket intake; provide 4 Kanban columns (`CONFIRMED -> TAKEN -> PREPARING -> READY -> COMPLETED`) with optimistic updates and bulk reset/delete controls.
> 2. **Floor Map & QR Standee Studio (`/admin/tables`):** Enforce active-table subscription limits (`getMaxActiveTablesForPlan`), generate downloadable/printable QR standees for dine-in tables, doorstep delivery, and bulk catering.
> 3. **Menu & Bulk CSV Import (`/admin/menu`, `lib/utils/menuImportParser.ts`):** Support single-tap 86 availability toggling and flexible CSV header mapping with duplicate detection.
> 4. **Revenue Intelligence & Exports (`/admin/revenue`, `lib/analytics/revenue.ts`, `pdfReportGenerator.ts`):** Implement timezone-aware (`Asia/Kolkata`) Daily, Weekly, Monthly, Yearly, and Custom analytics with `jsPDF` multi-page PDF and CSV exports.
> 5. **Founder Command Center (`/admin/super-admin/*`):** Aggregate platform SaaS MRR, food GMV, expiring subscription radar, restaurant approval toggles, Team Member permission management, and Resend-powered demo-lead / invitation workflows.

---

## Phase 6 — Performance, Mobile & Security Refinement Pass

**Prompt:**
> Run a production hardening and optimization pass across the application:
> - Wrap heavy interactive landing sections in `next/dynamic(..., { ssr: false })` and configure `optimizePackageImports`, `AVIF`/`WebP` image formats, and `X-Frame-Options` / `HSTS` / `nosniff` / `Permissions-Policy` headers in `next.config.mjs`.
> - Clamp WebGL `devicePixelRatio` to `2` in `Hero3DScene.tsx` and disable `CustomCursor` / `TiltCard` listeners on touch devices (`hasFinePointer()`).
> - Inject a pre-hydration `<script>` in `app/layout.tsx` to apply `localStorage.getItem("angadiflow_lang")` before first paint.
> - Protect `/api/demo-request` with Zod validation, sliding-window IP rate limiting (`lib/security/rateLimit.ts`), a hidden `hp_company` honeypot field, and 2-minute deduplication.
> - Configure `.github/workflows/ci.yml` to run `npm ci` and `npm run build` on every push/PR to `main`.
