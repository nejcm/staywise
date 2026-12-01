# 0004: Per-stay guest links

## Context

Each property had exactly one enabled bearer link. The only way to cut off a past guest was to rotate it, which also breaks every printed QR card and the link current guests hold. `app.reservations` existed with retention but nothing used it.

## Decision

A share link has a `kind`: `property` (the existing long-lived link, still one enabled per property) or `stay` (one per reservation, created by the host from dates alone):

- A stay link references its reservation through the composite key `(reservation_id, property_id)`, so it cannot point at another property's stay, and it carries `expires_at`. The check `(kind = 'stay') = (reservation_id is not null and expires_at is not null)` keeps the two kinds apart.
- One enabled property link per property and one enabled link per reservation, each enforced by a unique index.
- Expiry is enforced in RLS, not in app code: every guest policy rechecks the link row through `share_links_guest_read`, which carries the expiry, and `properties_guest_read`, which cannot subquery `app.share_links` without policy recursion, calls the definer `app.current_link_live`. The guest context is set only after the link row is read under its guest policy, so an expired link never gets one.
- A link expires at 12:00 the day after check-out in the property's timezone (`app.properties.timezone`), computed in SQL from the reservation dates. The exchange clamps the guest session to the link expiry.
- Revoking a stay link disables it and deletes its sessions, the same as disabling the property link.
- Manual stays use `source = 'manual'` and a random `external_id`. `guest_first_name` stays unused: there is no guest identity on a stay until there is a reason to show one.
- An expired link returns the existing generic denial. There is no "your stay ended" message, because it would confirm that the link was real.

## Consequences

- Hosts can hand each booking its own link and QR and leave the printed property card alone.
- Expired stay links stay in the table until their reservation is deleted, 90 days after the stay ends, and then cascade with their sessions. Their digests remain until then but cannot be used.
- The kill switch is unchanged: stay links use the same exchange and read entry points.
- Not included: iCal import. A later change to the property timezone does not move existing stay expiries.
