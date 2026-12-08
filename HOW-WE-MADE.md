# How We Made AngadiFlow

> An end-to-end engineering retrospective of **AngadiFlow** — a multi-tenant Restaurant Operating System unifying zero-app QR ordering, live Kitchen Display Systems (KDS), dining floor management, dual payment orchestration (Cashfree PG + Razorpay), and automated revenue intelligence.

---

## 1. Visual Direction & Design Tokens (**Flowspace Design System**)

AngadiFlow was engineered around a dual-surface aesthetic called **Flowspace** (`app/globals.css`, `tailwind.config.ts`, `app/design-system/page.tsx`):

- **Flowspace Light (Public Marketing & Restaurant Admin OS):** Warm, high-legibility daylight surfaces designed for daytime hospitality managers and desktop analytics.
- **Flowspace Basalt (Customer QR Ordering & Design Showcase):** Low-glare dark surfaces designed for dimly lit dining rooms and OLED mobile screens during evening service.

### Core Color Tokens

| Token / Variable | Hex Value | Role & Usage |
| :--- | :--- | :--- |
| `--flow-canvas` (Light) | `#FAFAF9` | Warm Ivory primary background canvas |
| `--flow-surface` (Light) | `#FFFFFF` | Pure White elevated module cards (`1px solid #E2E8F0`) |
| `--flow-parchment` (Light) | `#0F172A` | Charcoal Deep Slate primary typography |
| `brand.navy.950` (Basalt) | `#0C0D0E` / `#0E1012` | Customer QR & dark-mode canvas |
| `brand.navy.900` / `800` | `#141517` / `#1B1E21` | Basalt primary & elevated card surfaces |
| `--flow-saffron` (Primary) | `#E65D2E` | Signature Cinnabar Saffron CTAs, active rails, focus rings (`#FF7344` hover) |
| `--flow-emerald` | `#10B981` / `#059669` | Paid status, live WebSocket sync, plated tickets |
| `--flow-amber` | `#F59E0B` / `#D97706` | Active cooking timers, preparation alerts, webhook states |
| `--flow-crimson` | `#EF4444` / `#DC2626` | Non-veg indicators, destructive confirmations, payment failures |
| `--flow-blue` | `#2563EB` / `#38BDF8` | New intake tickets, table browsing status, auth boundaries |

### Typography & Structural Graphics

- **Type Pairing:** `Plus Jakarta Sans` (`--font-sans`) for crisp editorial headings and UI controls, paired with `JetBrains Mono` (`--font-mono`) with `font-variant-numeric: tabular-nums` and `-0.02em` tracking so live KDS stopwatches, order IDs (`#ORD-204`), and INR currency figures never jitter as digits tick.
- **Architectural Grids & Morphism:** `.architectural-grid` (32px subtle floor grid), `.architectural-grid-fine` (16px detail grid), and `.glass-surface` / `.glass-elevated` translucent overlays anchor interactive floor maps and simulation viewports.

---

## 2. Multi-Tenant Data & State Architecture

### Relational Schema & Tenant Scoping

Built on **Supabase PostgreSQL** (`supabase/COMPLETE_SUPABASE_SCHEMA.sql`), every restaurant outlet is modeled as an isolated tenant linked through `restaurant_members` (`UNIQUE (restaurant_id, user_id)`):

- **Identity & Platform Control:** `profiles`, `invitations`, `password_reset_tokens`, `audit_logs`, `website_content`.
- **Tenant Catalog & Floor:** `restaurants`, `categories`, `menu_items`, `restaurant_tables`, `table_qr_codes`.
- **Commerce & Settlement:** `orders` (`TABLE`, `DELIVERY`, `BULK`), `order_items`, `payments` (`FOOD_ORDER` vs `SUBSCRIPTION`), `service_requests` (`WAITER_CALL`, `CASH_COLLECTION`), `customers`, `subscriptions`, `subscription_plans`.

### 0ms Client Hydration & Hard Route Boundaries

In `lib/hooks/useCurrentShop.ts`, admin navigation avoids repetitive loading spinners through a layered caching strategy:

1. **Instant `sessionStorage` Hydration:** Restores `angadiflow_shop_context` immediately on mount (120-second storage window) paired with a 30-second in-memory singleton cache.
2. **Request Deduplication:** Concurrent hooks share a single `inFlightShopPromise` instead of firing duplicate `/auth` and `profiles` calls.
3. **Founder Platform Hard Boundary:** Any navigation into `/admin/super-admin/*` passes through `isFounderPlatformPath()`, forcibly nullifying active `shop` state so platform telemetry never leaks or blends with an individual restaurant tenant.
4. **Full Auth Purge on Role Switch:** `forcePurgeAllClientAuthState()` sweeps `sessionStorage`, `sb-*`/`angadiflow*` `localStorage` keys, and auth cookies before transitioning between accounts.

### Dual Real-Time Synchronization

On `/admin` and `/admin/orders` (Kitchen KDS), live updates operate through a **hybrid push + fallback model**:
- Primary: Supabase Realtime `postgres_changes` subscribed per `restaurant_id` (`kds_orders_<shopId>`), distinguishing `INSERT` (triggers Web Audio chime), `UPDATE` (removes `COMPLETED`/`CANCELLED` tickets or re-hydrates items), and `DELETE`.
- Fallback: A quiet 14-second background sync ensures dining rooms on spotty Wi-Fi never drift out of sync.

---

## 3. Motion, 3D WebGL & UI Craftsmanship

All animations obey a single motion contract (`lib/motion.ts`) defining `MOTION_TIMINGS` (`100ms`–`12000ms`), `MOTION_EASINGS` (`standard`, `emphasized`, `spring`, `decelerate`), and client capability helpers (`getPrefersReducedMotion()`, `hasFinePointer()`):

- **Three.js 3D Bistro Hero (`components/public/Hero3DScene.tsx`):** Constructs a complete 3D restaurant tabletop using `MeshStandardMaterial` under ACES Filmic tone mapping (`exposure: 1.15`) and a 3-point light rig (ambient, directional shadow key, cool fill, warm rim). A dynamic `512×1024` 2D `<canvas>` texture (`CanvasTexture`) redraws the 3D smartphone screen across 6 operational stages (QR Scan &rarr; Menu &rarr; Kitchen Ticket &rarr; Food Pass &rarr; Direct UPI &rarr; Midnight Ledger), complete with floating harmonic physics (`Math.sin`/`Math.cos`) and pointer drag inspection with `0.95` rotational decay.
- **Sticky Operational Story (`StickyProductStory.tsx`):** Uses Framer Motion `layoutId="activeStoryPill"` spring transitions and `AnimatePresence` to synchronize a 6-step narrative rail with an animated simulation viewport.
- **Tactile Micro-Interactions:**
  - `TiltCard.tsx`: Perspective tilt (`rotateX`/`rotateY`) + radial specular sheen.
  - `CustomCursor.tsx`: Dual-layer cursor with a fixed `#E65D2E` core dot and a `0.18`-lerped outer ring displaying contextual labels (`"Drag 3D"`) over interactive canvases.
  - `AnimatedCounter.tsx`: `IntersectionObserver`-triggered ease-out cubic interpolation formatted in `en-IN` locale (`₹32,450`).
  - Zero-asset **Web Audio API Chime** (`playKitchenChime()` in `app/admin/orders/page.tsx`): Synthesizes a clean D5 &rarr; A5 sine-wave chime on new KDS intake without downloading MP3 files.

---

## 4. Mobile Responsiveness & Dining-Room Ergonomics

- **Zero-App QR Entry (`/t/[token]`, `/delivery/[token]`, `/bulk/[token]`):** Opens directly in Safari/Chrome with thumb-friendly category tabs, Veg/Non-Veg chips, one-tap **Call Waiter** idempotency protection, and a `max-h-[92vh]` bottom `CartDrawer` (`components/customer/CartDrawer.tsx`).
- **Coarse-Pointer Safeguards:** Both `CustomCursor` and `TiltCard` detect `hasFinePointer()` (`(pointer: fine) and (hover: hover)`) so touch devices never suffer stuck hover states or superfluous `mousemove` calculations.
- **Third-Party Checkout Scroll-Lock Recovery:** Mobile payment overlays (Razorpay/Radix dialogs) frequently leave `overflow: hidden` or `data-scroll-locked` stranded on `document.body` upon dismissal or Android back-button cancellation. `forceUnlockDocumentScroll()` (`lib/razorpay/checkout-lifecycle.ts`) deterministically scrubs inline scroll locks and orphaned `.razorpay-*` DOM nodes across all exit paths.
- **Pre-Hydration 6-Language Localization:** Supports `en`, `ta`, `hi`, `te`, `ml`, and `kn` (`lib/i18n/types.ts`). An inline script in `app/layout.tsx` reads `localStorage.getItem("angadiflow_lang")` before first paint to prevent locale flash.
- **Thermal Receipt & Standee `@media print`:** `app/globals.css` hides non-essential UI chrome during `window.print()`, isolating `#printable-receipt` (`380px`) and `#printable-qr-standee` (`480px`) with crisp black-on-white print contrast.

---

## 5. Security, Authorization & Validation Rules

1. **Edge Route Isolation (`middleware.ts`):** Intercepts all `/admin/*` traffic via `@supabase/ssr`. Non-platform users attempting `/admin/super-admin/*` redirect to `/admin`; `TEAM_MEMBER` accounts attempting `/admin` shop routes redirect to `/admin/super-admin`; `/admin/super-admin/team` is strictly locked to `FOUNDER`.
2. **Centralized Server RBAC (`lib/auth/requireAuthorizedShop.ts`):**
   - Resolves identity strictly from Supabase session cookies or Bearer token — never from client `user_id` or `role` fields.
   - Enforces `is_active` status (deactivated accounts get immediate `403`).
   - Enforces **View-Only Team Member** rules: mutating HTTP methods (`POST`, `PUT`, `PATCH`, `DELETE`) on platform routes are automatically rejected with `403`, and `GET` access checks 12 granular permission keys (`lib/constants/permissions.ts`).
   - Verifies tenant membership in `restaurant_members` and logs unauthorized attempts (`UNAUTHORIZED_SHOP_ACCESS_ATTEMPT`) into `audit_logs`.
   - Enforces subscription feature gates (`resolveActivePlanKey()` + `hasFeatureAccess()`) server-side (`403 FEATURE_LOCKED`).
3. **PostgreSQL Row-Level Security (`supabase/COMPLETE_SUPABASE_SCHEMA.sql`):** `SECURITY DEFINER` helpers (`is_super_admin()`, `can_manage_restaurant(rest_id)`) guard tenant data, audit logs, invitations, and password-reset tokens.
4. **Server-Authoritative Order & Payment Verification:**
   - `POST /api/orders` rejects client prices and totals, recomputing item prices, `tax_rate`, `delivery_charge`, and `parcel_charge` from PostgreSQL while verifying `table_id` and `qr_token` ownership.
   - **Strict Dual Gateway Separation:** Food orders exclusively run through **Cashfree PG** (`verifyCashfreeWebhookSignature()` using `crypto.timingSafeEqual` over `HMAC-SHA256(timestamp + rawBody)`, plus S2S status verification and amount tolerance checks); SaaS subscriptions exclusively run through **Razorpay**, whose webhook explicitly ignores any `FOOD_ORDER` payload.
5. **Input Validation & Anti-Abuse:** All forms and mutations validate via **Zod** (`lib/validations/index.ts`). Public endpoints like `/api/demo-request` combine sliding-window IP rate limiting (`lib/security/rateLimit.ts`), a hidden `hp_company` honeypot field, and a 2-minute duplicate submission guard.

---

## 6. Performance Optimizations (Problem &rarr; Fix)

| Performance Problem | Root Cause | Architectural Fix | Code Location |
| :--- | :--- | :--- | :--- |
| **Slow public landing TTFB on cold starts** | Querying partner restaurants & team CMS dynamically on every `/` request | Enabled Next.js **ISR (`revalidate = 300`)** with parallel `Promise.all` fetching and filtered showcase index `idx_restaurants_public_showcase` | `app/(public)/page.tsx`, `supabase/COMPLETE_SUPABASE_SCHEMA.sql` |
| **Bloated initial JS bundle on landing page** | Three.js, Recharts, and `canvas-confetti` bundled eagerly into initial route chunk | Wrapped `Hero3DScene`, `HorizontalWorkflow`, `InteractiveFloorPlan`, `LivePaymentSimulator`, `AnalyticsShowcase`, and `StickyProductStory` in `next/dynamic(..., { ssr: false })` + `optimizePackageImports` | `components/public/LandingPageView.tsx`, `next.config.mjs` |
| **High-DPI GPU drain in 3D Hero** | Unbounded `devicePixelRatio` (3x–4x) and background animation on reduced-motion devices | Clamped WebGL renderer `setPixelRatio(Math.min(window.devicePixelRatio, 2))`, swapped to static fallback under `prefers-reduced-motion`, and used lightweight `CanvasTexture` redraws only when `activeStage` changes | `components/public/Hero3DScene.tsx`, `lib/motion.ts` |
| **Duplicate auth/shop fetches across admin tabs** | Multiple mounted components reading current shop and profile independently | Implemented `sessionStorage` 0ms initial cache, 30s in-memory singleton (`globalShopCache`), and `inFlightShopPromise` deduplication | `lib/hooks/useCurrentShop.ts` |
| **Double orders or duplicate payment writes on unstable mobile networks** | Users tapping Checkout twice or Cashfree webhook racing with browser return redirect | Added client `idempotency_key` + server `inFlightOrderCreations` / `inFlightVerifications` Maps + DB `[IDEMPOTENCY:...]` check + KDS status non-regression guard | `app/api/orders/route.ts`, `lib/cashfree/index.ts`, `app/api/subscriptions/verify/route.ts` |
| **Locale flash on first render** | Language preference read inside React `useEffect` after SSR HTML painted | Added tiny inline `<script>` in `<head>` setting `document.documentElement.lang` from `localStorage` before hydration | `app/layout.tsx` |
| **Unoptimized image payload & static caching** | Default PNG assets and uncached static responses | Configured `AVIF`/`WebP` image negotiation (`minimumCacheTTL: 2592000`) and immutable `max-age=31536000` response headers for static assets | `next.config.mjs` |
