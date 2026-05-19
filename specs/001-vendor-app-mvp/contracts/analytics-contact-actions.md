# Contract: Analytics and Contact Actions

## Purpose

Define the MVP analytics summary contract and customer contact action behavior.

## Analytics Summary Contract

The dashboard and analytics summary expose exactly these metrics for the owned shop:

- today orders count
- today revenue
- active orders count
- cancelled orders today

Rules:

- Scope is same-day operational summary only.
- Charts, exports, and historical reports are out of scope.
- The backend should remain the source of truth for what counts as "today".

## Contact Action Contract

Order details must expose:

- address
- phone number
- address notes
- Call button
- WhatsApp button

Behavior rules:

- Call opens the device dialer.
- WhatsApp opens a draft chat/message with a normalized Egyptian phone number.
- Message must not be sent automatically.
- Failures must map to clear user-facing feedback.

## Phone Normalization Contract

Accepted normalization outcomes:

- local Egypt mobile format -> `+20...`
- `0020...` -> `+20...`
- existing `+20...` preserved
- spaces and punctuation removed
