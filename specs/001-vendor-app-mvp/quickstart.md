# Quickstart: Vendor App MVP Plan Follow-Through

This document describes how to execute the approved plan without jumping straight into task generation from memory.

## Scope Reminder

- Work in `D:\flutter\makanak_vendors`
- Planning artifacts live in `D:\flutter\makanak_vendors\my-project\specs\001-vendor-app-mvp`
- Customer app at `D:\flutter\makanak` is reference-only
- Do not treat this document as permission to change the customer app

## Recommended Implementation Order

1. Bootstrap the vendor app shell.
   - Remove starter app scaffolding.
   - Add approved dependencies.
   - Set up app theme, Cairo font, Arabic/RTL defaults, routing shell, and dependency injection.

2. Wire Supabase access and auth gate.
   - Initialize Supabase.
   - Restore session and resolve `profiles.role` plus owned shop.
   - Implement Splash/Auth Gate, Login, Access Denied, and No Shop Assigned routing.

3. Lock down backend access before feature screens depend on it.
   - Add or verify RLS policies.
   - Add order transition validation.
   - Add storage policies for product image uploads.
   - Add analytics summary backend contract if needed.

4. Build core vendor flows.
   - Dashboard and analytics summary
   - Orders list and order details
   - Reject bottom sheet and order transition updates
   - Product list, add, edit, visibility, and stock controls
   - Settings/Profile with shop availability updates

5. Add realtime and notifications.
   - Supabase Realtime order subscriptions
   - FCM token registration
   - Foreground local notification presentation
   - Background tap-through to order details

6. Finish contact actions and production checks.
   - Egyptian phone normalization
   - Dialer and WhatsApp launching
   - Friendly failure messaging
   - Real-device verification

## Verification Commands

Run these during implementation, not now:

```powershell
flutter pub get
flutter analyze
flutter test
```

Add targeted commands later if integration tests or backend SQL verification scripts are introduced.

## Manual Verification Checklist

- Vendor account can sign in and reach the dashboard.
- Non-vendor account sees Access Denied and is signed out.
- Vendor with no assigned shop sees No Shop Assigned.
- Only owned shop orders/products are visible.
- Invalid order transitions are blocked.
- Product hide flow works via `is_visible` without delete.
- Product image upload/replacement works for the owned shop only.
- Foreground and background new-order notifications both alert correctly.
- Tapping a notification opens the correct order details.
- Call and WhatsApp buttons open safe draft/contact flows.
- Arabic text, Cairo font, and RTL layout remain readable on small phones.

## Notes for the Next Spec Kit Step

When this plan is accepted, the next workflow step is `/speckit.tasks`. That step should break the work into reviewable, architecture-safe tasks that mirror the structure in `plan.md`, `research.md`, `data-model.md`, and `contracts/`.
