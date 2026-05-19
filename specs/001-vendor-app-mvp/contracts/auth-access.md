# Contract: Auth and Access

## Purpose

Define the vendor auth gate, login, and access-resolution behavior for the MVP.

## Inputs

- email
- password
- existing Supabase session, if present

## Access Resolution Rules

1. Restore or create a Supabase session.
2. Read the signed-in user's `profiles.role`.
3. If `role != vendor`, route to Access Denied and sign out.
4. If `role = vendor`, resolve the owned shop using `shops.owner_id = auth.uid()`.
5. If no shop exists, route to No Shop Assigned.
6. If exactly one shop exists, continue to the Vendor Dashboard.

## Output States

| State | Meaning | Route |
|------|---------|-------|
| `signed_out` | No active session | Login |
| `access_denied` | Authenticated but not a vendor | Access Denied, then signed out |
| `no_shop_assigned` | Vendor role without owned shop | No Shop Assigned |
| `vendor_ready` | Vendor role with one owned shop | Vendor Dashboard |

## Error Contract

- Technical auth/profile failures must map to vendor-friendly messages.
- The UI must not expose Supabase exception text directly.
- Retry should remain available on recoverable failures.
