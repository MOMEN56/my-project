# Research: Vendor App MVP

## Decision 1: Use Cubit-first `flutter_bloc` state management

- Decision: Use `flutter_bloc` with Cubits as the default state management model for auth, orders, products, analytics, and settings.
- Rationale: The feature set needs predictable async state transitions and testable loading/error/success flows, but it does not need event-heavy full Bloc complexity everywhere. Cubit is easier to teach, easier to review, and fits the constitution's "simple, teachable code" rule.
- Alternatives considered:
  - Full Bloc for every feature: rejected because the extra ceremony is hard to justify for this MVP.
  - `setState`/ad hoc controllers: rejected because auth, realtime, notifications, and product flows would become too fragile.

## Decision 2: Use GetIt only for dependency registration and lookup

- Decision: Use `get_it` for app-wide dependency wiring.
- Rationale: The project needs clean access to Supabase, notification services, repositories, and Cubit factories without introducing a heavier framework.
- Alternatives considered:
  - Manual dependency threading through widgets: rejected because it becomes noisy fast across multiple features.
  - A larger framework that mixes routing/state/DI: rejected because it would add unnecessary surface area for a junior-friendly codebase.

## Decision 3: Keep client reads simple and push security into Supabase policies

- Decision: Read vendor data directly from Supabase using the authenticated client, with row ownership enforced by RLS and narrow column/update permissions where needed.
- Rationale: The app is a mobile client, not a public admin panel. Direct reads keep the Flutter side straightforward while the database remains the source of truth for shop isolation.
- Alternatives considered:
  - Route all reads through backend functions: rejected because it adds latency and maintenance without clear MVP value.
  - Trust client-side shop filtering only: rejected because that is not real security.

## Decision 4: Enforce order transition rules in the database, not in Flutter only

- Decision: Vendor order updates will be validated on the backend side through database rules, not just hidden UI buttons.
- Rationale: The Flutter UI should guide valid transitions, but the database must be the final guard for allowed status changes and writable fields.
- Alternatives considered:
  - UI-only transition checks: rejected because any client can be bypassed.
  - A large custom backend just for orders: rejected because Supabase can enforce the needed rules more simply.

## Decision 5: Use a backend-owned push path and keep FCM credentials out of Flutter

- Decision: Treat FCM sending as a trusted backend integration path, preferably a Supabase Edge Function or equivalent secure server process.
- Rationale: The spec explicitly forbids direct client push sending. Device tokens can live in Supabase, but message dispatch must stay server-side.
- Alternatives considered:
  - Send notifications from Flutter: rejected by the product requirement and by basic security practice.
  - Depend on Realtime alone for alerts: rejected because Realtime is not a background push system.

## Decision 6: Use Supabase Realtime for freshness and FCM for alerts

- Decision: Combine Supabase Realtime Postgres Changes with Firebase Messaging instead of picking only one.
- Rationale: Realtime is excellent for live in-app order sync after the vendor is already inside the app. FCM is still required for background and terminated-state alerts.
- Alternatives considered:
  - FCM only: rejected because it gives weaker in-app sync and would force more manual refreshes.
  - Realtime only: rejected because it cannot replace background push notifications.

## Decision 7: Use a single primary product image backed by Supabase Storage

- Decision: Support exactly one primary product image in v1, stored in Supabase Storage under a shop-scoped folder path.
- Rationale: This meets the clarified MVP need without opening a much larger media-management problem.
- Alternatives considered:
  - Multi-image galleries: rejected as out of scope.
  - Defer all product images: rejected because clarification approved image upload in v1.

## Decision 8: Keep analytics as a backend-shaped summary contract

- Decision: Implement analytics as one summary contract for today's metrics, ideally resolved by backend SQL logic rather than scattered client aggregation.
- Rationale: "Today" should follow Egypt business expectations consistently, and summary metrics should match operational data in one place.
- Alternatives considered:
  - Client-side aggregation over multiple raw queries: rejected because it is easier to get wrong and harder to verify.
  - Full charts/reporting: rejected because clarified MVP scope is summary only.

## Decision 9: Use shared phone normalization and launcher services

- Decision: Centralize Egyptian phone normalization and contact launching in shared services under `core`.
- Rationale: The same normalization rules must be used by both Call and WhatsApp actions, and launcher failures must be handled consistently.
- Alternatives considered:
  - Inline formatting inside the order details widget: rejected because it leaks business rules into the UI layer.
  - A dedicated WhatsApp plugin: rejected because `url_launcher` already covers the required behavior.

## Decision 10: Add only the minimum packages required for the approved MVP

- Decision: Plan for `flutter_bloc`, `get_it`, `supabase_flutter`, `firebase_messaging`, `flutter_local_notifications`, `url_launcher`, and `image_picker`, plus standard Flutter localization support.
- Rationale: Each package maps to an explicit requirement. No extra form, navigation, or image-editing packages are needed at planning time.
- Alternatives considered:
  - Add more convenience packages early: rejected because the repo is still greenfield and should stay understandable.

## Current Package Snapshot

These were current stable package lines in official pub.dev docs on 2026-05-19 and should be rechecked against the local Flutter SDK before implementation:

- `supabase_flutter`: `^2.12.4`
- `flutter_bloc`: `^9.1.1`
- `get_it`: `^9.2.1`
- `firebase_messaging`: `^16.2.2`
- `flutter_local_notifications`: `^21.0.0`
- `url_launcher`: `^6.3.2`
- `image_picker`: `^1.2.2`

## Repo Reality Checks

- The vendor app is still the default Flutter starter app, so implementation must begin with app shell cleanup and dependency setup.
- Cairo fonts and image assets already exist, but the approved notification sound file contract does not yet match the current repo asset naming.
- The Android app still needs vendor-specific notification channel/resource setup and final application metadata alignment.

## Official Sources Consulted

- Supabase password auth docs
- Supabase Flutter sign-in reference
- Supabase Realtime Postgres Changes docs
- Supabase Storage access control docs
- Supabase push notifications with Edge Functions example
- Firebase Cloud Messaging Flutter receive-message docs
- `supabase_flutter` package page
- `flutter_bloc` package page
- `get_it` package page
- `firebase_messaging` package page
- `flutter_local_notifications` package page and API docs
- `url_launcher` package page and API docs
