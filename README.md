<div align="center">

<!-- Animated Wave Hero Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0C0D0E,50:1B1E21,100:E65D2E&height=240&section=header&text=AngadiFlow&fontSize=58&fontColor=FAFAF9&fontAlignY=38&desc=One%20QR.%20Complete%20Restaurant%20Control.&descAlignY=58&descSize=18&animation=fadeIn" width="100%" alt="AngadiFlow Animated Hero Banner" />

<!-- Live Animated Typing Subtitle -->
<a href="https://angadiflow.in">
  <img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=900&color=E65D2E&center=true&vCenter=true&width=760&lines=Three.js+3D+Bistro+Scene+%26+Interactive+Floor+Plan;Zero-App+Table+QR+Ordering+%2B+Realtime+Kitchen+KDS;Dual+Payment+Engine%3A+Cashfree+UPI+%26+Razorpay+SaaS;Multi-Tenant+Supabase+RLS+%26+6-Language+i18n" alt="AngadiFlow Core Engineering Highlights" />
</a>

<br />

<!-- Shields.io For-The-Badge Row -->
<p>
  <a href="https://angadiflow.in" target="_blank">
    <img src="https://img.shields.io/badge/LIVE_DEMO-ANGADIFLOW.IN-E65D2E?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/Next.js_14-App_Router-0F172A?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 14" />
  <img src="https://img.shields.io/badge/TypeScript-5.6-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-Flowspace-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Three.js-WebGL_3D-0C0D0E?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Supabase-Postgres_+_RLS-10B981?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Cashfree_PG-UPI_Orders-F59E0B?style=for-the-badge&logo=cashapp&logoColor=white" alt="Cashfree PG" />
  <img src="https://img.shields.io/badge/Razorpay-SaaS_Billing-2563EB?style=for-the-badge&logo=razorpay&logoColor=white" alt="Razorpay" />
</p>

<!-- Quick-Jump Navigation Links -->
<p>
  <a href="#live-walkthrough"><strong>Live Walkthrough</strong></a> &bull;
  <a href="#system-architecture"><strong>System Architecture</strong></a> &bull;
  <a href="#features"><strong>Features</strong></a> &bull;
  <a href="#making-of-blueprint"><strong>Making-Of Blueprint</strong></a>
</p>

</div>

---

## Executive Summary

**AngadiFlow** is a multi-tenant restaurant operating system built to unify **zero-app customer QR ordering**, **live Kitchen Display Systems (KDS)**, **table turnover floor mapping**, **dual payment orchestration (Cashfree UPI for diners + Razorpay for SaaS subscriptions)**, and **automated GST/revenue intelligence** into one synchronized cloud platform.

> **Case-Study Scope:** This repository is a standalone, public-ready architectural case study. All environment credentials, database connection URIs, payment secrets, and proprietary production source files are intentionally excluded.

---

<h2 id="live-walkthrough">Live Walkthrough</h2>

> **Drop-In Walkthrough Asset:** Record a 20–40 second 60fps MP4/GIF walkthrough of the 3D Hero, Floor Plan status cycling, Cashfree UPI simulator, and `/t/agf_table_01_demo` QR ordering flow, then save it as `./assets/demo.gif` to activate the live preview below.

<div align="center">
  <img src="./assets/demo.gif" width="100%" alt="AngadiFlow Interactive Walkthrough Preview — Drop your recorded walkthrough at ./assets/demo.gif" />
</div>

<p align="center">
  <sub>Recommended capture flow: <code>/</code> (3D Bistro drag + 6 stages) &rarr; <code>/#tables</code> (status cycle) &rarr; <code>/#payments</code> (UPI simulation) &rarr; <code>/t/agf_table_01_demo</code> (QR cart &amp; tracker).</sub>
</p>

---

<h2 id="system-architecture">System Architecture</h2>

AngadiFlow separates **public SSR/ISR rendering**, **server-authoritative order pricing**, **two isolated payment gateways**, and **multi-tenant Supabase PostgreSQL + Realtime**:

<div align="center">
  <img src="./assets/architecture.svg" width="100%" alt="AngadiFlow Animated 60fps System Architecture Diagram" />
</div>

<br />

<details>
<summary><strong>Core Engineering Pillars — Security, Data Flow, Performance, Mobile UX &amp; Deployment (Click to Expand)</strong></summary>

<br />

| Engineering Pillar | Architectural Implementation | Codebase Anchor |
| :--- | :--- | :--- |
| **Security & Tenant Isolation** | Edge RBAC middleware (`middleware.ts`) + centralized `requireAuthorizedShop()` guard enforcing 3-tier authority (`FOUNDER`, view-only `TEAM_MEMBER` across 12 granular permissions, and tenant `SHOP_OWNER`/`STAFF`), backed by PostgreSQL `SECURITY DEFINER` RLS helpers, Zod validation, and sliding-window rate limiting. | `middleware.ts`, `lib/auth/requireAuthorizedShop.ts`, `supabase/COMPLETE_SUPABASE_SCHEMA.sql` |
| **State & Data Flow** | Client session hydration via `sessionStorage` + module singleton (`useCurrentShop`) with a hard Founder platform boundary (`/admin/super-admin` clears active shop context), paired with server-authoritative price/tax calculation and `inFlightOrderCreations` idempotency deduplication. | `lib/hooks/useCurrentShop.ts`, `app/api/orders/route.ts`, `lib/db/index.ts` |
| **Dual Payment Architecture** | Strict gateway separation: **Cashfree PG** exclusively powers customer food orders (`/api/payments/cashfree/*`) with timing-safe HMAC-SHA256 webhooks and S2S verification; **Razorpay** exclusively powers restaurant SaaS plans (`/api/subscriptions/*`, `/api/webhooks/razorpay`) and explicitly rejects food-order payloads. | `lib/cashfree/index.ts`, `app/api/webhooks/razorpay/route.ts`, `lib/subscriptions/config.ts` |
| **Performance Engineering** | Public landing route uses Next.js ISR (`revalidate = 300`), heavy interactive modules (`Hero3DScene`, `LivePaymentSimulator`, `AnalyticsShowcase`) load via `next/dynamic` (`ssr: false`), WebGL pixel ratio is clamped to `Math.min(devicePixelRatio, 2)`, and `next.config.mjs` enables `optimizePackageImports` + immutable asset caching. | `app/(public)/page.tsx`, `components/public/LandingPageView.tsx`, `next.config.mjs` |
| **Mobile & Dining UX** | Zero-app mobile QR routes (`/t/[token]`, `/delivery/[token]`, `/bulk/[token]`), touch-friendly bottom `CartDrawer`, `forceUnlockDocumentScroll()` recovery after third-party payment iframes, synthesized Web Audio KDS chimes, and 6-language i18n (`en`, `ta`, `hi`, `te`, `ml`, `kn`). | `app/(customer)/t/[token]/page.tsx`, `components/customer/CartDrawer.tsx`, `lib/razorpay/checkout-lifecycle.ts`, `lib/i18n/` |
| **Deployment & Observability** | Deployed on **Vercel** (`https://angadiflow.in`) with GitHub Actions CI (`npm ci` + `npm run build` type/build check), HSTS/CSP security headers, `/api/health` schema & auth probe, and Founder audit logging. | `.github/workflows/ci.yml`, `next.config.mjs`, `app/api/health/route.ts` |

</details>

---

<h2 id="features">Features &amp; Interface Gallery</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="./screenshots/01-hero-3d-desktop.png">
        <img src="./screenshots/01-hero-3d-desktop.png" width="100%" alt="01. 3D Interactive Bistro Hero" />
      </a>
      <br />
      <strong>01. Interactive 3D Bistro Hero (Desktop)</strong><br />
      <sub>Custom Three.js WebGL tabletop with dynamic 2D canvas-textured smartphone cycling through all 6 dining stages, acrylic QR standee, KDS ticket, and brass waiter bell.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="./screenshots/02-workflow-operations-desktop.png">
        <img src="./screenshots/02-workflow-operations-desktop.png" width="100%" alt="02. Horizontal Workflow & Diner/Kitchen Operations" />
      </a>
      <br />
      <strong>02. Connected 6-Stage Workflow Reel</strong><br />
      <sub>Snap-scroll horizontal pipeline illustrating every handoff from Table Standee QR Scan and Digital Menu to Encrypted Ticket, Kitchen KDS Pass, Direct UPI, and Daily Ledger.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./screenshots/03-floor-plan-simulator-desktop.png">
        <img src="./screenshots/03-floor-plan-simulator-desktop.png" width="100%" alt="03. Interactive Dining Room Floor Plan" />
      </a>
      <br />
      <strong>03. Real-Time Dining Floor Map Simulator</strong><br />
      <sub>Click-to-advance table architecture tracking Available, Browsing, Preparing, Plated, and Bill Requested states alongside a 3D TiltCard Live Table Dossier.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="./screenshots/04-payment-simulator-desktop.png">
        <img src="./screenshots/04-payment-simulator-desktop.png" width="100%" alt="04. Live Cashfree UPI Simulator" />
      </a>
      <br />
      <strong>04. Cashfree UPI &amp; Settlement Simulator</strong><br />
      <sub>Interactive checkout sandbox demonstrating webhook state verification, confetti confirmation, and real-time revenue reconciliation with 0% food commission.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./screenshots/05-analytics-velocity-desktop.png">
        <img src="./screenshots/05-analytics-velocity-desktop.png" width="100%" alt="05. Restaurant Intelligence & Hourly Velocity" />
      </a>
      <br />
      <strong>05. Restaurant Intelligence &amp; Velocity</strong><br />
      <sub>Viewport-triggered AnimatedCounter KPIs, Framer Motion hourly rush histogram highlighting 13:00 and 21:00 peaks, category bars, and Cashfree vs Cash Desk mix.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="./screenshots/06-sticky-product-story-desktop.png">
        <img src="./screenshots/06-sticky-product-story-desktop.png" width="100%" alt="06. Sticky Operational Story Sequence" />
      </a>
      <br />
      <strong>06. Sticky Operational Story Sequence</strong><br />
      <sub>Two-column interactive walkthrough with shared-layout Saffron rail transitions, play/pause controls, and synchronized simulation viewport for Order #1042.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./screenshots/07-customer-qr-menu-mobile.png">
        <img src="./screenshots/07-customer-qr-menu-mobile.png" width="100%" alt="07. Mobile Customer QR Menu" />
      </a>
      <br />
      <strong>07. Zero-App Diner QR Menu (Mobile 390px)</strong><br />
      <sub>Flowspace Basalt mobile dining experience at <code>/t/[token]</code> with instant Veg/Non-Veg filtering, 6-language switcher, one-tap Waiter Summon, and bottom CartDrawer.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="./screenshots/08-order-tracker-mobile.png">
        <img src="./screenshots/08-order-tracker-mobile.png" width="100%" alt="08. Mobile Live Order Tracker & Receipt" />
      </a>
      <br />
      <strong>08. Live Order Tracker &amp; Bill (Mobile 390px)</strong><br />
      <sub>Real-time status polling, celebratory confirmation confetti, S2S Cashfree payment re-verification trigger, and printable GST receipt view.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <sub>Additional captures stored in <code>./screenshots/</code>: <a href="./screenshots/09-role-aware-login-desktop.png">09. Two-Step Role-Aware Auth Portal</a> &bull; <a href="./screenshots/10-hero-responsive-mobile.png">10. Mobile Responsive Hero &amp; Drawer</a></sub>
</p>

---

<h2 id="making-of-blueprint">Making-Of Blueprint</h2>

Explore the complete engineering documentation behind **AngadiFlow**:

| Document | Contents &amp; Engineering Depth |
| :--- | :--- |
| **[HOW-WE-MADE.md](./HOW-WE-MADE.md)** | Design tokens (Flowspace Light &amp; Basalt), multi-tenant auth &amp; state architecture, Three.js + Framer Motion craftsmanship, mobile scroll-lock recovery, security &amp; RLS rules, and a Problem &rarr; Fix performance table. |
| **[PROMPTS.md](./PROMPTS.md)** | Clean, layer-by-layer AI engineering playbook: Architectural Brief (Phase 0) &rarr; Public 3D &amp; Interactive Modules &rarr; Diner QR &amp; KDS &rarr; Dual Gateways &amp; Founder RBAC &rarr; Security &amp; Mobile Refinement Rounds. |
| **[PSEUDOCODE.md](./PSEUDOCODE.md)** | Plain-language algorithmic breakdowns for 7 core systems: 3-Tier RBAC Guard, Server-Authoritative Order Pricing &amp; Idempotency, Cashfree HMAC &amp; KDS Non-Regression, Plan Entitlement Resolver, Realtime KDS Chime Loop, Timezone Revenue Engine, and Scroll-Lock Recovery. |
| **[GIT_PUBLISH_COMMANDS.txt](./GIT_PUBLISH_COMMANDS.txt)** | Desktop + mobile screenshot verification checklist and exact copy-paste `git init` &rarr; `git push` commands to publish this standalone portfolio case study. |

---

<div align="center">

<!-- Animated Footer Wave -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:E65D2E,50:1B1E21,100:0C0D0E&height=120&section=footer&text=Built%20for%20Fast%20Dining%20Rooms%20%E2%80%A2%20Zero%20Food%20Commissions&fontSize=15&fontColor=FAFAF9&fontAlignY=70" width="100%" alt="AngadiFlow Animated Footer Banner" />

</div>
