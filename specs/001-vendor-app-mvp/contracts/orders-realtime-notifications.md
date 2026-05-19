# Contract: Orders, Realtime, and Notifications

## Purpose

Define the vendor-facing order flow, allowed mutations, live updates, and new-order alert behavior.

## Order Read Contract

Vendor-visible order data must be scoped to the single owned shop.

Required detail payload includes:

- order identity
- current status
- order details/items summary
- totals shown as read-only
- customer address
- customer phone number
- address notes

## Order Mutation Contract

Vendor may update only:

- `status`
- `rejection_reason`
- `updated_at`

Vendor may never update:

- `user_id`
- `shop_id`
- `product_id`
- `user_address_id`
- `order_details`
- `items_total`
- `shipping_price`
- `order_total`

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

`rejection_reason` remains optional.

## Realtime Contract

- Subscribe only after shop ownership is resolved.
- Limit order event listening to the owned `shop_id`.
- Refresh order list/detail state on relevant inserts and updates.
- Deduplicate rapid FCM + Realtime events by `order_id` and latest known timestamp.

## Notification Contract

Remote payload should include enough data to route safely:

| Field | Required | Purpose |
|------|----------|---------|
| `type` | yes | Identify vendor new-order notification |
| `order_id` | yes | Open order details |
| `shop_id` | yes | Defensive ownership verification |

Foreground behavior:

- show alert
- play sound
- refresh orders

Background behavior:

- show system notification with sound
- open order details on tap

Android requirements:

- channel id: `new_orders_channel`
- raw sound name: `order_notification`
- raw file path: `android/app/src/main/res/raw/order_notification.mp3`
