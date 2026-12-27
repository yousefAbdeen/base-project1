# System Architecture: MENUHUB

**Scope:** 3-Week Multi-Tenant MVP Pilot  
**Stack:** Laravel (REST API) · React (Admin & Staff Dashboards) · Next.js (Customer QR Menu) · MySQL 8.x

---

## 1. High-Level Architecture

MENUHUB uses a **decoupled API-first, multi-tenant architecture** with logical data isolation inside a single MySQL 8.x database.

```text
[ Customer Phone ] ──► [ Next.js QR Menu ] ────┐
                                               ├──► [ Laravel REST API ] ──► [ MySQL 8.x ]
[ Owner / Cashier / Waiter / Kitchen ]         │      (Tenant Isolation,       (Composite FKs,
                      ──► [ React Dashboards ] ┘       RBAC, State Machine,     restaurant_id
                                                       Server-Side Pricing)     Indexes)
```

### Key Architectural Decisions
* **Single Database, Logical Isolation:** All tenant-owned records include `restaurant_id`. Composite foreign keys `(restaurant_id, parent_id)` prevent cross-tenant linking at the database level.
* **Server-Side Authority:** Pricing, order totals, subscription caps (`max_tables`, `max_staff_users`), and state transitions are enforced strictly in Laravel.
* **Opaque QR Access:** Public customer endpoints resolve the tenant and table via a rotatable `qr_token` rather than trusting client-supplied `restaurant_id` or `table_id`.
* **MVP Real-Time Strategy:** Lightweight HTTP polling in React dashboards for the 3-week pilot, keeping interfaces abstracted so WebSockets (e.g., Laravel Reverb) can be dropped in post-pilot.

---

## 2. Clean Code Standards & Conventions

### Backend (Laravel)
* **Thin Controllers, Fat Actions/Services:** Controllers handle HTTP validation and response formatting only. Business logic lives in dedicated `Actions/` or `Services/`.
* **Strict Tenant Scoping:** Apply a global tenant scope (e.g., `BelongsToRestaurant` trait) or explicit repository/query scoping derived exclusively from the authenticated user's session or validated `qr_token`.
* **Form Requests for Validation:** Every mutating endpoint uses a dedicated `FormRequest` class.
* **API Resources:** All JSON responses are formatted via Laravel `JsonResource` classes so internal schema details are never leaked.
* **State Machine Guardrails:** Order status transitions are validated through a single `OrderStateTransition` service or enum method—never updated directly via mass assignment.
* **Money as Integers:** All monetary values use integer cents (`price_cents`, `unit_price_cents`, `amount_cents`) to avoid floating-point errors.

### Frontend (React & Next.js)
* **Feature-Based Structure:** Group components, hooks, types, and API calls by domain feature rather than dumping everything into global folders.
* **Typed API Contracts:** Define shared TypeScript interfaces matching Laravel API Resource responses.
* **Single-Responsibility Components:** Separate data-fetching hooks (`useOrders`, `useMenu`) from presentational UI components.
* **No Business Math on Client:** Next.js/React may display estimated cart subtotals for UX, but always display and rely on server-returned totals after submission.

---

## 3. Repository & File Structure

A clean monorepo layout keeps the backend, staff dashboards, and customer QR menu organized and independently deployable:

```text
menuhub/
├── backend-api/                        # Laravel 11 REST API
│   ├── app/
│   │   ├── Actions/                    # Single-purpose business operations
│   │   │   ├── Orders/
│   │   │   │   ├── PlaceCustomerOrder.php
│   │   │   │   └── TransitionOrderStatus.php
│   │   │   └── Payments/
│   │   │       └── RecordManualPayment.php
│   │   ├── Enums/                      # PHP Backed Enums
│   │   │   ├── OrderStatus.php
│   │   │   ├── PaymentMethod.php
│   │   │   └── UserRole.php
│   │   ├── Http/
│   │   │   ├── Controllers/Api/V1/
│   │   │   │   ├── Auth/
│   │   │   │   ├── Owner/              # Categories, Items, Tables, Staff, Summary
│   │   │   │   ├── Operations/         # Cashier, Kitchen, Waiter queues
│   │   │   │   └── PublicQr/           # Customer menu & order submission
│   │   │   ├── Middleware/
│   │   │   │   ├── ResolveTenantScope.php
│   │   │   │   └── EnsureSubscriptionActive.php
│   │   │   ├── Requests/               # Validation FormRequests
│   │   │   └── Resources/              # API JSON transformers
│   │   ├── Models/
│   │   │   └── Concerns/
│   │   │       └── BelongsToRestaurant.php
│   │   ├── Policies/                   # RBAC authorization policies
│   │   └── Services/
│   │       └── QrTokenService.php
│   ├── database/
│   │   ├── migrations/
│   │   └── seeders/
│   ├── routes/
│   │   └── api.php
│   └── tests/
│       └── Feature/
│           ├── TenantIsolationTest.php
│           ├── OrderStateMachineTest.php
│           └── ServerPricingTest.php
│
├── staff-dashboard/                    # React (Vite + TypeScript)
│   ├── src/
│   │   ├── api/                        # Axios/Fetch client & typed endpoints
│   │   ├── components/                 # Reusable UI primitives
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   ├── owner-menu/             # Categories, items, availability toggle
│   │   │   ├── owner-tables/           # Table CRUD & QR token rotation
│   │   │   ├── cashier/                # Incoming confirmation & payment close
│   │   │   ├── kitchen/                # Simplified KDS tickets
│   │   │   └── waiter/                 # Table status & ready orders
│   │   ├── hooks/                      # Polling & shared state hooks
│   │   ├── routes/                     # Role-protected routes
│   │   └── types/                      # Shared TypeScript interfaces
│   └── package.json
│
├── customer-qr-menu/                   # Next.js (App Router + TypeScript)
│   ├── src/
│   │   ├── app/
│   │   │   └── m/[qrToken]/            # Dynamic QR menu route
│   │   │       ├── page.tsx            # Menu browsing
│   │   │       └── status/page.tsx     # Order status view (Should Have)
│   │   ├── components/                 # Category tabs, Item card, Cart drawer
│   │   ├── lib/                        # API client & formatting helpers
│   │   ├── store/                      # Lightweight cart state
│   │   └── types/
│   └── package.json
│
└── docs/                               # Project documentation
    ├── Product-overview.md
    ├── product-analysis.md
    ├── MVP-Scope.md
    └── System-architecute.md
```

---

## 4. Tooling & Engineering Ecosystem

| Category | Tool | Purpose |
| :--- | :--- | :--- |
| **Backend Framework** | Laravel (PHP 8.2+) | REST API, Sanctum auth, RBAC policies, Eloquent ORM |
| **Database** | MySQL 8.x | Multi-tenant relational storage with composite foreign keys |
| **Staff Frontend** | React + Vite + TypeScript | Fast SPA dashboards for Owner, Cashier, Waiter, Kitchen |
| **Customer Frontend** | Next.js + TypeScript | Fast, mobile-first public QR menu |
| **Styling** | Tailwind CSS | Consistent, rapid UI development across both frontends |
| **Data Fetching** | TanStack Query (React Query) | Caching, retry logic, and clean HTTP polling intervals |
| **Code Quality (PHP)** | Laravel Pint · PHPStan | Automated code formatting and static analysis |
| **Code Quality (JS/TS)** | ESLint · Prettier | Consistent TypeScript formatting and lint rules |
| **API Testing** | Pest / PHPUnit · Postman | Automated feature/isolation tests and manual endpoint checks |
| **Version Control** | Git (trunk/feature branches) | Small PRs aligned with the 3-week MVP milestones |

---

## 5. Security & Isolation Guardrails

1. **Tenant Resolution:** Authenticated staff requests always read `restaurant_id` from the token/user record—never from request bodies or query parameters.
2. **Idempotency:** Customer order submission supports an `Idempotency-Key` header (or client request UUID) to prevent duplicate orders on unstable mobile networks.
3. **RBAC Enforcement:** Every operational endpoint validates both tenant ownership and user role via Laravel Policies (`owner`, `cashier`, `waiter`, `kitchen`).
4. **QR Token Hygiene:** `qr_token` values are generated with cryptographically secure random strings (`Str::random` / opaque tokens) and can be rotated by the Owner to revoke old printed links.