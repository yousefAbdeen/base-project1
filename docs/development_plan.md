# Development Plan: MENUHUB (3-Week MVP Pilot)

**Goal:** Deliver a pilot-ready multi-tenant QR menu and restaurant order management SaaS in **3 weeks** using **Laravel**, **React**, **Next.js**, and **MySQL 8.x**.  
**Source Documents:** `Product-overview.md`, `product-analysis.md`, `MVP-Scope.md`, `System-architecute.md`, `database.md`, `api.md`, `uiux.md`.

---

## Priority Legend
* **P0 (Critical):** Must Have — blocks the 3-week pilot launch.
* **P1 (High):** Should Have — high operational value; complete in Week 3 if time permits.
* **P2 (Normal):** Nice to Have — polish/UX enhancement within MVP boundaries.

---

## 1. Database Tasks (MySQL 8.x)

### `DB-01` — Create Multi-Tenant Core Migrations (`restaurants`, `plans`, `subscriptions`, `users`)
* **Priority:** P0
* **Dependencies:** None
* **Description:** Write Laravel migrations for the tenant root, SaaS plan catalog, subscriptions, and staff accounts. Enforce `UNIQUE (restaurant_id, email)` and `UNIQUE (restaurant_id, id)` on tenant tables.
* **Acceptance Criteria:**
  * Migrations run cleanly forward and rollback without errors.
  * Two different restaurants can register a staff user with the exact same email address.
  * Duplicate email within the same restaurant is rejected by MySQL.

### `DB-02` — Create Catalog & Dining Table Migrations (`categories`, `menu_items`, `dining_tables`)
* **Priority:** P0
* **Dependencies:** `DB-01`
* **Description:** Create tables for menu categories, items (prices in `INT UNSIGNED` cents), and dining tables with rotatable opaque `qr_token`. Use composite foreign keys `(restaurant_id, category_id)`.
* **Acceptance Criteria:**
  * Inserting a `menu_item` referencing a `category_id` from a different `restaurant_id` fails at the database constraint level.
  * `qr_token` enforces global uniqueness; `(restaurant_id, table_code)` enforces per-tenant uniqueness.

### `DB-03` — Create Orders, Snapshots & Payments Migrations (`orders`, `order_items`, `payments`)
* **Priority:** P0
* **Dependencies:** `DB-02`
* **Description:** Create operational tables for orders (with `idempotency_key` and state `ENUM`), order items (with `item_name_snapshot` and `unit_price_cents`), and manual payments. Add composite foreign keys and tenant-scoped indexes.
* **Acceptance Criteria:**
  * Composite FKs prevent linking an `order_item` or `payment` to an order/item belonging to another restaurant.
  * Indexes exist on `orders(restaurant_id, status, created_at)` and `menu_items(restaurant_id, category_id, is_active, is_available, sort_order)`.
  * Duplicate `(restaurant_id, idempotency_key)` is rejected.

### `DB-04` — Create Pilot Seeders (Plans & Demo Restaurant)
* **Priority:** P0
* **Dependencies:** `DB-03`
* **Description:** Build Laravel seeders creating default subscription plans (`starter`, `pro`), one pilot restaurant, staff accounts for each role (`owner`, `cashier`, `waiter`, `kitchen`), sample categories, menu items, and dining tables with QR tokens.
* **Acceptance Criteria:**
  * Running `php artisan db:seed` populates a ready-to-test restaurant environment.
  * All seeded prices are stored in integer cents.

---

## 2. Backend Tasks (Laravel REST API)

### `BE-01` — Implement Tenant Scoping & Staff Authentication (Sanctum + RBAC)
* **Priority:** P0
* **Dependencies:** `DB-01`
* **Description:** Create `BelongsToRestaurant` model trait, `ResolveTenantScope` middleware, and auth endpoints (`/auth/login`, `/auth/logout`, `/auth/me`). Configure PHP enums (`UserRole`, `OrderStatus`, `PaymentMethod`).
* **Acceptance Criteria:**
  * Authenticated endpoints strictly scope queries to `auth()->user()->restaurant_id` and ignore any client-supplied `restaurant_id`.
  * Invalid/expired tokens return `401 Unauthorized`.

### `BE-02` — Owner Catalog & Instant Availability APIs
* **Priority:** P0
* **Dependencies:** `BE-01`, `DB-02`
* **Description:** Implement CRUD endpoints for `/owner/categories` and `/owner/items`, plus `PATCH /owner/items/{itemId}/availability` using `FormRequest` validation and `JsonResource` transformers.
* **Acceptance Criteria:**
  * Only `owner` role can mutate catalog items (others receive `403 Forbidden`).
  * Out-of-stock toggle immediately reflects in the public QR menu endpoint.
  * Deleting a category with active items is blocked with `409 Conflict` or `422`.

### `BE-03` — Owner Tables, QR Token Service & Staff Management APIs
* **Priority:** P0
* **Dependencies:** `BE-01`, `DB-02`
* **Description:** Build `QrTokenService` and endpoints for `/owner/tables`, `/owner/tables/{tableId}/rotate-qr`, and `/owner/staff`. Enforce subscription plan caps (`max_tables`, `max_staff_users`).
* **Acceptance Criteria:**
  * Creating a table or staff user beyond the active plan limit returns `422 Unprocessable Entity`.
  * Rotating a table's QR token immediately invalidates the old token on public endpoints (`404 Not Found`).

### `BE-04` — Public Customer QR Menu & Order Submission API
* **Priority:** P0
* **Dependencies:** `BE-02`, `BE-03`, `DB-03`
* **Description:** Build `GET /public/qr/{qrToken}/menu` and `POST /public/qr/{qrToken}/orders` via the `PlaceCustomerOrder` action. Enforce server-side pricing, item availability checks, historical snapshots, and `Idempotency-Key` support inside a DB transaction.
* **Acceptance Criteria:**
  * Client-submitted prices are completely ignored; totals are computed solely from DB `price_cents`.
  * Submitting an order containing an unavailable item fails cleanly with `409 Conflict`.
  * Repeating the same request with the same `Idempotency-Key` returns the existing order instead of creating a duplicate.

### `BE-05` — Operations Queues & Order State Machine API
* **Priority:** P0
* **Dependencies:** `BE-04`
* **Description:** Implement `GET /ops/orders`, `GET /ops/orders/{orderId}`, `GET /ops/tables`, and `PATCH /ops/orders/{orderId}/status` guarded by `TransitionOrderStatus` and Laravel Policies.
* **Acceptance Criteria:**
  * Invalid transitions (e.g., `pending_confirmation` → `ready`) return `409 Conflict`.
  * Unauthorized role transitions (e.g., `waiter` marking `preparing`) return `403 Forbidden`.
  * Setting an order to `confirmed` / `preparing` / `ready` / `served` updates correctly and returns formatted JSON.

### `BE-06` — Manual Payment Recording & Safe Table Closing API
* **Priority:** P0
* **Dependencies:** `BE-05`
* **Description:** Implement `POST /ops/orders/{orderId}/payments` (`cash`, `card_terminal`, `transfer`) and `POST /ops/tables/{tableId}/close` inside database transactions.
* **Acceptance Criteria:**
  * Closing a table resets `dining_tables.status` to `available` only when no unpaid active orders remain; otherwise returns `409 Conflict`.
  * Payment records preserve `recorded_by_user_id` and `paid_at`.

### `BE-07` — Daily Summary Report & Bill Request Endpoints (`Should Have`)
* **Priority:** P1
* **Dependencies:** `BE-06`
* **Description:** Implement `GET /owner/reports/daily?date=YYYY-MM-DD`, `POST /public/qr/{qrToken}/request-bill`, and `GET /public/qr/{qrToken}/orders/{orderNumber}`.
* **Acceptance Criteria:**
  * Daily summary accurately aggregates total orders, cancelled count, and revenue grouped by payment method.
  * Requesting the bill changes the table status to `bill_requested`.

---

## 3. Frontend Tasks (Next.js + React + Tailwind Emerald Theme)

### `FE-01` — Design System Tokens & Shared UI Setup
* **Priority:** P0
* **Dependencies:** None
* **Description:** Configure Tailwind CSS with the unified Emerald Green palette (`#059669`, `#047857`, `#10B981`, `#D1FAE5`, `#ECFDF5`), semantic status colors, `Inter` font, `tabular-nums`, and minimum `44px` touch target button standards in both `customer-qr-menu` (Next.js) and `staff-dashboard` (React).
* **Acceptance Criteria:**
  * Both apps share consistent colors, card borders (`14px` radius), buttons (`10px` radius), and status badges.

### `FE-02` — Next.js Customer QR Menu & Item Detail Bottom Sheet
* **Priority:** P0
* **Dependencies:** `FE-01`, `BE-04`
* **Description:** Build `/m/[qrToken]` featuring the restaurant header, table badge, sticky horizontal category pill bar, mobile-first item cards, and item detail bottom sheet with quantity stepper and item-level note input.
* **Acceptance Criteria:**
  * Loads cleanly on `360px–430px` mobile viewports with zero horizontal overflow.
  * Out-of-stock items are hidden or clearly disabled.

### `FE-03` — Next.js Shopping Cart, Order Submission & Confirmation View
* **Priority:** P0
* **Dependencies:** `FE-02`, `BE-04`
* **Description:** Implement client cart state, sticky bottom cart bar, `Idempotency-Key` UUID generation per submission, checkout review, and order confirmation screen displaying the server-returned order number and total.
* **Acceptance Criteria:**
  * Double-tapping Submit does not create duplicate orders.
  * Checkout completes in 3 taps or fewer from the cart bar.
  * Confirmation screen renders the exact server-calculated total.

### `FE-04` — React Staff Auth, Routing & Owner Menu/Tables Dashboard
* **Priority:** P0
* **Dependencies:** `FE-01`, `BE-01`, `BE-02`, `BE-03`
* **Description:** Build login screen, role-protected routes, Owner category/item CRUD with instant inline availability toggle switch, table/QR card grid, `Rotate QR` action (with confirmation modal), and staff management view.
* **Acceptance Criteria:**
  * Owner can toggle an item out of stock in one click.
  * Rotating a QR displays a confirmation prompt before updating the token.

### `FE-05` — React Cashier Dashboard (Confirmation & Settlement)
* **Priority:** P0
* **Dependencies:** `FE-04`, `BE-05`, `BE-06`
* **Description:** Build two-column split layout: left action queue (`Pending Confirmation`, `Ready to Settle`, `Bill Requested`) with HTTP polling (TanStack Query), right selected order panel with itemized snapshots, notes, 3-button payment modal (`Cash`, `Card Terminal`, `Transfer`), and `Close Table` action.
* **Acceptance Criteria:**
  * Incoming QR orders appear automatically via polling without manual page refresh.
  * Cashier can confirm an order, record payment, and close the table cleanly.

### `FE-06` — React Kitchen Display (KDS) & Waiter Floor Companion
* **Priority:** P0
* **Dependencies:** `FE-04`, `BE-05`
* **Description:** Build tablet-friendly KDS card grid (oldest-first, elapsed timer, highlighted amber allergy/item notes, single full-width action button `Start Preparing` → `Mark Ready`) and Waiter view (priority strip for `Ready to Serve` orders, color-coded table grid, one-tap `Mark Served`).
* **Acceptance Criteria:**
  * Item notes are always visible on KDS tickets without expanding.
  * Waiter sees ready orders immediately and marks them `served` in one tap.

### `FE-07` — Owner Daily Summary & Customer Status/Bill Request UI (`Should Have`)
* **Priority:** P1
* **Dependencies:** `FE-03`, `FE-05`, `BE-07`
* **Description:** Add KPI summary cards (Total Orders, Cancelled, Cash/Card/Transfer Revenue) to the Owner dashboard and add the `Request Bill` button + live order status page (`/m/[qrToken]/status`) to the Next.js app.
* **Acceptance Criteria:**
  * Owner daily summary matches backend payment records.
  * Clicking `Request Bill` displays a confirmation banner and flags the table in Cashier/Waiter views.

---

## 4. Testing & Pilot Readiness Tasks

### `QA-01` — Automated Tenant Isolation & RBAC Feature Tests (Pest/PHPUnit)
* **Priority:** P0
* **Dependencies:** `BE-02`, `BE-03`, `BE-05`
* **Description:** Write `TenantIsolationTest.php` verifying that Restaurant A cannot read, update, or transition categories, items, tables, orders, or payments belonging to Restaurant B, and that every role is blocked from unauthorized endpoints.
* **Acceptance Criteria:**
  * 100% of cross-tenant access attempts return `403` or `404`.
  * 100% of unauthorized role actions return `403`.

### `QA-02` — Automated Server-Side Pricing, Idempotency & State Machine Tests
* **Priority:** P0
* **Dependencies:** `BE-04`, `BE-05`, `BE-06`
* **Description:** Write `ServerPricingTest.php` and `OrderStateMachineTest.php` covering tampered client prices, out-of-stock order rejection, duplicate `Idempotency-Key` calls, historical snapshot immutability after price updates, and table-close guards.
* **Acceptance Criteria:**
  * All feature tests pass in CI/local suite (`php artisan test`).

### `QA-03` — End-to-End 3-Role Operational Dry Run & Pilot Checklist
* **Priority:** P0
* **Dependencies:** `FE-03`, `FE-05`, `FE-06`, `QA-01`, `QA-02`
* **Description:** Execute a full live simulation using real devices (phone for Customer QR, tablet for Kitchen/Waiter, laptop for Cashier/Owner) across 5+ consecutive orders including one cancelled order, one out-of-stock toggle, and one item note.
* **Acceptance Criteria:**
  * Zero lost tickets, zero duplicate orders, accurate end-of-day totals, and all tables successfully reset to `available`.