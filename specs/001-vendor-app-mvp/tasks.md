# Tasks: Vendor App MVP

**Input**: Design documents from `/specs/001-vendor-app-mvp/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Include verification tasks for every story. Prefer `flutter analyze` plus targeted unit, widget, and cubit tests. Add explicit manual verification tasks where device or backend behavior is required.

**Organization**: Tasks are grouped by user story so each increment stays reviewable and independently testable once its dependencies are complete.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel once its direct dependencies are complete
- **[Story]**: Which user story the task belongs to (`US1`, `US2`, `US3`, `US4`)
- Every task includes exact file paths

## Path Conventions

- **Flutter app**: `lib/`, `test/`, `assets/`, `android/`, `ios/`
- **Backend artifacts for vendor app**: `supabase/migrations/`, `supabase/functions/`, `supabase/tests/`
- **Spec Kit docs**: `my-project/specs/001-vendor-app-mvp/`
- **Customer app**: `D:\flutter\makanak` is reference-only and must not be modified

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Bootstrap the separate vendor app, normalize assets early, and prepare the project for feature work.

- [ ] T001 Update `pubspec.yaml` with approved runtime and dev dependencies, Cairo font declarations, asset declarations, and localization configuration for the vendor app.
- [ ] T002 Normalize the notification sound asset from `assets/soundes/order_notification.mp3.mp4` to `assets/sounds/order_notification.mp3` and align the declared Flutter asset path in `pubspec.yaml`.
- [ ] T003 Add the Android raw notification sound resource at `android/app/src/main/res/raw/order_notification.mp3` from the normalized vendor asset.
- [ ] T004 Replace the starter counter bootstrap in `lib/main.dart` and create the root vendor app shell in `lib/app.dart`.
- [ ] T005 Create shared vendor app foundation in `lib/core/constants/app_colors.dart`, `lib/core/themes/app_theme.dart`, `lib/core/utils/responsive_helper.dart`, `lib/core/l10n/app_strings.dart`, `lib/core/routing/app_router.dart`, and `lib/core/di/service_locator.dart`.
- [ ] T006 Update platform configuration for notifications, URL launching, app identity, and RTL-safe startup in `android/app/src/main/AndroidManifest.xml`, `android/app/build.gradle.kts`, `ios/Runner/Info.plist`, and `ios/Runner/AppDelegate.swift`.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Put backend safety, shared services, and verification gates in place before any vendor screen depends on them.

**CRITICAL**: No user story work should begin until this phase is complete and verified.

- [ ] T007 Create Supabase bootstrap and environment wiring in `lib/core/config/supabase_config.dart` and `lib/core/services/supabase/supabase_bootstrap.dart`.
- [ ] T008 [P] Create shared failure, loading, empty, and retry infrastructure in `lib/core/errors/app_failure.dart`, `lib/core/errors/error_mapper.dart`, and `lib/shared/views/state_view.dart`.
- [ ] T009 Create vendor-access RLS and grants for `profiles`, `shops`, `orders`, `products`, `user_addresses`, and `user_push_tokens` in `supabase/migrations/20260519_001_vendor_access_rls.sql`.
- [ ] T010 Create backend guards for allowed order transitions and restricted shop/order writable fields in `supabase/migrations/20260519_002_vendor_order_and_shop_guards.sql`.
- [ ] T011 Create the product image bucket and storage policies in `supabase/migrations/20260519_003_vendor_product_storage.sql`.
- [ ] T012 Create the analytics summary SQL or RPC contract and required grants in `supabase/migrations/20260519_004_vendor_analytics_summary.sql`.
- [ ] T013 Create the trusted backend notification sender scaffold in `supabase/functions/vendor_new_order_push/index.ts` and `supabase/functions/vendor_new_order_push/README.md`.
- [ ] T014 Create multi-vendor RLS, Data API exposure, and contract verification scripts in `supabase/tests/vendor_rls_checks.sql` and `supabase/tests/vendor_contract_smoke_test.md`.
- [ ] T015 Wire shared service registration for Supabase, repositories, notifications, realtime, and contact actions in `lib/core/di/service_locator.dart`.

**Checkpoint**: Foundation ready. Backend access rules, storage policy, and notification sender contract are in place before screen work starts.

---

## Phase 3: User Story 1 - Secure Vendor Access (Priority: P1)

**Goal**: Let only valid vendor accounts with an assigned shop enter the vendor app.

**Independent Test**: Sign in with an assigned vendor account, a non-vendor account, and a vendor account without a shop, then confirm each route lands on the correct screen and no restricted data is exposed.

### Tests for User Story 1

- [ ] T016 [P] [US1] Add auth gate cubit coverage in `test/features/auth/presentation/manager/auth_gate_cubit_test.dart`.
- [ ] T017 [P] [US1] Add widget flow coverage for splash, login, access denied, and no-shop routes in `test/features/auth/presentation/views/auth_gate_flow_test.dart`.

### Implementation for User Story 1

- [ ] T018 [P] [US1] Create auth and access entities plus repository contracts in `lib/features/auth/domain/entities/access_context.dart` and `lib/features/auth/domain/repos/auth_repository.dart`.
- [ ] T019 [P] [US1] Implement Supabase auth, profile, and owned-shop data access in `lib/features/auth/data/models/access_context_model.dart`, `lib/features/auth/data/data_sources/auth_remote_data_source.dart`, and `lib/features/auth/data/repos/auth_repository_impl.dart`.
- [ ] T020 [US1] Implement session restore, login, sign-out, and access-resolution state in `lib/features/auth/presentation/manager/auth_gate_cubit.dart` and `lib/features/auth/presentation/manager/login_cubit.dart`.
- [ ] T021 [US1] Build the auth-entry screens in `lib/features/auth/presentation/views/splash_auth_gate_view.dart`, `lib/features/auth/presentation/views/login_view.dart`, `lib/features/auth/presentation/views/access_denied_view.dart`, and `lib/features/auth/presentation/views/no_shop_assigned_view.dart`.
- [ ] T022 [US1] Register protected vendor routing and post-login navigation in `lib/core/routing/app_router.dart` and `lib/app.dart`.
- [ ] T023 [US1] Add localized validation and user-friendly auth error copy in `lib/core/l10n/app_strings.dart` and `lib/features/auth/presentation/widgets/login_form.dart`.
- [ ] T024 [US1] Run `flutter analyze` plus vendor, non-vendor, and no-shop verification using `test/features/auth/` and record the result in `my-project/specs/001-vendor-app-mvp/checklists/requirements.md`.

**Checkpoint**: User Story 1 is functional and blocks all non-vendor or unassigned access safely.

---

## Phase 4: User Story 2 - Manage Orders and Contact Customers (Priority: P2)

**Goal**: Let a signed-in vendor view only their shop orders, perform allowed status transitions, reject orders, and contact customers from order details.

**Independent Test**: Open orders for the assigned shop, perform valid and invalid status changes, reject an eligible order with or without a reason, and confirm call and WhatsApp actions behave safely.

### Tests for User Story 2

- [ ] T025 [P] [US2] Add repository and status-rule coverage in `test/features/orders/data/orders_repository_impl_test.dart` and `test/features/orders/domain/order_status_rules_test.dart`.
- [ ] T026 [P] [US2] Add cubit and widget coverage for orders list, order details, and reject flow in `test/features/orders/presentation/manager/orders_cubit_test.dart` and `test/features/orders/presentation/views/order_details_view_test.dart`.

### Implementation for User Story 2

- [ ] T027 [P] [US2] Create order, order-status, and customer-contact entities plus repository contracts in `lib/features/orders/domain/entities/order_entity.dart`, `lib/features/orders/domain/entities/order_status.dart`, `lib/features/orders/domain/entities/customer_contact.dart`, and `lib/features/orders/domain/repos/orders_repository.dart`.
- [ ] T028 [P] [US2] Implement order and address mapping plus vendor-safe Supabase reads and updates in `lib/features/orders/data/models/order_model.dart`, `lib/features/orders/data/models/user_address_model.dart`, `lib/features/orders/data/data_sources/orders_remote_data_source.dart`, and `lib/features/orders/data/repos/orders_repository_impl.dart`.
- [ ] T029 [P] [US2] Implement Egyptian phone normalization and launcher services in `lib/core/services/contact_actions/egypt_phone_normalizer.dart` and `lib/core/services/contact_actions/url_launcher_contact_action_service.dart`.
- [ ] T030 [US2] Implement order list and order details state management in `lib/features/orders/presentation/manager/orders_cubit.dart` and `lib/features/orders/presentation/manager/order_details_cubit.dart`.
- [ ] T031 [US2] Build the order management UI in `lib/features/orders/presentation/views/orders_list_view.dart`, `lib/features/orders/presentation/views/order_details_view.dart`, and `lib/features/orders/presentation/widgets/reject_order_bottom_sheet.dart`.
- [ ] T032 [US2] Add guarded transition controls and customer contact actions in `lib/features/orders/presentation/widgets/order_status_actions.dart` and `lib/features/orders/presentation/widgets/order_contact_actions.dart`.
- [ ] T033 [US2] Verify allowed transitions, optional rejection reason behavior, and call or WhatsApp launching with `test/features/orders/` and record results in `my-project/specs/001-vendor-app-mvp/checklists/requirements.md`.

**Checkpoint**: User Story 2 is independently usable for order handling and customer contact inside the authenticated vendor shell.

---

## Phase 5: User Story 3 - Maintain Shop Products and Availability (Priority: P3)

**Goal**: Let a signed-in vendor manage shop products, upload or replace one primary image, adjust availability fields, and update allowed shop settings.

**Independent Test**: Open the vendor's products, add a product with an image, edit an existing product, toggle `is_visible`, update `in_stock` and `stock_quantity`, and update `is_open` plus `working_hours` without touching restricted shop fields.

### Tests for User Story 3

- [ ] T034 [P] [US3] Add product repository and image-upload coverage in `test/features/products/data/products_repository_impl_test.dart` and `test/features/products/data/product_image_upload_service_test.dart`.
- [ ] T035 [P] [US3] Add cubit and widget coverage for products and shop settings in `test/features/products/presentation/manager/product_form_cubit_test.dart`, `test/features/products/presentation/views/products_list_view_test.dart`, and `test/features/settings/presentation/manager/shop_settings_cubit_test.dart`.

### Implementation for User Story 3

- [ ] T036 [P] [US3] Create product and shop-setting entities plus repository contracts in `lib/features/products/domain/entities/product_entity.dart`, `lib/features/products/domain/repos/products_repository.dart`, `lib/features/settings/domain/entities/shop_settings.dart`, and `lib/features/settings/domain/repos/shop_repository.dart`.
- [ ] T037 [P] [US3] Implement vendor-safe product and shop data access in `lib/features/products/data/models/product_model.dart`, `lib/features/products/data/data_sources/products_remote_data_source.dart`, `lib/features/products/data/repos/products_repository_impl.dart`, `lib/features/settings/data/data_sources/shop_remote_data_source.dart`, and `lib/features/settings/data/repos/shop_repository_impl.dart`.
- [ ] T038 [P] [US3] Implement single-image upload and replacement flow in `lib/features/products/data/data_sources/product_image_storage_data_source.dart` and `lib/features/products/data/services/product_image_upload_service.dart`.
- [ ] T039 [US3] Implement products list and product form state in `lib/features/products/presentation/manager/products_cubit.dart` and `lib/features/products/presentation/manager/product_form_cubit.dart`.
- [ ] T040 [US3] Build Products List, Add Product, and Edit Product UI in `lib/features/products/presentation/views/products_list_view.dart`, `lib/features/products/presentation/views/product_form_view.dart`, and `lib/features/products/presentation/widgets/product_form_fields.dart`.
- [ ] T041 [US3] Implement vendor shop availability settings in `lib/features/settings/presentation/manager/shop_settings_cubit.dart` and `lib/features/settings/presentation/views/settings_profile_view.dart`.
- [ ] T042 [US3] Verify image upload or replacement, `in_stock`, `stock_quantity`, `is_visible`, `is_open`, and `working_hours` behavior with `test/features/products/`, `test/features/settings/`, and record results in `my-project/specs/001-vendor-app-mvp/checklists/requirements.md`.

**Checkpoint**: User Story 3 is independently usable for catalog and shop availability management.

---

## Phase 6: User Story 4 - Stay Aware of New Orders and Shop Performance (Priority: P4)

**Goal**: Let a signed-in vendor receive audible new-order alerts, open the correct order from notifications, and review daily dashboard and analytics summary metrics.

**Independent Test**: Trigger a new order while the app is in foreground and background, confirm the correct sound and navigation behavior, then verify the dashboard and analytics numbers against same-day order data.

### Tests for User Story 4

- [ ] T043 [P] [US4] Add analytics, notification, and realtime service coverage in `test/features/analytics/data/analytics_repository_impl_test.dart`, `test/core/services/notifications/local_notification_service_test.dart`, and `test/core/services/realtime/orders_realtime_service_test.dart`.
- [ ] T044 [P] [US4] Add cubit and widget coverage for dashboard, analytics, and notification deep-linking in `test/features/dashboard/presentation/manager/dashboard_cubit_test.dart`, `test/features/analytics/presentation/views/analytics_summary_view_test.dart`, and `test/features/orders/presentation/notification_open_order_test.dart`.

### Implementation for User Story 4

- [ ] T045 [P] [US4] Create analytics entities, repositories, and remote data access in `lib/features/analytics/domain/entities/vendor_analytics_summary.dart`, `lib/features/analytics/domain/repos/analytics_repository.dart`, `lib/features/analytics/data/data_sources/analytics_remote_data_source.dart`, and `lib/features/analytics/data/repos/analytics_repository_impl.dart`.
- [ ] T046 [P] [US4] Implement local notification, Firebase messaging, push-token, and realtime services in `lib/core/services/notifications/local_notification_service.dart`, `lib/core/services/notifications/firebase_messaging_service.dart`, `lib/core/services/notifications/push_token_service.dart`, and `lib/core/services/realtime/orders_realtime_service.dart`.
- [ ] T047 [US4] Implement dashboard and analytics state management in `lib/features/dashboard/presentation/manager/dashboard_cubit.dart` and `lib/features/analytics/presentation/manager/analytics_cubit.dart`.
- [ ] T048 [US4] Build Vendor Dashboard and Analytics Summary UI in `lib/features/dashboard/presentation/views/vendor_dashboard_view.dart`, `lib/features/dashboard/presentation/widgets/dashboard_summary_cards.dart`, and `lib/features/analytics/presentation/views/analytics_summary_view.dart`.
- [ ] T049 [US4] Integrate foreground or background order alert routing and order-details deep linking in `lib/app.dart`, `lib/core/routing/app_router.dart`, and `lib/features/orders/presentation/manager/order_notification_coordinator.dart`.
- [ ] T050 [US4] Connect vendor token registration to the trusted backend sender and treat the smoke test as a release dependency in `supabase/functions/vendor_new_order_push/index.ts`, `supabase/tests/vendor_push_smoke_test.md`, and `lib/features/auth/presentation/manager/auth_gate_cubit.dart`.
- [ ] T051 [US4] Verify today metrics, realtime refresh, foreground sound, background tap-through, and safe sign-out or profile behavior with `test/features/dashboard/`, `test/features/analytics/`, and record results in `my-project/specs/001-vendor-app-mvp/checklists/requirements.md`.

**Checkpoint**: User Story 4 is independently usable once the backend sender smoke test passes and the app opens the correct order from notifications.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Final cleanup, release checks, and shared verification across the whole vendor MVP.

- [ ] T052 [P] Update implementation runbook and any changed verification notes in `my-project/specs/001-vendor-app-mvp/quickstart.md` and `my-project/specs/001-vendor-app-mvp/checklists/requirements.md`.
- [ ] T053 Remove starter leftovers, dead code, unused imports, and obsolete assets across `lib/`, `assets/`, `android/`, and `ios/`.
- [ ] T054 [P] Run the final verification suite with `flutter analyze`, `flutter test`, device notification checks, and contact-action checks, then record outcomes in `my-project/specs/001-vendor-app-mvp/checklists/requirements.md`.
- [ ] T055 Confirm the customer app at `D:\flutter\makanak` remained reference-only and document any shared-backend assumptions in `my-project/specs/001-vendor-app-mvp/quickstart.md`.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Starts immediately.
- **Foundational (Phase 2)**: Depends on Setup and blocks all story work.
- **User Story 1 (Phase 3)**: Depends on Foundational completion.
- **User Story 2 (Phase 4)**: Depends on Foundational and User Story 1 because order flows require the authenticated vendor shell.
- **User Story 3 (Phase 5)**: Depends on Foundational and User Story 1 because product and shop flows require the authenticated vendor shell.
- **User Story 4 (Phase 6)**: Depends on Foundational, User Story 1, and the order detail route from User Story 2 for notification tap-through.
- **Polish (Phase 7)**: Depends on all intended user stories being complete.

### User Story Dependencies

- **US1**: First deliverable and authentication gate for the rest of the MVP.
- **US2**: Requires authenticated shop context from US1.
- **US3**: Requires authenticated shop context from US1.
- **US4**: Requires authenticated shop context from US1 and reuses order navigation from US2.

### Within Each User Story

- Test scaffolding before or alongside implementation for the risky paths.
- Data and repository work before cubits.
- Cubits before final UI wiring.
- UI before story verification.
- Story verification before moving to the next release candidate.

### Parallel Opportunities

- T008 can run in parallel with T009-T014 once T007 is in place.
- T016 and T017 can run in parallel for US1.
- T018 and T019 can run in parallel for US1.
- T025 and T026 can run in parallel for US2.
- T027, T028, and T029 can run in parallel for US2.
- T034 and T035 can run in parallel for US3.
- T036, T037, and T038 can run in parallel for US3.
- T043 and T044 can run in parallel for US4.
- T045 and T046 can run in parallel for US4.
- T052 and T054 can run in parallel during final polish.

---

## Parallel Example: User Story 1

```text
Task: "Add auth gate cubit coverage in test/features/auth/presentation/manager/auth_gate_cubit_test.dart"
Task: "Add widget flow coverage for splash, login, access denied, and no-shop routes in test/features/auth/presentation/views/auth_gate_flow_test.dart"
Task: "Create auth and access entities plus repository contracts in lib/features/auth/domain/entities/access_context.dart and lib/features/auth/domain/repos/auth_repository.dart"
```

## Parallel Example: User Story 2

```text
Task: "Add repository and status-rule coverage in test/features/orders/data/orders_repository_impl_test.dart and test/features/orders/domain/order_status_rules_test.dart"
Task: "Implement order and address mapping plus vendor-safe Supabase reads and updates in lib/features/orders/data/models/order_model.dart, lib/features/orders/data/models/user_address_model.dart, lib/features/orders/data/data_sources/orders_remote_data_source.dart, and lib/features/orders/data/repos/orders_repository_impl.dart"
Task: "Implement Egyptian phone normalization and launcher services in lib/core/services/contact_actions/egypt_phone_normalizer.dart and lib/core/services/contact_actions/url_launcher_contact_action_service.dart"
```

## Parallel Example: User Story 3

```text
Task: "Add product repository and image-upload coverage in test/features/products/data/products_repository_impl_test.dart and test/features/products/data/product_image_upload_service_test.dart"
Task: "Implement vendor-safe product and shop data access in lib/features/products/data/models/product_model.dart, lib/features/products/data/data_sources/products_remote_data_source.dart, lib/features/products/data/repos/products_repository_impl.dart, lib/features/settings/data/data_sources/shop_remote_data_source.dart, and lib/features/settings/data/repos/shop_repository_impl.dart"
Task: "Implement single-image upload and replacement flow in lib/features/products/data/data_sources/product_image_storage_data_source.dart and lib/features/products/data/services/product_image_upload_service.dart"
```

## Parallel Example: User Story 4

```text
Task: "Add analytics, notification, and realtime service coverage in test/features/analytics/data/analytics_repository_impl_test.dart, test/core/services/notifications/local_notification_service_test.dart, and test/core/services/realtime/orders_realtime_service_test.dart"
Task: "Create analytics entities, repositories, and remote data access in lib/features/analytics/domain/entities/vendor_analytics_summary.dart, lib/features/analytics/domain/repos/analytics_repository.dart, lib/features/analytics/data/data_sources/analytics_remote_data_source.dart, and lib/features/analytics/data/repos/analytics_repository_impl.dart"
Task: "Implement local notification, Firebase messaging, push-token, and realtime services in lib/core/services/notifications/local_notification_service.dart, lib/core/services/notifications/firebase_messaging_service.dart, lib/core/services/notifications/push_token_service.dart, and lib/core/services/realtime/orders_realtime_service.dart"
```

---

## Implementation Strategy

### MVP First (Secure Access Slice)

1. Complete Phase 1: Setup.
2. Complete Phase 2: Foundational.
3. Complete Phase 3: User Story 1.
4. Validate vendor, non-vendor, and no-shop routing.
5. Stop and review before starting order or product flows.

### Incremental Delivery

1. Deliver US1 to unlock the vendor shell.
2. Deliver US2 for core order operations.
3. Deliver US3 for catalog and shop availability updates.
4. Deliver US4 for alerts and operational visibility.
5. Finish with Phase 7 polish and release verification.

### Release Dependency Reminder

- The backend notification sender in `supabase/functions/vendor_new_order_push/` is a release dependency for US4.
- Do not call notification work complete until `supabase/tests/vendor_push_smoke_test.md` is executed and recorded.
- Keep `D:\flutter\makanak` reference-only throughout implementation.

---

## Notes

- [P] tasks touch different files and can be parallelized after their direct prerequisites are complete.
- Every story remains reviewable as its own increment, even though US2-US4 rely on the authenticated vendor shell from US1.
- Keep business logic out of widgets, preserve localized-ready copy, and verify backend safety before UI claims are treated as complete.
