# Product Overview: MENUHUB

## 1. Project Name
**MENUHUB** — Multi-Tenant QR Menu & Restaurant Order Management SaaS

---

## 2. Description
MENUHUB is a cloud-based, subscription-driven Software as a Service (SaaS) platform designed for restaurants and cafés. It replaces static paper menus and disconnected manual ordering workflows with an instant, browser-based QR digital menu and a unified operational order pipeline connecting customers, waiters, cashiers, and kitchen staff—without requiring heavy legacy POS hardware or mobile app installations.

---

## 3. Problem Statement
Many restaurants and cafés rely on printed menus, static images shared over messaging apps, and verbal or paper-based communication between the dining floor, cashier, and kitchen. This creates three core operational bottlenecks:

* **Slow and Costly Menu Updates:** Changing prices, descriptions, or marking sold-out items requires reprinting or delayed manual updates, leading to customer frustration and revenue leakage.
* **Operational Errors and Order Friction:** Missing customizations, orders placed for unavailable items, and miscommunication between waiters and the kitchen cause delays and food waste.
* **Lack of Real-Time Visibility:** Staff and customers have limited visibility into order statuses (*pending confirmation*, *preparing*, *ready*, *served*), slowing down table turnover and bill settlement.

---

## 4. Product Objectives
* **Accelerate Menu Management:** Enable restaurant owners to update categories, items, prices, and stock availability in real time.
* **Unify Order Execution:** Establish a single, traceable order workflow from the customer's QR scan to kitchen preparation, waiter delivery, and cashier settlement.
* **Minimize Onboarding Friction:** Deliver a zero-install web experience for diners and lightweight role-based dashboards for staff.
* **Ensure Secure Multi-Tenancy:** Logically isolate each restaurant's catalog, staff, tables, and order data within a scalable SaaS architecture.
* **Validate MVP Value Rapidly:** Focus initial development on core ordering and operational essentials to support pilot launches and subscription validation.

---

## 5. Target Users & Roles

| Role | Primary Goal (MVP) | Key Pain Point Addressed | Core Permissions / Outputs |
| :--- | :--- | :--- | :--- |
| **Restaurant Owner** | Configure the digital menu, pricing, dining tables, QR codes, and SaaS subscription. | Reprinting costs and inability to instantly hide out-of-stock items. | Full tenant administration, catalog CRUD, QR generation, staff management, daily summary. |
| **Cashier** | Review incoming orders, confirm tickets, record payments, and close tables. | Order-to-bill mismatches and slow checkout reconciliation. | Order queue view, order confirmation, manual payment recording, table closing. |
| **Waiter** | Monitor table statuses, assist diners, and deliver ready orders accurately. | Frequent back-and-forth trips to check item availability or kitchen readiness. | Table status board, ready-for-delivery notifications, order delivery marking. |
| **Customer (Diner)** | Browse the menu, customize items with notes, submit orders, or request service/bill. | Outdated menus, unclear pricing, and uncertainty about order progress. | Fast mobile web menu via table QR token (no app download required). |
| **Kitchen Staff** | Receive organized order tickets with notes and update preparation status. | Unreadable/duplicate tickets and lack of clear preparation priority. | Simplified Kitchen Display view (KDS) with status toggles (`preparing`, `ready`). |

---

## 6. Core Features (MVP)

### Multi-Tenant SaaS & Access Control
* Logical tenant isolation anchored by `restaurant_id` across all tenant-owned data and composite database constraints.
* Role-Based Access Control (RBAC) supporting `owner`, `cashier`, `waiter`, and `kitchen` accounts.
* SaaS subscription lifecycle management (`trial`, `active`, `past_due`, `suspended`) with plan limits (`max_tables`, `max_staff_users`).

### Catalog & QR Table Management
* Category and menu item CRUD with sorting, descriptions, images, and pricing stored in minor currency units (cents).
* Instant availability toggle (86/out-of-stock) to hide unavailable dishes immediately.
* Dining table management with rotatable, opaque `qr_token` generation per table.

### Customer QR Ordering Experience
* Browser-based digital menu scoped securely via the table's QR token.
* Cart management, item-level notes (allergies/preferences), and server-validated order submission.
* Historical price and item-name snapshots on every order item to protect billing accuracy.

### Unified Operational Workflow
* Structured order state machine: `pending_confirmation` → `confirmed` → `preparing` → `ready` → `served` → `completed` (or `cancelled`).
* Role-specific operational queues for Cashiers, Kitchen Staff, and Waiters.

### Settlement & Daily Reporting
* Manual payment recording (`cash`, `card_terminal`, `transfer`) with partial/split settlement support.
* Safe table release back to `available` once active orders are settled.
* Basic daily operational summary (total orders, cancellations, revenue by payment method).

---

## 7. Technology Stack

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **Backend API** | **Laravel** | Multi-tenant REST API, RBAC authentication, order state machine, subscription enforcement, server-side pricing validation, and background jobs. |
| **Frontend (Admin & Staff)** | **React** | Interactive dashboards for Restaurant Owners, Cashiers, Waiters, and Kitchen Display (KDS). |
| **Frontend (Customer QR Menu)** | **Next.js** | Fast, mobile-first, SEO/performance-optimized public QR menu and customer ordering experience. |
| **Database** | **MySQL 8.x** | Relational multi-tenant storage utilizing composite foreign keys, strict tenant-scoped indexing, and transactional order/payment integrity. |

---

## 8. Product Scope

### In-Scope (MVP / Must-Have)
* Multi-tenant SaaS foundation with logical restaurant data isolation.
* Menu management (categories, items, prices, instant availability toggles).
* Table management and unique QR code generation per table.
* Mobile web QR ordering flow with item notes and server-side pricing.
* Core role-based workflows for Owner, Cashier, Waiter, and Kitchen.
* Manual payment confirmation and table closing.
* Basic daily sales and order summary dashboard.
* Subscription plan enforcement (table and staff user caps).

### Out-of-Scope (Post-MVP / Future Phases)
* Complex dynamic pricing engines, loyalty programs, and promotional coupons.
* Native mobile applications (iOS/Android) for customers.
* Deep inventory tracking, recipe costing, and supplier invoice reconciliation.
* Multi-gateway automated online payment integrations and legacy POS hardware connectors.
* Predictive analytics, AI forecasting, and complex multi-branch franchise reporting.