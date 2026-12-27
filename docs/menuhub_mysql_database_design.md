# Database Design: MENUHUB (MySQL 8.x)

**Architecture:** Multi-Tenant SaaS (Single Database with Strict Logical Isolation per Restaurant)  
**Scope:** 3-Week MVP Pilot (No SQL migrations or code included)

---

## 1. Logical Tenant Isolation Strategy

To guarantee that every restaurant's data is strictly isolated inside a single MySQL 8.x database:

1. **Tenant Root (`restaurants.id`):** Every tenant-owned table includes `restaurant_id BIGINT UNSIGNED NOT NULL`.
2. **Composite Foreign Keys:** Parent tables expose `UNIQUE (restaurant_id, id)` so child tables reference `(restaurant_id, parent_id)` instead of `parent_id` alone. This makes cross-tenant linking **impossible at the database constraint level**.
3. **Scoped Uniqueness:** Business keys such as user emails (`email`) and table codes (`table_code`) are unique **per restaurant**, not globally.
4. **Opaque Public Access:** Customer QR ordering resolves both `restaurant_id` and `dining_table_id` via `dining_tables.qr_token` (unique, rotatable, non-sequential).
5. **Financial Integrity:** All prices and payment amounts are stored as **integer minor currency units (cents)** (`INT UNSIGNED`) to avoid floating-point rounding errors.

---

## 2. Table Definitions

### 2.1 `restaurants` (Tenant Root)
Stores each subscribing restaurant as an isolated tenant.

* **Primary Key:** `id`
* **Foreign Keys:** None

| Column | Data Type | Nullable / Default | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | `NOT NULL` | `PRIMARY KEY`, `AUTO_INCREMENT` |
| `name` | `VARCHAR(150)` | `NOT NULL` | Display name of the restaurant |
| `slug` | `VARCHAR(150)` | `NOT NULL` | `UNIQUE` — URL-friendly identifier |
| `currency_code` | `CHAR(3)` | `NOT NULL, DEFAULT 'USD'` | ISO 4217 currency code |
| `timezone` | `VARCHAR(64)` | `NOT NULL, DEFAULT 'UTC'` | Used for daily summary boundaries |
| `status` | `ENUM('trial','active','past_due','suspended','cancelled')` | `NOT NULL, DEFAULT 'trial'` | SaaS lifecycle state |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | |
| `updated_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | |

---

### 2.2 `plans` (SaaS Subscription Plans)
Global catalog of subscription tiers and their resource limits.

* **Primary Key:** `id`
* **Foreign Keys:** None

| Column | Data Type | Nullable / Default | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | `NOT NULL` | `PRIMARY KEY`, `AUTO_INCREMENT` |
| `code` | `VARCHAR(50)` | `NOT NULL` | `UNIQUE` (e.g., `starter`, `pro`) |
| `name` | `VARCHAR(100)` | `NOT NULL` | Plan display name |
| `monthly_price_cents` | `INT UNSIGNED` | `NOT NULL` | Monthly fee in cents |
| `max_tables` | `INT UNSIGNED` | `NOT NULL` | Maximum allowed dining tables |
| `max_staff_users` | `INT UNSIGNED` | `NOT NULL` | Maximum allowed staff accounts |
| `is_active` | `BOOLEAN` | `NOT NULL, DEFAULT TRUE` | Available for new subscriptions |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | |
| `updated_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | |

---

### 2.3 `subscriptions`
Tracks each restaurant's active or historical SaaS subscription.

* **Primary Key:** `id`
* **Foreign Keys:**
  * `restaurant_id` → `restaurants(id)` (`ON DELETE RESTRICT`)
  * `plan_id` → `plans(id)` (`ON DELETE RESTRICT`)

| Column | Data Type | Nullable / Default | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | `NOT NULL` | `PRIMARY KEY`, `AUTO_INCREMENT` |
| `restaurant_id` | `BIGINT UNSIGNED` | `NOT NULL` | `FK -> restaurants(id)` |
| `plan_id` | `BIGINT UNSIGNED` | `NOT NULL` | `FK -> plans(id)` |
| `status` | `ENUM('trial','active','past_due','suspended','cancelled')` | `NOT NULL, DEFAULT 'trial'` | Subscription state |
| `current_period_start` | `DATETIME` | `NOT NULL` | Billing period start |
| `current_period_end` | `DATETIME` | `NOT NULL` | Billing period end |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | |
| `updated_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | |

---

### 2.4 `users` (Staff Accounts)
Stores tenant-scoped staff users (`owner`, `cashier`, `waiter`, `kitchen`).

* **Primary Key:** `id`
* **Foreign Keys:**
  * `restaurant_id` → `restaurants(id)` (`ON DELETE RESTRICT`)
* **Unique Constraints:**
  * `UNIQUE (restaurant_id, id)` (for composite FK targets if needed)
  * `UNIQUE (restaurant_id, email)` (same email can exist in different restaurants)

| Column | Data Type | Nullable / Default | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | `NOT NULL` | `PRIMARY KEY`, `AUTO_INCREMENT` |
| `restaurant_id` | `BIGINT UNSIGNED` | `NOT NULL` | `FK -> restaurants(id)` |
| `full_name` | `VARCHAR(120)` | `NOT NULL` | Staff display name |
| `email` | `VARCHAR(190)` | `NOT NULL` | Unique per `restaurant_id` |
| `password_hash` | `VARCHAR(255)` | `NOT NULL` | Bcrypt / Argon2id hash |
| `role` | `ENUM('owner','cashier','waiter','kitchen')` | `NOT NULL` | RBAC role |
| `is_active` | `BOOLEAN` | `NOT NULL, DEFAULT TRUE` | Account active flag |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | |
| `updated_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | |

---

### 2.5 `dining_tables`
Represents physical tables per restaurant and holds their rotatable QR tokens.

* **Primary Key:** `id`
* **Foreign Keys:**
  * `restaurant_id` → `restaurants(id)` (`ON DELETE RESTRICT`)
* **Unique Constraints:**
  * `UNIQUE (restaurant_id, id)` (enables composite FK from `orders`)
  * `UNIQUE (restaurant_id, table_code)`
  * `UNIQUE (qr_token)`

| Column | Data Type | Nullable / Default | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | `NOT NULL` | `PRIMARY KEY`, `AUTO_INCREMENT` |
| `restaurant_id` | `BIGINT UNSIGNED` | `NOT NULL` | `FK -> restaurants(id)` |
| `table_code` | `VARCHAR(32)` | `NOT NULL` | e.g., `T-01`, `A-05` |
| `qr_token` | `VARCHAR(128)` | `NOT NULL` | `UNIQUE` — Opaque, rotatable token |
| `seats` | `TINYINT UNSIGNED` | `NOT NULL, DEFAULT 4` | Seating capacity |
| `status` | `ENUM('available','occupied','bill_requested')` | `NOT NULL, DEFAULT 'available'` | Live floor status |
| `is_active` | `BOOLEAN` | `NOT NULL, DEFAULT TRUE` | Soft disable flag |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | |
| `updated_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | |

---

### 2.6 `categories`
Menu categories owned by a specific restaurant.

* **Primary Key:** `id`
* **Foreign Keys:**
  * `restaurant_id` → `restaurants(id)` (`ON DELETE RESTRICT`)
* **Unique Constraints:**
  * `UNIQUE (restaurant_id, id)` (enables composite FK from `menu_items`)

| Column | Data Type | Nullable / Default | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | `NOT NULL` | `PRIMARY KEY`, `AUTO_INCREMENT` |
| `restaurant_id` | `BIGINT UNSIGNED` | `NOT NULL` | `FK -> restaurants(id)` |
| `name` | `VARCHAR(100)` | `NOT NULL` | Category title |
| `sort_order` | `INT` | `NOT NULL, DEFAULT 0` | Display order in QR menu |
| `is_active` | `BOOLEAN` | `NOT NULL, DEFAULT TRUE` | Visibility flag |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | |
| `updated_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | |

---

### 2.7 `menu_items`
Catalog dishes/drinks belonging to a restaurant and one of its categories.

* **Primary Key:** `id`
* **Foreign Keys:**
  * `restaurant_id` → `restaurants(id)` (`ON DELETE RESTRICT`)
  * `(restaurant_id, category_id)` → `categories(restaurant_id, id)` (`ON DELETE RESTRICT`)
* **Unique Constraints:**
  * `UNIQUE (restaurant_id, id)` (enables composite FK from `order_items`)

| Column | Data Type | Nullable / Default | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | `NOT NULL` | `PRIMARY KEY`, `AUTO_INCREMENT` |
| `restaurant_id` | `BIGINT UNSIGNED` | `NOT NULL` | `FK -> restaurants(id)` |
| `category_id` | `BIGINT UNSIGNED` | `NOT NULL` | Composite FK with `restaurant_id` |
| `name` | `VARCHAR(150)` | `NOT NULL` | Item display name |
| `description` | `TEXT` | `NULL` | Optional item description |
| `price_cents` | `INT UNSIGNED` | `NOT NULL` | Current price in cents |
| `image_url` | `VARCHAR(500)` | `NULL` | Optional image URL |
| `is_available` | `BOOLEAN` | `NOT NULL, DEFAULT TRUE` | Instant out-of-stock (86) toggle |
| `is_active` | `BOOLEAN` | `NOT NULL, DEFAULT TRUE` | Soft delete / archive flag |
| `sort_order` | `INT` | `NOT NULL, DEFAULT 0` | Display order inside category |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | |
| `updated_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | |

---

### 2.8 `orders`
Customer orders linked to a restaurant and dining table, driving Cashier, Kitchen, and Waiter queues.

* **Primary Key:** `id`
* **Foreign Keys:**
  * `restaurant_id` → `restaurants(id)` (`ON DELETE RESTRICT`)
  * `(restaurant_id, dining_table_id)` → `dining_tables(restaurant_id, id)` (`ON DELETE RESTRICT`)
  * `confirmed_by_user_id` → `users(id)` (`ON DELETE SET NULL`)
  * `served_by_user_id` → `users(id)` (`ON DELETE SET NULL`)
* **Unique Constraints:**
  * `UNIQUE (restaurant_id, id)` (enables composite FK from `order_items` & `payments`)
  * `UNIQUE (restaurant_id, order_number)`
  * `UNIQUE (restaurant_id, idempotency_key)` (prevents duplicate submissions on flaky mobile networks)

| Column | Data Type | Nullable / Default | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | `NOT NULL` | `PRIMARY KEY`, `AUTO_INCREMENT` |
| `restaurant_id` | `BIGINT UNSIGNED` | `NOT NULL` | `FK -> restaurants(id)` |
| `dining_table_id` | `BIGINT UNSIGNED` | `NOT NULL` | Composite FK with `restaurant_id` |
| `order_number` | `VARCHAR(32)` | `NOT NULL` | Human-readable ticket number per restaurant |
| `idempotency_key` | `VARCHAR(64)` | `NULL` | Optional client UUID to avoid duplicate orders |
| `status` | `ENUM('pending_confirmation','confirmed','preparing','ready','served','completed','cancelled')` | `NOT NULL, DEFAULT 'pending_confirmation'` | Enforced state machine |
| `subtotal_cents` | `INT UNSIGNED` | `NOT NULL, DEFAULT 0` | Server-computed sum of items |
| `total_cents` | `INT UNSIGNED` | `NOT NULL, DEFAULT 0` | Server-computed final total |
| `notes` | `VARCHAR(500)` | `NULL` | Order-level note |
| `confirmed_by_user_id` | `BIGINT UNSIGNED` | `NULL` | `FK -> users(id)` |
| `served_by_user_id` | `BIGINT UNSIGNED` | `NULL` | `FK -> users(id)` |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | |
| `updated_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | |

---

### 2.9 `order_items`
Line items belonging to an order, storing **historical snapshots** of item name and price at submission time.

* **Primary Key:** `id`
* **Foreign Keys:**
  * `restaurant_id` → `restaurants(id)` (`ON DELETE RESTRICT`)
  * `(restaurant_id, order_id)` → `orders(restaurant_id, id)` (`ON DELETE CASCADE`)
  * `(restaurant_id, menu_item_id)` → `menu_items(restaurant_id, id)` (`ON DELETE RESTRICT`)

| Column | Data Type | Nullable / Default | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | `NOT NULL` | `PRIMARY KEY`, `AUTO_INCREMENT` |
| `restaurant_id` | `BIGINT UNSIGNED` | `NOT NULL` | `FK -> restaurants(id)` |
| `order_id` | `BIGINT UNSIGNED` | `NOT NULL` | Composite FK with `restaurant_id` |
| `menu_item_id` | `BIGINT UNSIGNED` | `NOT NULL` | Composite FK with `restaurant_id` |
| `item_name_snapshot` | `VARCHAR(150)` | `NOT NULL` | Preserves name if catalog item is renamed |
| `unit_price_cents` | `INT UNSIGNED` | `NOT NULL` | Preserves price at order time |
| `quantity` | `SMALLINT UNSIGNED` | `NOT NULL` | Must be `> 0` |
| `item_notes` | `VARCHAR(300)` | `NULL` | Item-level allergies/preferences for Kitchen |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | |

---

### 2.10 `payments`
Manual payment records settled by the Cashier (`cash`, `card_terminal`, `transfer`).

* **Primary Key:** `id`
* **Foreign Keys:**
  * `restaurant_id` → `restaurants(id)` (`ON DELETE RESTRICT`)
  * `(restaurant_id, order_id)` → `orders(restaurant_id, id)` (`ON DELETE RESTRICT`)
  * `recorded_by_user_id` → `users(id)` (`ON DELETE SET NULL`)

| Column | Data Type | Nullable / Default | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | `NOT NULL` | `PRIMARY KEY`, `AUTO_INCREMENT` |
| `restaurant_id` | `BIGINT UNSIGNED` | `NOT NULL` | `FK -> restaurants(id)` |
| `order_id` | `BIGINT UNSIGNED` | `NOT NULL` | Composite FK with `restaurant_id` |
| `method` | `ENUM('cash','card_terminal','transfer')` | `NOT NULL` | Manual MVP settlement method |
| `amount_cents` | `INT UNSIGNED` | `NOT NULL` | Amount paid in cents |
| `status` | `ENUM('unpaid','paid','refunded')` | `NOT NULL, DEFAULT 'paid'` | Payment status |
| `recorded_by_user_id` | `BIGINT UNSIGNED` | `NULL` | `FK -> users(id)` |
| `paid_at` | `DATETIME` | `NULL` | Timestamp when payment was recorded |
| `created_at` | `TIMESTAMP` | `NOT NULL, DEFAULT CURRENT_TIMESTAMP` | |

---

## 3. Relationships Summary

| Parent Table | Child Table | Cardinality | Isolation / Referential Rule |
| :--- | :--- | :--- | :--- |
| `restaurants` | `subscriptions` | `1 : N` | Restrict delete; preserves billing history |
| `plans` | `subscriptions` | `1 : N` | Restrict delete |
| `restaurants` | `users` | `1 : N` | Scoped unique email `(restaurant_id, email)` |
| `restaurants` | `dining_tables` | `1 : N` | Scoped unique code `(restaurant_id, table_code)` |
| `restaurants` | `categories` | `1 : N` | Tenant-isolated catalog grouping |
| `categories` | `menu_items` | `1 : N` | Composite FK `(restaurant_id, category_id)` |
| `dining_tables` | `orders` | `1 : N` | Composite FK `(restaurant_id, dining_table_id)` |
| `orders` | `order_items` | `1 : N` | Composite FK `(restaurant_id, order_id)` |
| `menu_items` | `order_items` | `1 : N` | Composite FK `(restaurant_id, menu_item_id)` + price/name snapshot |
| `orders` | `payments` | `1 : N` | Composite FK `(restaurant_id, order_id)` (supports partial/split payments later) |
| `users` | `orders` / `payments` | `1 : N` | `ON DELETE SET NULL` to keep operational audit trail |

---

## 4. Recommended Tenant-Scoped Indexes

* **`menu_items`:** `(restaurant_id, category_id, is_active, is_available, sort_order)` — fast customer QR menu rendering.
* **`orders`:** `(restaurant_id, status, created_at)` — fast Cashier, Kitchen, and Waiter queue polling.
* **`orders`:** `(restaurant_id, dining_table_id, status)` — quick check for active orders before closing/releasing a table.
* **`order_items`:** `(restaurant_id, order_id)` — fast ticket rendering.
* **`payments`:** `(restaurant_id, paid_at, method)` — fast daily operational summary reporting.