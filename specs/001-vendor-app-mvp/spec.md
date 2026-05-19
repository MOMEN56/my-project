# Feature Specification: Vendor App MVP

**Feature Branch**: `001-vendor-app-mvp`

**Created**: 2026-05-19

**Status**: Draft

**Input**: User description: "Specify the MVP feature for Makanak Vendors /
تجار مكانك."

## Constitution Alignment *(mandatory)*

### Architecture & Ownership

- **Affected Layers**: `presentation`, `domain`, `data`, `core`, and `shared`
  for vendor authentication, shop access, order management, product management,
  notifications, analytics summary, and settings/profile flows.
- **Boundary Plan**: Widgets will only render state and trigger actions. Access
  checks, shop ownership rules, order transition rules, writable-field limits,
  contact normalization, and alert eligibility remain outside the UI layer.

### UX & Content Guardrails

- **User-Facing Copy**: All vendor-facing text must be centralized and ready
  for localization, with Arabic-first wording that still supports future
  English expansion.
- **Responsive Behavior**: The MVP is phone-first and must keep key actions,
  status labels, bottom-sheet content, and customer contact details usable on
  narrow mobile screens without relying on heavy truncation.
- **UI States**: Splash/auth gate, login, dashboard, orders, order details,
  products, analytics, and settings must each define loading, empty, error, and
  success behavior where relevant.

### Safety & Verification

- **Policy / Privacy / Permissions**: Only vendor accounts may enter. Vendors
  may view only their assigned shop data. Customer phone/address data appears
  only inside relevant order details. Customer contact actions require explicit
  vendor action. Audible new-order alerts must originate from a trusted backend
  path rather than direct client-triggered sending.
- **Verification Plan**: Validate login routing, access denial, no-shop flow,
  allowed order status transitions, rejection handling, protected-field
  restrictions, customer contact actions, product add/edit behavior, shop
  update restrictions, notification deep-link behavior, and analytics summary
  accuracy before planning.

## Clarifications

### Session 2026-05-19

- Q: Should product image upload be included in v1? -> A: Include basic product
  image upload and replacement in v1; defer advanced image editing.
- Q: Should vendors manage `in_stock`, `stock_quantity`, and `is_visible` in
  v1? -> A: Yes, these belong in v1 product management.
- Q: How should `working_hours` be modeled in v1? -> A: Keep `working_hours` as
  a simple text field.
- Q: Is product deletion in scope for v1? -> A: No; vendors should hide
  products using `is_visible` instead.
- Q: How should new-order push delivery be framed for planning? -> A: Treat it
  as a required backend-controlled integration path, not Flutter-only behavior.
- Q: What analytics scope is included in v1? -> A: Summary metrics only:
  today orders count, today revenue, active orders count, and cancelled orders
  today.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Secure Vendor Access (Priority: P1)

A shop owner signs in to the vendor app and is allowed into the business only
when their account is a vendor account with an assigned shop.

**Why this priority**: No vendor workflow can happen safely until the app can
separate valid vendors from non-vendors and handle unassigned accounts clearly.

**Independent Test**: A tester can verify this story by trying three accounts:
an assigned vendor, a non-vendor account, and a vendor account with no assigned
shop, then confirming each route lands on the correct screen.

**Acceptance Scenarios**:

1. **Given** a valid vendor account with one assigned shop, **When** the vendor
   opens the app and signs in, **Then** the app routes from the splash/auth
   gate to the vendor dashboard for that shop.
2. **Given** an account that is not a vendor account, **When** the user signs
   in, **Then** the app shows Access Denied, prevents shop access, and signs
   the user out.
3. **Given** a vendor account with no assigned shop, **When** the vendor signs
   in, **Then** the app shows No Shop Assigned and does not expose shop,
   product, or order management screens.

---

### User Story 2 - Manage Orders and Contact Customers (Priority: P2)

A vendor reviews shop orders, moves them through the allowed fulfillment
statuses, rejects an order when needed, and contacts the customer directly from
order details.

**Why this priority**: Order handling is the core business value of the vendor
app and must be reliable before broader shop management features matter.

**Independent Test**: A tester can open an order for the assigned shop, perform
valid status changes, attempt invalid status changes, reject an eligible order,
and use the call and WhatsApp actions from order details.

**Acceptance Scenarios**:

1. **Given** an order in `تحت المراجعة`, **When** the vendor marks it as
   `يتم تحضيره`, **Then** the order moves to that status and remains visible in
   the shop's order flow.
2. **Given** an order in `تحت المراجعة`, **When** the vendor rejects it with
   or without a rejection reason, **Then** the order moves to `ملغي` and the
   optional rejection reason is saved if provided.
3. **Given** an order in `يتم تحضيره`, **When** the vendor marks it as
   `خرج للتوصيل`, **Then** the app accepts the change and updates the order
   timeline.
4. **Given** an order in `خرج للتوصيل`, **When** the vendor marks it as
   `تم توصيله`, **Then** the app completes the allowed final transition.
5. **Given** an order in any state, **When** the vendor attempts a transition
   outside the approved flow, **Then** the app blocks the change and explains
   that the selected status is not available for the current order state.
6. **Given** a vendor opens order details, **When** they review the customer
   section, **Then** they can see the delivery address, phone number, address
   notes, and clear Call and WhatsApp actions.
7. **Given** a vendor taps WhatsApp from order details, **When** the device can
   open WhatsApp, **Then** a chat draft opens with a normalized Egyptian phone
   number and a prefilled order-related message that is not sent
   automatically.

---

### User Story 3 - Maintain Shop Products and Availability (Priority: P3)

A vendor manages the products offered by their assigned shop, including basic
product image handling and product availability controls, and updates basic
shop availability details needed for daily operations.

**Why this priority**: Vendors need to keep their catalog and availability
current so customers see the right shop readiness and product offering.

**Independent Test**: A tester can open the products list, add a new product
with its primary image, edit an existing product, update `in_stock`,
`stock_quantity`, and `is_visible`, and update shop open status or working
hours without touching restricted shop settings.

**Acceptance Scenarios**:

1. **Given** a vendor opens Products List, **When** products exist for the
   assigned shop, **Then** the app shows only that shop's products.
2. **Given** a vendor adds a new product using the current business catalog
   rules, **When** the save succeeds, **Then** the product appears in the shop
   product list with its primary image when one was provided.
3. **Given** a vendor edits an existing product, **When** the save succeeds,
   **Then** the updated product details, availability fields, and primary image
   replacement appear in the product list and detail views.
4. **Given** a vendor wants to stop selling a product temporarily, **When**
   they set `is_visible` to hidden, **Then** the product is hidden from
   customer-facing visibility without being deleted.
5. **Given** a vendor changes shop availability, **When** they update open
   status or working hours, **Then** the app saves only those allowed shop
   changes and leaves restricted shop attributes untouched.

---

### User Story 4 - Stay Aware of New Orders and Shop Performance (Priority: P4)

A vendor stays aware of new incoming orders through audible alerts and can
quickly review daily performance from dashboard, analytics summary, and
settings/profile entry points.

**Why this priority**: Once access, orders, and products are working, the MVP
must help the vendor react quickly to demand and understand same-day activity.

**Independent Test**: A tester can trigger a new order event, confirm alert
behavior in foreground and background, tap the alert into order details, and
confirm the analytics summary values match current same-day order data.

**Acceptance Scenarios**:

1. **Given** a new order arrives while the app is in the foreground, **When**
   the vendor is actively using the app, **Then** the app shows an in-app alert,
   plays the order alert sound, and refreshes the order list.
2. **Given** a new order arrives while the app is in the background, **When**
   the vendor receives the alert, **Then** the system shows a notification with
   sound and tapping it opens the relevant order details.
3. **Given** a vendor opens the dashboard or analytics summary, **When** there
   are orders for today, **Then** the app shows today orders count, today
   revenue, active orders count, and cancelled orders today.
4. **Given** a vendor opens Settings/Profile, **When** they review account and
   shop information, **Then** they can see the profile context needed to manage
   the shop and exit the session safely.

### Edge Cases

- A saved session belongs to a user whose role is no longer `vendor`.
- A vendor account is valid but no shop is assigned yet.
- An order changes state elsewhere while the vendor is viewing order details.
- A vendor tries to reject an order without entering a rejection reason.
- A customer phone number is missing, incomplete, or not in a valid Egyptian
  format.
- The device cannot open WhatsApp or the dialer.
- A new order arrives while the vendor is already viewing that same order.
- A product has no image, or the vendor replaces the image during edit.
- A product is hidden from customers but still needs to remain editable by the
  vendor.
- A vendor sets `stock_quantity` to zero or changes stock visibility while the
  product remains in the catalog.
- The shop has no products, no active orders, or no orders today.
- The vendor loses connectivity while refreshing orders, products, analytics,
  or settings.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST provide the following vendor-facing screens:
  Splash/Auth Gate, Login, Access Denied, No Shop Assigned, Vendor Dashboard,
  Orders List, Order Details, Reject Order Bottom Sheet, Products List, Add
  Product, Edit Product, Analytics Summary, and Settings/Profile.
- **FR-002**: The system MUST allow sign-in through email and password only for
  pre-created vendor accounts.
- **FR-003**: The system MUST NOT offer self-sign-up, Google sign-in, or other
  social sign-in methods in this MVP.
- **FR-004**: The system MUST allow entry only to users whose account role is
  `vendor`.
- **FR-005**: The system MUST show Access Denied and sign the user out when the
  signed-in account is not a vendor account.
- **FR-006**: The system MUST check whether a signed-in vendor has an assigned
  shop and show No Shop Assigned when no shop is linked to the vendor.
- **FR-007**: The system MUST treat v1 vendor ownership as exactly one vendor
  account linked to exactly one shop.
- **FR-008**: The system MUST show only the assigned shop's orders, products,
  analytics, and settings context to the signed-in vendor.
- **FR-009**: The Vendor Dashboard and Analytics Summary MUST show today orders
  count, today revenue, active orders count, and cancelled orders today.
- **FR-010**: The Orders List MUST show orders for the assigned shop with clear
  current status information.
- **FR-011**: The Order Details view MUST show order information, delivery
  address, customer phone number, address notes, and contact actions.
- **FR-012**: The system MUST allow order statuses only from this set:
  `تحت المراجعة`, `يتم تحضيره`, `خرج للتوصيل`, `تم توصيله`, `ملغي`.
- **FR-013**: The system MUST allow only these order status transitions:
  `تحت المراجعة -> يتم تحضيره`, `تحت المراجعة -> ملغي`,
  `يتم تحضيره -> خرج للتوصيل`, and `خرج للتوصيل -> تم توصيله`.
- **FR-014**: The system MUST allow an optional rejection reason only when the
  vendor rejects an eligible order.
- **FR-015**: Vendor order updates MUST be limited to status, optional
  rejection reason, and the update timestamp.
- **FR-016**: Vendor order updates MUST NOT allow changes to customer identity,
  shop identity, product linkage, address linkage, order details, item totals,
  shipping price, or order total.
- **FR-017**: The system MUST provide a Call action that opens the device
  dialer from order details.
- **FR-018**: The system MUST provide a WhatsApp action that opens a chat draft
  using a normalized Egyptian phone number and a prefilled order-related
  message that the vendor must send manually.
- **FR-019**: The system MUST notify the vendor about new orders with an
  audible alert and direct access to the relevant order details.
- **FR-020**: The system MUST refresh visible order data when a new order alert
  is received while the vendor is already in the app.
- **FR-021**: The system MUST ensure new-order push delivery comes from a
  trusted backend-controlled integration path, not directly from the vendor
  client, and the feature MUST be planned with that backend dependency in mind.
- **FR-022**: The Products List MUST show only products belonging to the
  assigned shop.
- **FR-023**: The system MUST allow the vendor to add a product using the
  existing business catalog rules for required product information and one
  primary product image in v1.
- **FR-024**: The system MUST allow the vendor to edit existing products for
  the assigned shop, including replacing the primary product image.
- **FR-025**: The system MUST allow the vendor to update `in_stock`,
  `stock_quantity`, and `is_visible` as part of v1 product management.
- **FR-026**: Product deletion MUST remain out of scope in v1, and the vendor
  MUST use `is_visible` when they need to hide a product instead of removing it.
- **FR-027**: The system MUST allow the vendor to update only shop open/closed
  status and `working_hours` from the vendor app.
- **FR-028**: `working_hours` MUST remain a simple text field in v1 rather than
  a structured schedule model.
- **FR-029**: The system MUST NOT allow the vendor to change shop ownership,
  activation, visibility, or category from the vendor app.
- **FR-030**: The Settings/Profile screen MUST show vendor and shop profile
  context needed for daily operation and allow a safe sign-out path.
- **FR-031**: The system MUST provide user-friendly loading, empty, success,
  and error states across auth, orders, products, analytics, and settings
  flows.

### Quality Constraints / Non-Functional Requirements *(mandatory)*

- **QC-001**: All vendor-facing text MUST be localized-ready and centralized
  rather than hardcoded inside screens.
- **QC-002**: The MVP MUST remain usable on common phone screen sizes with
  Arabic-first layouts that keep primary actions visible and understandable.
- **QC-003**: The experience MUST protect shop data so non-vendors and
  unassigned vendors cannot access shop, product, order, or customer contact
  information.
- **QC-004**: The app MUST show clear non-technical error messages and MUST NOT
  expose raw backend failures or internal exception details to vendors.
- **QC-005**: The new-order alert experience MUST remain noticeable in both
  foreground and background usage through the provided order alert sound.
- **QC-006**: Customer contact actions MUST require explicit vendor action and
  MUST NOT auto-call, auto-open sent messages, or auto-send WhatsApp content.
- **QC-007**: Daily analytics values MUST match the same-day operational data
  the vendor is expected to act on during business hours in Egypt.

### Key Entities *(include if feature involves data)*

- **Vendor Account**: A business user identity that can enter the vendor app
  only when the account role is vendor.
- **Assigned Shop**: The single shop the vendor is allowed to access and manage
  in v1, including open status and working hours.
- **Order**: A customer purchase record for the assigned shop, including status,
  rejection reason, delivery details, and read-only commercial totals.
- **Product**: A shop catalog item the vendor can list, add, and edit using the
  existing business product structure, including one primary image and the v1
  availability fields `in_stock`, `stock_quantity`, and `is_visible`.
- **Customer Contact Details**: Delivery address, phone number, and address
  notes shown only inside order details so the vendor can contact the customer.
- **Analytics Summary**: A same-day operational snapshot containing today
  orders count, today revenue, active orders count, and cancelled orders today.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: At least 95% of tested valid vendor accounts with an assigned
  shop can reach the dashboard in under 60 seconds from app open.
- **SC-002**: 100% of tested non-vendor accounts and vendor accounts without an
  assigned shop are blocked from shop management and routed to the correct
  blocked screen.
- **SC-003**: In at least 90% of tested cases, a vendor can complete a valid
  order status update in under 30 seconds from opening the order.
- **SC-004**: In at least 95% of connected test cases, a new order produces a
  noticeable alert and opens the correct order details when the vendor taps the
  alert.
- **SC-005**: In at least 90% of supervised test runs, vendors can add or edit
  a product without leaving their assigned shop context.
- **SC-006**: Dashboard and analytics summary metrics match sampled same-day
  order data in 100% of verification checks.

## Assumptions

- Vendor accounts are created by an admin before the vendor uses the app.
- Each vendor owns exactly one shop in v1, and multi-shop access will be
  addressed later.
- Existing business data already contains the order, product, shop, address,
  and contact information needed for the MVP vendor flows.
- Each product can be managed with one primary image in v1, while advanced
  image editing and multi-image management can wait for a later phase.
- The definition of "today" for operational metrics follows Egypt business-day
  expectations for this MVP.
- Vendor devices can open the system dialer and can attempt a WhatsApp deep
  link when WhatsApp is available.
- A backend-controlled notification path will be available for new-order alerts
  before the vendor MVP is released.
- The provided vendor assets include `app_icon.png`, `splash_screen.png`,
  Cairo fonts, and `order_notification.mp3`.

## Out of Scope

- Multi-shop ownership or switching between multiple shops.
- Self-service sign-up, passwordless sign-in, Google sign-in, or other social
  authentication methods.
- Customer app changes or customer-facing feature work.
- Advanced analytics charts, custom reports, exports, or date-range analytics.
- Editing order pricing, order totals, item totals, customer identity fields,
  address ownership, or other protected order data.
- Editing restricted shop fields beyond open status and working hours.
- Product deletion, bulk import, or catalog redesign.
- Advanced product image editing, multi-image galleries, or media management
  beyond basic image upload and replacement.
- Automatic sending of WhatsApp messages or any in-app customer chat flow.
- Direct push sending from the vendor client.
- Implementation planning, Flutter coding, or source-file changes in this
  specification phase.
