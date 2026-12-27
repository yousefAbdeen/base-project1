# MVP Scope: MENUHUB (3-Week Pilot Build)

**Goal:** Launch a pilot-ready initial version in 1–2 real restaurants within **3 weeks** to validate the core value loop: browsing the menu via QR, submitting an order, fulfilling it across Cashier, Kitchen, and Waiter, and settling the bill safely—while preserving logical multi-tenant SaaS data isolation.

**Guiding Principle:** Any feature that does not directly serve the core order lifecycle or cannot be reliably tested within 3 weeks is pushed out of `Must Have`.

---

## 1. Must Have (Required for Week 3 Pilot)

*Without these items, the system cannot run a live pilot in a real restaurant.*

### A. Logical Isolation & Authentication (Tenancy & Auth)
* Logical isolation of every restaurant's data via `restaurant_id` across all queries and composite constraints in MySQL 8.x.
* Staff login with basic RBAC roles: `owner`, `cashier`, `waiter`, and `kitchen`.
* Single active subscription record for the pilot restaurant enforcing core plan limits (`max_tables`, `max_staff_users`).

### B. Menu Catalog, Tables & QR Codes
* Category and menu item management (create, edit, sort, disable/delete) with prices stored in **minor currency units (cents)**.
* Instant item availability toggle (`is_available`) to hide out-of-stock dishes immediately.
* Dining table management with unique, rotatable `qr_token` generation per table.

### C. Customer QR Ordering Experience (Next.js)
* Direct browser-based menu access via the table QR URL without requiring an app download.
* Simple shopping cart + item-level text note (e.g., no onions / allergy note).
* Order submission with strict **server-side pricing validation and total calculation (Laravel)**.
* Historical snapshots (`item_name_snapshot`, `unit_price_cents`) stored on every order item to protect billing accuracy.

### D. Operational Order Lifecycle (React Dashboards)
* Core order state transitions:
  `pending_confirmation` → `confirmed` → `preparing` → `ready` → `served` → `completed` (or `cancelled`).
* **Cashier view:** View incoming orders and confirm or cancel them.
* **Kitchen view (Simplified KDS):** View confirmed tickets with notes and update status (`preparing`, `ready`).
* **Waiter view:** View table statuses and ready orders, and mark them as delivered (`served`).

### E. Settlement & Table Closing
* Manual payment recording (`cash`, `card_terminal`, `transfer`).
* Closing the order and automatically returning the dining table status to `available` once active orders are settled.

---

## 2. Should Have (High Value — Week 3 If Time Permits)

*Improves operational quality without blocking the start of the pilot.*

* **Basic Daily Summary for Owner:** Total orders, cancelled orders, and total collected revenue by payment method.
* **Automatic Periodic Updates (HTTP Polling):** Refresh Kitchen, Waiter, and Cashier queues every few seconds without manual page reloads (fast MVP alternative to WebSockets).
* **Customer Service / Bill Request:** A simple button on the customer menu that changes the table status to `bill_requested` for Waiters/Cashiers.
* **QR Token Rotation:** Invalidate an old QR token and generate a new one from the Owner dashboard when needed.
* **Customer Order Status Summary:** Display the latest status of the submitted order in the customer's browser.

---

## 3. Could Have (Secondary Enhancements — Post-Pilot)

*Useful additions, but not required to prove core value within 3 weeks.*

* **Partial / Split Settlement** support for a single order.
* **Search and Category Filters** inside the customer menu for larger catalogs.
* **Printable QR Export (PDF)** formatted as table tent cards.
* **Real-Time WebSockets** (e.g., Laravel Reverb/Pusher) instead of HTTP polling.
* **Bilingual Support (Arabic/English)** with automatic `RTL/LTR` layout switching.

---

## 4. Not Now (Strictly Out of Scope for MVP)

*Intentionally deferred to protect the 3-week timeline and avoid unnecessary complexity.*

* Native customer mobile applications (iOS / Android).
* Automated multi-gateway online payment integrations.
* Inventory management, recipe costing, and supplier invoice tracking.
* Loyalty programs, coupons, and dynamic pricing/promotion engines.
* Connectors for legacy POS hardware or third-party terminals.
* Multi-branch reporting and advanced predictive analytics.

---

## 5. 3-Week Delivery Rhythm

| Week | Focus | Testable Output |
| :--- | :--- | :--- |
| **Week 1** | Foundation + Catalog + QR | `restaurant_id` isolation, RBAC login, category/item/table CRUD, and `qr_token` generation. |
| **Week 2** | Customer UI + Order Loop | Next.js menu working via QR, server-priced order submission, and Cashier/Kitchen/Waiter queues. |
| **Week 3** | Settlement + Hardening + Pilot | Manual payment recording, table closing, tenant isolation testing, and live pilot in one restaurant. |

---

## 6. Quick Decisions Needed Before Starting

* **Confirmation Mode:** Start with manual Cashier confirmation (`pending_confirmation`) as the safest and simplest pilot default.
* **Live Update Mechanism:** Use lightweight HTTP polling in the MVP and defer WebSockets until post-pilot.
* **Pilot Language & Currency:** Standardize on one default language and one default currency for the first pilot restaurant.