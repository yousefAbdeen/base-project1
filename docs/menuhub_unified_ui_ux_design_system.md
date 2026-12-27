# UI/UX Design System & Guidelines: MENUHUB

**Scope:** Unified Design Language for **Next.js (Customer QR Menu)** and **React (Admin & Staff Dashboards)**  
**Primary Brand Color:** Fresh Emerald Green  
**UX Goal:** Effortless, fast, error-proof, and visually cohesive across mobile phones, tablets, and desktop screens.

---

## 1. Core UX Principles

1. **Zero-Friction Ordering (Customer):** Customers scan a QR code and browse immediately—no login, no app install, and no cluttered popups. Checkout takes **3 taps or fewer** from the cart.
2. **Speed Over Decoration (Staff):** Kitchen, Cashier, and Waiter interfaces prioritize high readability, large touch targets, and instant status recognition under busy restaurant lighting and rush hours.
3. **One Visual Language:** Both the public QR menu and staff dashboards share the same green brand palette, typography, spacing scale, button shapes, and status badge colors so the product feels unified.
4. **Clear Feedback & Error Prevention:** Every action (adding an item, toggling availability, confirming an order, recording a payment) gives immediate visual feedback (toast, optimistic state, or confirmation prompt for destructive actions).
5. **Mobile-First, Responsive Everywhere:**
   * **Customer QR Menu:** Designed for 360px–430px phones (thumb-friendly bottom navigation & sticky cart bar).
   * **Waiter & Kitchen:** Optimized for tablets (768px–1024px) in portrait or landscape.
   * **Owner & Cashier:** Optimized for tablets and desktops (1024px–1440px+).

---

## 2. Color System (Unified Green Palette)

Green conveys freshness, trust, food quality, and clear forward action. Neutral slate grays keep the UI calm and readable so food photography and active order alerts stand out.

### Brand & Action Colors (Green)
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `--color-primary-600` | `#059669` | Primary buttons, active tabs, selected states, key CTAs |
| `--color-primary-700` | `#047857` | Hover/pressed state for primary buttons |
| `--color-primary-500` | `#10B981` | Brand highlights, success indicators, active toggles |
| `--color-primary-100` | `#D1FAE5` | Subtle badges, active menu chips, soft selection backgrounds |
| `--color-primary-50` | `#ECFDF5` | Light card highlights, confirmation banners |

### Neutral Surfaces & Text
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `--color-bg` | `#F8FAFC` | Main app background (soft off-white) |
| `--color-surface` | `#FFFFFF` | Cards, modals, drawers, table rows |
| `--color-border` | `#E2E8F0` | Dividers, input borders, card outlines |
| `--color-text-primary` | `#0F172A` | Headings, prices, critical ticket details |
| `--color-text-secondary` | `#475569` | Item descriptions, metadata, table subtitles |
| `--color-text-muted` | `#94A3B8` | Placeholders, disabled labels |

### Semantic Order & Status Colors
Consistent across **Customer Status**, **Cashier**, **Kitchen (KDS)**, and **Waiter** views:

| Status / State | Background | Text / Icon | Hex Accent |
| :--- | :--- | :--- | :--- |
| **Available / Ready / Completed / Paid** | `#D1FAE5` | `#065F46` | `#10B981` (Emerald) |
| **Pending Confirmation / Bill Requested** | `#FEF3C7` | `#92400E` | `#F59E0B` (Amber) |
| **Confirmed / Preparing** | `#DBEAFE` | `#1E40AF` | `#3B82F6` (Blue) |
| **Cancelled / Out of Stock / Error** | `#FEE2E2` | `#991B1B` | `#EF4444` (Red) |

---

## 3. Typography & Spacing

* **Primary Font:** `Inter` (English/Latin) paired with `Cairo` or `Tajawal` if RTL/Arabic is enabled later.
* **Numbers & Prices:** Always use `font-variant-numeric: tabular-nums;` so prices, quantities, and order totals align cleanly in columns and receipts.
* **Scale:**
  * Page Title: `24px / 700` (Mobile: `20px / 700`)
  * Section / Category Header: `18px / 600`
  * Card Title / Item Name: `16px / 600`
  * Body / Description: `14px / 400`
  * Badge / Caption / Timestamp: `12px / 500`
* **Spacing Grid:** Strict `4px` base unit (`4, 8, 12, 16, 20, 24, 32px`).
* **Border Radius:**
  * Buttons & Inputs: `10px`
  * Cards & Tickets: `14px`
  * Modals & Bottom Drawers: `18px`
  * Status Pills / Chips: `9999px` (full pill)

---

## 4. Shared Component Standards (Tailwind CSS)

* **Buttons:**
  * Minimum height: **`44px`** (touch-friendly for phones and tablets).
  * **Primary:** Solid `#059669` background, white text, subtle press scale.
  * **Secondary:** White background, `#E2E8F0` border, `#0F172A` text.
  * **Destructive:** `#EF4444` only for irreversible actions (cancel order, deactivate item).
* **Cards:** White surface, `1px solid #E2E8F0` border, soft shadow (`0 1px 3px rgba(0,0,0,0.04)`), clean `16px` internal padding.
* **Status Badges:** Soft tinted background + darker high-contrast text + small leading dot/icon (never rely on color alone for accessibility).
* **Empty States:** Clear icon, short helpful sentence, and one primary green action (e.g., *"No active orders yet — new QR orders will appear here automatically"*).
* **Loading States:** Use subtle skeleton loaders matching card shapes instead of blocking full-screen spinners.

---

## 5. Role-by-Role UX & Layout Blueprints

### A. Customer QR Menu (`Next.js` — Mobile-First)
* **Top Header:** Clean white bar showing Restaurant Name, **Table Badge** (e.g., `Table T-05` in soft green), and subtle branding.
* **Category Navigation:** Sticky horizontal scrollable pill bar. Active category uses `#059669` fill with white text.
* **Menu Item Card:** Horizontal layout — square rounded food thumbnail on one side, Item Name, short 2-line description, bold price, and a prominent green `+` / `Add` button. Out-of-stock items are cleanly muted or hidden.
* **Item Detail Bottom Sheet:** Opens on tap with larger image, optional item-level note input (*"e.g., no onions, allergy info"*), quantity stepper (`- 1 +`), and full-width green `Add to Cart` button.
* **Sticky Bottom Cart Bar:** Floats above the bottom edge whenever the cart has items, showing item count, subtotal, and `View Cart →`.
* **Order Confirmation Screen:** Calm green success banner, bold Order Number (`A-0042`), status badge, and optional `Request Bill` button (`Should Have`).

### B. Owner Dashboard (`React` — Menu, Tables & Summary)
* **Sidebar / Navigation:** Clean light sidebar with green active indicator: *Menu*, *Tables & QR*, *Staff*, *Daily Summary*.
* **Menu Management:**
  * Drag/sort-friendly list grouped by category.
  * **Instant Availability Toggle Switch** (Green = In Stock, Gray/Red = Out of Stock) accessible right on every row with zero extra clicks.
* **Tables & QR View:** Card grid showing Table Code (`T-01`), Seat count, Live Status badge, QR preview, and `Rotate QR` action.
* **Daily Summary:** 3–4 clean KPI cards (Total Orders, Cancelled, Cash Revenue, Card/Transfer Revenue) with generous white space.

### C. Cashier View (`React` — Fast Confirmation & Settlement)
* **Two-Column Split Layout:**
  * **Left Column (Action Queue):** Tabs for `Pending Confirmation`, `Ready to Settle`, and `Bill Requested` (amber badge counter).
  * **Right Column (Selected Order Panel):** Large ticket header (`Table T-05 · Order #A-0042`), itemized snapshot list, notes highlighted, bold total, and clear action buttons (`Confirm Order` in `#059669`, `Record Payment`, `Close Table`).
* **Payment Modal:** Simple 3-button method selector (`Cash`, `Card Terminal`, `Transfer`) with large touch targets and instant confirmation.

### D. Kitchen Display View — KDS (`React` — High-Readability Tablet)
* **Card Grid Layout:** Clean Kanban-like columns or card grid ordered oldest-first so no ticket is forgotten.
* **Ticket Card:**
  * Header with Table Code, Order Number, and elapsed timer (turns amber after 10 min, red after 20 min).
  * **Large Item Quantities** (`2x Classic Burger`) with item notes highlighted in a soft amber box (`Note: No onions`) so chefs never miss allergies.
  * Single full-width primary button at the bottom of each card: `Start Preparing` → `Mark Ready`.

### E. Waiter View (`React` — Mobile/Tablet Floor Companion)
* **Top Priority Strip:** Highlights **Ready to Serve** orders at the very top with a soft green glow and table number for instant pickup.
* **Floor Table Grid:** Visual cards for each table color-coded by status (`Available`, `Occupied`, `Bill Requested`).
* **One-Tap Action:** Marking a ready order as `Served` takes a single tap on the card.

---

## 6. Accessibility & Quality Checklist

* **Color Contrast:** All text/button pairings meet WCAG AA contrast (at least `4.5:1`; `#059669` / `#047857` paired with crisp white `#FFFFFF` text).
* **Touch Targets:** Minimum `44×44px` on all interactive controls for fast tablet and mobile usage.
* **Confirmation Safeguards:** Destructive actions (`Cancel Order`, `Rotate QR`, `Disable Item`) require a clear 1-step confirmation dialog.
* **No Hidden Notes:** Customer allergy/modification notes must always remain visible in both Cashier and Kitchen views without requiring extra clicks to expand.