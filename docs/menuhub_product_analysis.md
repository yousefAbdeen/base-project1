# Product Analysis: MENUHUB

*Source of Truth: Derived strictly from `Product-overview.md` (MVP Scope). No unapproved features or assumptions have been added.*

---

## 1. Problem Statement

Restaurants and cafés frequently rely on static printed menus, images shared via messaging apps, and disconnected manual or verbal communication between the dining floor, cashier, and kitchen. This results in three core operational problems:

* **Slow and Costly Menu Updates:** Modifying prices, descriptions, or item availability requires reprinting or delayed manual updates, causing customer frustration and revenue loss.
* **Operational Errors and Order Friction:** Missing customizations, orders placed for unavailable items, and miscommunication between waiters and kitchen staff lead to service delays and food waste.
* **Lack of Real-Time Visibility:** Staff and customers lack clear visibility into order statuses (*pending confirmation*, *preparing*, *ready*, *served*), slowing table turnover and bill settlement.

---

## 2. Target Audience

MENUHUB serves five primary user groups within the MVP:

| User Group | Primary Goal (MVP) | Key Pain Point Addressed |
| :--- | :--- | :--- |
| **Restaurant Owner** | Manage the digital menu, pricing, dining tables, QR codes, staff accounts, and SaaS subscription. | Reprinting costs and inability to instantly hide out-of-stock items. |
| **Cashier** | Review incoming orders, confirm tickets, record manual payments, and close tables. | Order-to-bill mismatches and slow checkout reconciliation. |
| **Waiter** | Monitor table statuses, assist diners, and deliver ready orders accurately. | Frequent back-and-forth trips to check item availability or kitchen readiness. |
| **Customer (Diner)** | Browse the menu, add item notes, submit orders, or request service/bill via a table QR code. | Outdated menus, unclear pricing, and uncertainty about order progress. |
| **Kitchen Staff** | Receive organized order tickets with notes and update preparation status. | Unreadable/duplicate tickets and lack of clear preparation priority. |

---

## 3. Value Proposition

* **For Restaurant Owners:** Instant, zero-reprint control over menu items, prices, and stock availability within a flexible subscription model, paired with a daily operational summary.
* **For Operations Staff (Cashier, Waiter, Kitchen):** A unified, traceable order workflow that reduces miscommunication between the dining floor and the kitchen while accelerating delivery and bill settlement.
* **For Customers:** A fast, zero-install, mobile web ordering experience via table QR codes with clear pricing and customization notes.
* **Positioning:** A lightweight multi-tenant SaaS connecting customers, waiters, cashiers, and kitchen staff in one streamlined pipeline—without requiring heavy legacy POS hardware.

---

## 4. Business Requirements (BR)

* **BR-01 (Multi-Tenant SaaS Model):** The platform must operate as a cloud-based SaaS with strict logical isolation of each restaurant's catalog, staff, tables, and order data.
* **BR-02 (Subscription Lifecycle Management):** The system must support subscription statuses (`trial`, `active`, `past_due`, `suspended`) to govern tenant access.
* **BR-03 (Plan Limit Enforcement):** The platform must enforce subscription plan caps on `max_tables` and `max_staff_users`.
* **BR-04 (Billing Accuracy):** Historical pricing and item names must be preserved on submitted orders to protect revenue and billing reconciliation.
* **BR-05 (MVP Scope Discipline):** The initial release must exclude complex dynamic pricing, loyalty programs, coupons, native customer mobile apps, deep inventory/recipe tracking, multi-gateway automated online payments, legacy POS hardware connectors, and predictive analytics.

---

## 5. Functional Requirements (FR)

### A. Tenancy, Access Control & Subscription
* **FR-01:** The system must isolate all tenant-owned records using `restaurant_id` and enforce access strictly within the authenticated restaurant scope.
* **FR-02:** The system must enforce Role-Based Access Control (RBAC) for four staff roles: `owner`, `cashier`, `waiter`, and `kitchen`.
* **FR-03:** The Restaurant Owner must be able to manage staff accounts within the subscription's `max_staff_users` limit.

### B. Catalog & Dining Table Management
* **FR-04:** The Restaurant Owner must be able to create, read, update, and delete (CRUD) menu categories and menu items, including sorting order, descriptions, images, and prices.
* **FR-05:** The Restaurant Owner must be able to instantly toggle item availability (in-stock / out-of-stock) to hide unavailable dishes immediately.
* **FR-06:** The Restaurant Owner must be able to manage dining tables (within `max_tables`) and generate rotatable, opaque `qr_token` identifiers per table.

### C. Customer QR Ordering
* **FR-07:** Customers must be able to open the digital menu in a mobile web browser using a table's QR token without installing an app.
* **FR-08:** Customers must be able to add items to a cart, attach item-level notes (e.g., allergies/preferences), and submit orders.
* **FR-09:** The system must store snapshots of `item_name` and price at the time of order submission on every order item.

### D. Unified Operational Workflow
* **FR-10:** The system must enforce an order state machine: `pending_confirmation` → `confirmed` → `preparing` → `ready` → `served` → `completed` (or `cancelled`).
* **FR-11:** Cashiers must be able to view incoming orders and confirm them.
* **FR-12:** Kitchen Staff must be able to view organized order tickets with item notes and toggle preparation statuses (`preparing`, `ready`).
* **FR-13:** Waiters must be able to view table statuses, see ready-for-delivery notifications, and mark orders as delivered (`served`).

### E. Settlement & Reporting
* **FR-14:** Cashiers must be able to record manual payments using `cash`, `card_terminal`, or `transfer`, including partial/split settlement support.
* **FR-15:** The system must safely return a dining table to `available` once its active orders are settled.
* **FR-16:** The Restaurant Owner must be able to view a basic daily operational summary showing total orders, cancellations, and revenue by payment method.

---

## 6. Non-Functional Requirements (NFR)

* **NFR-01 (Data Isolation & Security):** Every restaurant's data must be logically isolated in MySQL 8.x using `restaurant_id` scoping, composite foreign keys, and tenant-scoped indexing so cross-tenant access is prevented.
* **NFR-02 (Transactional Integrity):** Order creation and payment recording must maintain transactional integrity to prevent corrupted totals or inconsistent table statuses.
* **NFR-03 (QR Token Security):** Dining table QR links must use rotatable, opaque `qr_token` values rather than predictable sequential identifiers.
* **NFR-04 (Performance & Mobile-First UX):** The Next.js customer QR menu must be fast, responsive, and mobile-first to support instant browsing from diners' phones.
* **NFR-05 (Maintainable Architecture):** The solution must adhere to the defined technology stack: **Laravel** (Backend REST API), **React** (Admin & Staff dashboards), **Next.js** (Customer QR Menu), and **MySQL 8.x** (Database).

---

## 7. Validation Rules

* **Monetary Values:** All catalog and order prices must be stored and processed as minor currency units (cents) to avoid floating-point rounding errors.
* **Server-Side Pricing:** Order totals and item prices must be validated and calculated on the backend (Laravel); client-submitted prices must never be trusted.
* **Subscription Caps:** Creating a new dining table or staff account must be rejected if the restaurant has reached `max_tables` or `max_staff_users` for its active plan.
* **Tenant & Token Scope:** API requests for catalog, orders, and tables must be validated against the authenticated user's `restaurant_id` or a valid, active table `qr_token`.
* **State Transition Validation:** Order status updates must follow the defined state machine sequence and be restricted to the authorized role.
* **Historical Integrity:** Modifying or toggling a menu item's price/availability after an order is placed must not alter existing order item snapshots.

---

## 8. Open Questions Requiring Clarification

The following items are referenced at a high level in `Product-overview.md` and require explicit product decisions before detailed engineering or migration work begins:

1. **Order Confirmation Mode:** Should incoming customer orders always enter `pending_confirmation` for manual Cashier review, or can a restaurant configure auto-confirmation directly to the Kitchen?
2. **Waiter Calls & Bill Requests:** The Target Users section mentions customers can *"request service/bill"*, while the Core Features focus on ordering and settlement. Should waiter calls and bill requests be tracked as persistent database records/notifications in MVP?
3. **Subscription Enforcement Behavior:** When a subscription enters `past_due` or `suspended`, should the customer QR menu be completely blocked, or put into read-only mode (browse only, no ordering)?
4. **Partial / Split Settlement Rules:** How should the Cashier close a table when only a partial payment has been recorded (e.g., block table release until remaining balance is zero)?
5. **Cancellation Authority:** Which roles (`owner`, `cashier`, `waiter`, `kitchen`) are permitted to transition an order to `cancelled`, and at which stages (e.g., before vs. after `preparing`)?
6. **Multi-Language & Currency Support:** Which default language(s), RTL/LTR layout requirements, and currency codes must be supported for the initial MVP pilot?
7. **Real-Time Update Mechanism:** Should status updates across Kitchen, Waiter, and Cashier screens use WebSockets (e.g., Laravel Reverb/Pusher) or periodic HTTP polling in the MVP?