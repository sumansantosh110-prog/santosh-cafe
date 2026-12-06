# Santoshcafe — Phase 1: UI/UX Design System, Wireframes & Component Specification

> **Status:** Phase 1 Deliverable (awaiting owner/user review before Phase 2)  
> **Creative Direction:** Dark Luxury / Artisanal Espresso House  
> **Note:** All sample copy, prices, and hours in wireframes/prototypes are `[DEMO DATA]` until owner inputs are provided. 3D regions reserve explicit slots for the downloaded `.glb` assets once supplied.

---

## 1. Visual Identity & Colour System

### 1.1 Semantic Palette Tokens

| Token Name | Hex | Usage | Contrast Target (vs text) |
|---|---|---|---|
| `--bg-void` | `#0B0705` | Deepest canvas background, 3D hero backdrop | ≥ 14:1 with `--text-cream` |
| `--bg-espresso` | `#160F0B` | Primary page sections, alternating surface | ≥ 12:1 with `--text-cream` |
| `--bg-roast` | `#231812` | Cards, drawers, modals, elevated panels | ≥ 10:1 with `--text-cream` |
| `--bg-crema-tint` | `#2E2018` | Hover states, active pills, input surfaces | — |
| `--accent-caramel` | `#C88A4B` | Secondary CTAs, highlights, price accents | ≥ 4.8:1 on `--bg-void` |
| `--accent-gold` | `#D8B46E` | Primary CTAs, active borders, luxury badges | ≥ 7.2:1 on `--bg-void` |
| `--accent-gold-hover` | `#E6C98C` | Button hover / focus ring | — |
| `--text-cream` | `#F6EFE6` | Primary headings & body text | — |
| `--text-oat` | `#CBBBAE` | Secondary descriptions, metadata | ≥ 7:1 on `--bg-espresso` |
| `--text-muted` | `#8F7E72` | Placeholders, disabled labels, captions | ≥ 4.5:1 on `--bg-void` |
| `--border-subtle` | `rgba(216, 180, 110, 0.16)` | Card & section hairline dividers | — |
| `--border-strong` | `rgba(216, 180, 110, 0.42)` | Focus rings & selected states | — |
| `--status-success` | `#5B9A74` | Confirmed order / reservation, available | — |
| `--status-warning` | `#D99B43` | Pending payment / pending approval | — |
| `--status-danger` | `#C95B5B` | Unavailable, payment failed, error | — |

### 1.2 Lighting & Material Mood (for 3D & UI Surfaces)
- **Surfaces:** Matte roasted ceramic, brushed warm brass, dark walnut grain, smoked glass (`backdrop-filter: blur(14px)` with `rgba(22, 15, 11, 0.78)`).
- **Lighting:** Warm key light (`#FFCF96`), subtle rim light (`#D8B46E`) to separate dark models from `#0B0705` backgrounds, soft ambient bounce (`#3D271C`).

---

## 2. Typography System

- **Display / Editorial Headings:** `'Cormorant Garamond'` (weights `500`, `600`, `700`; fallback `Georgia, serif`) — high-contrast editorial serifs for café storytelling and hero titles.
- **UI / Commerce / Body:** `'Plus Jakarta Sans'` (weights `400`, `500`, `600`, `700`; fallback `system-ui, sans-serif`) — crisp legibility for INR pricing, modifiers, cart totals, and admin tables.
- **Tabular Numerals:** `font-variant-numeric: tabular-nums` enforced on all `₹` prices, cart counts, order numbers, and admin KPIs.

| Scale Role | Font | Desktop Size | Mobile Size | Line Height | Tracking |
|---|---|---|---|---|---|
| Hero Display (`H1`) | Cormorant Garamond | `4.5rem` (72px) | `2.625rem` (42px) | `1.02` | `-0.02em` |
| Section Title (`H2`) | Cormorant Garamond | `2.75rem` (44px) | `1.875rem` (30px) | `1.10` | `-0.015em` |
| Card / Subheading (`H3`) | Cormorant Garamond | `1.5rem` (24px) | `1.25rem` (20px) | `1.22` | `0` |
| Body Lead | Plus Jakarta Sans | `1.125rem` (18px) | `1rem` (16px) | `1.6` | `0` |
| Body Default | Plus Jakarta Sans | `1rem` (16px) | `0.9375rem` (15px) | `1.6` | `0` |
| UI Label / Eyebrow | Plus Jakarta Sans | `0.75rem` (12px) | `0.75rem` (12px) | `1.2` | `0.18em` (uppercase) |

---

## 3. Responsive Breakpoints & Layout Grid

| Viewport Tier | Width Range | Grid Columns | Container Max | 3D & Navigation Strategy |
|---|---|---|---|---|
| **Mobile** | `320px – 639px` | 4 cols (`16px` gutter) | `100%` (`16px` pad) | Bottom sticky action bar (Menu / Cart / Reserve), simplified/poster-backed hero 3D (DPR ≤ 1.5), tap-only interactions (no hover dependence). |
| **Tablet** | `640px – 1023px` | 8 cols (`20px` gutter) | `720px – 920px` | Slide-over nav drawer, 2-col menu grid, lazy-loaded 3D with static fallback toggle. |
| **Laptop / Desktop** | `1024px – 1439px` | 12 cols (`24px` gutter) | `1200px` | Full sticky header, split hero (editorial left + 3D centerpiece right/center), 3-col menu grid. |
| **Large Desktop** | `1440px+` | 12 cols (`28px` gutter) | `1360px` | Expanded 3D canvas headroom, persistent Cart Drawer without layout shift. |

### Accessibility & Motion Rules
- Minimum interactive target size: `44px × 44px` on all buttons, category pills, quantity steppers, and slot chips.
- `prefers-reduced-motion: reduce`: disables floating/scroll-scrubbed 3D camera motion and continuous steam loops; renders clean static framing.
- **2D / WebGL-Off Resilience:** Every 3D viewport wraps in an `ErrorBoundary` + WebGL capability detector and swaps seamlessly to a high-resolution poster image without blocking Menu, Cart, Checkout, or Reservations.

---

## 4. Wireframes (Desktop & Mobile)

### 4.1 Global Navigation & Cart Shell

```text
DESKTOP HEADER (sticky, 72px, blurred espresso glass)
+------------------------------------------------------------------------+
| [LOGO] SANTOSHCAFE    Story   Menu   Experience   Explore   Contact    |
|                                       [Reserve Table]  [Cart (2)]      |
+------------------------------------------------------------------------+

MOBILE HEADER (60px) + BOTTOM BAR (56px, safe-area aware)
+----------------------------------+
| [=]   SANTOSHCAFE       [Cart 2] |
+----------------------------------+
| ... Page Content ...             |
+----------------------------------+
| [Menu]   [Reserve]   [Order Now] |
+----------------------------------+
```

### 4.2 Homepage Hero & Brand Story

```text
DESKTOP HERO (100svh, dark void #0B0705 + radial warm amber glow)
+------------------------------------------------------------------------+
|  CRAFTED IN SMALL BATCHES · [CITY DEMO]                                |
|                                                                        |
|  Where Roasted Craft          +-------------------------------------+  |
|  Meets Quiet Luxury.          |   [3D SLOT: hero-cup.glb]           |  |
|                               |   - Pointer tilt / slow float       |  |
|  Single-origin pours, slow    |   - Animated steam + floating beans |  |
|  brews & warm plates.         |   - Fallback: Hero cup photography  |  |
|                               +-------------------------------------+  |
|  [ Order Now ]  [ Explore Menu ]                                       |
|  [ Reserve a Table → ]                                                 |
+------------------------------------------------------------------------+

BRAND STORY (2-column asymmetric split, scroll-reveal)
+----------------------------------+-------------------------------------+
| [Real Café Interior Photo]       | OUR PHILOSOPHY                      |
| (Fallback/supplement to 3D)      | Roasted Daily. Poured Slowly.       |
|                                  | - Origin & beans narrative          |
|                                  | - Brewing craft highlights          |
+----------------------------------+-------------------------------------+
```

### 4.3 Interactive Menu & Product Customizer

```text
MENU CONTROLS
[ Search espresso, croissant, matcha... ]
[All] [Coffee] [Cold Beverages] [Tea] [Snacks] [Desserts] [Food] [Signature]

PRODUCT GRID (Desktop 3-col / Tablet 2-col / Mobile 1-col)
+-----------------------------+  +-----------------------------+
| [2D Photo / Optional 3D]    |  | [2D Photo / Optional 3D]    |
| SIGNATURE                   |  | SOLD OUT (disabled CTA)     |
| Caramel Gold Latte          |  | Classic Butter Croissant    |
| Double shot, house caramel  |  | Laminated French butter     |
| ₹280            [Customize] |  | ₹190          [Unavailable] |
+-----------------------------+  +-----------------------------+

PRODUCT CUSTOMIZER MODAL / MOBILE SHEET
+------------------------------------------+
| Caramel Gold Latte                 [X]   |
| Base: ₹280                               |
| Size (Required): (•) Regular  ( ) Large  |
| Milk:            (•) Whole    ( ) Oat +₹50|
| Add-ons:         [ ] Extra Espresso +₹60 |
| Qty: [-] 1 [+]   [ Add to Cart · ₹330 ]  |
+------------------------------------------+
```

### 4.4 3D Coffee Experience & Explore the Café

```text
3D COFFEE EXPERIENCE (GSAP ScrollTrigger narrative)
+------------------------------------------------------------------------+
| [Left: 3 Sticky Story Steps]   | [Right: 3D SLOT: espresso-machine.glb]|
| 01. Precision Grind            |  - Scroll drives camera & pour clip   |
| 02. 9-Bar Extraction           |  - Toggle: Pause Motion / 2D View     |
| 03. Velvety Crema Finish       |                                       |
+------------------------------------------------------------------------+

EXPLORE THE CAFÉ (Lazy-loaded interactive viewer)
+------------------------------------------------------------------------+
| [3D SLOT: cafe-interior.glb]                                           |
| Controls: [Bar View] [Lounge] [Patio] [Reset Camera] [Zoom +/-]        |
| Fallback: Curated 4-photo café gallery if model/WebGL unavailable      |
+------------------------------------------------------------------------+
```

### 4.5 Cart, Checkout, Reservations & Admin Wireframes

- **Cart & Checkout (2D-first for speed & reliability):**
  - Slide-over Cart Drawer → Fulfilment selector (`Pickup` vs `Delivery` + serviceable zone check) → Coupon code input → Customer contact & address → Server-calculated breakdown (`Subtotal`, `Discount`, `GST`, `Delivery Fee`, `Total in ₹`) → Razorpay Checkout → Live Order Status Tracker (`PENDING_PAYMENT` → `PAID` → `ACCEPTED` → `PREPARING` → `READY` → `OUT_FOR_DELIVERY` → `COMPLETED`).
- **Table Reservations (`/reserve`):**
  - Date picker → Party size (`1–12+`) → Live available time slot chips (queried from server capacity) → Contact details → Instant/Pending confirmation reference + cancel flow.
- **Owner Admin Dashboard (`/admin`):**
  - Sidebar navigation: `Overview` | `Orders` | `Products & Categories` | `Reservations` | `Delivery & Coupons` | `Settings` | `Audit Logs` (zero 3D overhead; optimized for rapid kitchen/counter operations).

---

## 5. Interactive Phase 1 Prototype

Open [phase1-prototype.html](file:///c:/Users/ranesh/OneDrive/Desktop/santosh%20cafe/docs/phase1-prototype.html) directly in any browser to inspect and interact with:
- Full Dark Luxury token palette, typography pairing, and responsive desktop/mobile layout
- Interactive category filtering, search, product customization modal, and live cart calculation (`[DEMO DATA]`)
- Explicit 3D asset placeholder frames with WebGL-off / Reduced-motion toggle simulation
- Interactive reservation slot selector & admin preview tab
