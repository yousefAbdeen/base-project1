# REST API Specification: MENUHUB

**Base URL:** `/api/v1`  
**Format:** JSON (`Content-Type: application/json`, `Accept: application/json`)  
**Scope:** 3-Week Multi-Tenant MVP Pilot  
**Backend:** Laravel (REST API + Sanctum Auth)

---

## 1. Conventions & Security Rules

* **Tenant Isolation:** Authenticated staff endpoints derive `restaurant_id` strictly from the authenticated user's session/token. Client-supplied `restaurant_id` values are **never trusted**.
* **Public QR Access:** Customer endpoints under `/public/qr/{qrToken}` resolve both `restaurant_id` and `dining_table_id` via the table's opaque, rotatable `qr_token`.
* **Money Format:** All prices and payment amounts are integers in **minor currency units (cents)** (e.g., `1250` = `12.50`).
* **Server-Side Pricing:** Order totals and item prices are always calculated on the server.
* **Idempotency:** `POST /public/qr/{qrToken}/orders` supports the optional `Idempotency-Key` HTTP header to prevent duplicate orders on unstable mobile networks.
* **Pagination:** List endpoints return standard Laravel paginated JSON envelopes (`data`, `links`, `meta`).

### Standard Error Responses

| HTTP Status | Meaning | Example Use Case |
| :--- | :--- | :--- |
| `400` | Bad Request | Malformed payload or invalid `Idempotency-Key` |
| `401` | Unauthorized | Missing or expired Sanctum token |
| `403` | Forbidden | Role lacks permission or tenant mismatch |
| `404` | Not Found | Invalid `qr_token` or resource outside restaurant scope |
| `409` | Conflict | Invalid order state transition or out-of-stock item |
| `422` | Unprocessable Entity | Validation failure or subscription limit reached (`max_tables`, `max_staff_users`) |

---

## 2. Authentication (Staff)

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/login` | Public | Authenticate staff (`email`, `password`, optional `restaurant_slug`). Returns Sanctum token + user role + restaurant context. |
| `POST` | `/auth/logout` | Authenticated | Revoke current access token. |
| `GET` | `/auth/me` | Authenticated | Return authenticated user profile, role, restaurant info, and subscription status. |

**`POST /auth/login` Response (`200 OK`):**
```json
{
  "token": "1|eyJ...",
  "user": {
    "id": 4,
    "full_name": "Sara Ahmad",
    "email": "sara@bistro.com",
    "role": "cashier"
  },
  "restaurant": {
    "id": 1,
    "name": "Bistro Hub",
    "currency_code": "USD",
    "subscription_status": "active"
  }
}
```

---

## 3. Owner — Catalog Management

**Required Role:** `owner`

### Categories
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/owner/categories` | List all categories for the restaurant (sorted by `sort_order`). |
| `POST` | `/owner/categories` | Create a new category (`name`, `sort_order`, `is_active`). |
| `PUT` | `/owner/categories/{categoryId}` | Update category details. |
| `DELETE` | `/owner/categories/{categoryId}` | Disable or delete a category (blocked if active items exist). |

### Menu Items
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/owner/items` | List menu items (supports `?category_id=`, `?is_available=`). |
| `POST` | `/owner/items` | Create menu item (`category_id`, `name`, `description`, `price_cents`, `image_url`, `sort_order`). |
| `PUT` | `/owner/items/{itemId}` | Update menu item details and price. |
| `PATCH` | `/owner/items/{itemId}/availability` | Instant 86/out-of-stock toggle (`{ "is_available": false }`). |
| `DELETE` | `/owner/items/{itemId}` | Soft-disable / archive item (`is_active = false`). |

---

## 4. Owner — Tables, QR Codes & Staff

**Required Role:** `owner`

### Dining Tables & QR
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/owner/tables` | List dining tables with status and current `qr_token`. |
| `POST` | `/owner/tables` | Create table (`table_code`, `seats`). Enforces plan `max_tables`. |
| `PUT` | `/owner/tables/{tableId}` | Update table metadata (`table_code`, `seats`, `is_active`). |
| `POST` | `/owner/tables/{tableId}/rotate-qr` | Generate a new opaque `qr_token` and invalidate the previous QR link. |

### Staff Accounts
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/owner/staff` | List staff users belonging to the restaurant. |
| `POST` | `/owner/staff` | Create staff account (`full_name`, `email`, `password`, `role`). Enforces plan `max_staff_users`. |
| `PATCH` | `/owner/staff/{userId}` | Update staff role or `is_active` status. |

### Daily Summary (Should Have)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/owner/reports/daily?date=YYYY-MM-DD` | Returns total orders, cancelled count, and total revenue grouped by payment method (`cash`, `card_terminal`, `transfer`). |

---

## 5. Customer — Public QR Menu & Ordering

**Access:** Public (scoped strictly by `qr_token`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/public/qr/{qrToken}/menu` | Fetch restaurant info, table code, active categories, and available menu items. |
| `POST` | `/public/qr/{qrToken}/orders` | Submit a new order. Calculates prices/totals server-side and saves item snapshots. |
| `GET` | `/public/qr/{qrToken}/orders/{orderNumber}` | View the current status of a submitted order (`Should Have`). |
| `POST` | `/public/qr/{qrToken}/request-bill` | Flag the dining table status as `bill_requested` (`Should Have`). |

**`POST /public/qr/{qrToken}/orders` Request:**
```json
{
  "notes": "Serve drinks first",
  "items": [
    {
      "menu_item_id": 12,
      "quantity": 2,
      "item_notes": "No onions"
    },
    {
      "menu_item_id": 19,
      "quantity": 1,
      "item_notes": null
    }
  ]
}
```

**`POST /public/qr/{qrToken}/orders` Response (`201 Created`):**
```json
{
  "data": {
    "id": 104,
    "order_number": "A-0042",
    "table_code": "T-05",
    "status": "pending_confirmation",
    "subtotal_cents": 2700,
    "total_cents": 2700,
    "items": [
      {
        "menu_item_id": 12,
        "item_name_snapshot": "Classic Burger",
        "unit_price_cents": 1100,
        "quantity": 2,
        "item_notes": "No onions"
      },
      {
        "menu_item_id": 19,
        "item_name_snapshot": "Fresh Lemonade",
        "unit_price_cents": 500,
        "quantity": 1,
        "item_notes": null
      }
    ],
    "created_at": "2026-12-22T15:20:00Z"
  }
}
```

---

## 6. Operations — Orders, Kitchen & Settlement

**Access:** Authenticated staff (filtered by role permissions)

### Order Queues & Tables
| Method | Endpoint | Allowed Roles | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/ops/orders` | `owner`, `cashier`, `waiter`, `kitchen` | List orders (supports `?status=pending_confirmation,confirmed`, `?table_id=`). Used for HTTP polling. |
| `GET` | `/ops/orders/{orderId}` | `owner`, `cashier`, `waiter`, `kitchen` | Fetch full order details with items and payments. |
| `GET` | `/ops/tables` | `owner`, `cashier`, `waiter` | Live dining floor table statuses (`available`, `occupied`, `bill_requested`). |

### Order State Transitions
`pending_confirmation` → `confirmed` → `preparing` → `ready` → `served` → `completed` (or `cancelled`)

| Method | Endpoint | Allowed Roles | Transition |
| :--- | :--- | :--- | :--- |
| `PATCH` | `/ops/orders/{orderId}/status` | Role-gated | Transitions order status through `OrderStateTransition` guard. |

**Allowed Role Transitions:**
* `pending_confirmation` → `confirmed` / `cancelled`: `cashier`, `owner`
* `confirmed` → `preparing`: `kitchen`, `owner`
* `preparing` → `ready`: `kitchen`, `owner`
* `ready` → `served`: `waiter`, `owner`
* `served` → `completed`: `cashier`, `owner` (requires order to be settled)

**`PATCH /ops/orders/{orderId}/status` Request:**
```json
{
  "status": "preparing"
}
```

### Payments & Table Closing
| Method | Endpoint | Allowed Roles | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/ops/orders/{orderId}/payments` | `cashier`, `owner` | Record manual payment (`method`: `cash` \| `card_terminal` \| `transfer`, `amount_cents`). |
| `POST` | `/ops/tables/{tableId}/close` | `cashier`, `owner` | Close settled table and reset status to `available` (fails with `409` if unpaid active orders remain). |