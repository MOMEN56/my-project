# Data Model: Vendor App MVP

## 1. Access Context

Logical model used by the auth gate after login or session restore.

| Field | Source | Notes |
|------|--------|-------|
| `auth_user_id` | Supabase Auth session | The authenticated user id used for ownership checks |
| `role` | `profiles` | Must equal `vendor` to continue |
| `shop_id` | `shops` | Resolved from `shops.owner_id = auth.uid()` |
| `has_assigned_shop` | derived | `false` routes to No Shop Assigned |

## 2. Profiles

Existing table: `profiles`

Known vendor MVP usage:

| Field | Use |
|------|-----|
| `role` | Access control gate |

Rules:

- Only `role = vendor` may enter the vendor app.
- The app does not allow vendor-side profile editing in v1.
- Any additional profile fields shown in Settings/Profile should be treated as read-only unless later approved.

## 3. Shops

Existing table: `shops`

| Field | Access | Notes |
|------|--------|-------|
| `id` | read | The single shop context for the vendor |
| `owner_id` | read-only | Must match `auth.uid()` |
| `is_open` | vendor writable | Shop availability toggle |
| `working_hours` | vendor writable | Simple text field in v1 |
| `is_active` | read-only | Must not be vendor editable |
| `is_visible` | read-only | Must not be vendor editable |
| `category` | read-only | Must not be vendor editable |

Relationships:

- One vendor owns exactly one shop in v1.
- One shop has many products.
- One shop has many orders.

## 4. Products

Existing table: `products`

Known logical fields for the MVP:

| Field | Access | Notes |
|------|--------|-------|
| `id` | read | Product identity |
| `shop_id` | read on existing rows, fixed on create | Must always belong to the vendor's shop |
| `primary_image_ref` | vendor writable | Maps to the existing image field or to one new single-image field if needed |
| `in_stock` | vendor writable | Availability flag |
| `stock_quantity` | vendor writable | Numeric inventory for MVP |
| `is_visible` | vendor writable | Hide instead of delete |
| `created_at` / `updated_at` | system managed | Treat as audit/system fields |
| existing catalog fields | vendor writable by business rules | Name/description/price/etc. must preserve the current backend contract |

Rules:

- Product deletion is out of scope.
- Product image scope is one primary image only.
- The exact existing business catalog fields must be preserved from the current backend schema/customer contract during implementation.

## 5. Orders

Existing table: `orders`

| Field | Access | Notes |
|------|--------|-------|
| `id` | read | Order identity |
| `shop_id` | read-only | Anchors vendor ownership |
| `user_id` | read-only | Customer identity link |
| `user_address_id` | read-only | Delivery/contact link |
| `status` | vendor writable | Restricted state machine |
| `rejection_reason` | vendor writable | Optional, relevant on rejection |
| `updated_at` | vendor writable/system stamped | Updated on status change |
| `order_details` | read-only | Full order content |
| `items_total` | read-only | Protected commercial field |
| `shipping_price` | read-only | Protected commercial field |
| `order_total` | read-only | Protected commercial field |

Allowed statuses:

- `تحت المراجعة`
- `يتم تحضيره`
- `خرج للتوصيل`
- `تم توصيله`
- `ملغي`

Allowed transitions:

- `تحت المراجعة -> يتم تحضيره`
- `تحت المراجعة -> ملغي`
- `يتم تحضيره -> خرج للتوصيل`
- `خرج للتوصيل -> تم توصيله`

Rules:

- `rejection_reason` is optional.
- Vendor must never edit customer identity, pricing, address linkage, or product linkage through the vendor app.

## 6. User Addresses

Existing table: `user_addresses`

Known logical fields for order contact:

| Field | Use |
|------|-----|
| address text | show in order details |
| phone number | Call and WhatsApp actions |
| address notes | show in order details |

Rules:

- Address rows are visible only when referenced by orders the vendor is allowed to see.
- The vendor app treats address data as read-only.

## 7. Push Tokens

Existing table: `user_push_tokens`

| Field | Use |
|------|-----|
| `user_id` | token ownership |
| token value | remote notification target |
| platform/device metadata | backend delivery/debugging as needed |
| timestamps | token freshness |

Rules:

- Vendors can manage only their own device tokens.
- Tokens exist only to support trusted backend notification delivery.

## 8. Analytics Summary

Logical read model, likely backed by SQL aggregation rather than a stored table.

| Field | Meaning |
|------|---------|
| `today_orders_count` | Orders created today for the owned shop |
| `today_revenue` | Same-day revenue total for the owned shop |
| `active_orders_count` | Orders not yet completed/cancelled |
| `cancelled_orders_today` | Orders cancelled today |

Rules:

- "Today" must follow Egypt business-day expectations consistently.
- Charts and historical reports are out of scope.

## 9. Storage Object Layout

Logical product image object format:

- bucket: dedicated product image bucket
- object path: `shops/{shopId}/products/{generatedFileName}`
- one current primary image reference per product row

Rules:

- Vendor uploads must be limited to the owned shop path.
- Public read compatibility should be preserved only if the shared customer-facing contract depends on public product image URLs.
