# Implementation Plan: Vendor App MVP

**Branch**: `001-vendor-app-mvp` | **Date**: 2026-05-19 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-vendor-app-mvp/spec.md`

## Summary

Build the first Makanak Vendors MVP as a separate Flutter mobile app for one vendor and one shop. The implementation will use Flutter + Dart with Cubit and GetIt on the client, Supabase for auth/data/storage/realtime, and Firebase Messaging plus `flutter_local_notifications` for new-order alerts. The plan keeps reads simple and client-driven, pushes security and ownership guarantees into Supabase policies and database rules, treats push delivery as a trusted backend integration, and preserves Arabic-first, RTL-first UX from the first usable release.

## Technical Context

**Language/Version**: Dart 3.7.2 from the current repo `pubspec.yaml`; Flutter stable compatible with the active local SDK

**Primary Dependencies**: Flutter SDK, `flutter_bloc`, `get_it`, `supabase_flutter`, `firebase_core`, `firebase_messaging`, `flutter_local_notifications`, `url_launcher`, `image_picker`, `flutter_localizations`

**Storage**: Supabase Postgres for operational data, Supabase Storage for a single primary product image, Supabase-managed local auth session persistence; no separate local database in v1

**Testing**: `flutter_test`, `bloc_test`, `mocktail`, `integration_test`, SQL/RLS verification, and targeted Android/iOS manual validation for notifications and launcher flows

**Target Platform**: Android and iOS phones, Arabic-first and RTL-first

**Project Type**: Separate Flutter vendor mobile app with feature-first structure and lightweight Clean Architecture boundaries

**Performance Goals**: Fast auth-gate routing, order/product refresh that feels immediate on normal mobile networks, no heavy work on the UI thread, and responsive vendor flows on common phone sizes

**Constraints**: No business logic in widgets, no customer app changes, one vendor owns exactly one shop in v1, email/password login only, backend-controlled push sending only, localized-ready copy, Cairo font, primary color `#004AAD`

**Scale/Scope**: Greenfield vendor MVP spanning auth, dashboard, orders, products, analytics, settings, realtime, storage, RLS, and push integration

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- [x] Layer boundaries are explicit: widgets stay focused on rendering and actions, Cubits coordinate UI state, repositories/data sources own Supabase access, and shared services stay in `core`.
- [x] User-facing copy, reusable values, and responsive sizing strategy are defined: Arabic-first copy must stay centralized and reusable sizing will live in shared `core` helpers rather than raw widget hardcoding.
- [x] Loading, empty, error, and success states are specified: auth, orders, products, analytics, and settings all require explicit state handling with non-technical error messages.
- [x] New dependencies, permissions, and background behavior are justified: Firebase Messaging, local notifications, image picking, and launcher behavior all serve explicit MVP requirements and need platform-compliant setup only.
- [x] Verification is planned honestly: implementation must include `flutter analyze`, targeted tests, and manual notification/contact verification before the feature is called complete.

## Project Structure

### Documentation (this feature)

```text
specs/001-vendor-app-mvp/
|-- plan.md
|-- research.md
|-- data-model.md
|-- quickstart.md
|-- contracts/
|   |-- analytics-contact-actions.md
|   |-- auth-access.md
|   |-- orders-realtime-notifications.md
|   `-- products-shop-management.md
`-- tasks.md
```

### Source Code (repository root)

```text
lib/
|-- core/
|   |-- config/
|   |-- constants/
|   |-- di/
|   |-- errors/
|   |-- l10n/
|   |-- routing/
|   |-- services/
|   |   |-- contact_actions/
|   |   |-- notifications/
|   |   `-- realtime/
|   |-- themes/
|   `-- utils/
|-- shared/
|   |-- dialogs/
|   |-- sheets/
|   |-- widgets/
|   `-- views/
|-- features/
|   |-- analytics/
|   |-- auth/
|   |-- dashboard/
|   |-- orders/
|   |-- products/
|   `-- settings/
`-- main.dart

test/
assets/
android/
ios/
```

**Structure Decision**: Use the repo constitution's feature-first layout with `presentation`, `domain`, and `data` folders inside each feature, but do not create `usecases/` by default. Cubits, repositories, and remote data sources are enough for this MVP unless a later task reveals repeated multi-step business workflows that truly deserve a use-case layer.

## Data Model

Detailed field notes live in [data-model.md](./data-model.md). The implementation will center on these logical entities:

- `AccessContext`: authenticated user id, resolved `profiles.role`, assigned shop presence, and owned shop identity.
- `Shop`: the single vendor-owned row from `shops`, with vendor-write scope limited to `is_open` and `working_hours`.
- `Product`: a shop-scoped catalog item with existing business catalog fields plus one primary image reference, `in_stock`, `stock_quantity`, and `is_visible`.
- `Order`: a shop-scoped purchase record with read-only commercial data and vendor-write scope limited to `status`, `rejection_reason`, and `updated_at`.
- `UserAddress`: the customer address snapshot exposed only through visible vendor orders, including address text, phone, and notes.
- `VendorAnalyticsSummary`: same-day metrics for today order count, today revenue, active orders count, and cancelled orders today.
- `VendorPushToken`: the vendor device token record stored in `user_push_tokens` for trusted backend notification delivery.

## Supabase / RLS Plan

- Treat `shops.owner_id = auth.uid()` as the root ownership rule for all vendor-visible business data.
- Use Supabase Auth email/password sign-in only; the app must immediately resolve `profiles.role` after session restoration or login.
- `profiles`: allow the authenticated user to read only their own profile record; no vendor-side profile mutation is needed in v1.
- `shops`: allow reading only the owned shop; allow updates only to `is_open` and `working_hours`, enforced with column privileges and RLS against the owned row.
- `orders`: allow reading only rows whose `shop_id` belongs to the authenticated vendor's owned shop. Allow updates only to `status`, `rejection_reason`, and `updated_at`, backed by database validation for the approved status graph.
- `products`: allow read, insert, and update only for products under the owned shop. Block deletion in v1 and rely on `is_visible` for hiding.
- `user_addresses`: allow read only for addresses referenced by vendor-visible orders so customer contact data never becomes a general directory.
- `user_push_tokens`: allow the authenticated user to upsert, rotate, and remove only their own device tokens.
- `notifications` and `order_status_notifications`: treat these as backend-managed records unless an implementation need emerges for vendor-side read access.
- `storage.objects`: create bucket-specific policies that allow product image uploads only within the owned shop's folder path.
- Use backend-side validation for order status transitions and rejection behavior instead of trusting the Flutter client.
- Keep authorization data out of editable JWT user metadata. Role checks come from `profiles.role`, and ownership checks come from `shops.owner_id`.
- If any new SQL objects are added for analytics or security helpers, explicitly verify their Data API exposure and grants during implementation rather than assuming Supabase defaults.

## Notification Architecture

- Register Firebase Messaging in the vendor app and store the device token in `user_push_tokens` after access is confirmed.
- Use a trusted backend integration path to send new-order pushes. The preferred plan is a Supabase Edge Function or equivalent trusted server path that has access to FCM credentials and vendor tokens.
- Foreground behavior: `firebase_messaging` receives the remote message, the app shows an in-app/local notification using `flutter_local_notifications`, plays the configured order sound, and refreshes orders/dashboard state.
- Background and terminated behavior: the system notification comes from FCM, uses the new-order channel and sound, and opens order details when tapped.
- Android notification requirements for v1:
  - channel id: `new_orders_channel`
  - sound resource: `android/app/src/main/res/raw/order_notification.mp3`
  - sound reference: `RawResourceAndroidNotificationSound('order_notification')`
- Deep-link payload should minimally include `type`, `order_id`, and `shop_id` so the app can route safely after launch.
- iOS still needs audible notification behavior, but the current approved custom-sound requirement is fully specified only for Android. The v1 plan allows default iOS alert sound unless a later asset packaging step adds an iOS custom sound variant.

## Realtime Order Update Approach

- Subscribe to Supabase Realtime Postgres Changes on `orders` only after the app resolves the owned `shop_id`.
- Scope each subscription to the single owned shop so the vendor app never listens to global order traffic.
- Use Realtime for in-app freshness and immediate list/detail sync, not as the sole alert channel.
- On `INSERT`, refresh visible order collections and dashboard metrics; if the app is already showing that order, update in place instead of pushing a duplicate navigation event.
- On `UPDATE`, refresh the affected order detail and any list section that depends on the changed status.
- Deduplicate FCM and Realtime handling by `order_id` and latest `updated_at` so foreground alerts do not cause noisy double-refresh behavior.
- On reconnect or app resume, trigger a defensive orders refresh because mobile Realtime connections are not guaranteed to stay perfect across background cycles.

## Product Image Upload Approach

- Use a dedicated Supabase Storage bucket for vendor product images with public read compatibility if the existing customer-facing product contract already expects directly accessible image URLs.
- Restrict writes through Storage RLS so vendors can upload only into their owned shop folder.
- Store one canonical primary image reference per product. The logical path format for v1 is `shops/{shopId}/products/{generatedFileName}`.
- New product flow: choose image, upload it, then save the resulting storage path/reference alongside the product data.
- Edit product flow: upload replacement image first, update the product row to the new image reference, then attempt best-effort cleanup of the previous image when safe.
- Do not add multi-image galleries, image editing, cropping workflows, or standalone media management in v1.
- Before implementation, map the logical primary image field to the existing `products` schema. If the current schema lacks a suitable column, add exactly one primary image reference field rather than designing a larger media model.

## Customer Contact via `url_launcher`

- Centralize Egyptian phone normalization in a shared service so order details, call, and WhatsApp actions all use one normalization rule.
- Normalize these common cases before launch:
  - `010xxxxxxxx` style local numbers -> `+2010xxxxxxxx`
  - `0020...` -> `+20...`
  - existing `+20...` numbers remain unchanged
  - spaces, hyphens, and parentheses are stripped
- Call action launches `tel:` with the normalized number.
- WhatsApp action first attempts a native WhatsApp deep link and may fall back to a `wa.me` URL with an encoded order-related message.
- The message must open as a draft only and must never send automatically.
- If the device cannot launch the dialer or WhatsApp, the app must show a clear vendor-friendly message instead of a raw exception.
- Platform launch queries and URL scheme declarations must be included during implementation for reliable `canLaunchUrl` checks.

## Testing / Verification Strategy

- Static verification:
  - `flutter analyze`
  - project lint compliance
  - no hardcoded user-facing widget text in touched flows
- Unit tests:
  - Egyptian phone normalization
  - order status transition validation helpers if mirrored client-side for UX
  - analytics DTO/entity mapping
  - product image path builder and upload error mapping
- Cubit tests:
  - auth gate routing for vendor, non-vendor, and no-shop states
  - orders list refresh on FCM/realtime signals
  - product save/edit states including image upload failure handling
  - settings/shop availability update states
- Widget tests:
  - login screen validation and loading/error states
  - access denied and no-shop screens
  - orders list, order details, and reject bottom sheet states
  - products list empty/loaded states
  - analytics summary cards and settings/profile shell
- Manual mobile verification:
  - sign in with vendor and non-vendor accounts
  - shop ownership isolation across at least two vendor accounts
  - allowed order transitions only
  - optional rejection reason behavior
  - call and WhatsApp launch behavior on a real device
  - foreground notification, background notification, and tap-through to order details
  - product image upload/replacement and `is_visible` hiding flow
  - RTL layout and Cairo font readability on small phones
- Backend verification:
  - RLS policy checks for cross-shop isolation
  - database validation for order transition rules
  - storage upload policy checks for wrong-shop paths
  - trusted push path smoke test with a real device token before release

## Risks and Mitigations

| Risk | Why It Matters | Mitigation |
|------|----------------|------------|
| Vendor app repo is still the default Flutter starter app | Planning can drift from the real bootstrap work still needed before feature code begins | Start implementation with app shell cleanup, theme/localization setup, and dependency wiring before feature screens |
| Notification sound asset is currently mismatched in the repo (`assets/soundes/order_notification.mp3.mp4`) and Android raw resource is missing | The approved Android notification sound contract will fail if asset naming stays inconsistent | Normalize the asset file early and add the required `res/raw/order_notification.mp3` resource before notification testing |
| Shared backend with the customer app can be broken by unsafe schema or storage changes | Vendor work could accidentally regress the customer experience | Preserve existing product/order contracts, prefer additive schema changes, and test against live-like shared data |
| RLS or column grants can silently overexpose or underexpose data | A vendor could see another shop's data, or legitimate updates could fail with zero rows affected | Verify policies with at least two vendor accounts and direct SQL/API checks, especially for `UPDATE` + `SELECT` combinations |
| Trusted push sender path may not exist yet | Flutter work alone cannot deliver background new-order alerts | Treat the backend sender as a release dependency and prove it with a device-token smoke test before launch |
| Realtime and FCM can produce duplicate updates | Vendors may hear repeated sounds or see redundant refresh behavior | Deduplicate by `order_id` and latest timestamp, and separate alerting from silent data refresh |
| Product schema may not yet have a clean single image reference column | Product image upload can stall if the write target is ambiguous | Confirm the current product image field used by the shared backend, or add one explicit primary image field only |
| RTL and Arabic typography issues often appear late | Text clipping and reversed layouts create a poor first impression for the target audience | Make RTL and small-screen checks part of widget/manual verification, not a final polish step |
| Supabase API exposure behavior changes over time | New tables/views/functions may not be callable even when SQL exists | Explicitly verify grants/exposure for any new database surface instead of assuming default exposure |

## Post-Design Constitution Check

- [x] Layer boundaries remain clean in the planned structure.
- [x] Localization-ready, Arabic-first, and responsive expectations are explicit.
- [x] Loading, empty, error, and success states are covered in the test strategy.
- [x] Store-sensitive behavior is limited to justified notification, launcher, and image-picker surfaces.
- [x] Verification is concrete and does not claim implementation or tests that have not happened yet.

## Complexity Tracking

No constitution violations currently require an exception. The only added complexity is the minimum required by the feature itself: push messaging, local notifications, image upload, and backend security rules.
