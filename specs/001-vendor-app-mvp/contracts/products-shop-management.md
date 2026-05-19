# Contract: Products and Shop Management

## Purpose

Define vendor product management, image upload scope, and allowed shop-setting edits.

## Product Read Contract

- Show only products belonging to the vendor's owned shop.
- Hidden products remain editable by the vendor.

## Product Write Contract

The vendor MVP must support:

- add product
- edit product
- replace one primary image
- update `in_stock`
- update `stock_quantity`
- update `is_visible`

Rules:

- Product deletion is out of scope.
- `is_visible` is the hide mechanism for v1.
- Exact existing product catalog fields must stay compatible with the shared backend/customer contract.

## Product Image Contract

- One primary image only in v1.
- Image must be stored under the owned shop path in Supabase Storage.
- Product row stores one canonical image reference/path.

## Shop Update Contract

Vendor may update only:

- `is_open`
- `working_hours`

Vendor may not update:

- `owner_id`
- `is_active`
- `is_visible`
- `category`

`working_hours` remains a simple text field in v1.
