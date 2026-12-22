# Jammed API changelog

## `2.11.0`: 22 December 2026

**Regular bookings, enquiries, groups and in-person payments**

Everything the Jammed staff app needs for a day at the front desk, for your own integrations too.

- **Groups** can be created, edited and deleted, and customers added or removed: `POST /groups.json`, `GET`, `PATCH` and `DELETE /groups/{id}.json`, `POST /groups/{id}/customers` and `DELETE /groups/{id}/customers/{customer_id}`. `GET /groups.json` takes `q` to search by name. Groups now include `notes`, and the `id` of each customer.
- **Regular bookings** can be listed, created and archived with `/regular_bookings`. Creating one makes its bookings for the next month straight away and lists any dates that clash.
- **Enquiries** can be listed, approved, rejected and turned into a booking with `/enquiries`.
- **Booking changes** that need the studio's approval: `GET /bookings/{code}/change`, then `POST` to its `/approve` or `/decline`.
- `POST /bookings/{code}/resend_door_code` emails the customer their door code again.
- **In-person payments** are now documented: `POST /sales`, `GET /shop_items` and `POST /terminal/connection_token`, which now also returns the `location_id` that Tap to Pay needs. `usage.shop` in `GET /studio.json` says whether the shop is switched on.
- `PUT` and `DELETE /push_token` turn alerts on and off for a device signed in to the staff app.
- `GET /bookings/{code}/studio_notes.json` now includes the customer's `additional_notes` and `number_expected`.
- Notifications now include the `booking_code` or `enquiry_code` they are about.
- Bookings can be created with `extras`, each with an `id` and `quantity`. `extra_ids` still works.

**Fixed**

- `POST /bookings/{code}/payment_requests` and `/payment_requests/charge` always failed. They now work, and `price` is optional: leave it out to ask for the whole balance.
- `extra_ids` was ignored when creating a booking.
- Bookings created or edited with a staff member's OAuth token now record who took them.
- `price` on a booking you create or update is the cost of the room, before extras and any tax added on top. The documentation now says so.

**Check these if you use them**

- `GET /groups.json` no longer lists deleted groups.
- `GET /recent_transactions` and `GET /money_ledger` now need the new `finance.read` scope on OAuth tokens instead of `payments.read`. `GET /dashboard` needs `bookings.read`, and `GET /studio.json` needs `staff.read`. API-key auth is unaffected.

## `2.10.0`: 16 December 2026

**The main location in the locations list**

- `GET /locations.json` now lists the studio's main location first, built from its own address in website settings, followed by its other locations by title. The main location has a `null` `id`, since it isn't a saved location, and `rooms_count` counts the rooms with a `null` `location_id`.
- Locations now include `main`: `true` for the main location, `false` for the others, including the `location` on rooms.
- The main location counts towards the page size and the `jammed-*` totals.
- If you read locations' `id` as always set, allow for `null`. `GET /locations/{id}.json` is unchanged and only finds saved locations.

## `2.9.0`: 9 December 2026

**Room locations and the customer's IP address**

See which site each room is at, with its full address and coordinates, and where an online booking was made from.

- `GET /locations.json` lists the studio's locations, ordered by title and paginated with the usual `jammed-*` headers. `GET /locations/{id}.json` shows one. Each has its `title`, the full `address`, the `locality`, `town` and `country`, the `lat` and `lon`, the `google_place_id`, the studio's `how_to_find_us` and `where_to_park` notes, and `rooms_count`. Locations are read-only.
- The studio's main address is not a location. A room there has a `null` `location_id`.
- Rooms (`GET /rooms.json` and `GET /rooms/{id}.json`) now include `location_id`, and `location`, the full location object, when the room is at one. Both are `null` for rooms at the main address.
- The `room` on bookings and booking webhooks now includes `location_id`.
- A booking's `source_data` now carries `ip`, the IP address the customer booked from, on bookings customers make online or in the Jammed app from today. Older bookings, and bookings made by staff or through the API, don't have it.
- `GET /locations.json` and `GET /locations/{id}.json` need `staff.read` on OAuth tokens. API-key auth is unaffected.
- No breaking changes: every field and endpoint is new.

## `2.8.1`: 3 December 2026

**Choose the day a booking anchor steers**

- Sticky bookings count days from 3am to 3am, so an anchor between midnight and 3am used to steer the evening before and leave its own day open. `POST /booking_anchors` now takes an optional `date` to say which day the anchor steers. It is kept when it is the calendar day of `anchor_at` or the day before; any other day is ignored and the 3am rule applies, as before.
- Booking anchors now include `business_date`, the day the anchor steers. `date` is still the calendar day the anchor falls on.
- A slot that starts or finishes on an anchor is now always offered, whichever day the anchor steers, and a staff member is never offered across one of their anchors.
- No breaking changes: `date` was already accepted and ignored, and `business_date` is a new field.

## `2.8.0`: 27 November 2026

**Memberships**

See which customers are members, filter by tier, and manage memberships from your own systems.

- Customers now include `is_member`, `true` while they have a current membership (started and not yet ended). It is always `false` when the studio has memberships turned off.
- The customer `membership` field is now documented. It was already returned while a customer had a current membership, and is `null` otherwise. It now also carries the membership `id`, the `membership_tier_id`, the `tier_icon`, the `payment_status` (`unbilled`, `not_started`, `confirming`, `active`, `past_due` or `paused`) and `perks_entitled`.
- `is_member` and the fuller `membership` are on customer responses, customer webhooks, and the `customer` on every booking response and booking webhook.
- `GET /customers.json` takes `membership` (`any` or `none`), `membership_tier_id` and `exclude_membership_tier_id` (one tier ID, or several separated by commas). They combine with each other and with `email`.
- `GET /membership_tiers.json` lists the studio's tiers, with `include_archived=true` for archived ones too. `GET /membership_tiers/{id}.json` shows one.
- `GET /customers/{customer_id}/memberships.json` lists a customer's memberships, including ended ones (`active=true` for just the active one). `POST` assigns one, `PATCH /customers/{customer_id}/memberships/{id}.json` changes its tier, dates or notes, and `DELETE` ends it.
- Changes made through the API behave exactly as they do in the admin: a new member on a Stripe-billed tier is emailed to set up payment, a tier change moves their subscription, and ending a membership cancels it.
- New webhooks: `membership.created`, `membership.updated` and `membership.ended`, sent wherever the change was made, including memberships that lapse at their end date.
- The membership endpoints answer `422` when the studio has memberships turned off. OAuth tokens need `customers.read` to read and `customers.write` to make changes. API-key auth is unaffected.
- No breaking changes: every field and endpoint is new.

## `2.7.0`: 26 November 2026

**Staff on bookings and a staff list**

Match the staff on a booking to the people in your own systems.

- Bookings now include `staff`, the staff assigned to the booking (such as an engineer or tutor) as `id`, `name` and `code`, and `staff_ids`, the same IDs on their own. Both are empty lists when nobody is assigned. A booking can have several staff.
- Bookings also include `taken_by_id`, the ID of the staff member who took the booking, next to the existing `taken_by` name. It is `null` when the customer booked online.
- These fields are on every booking response and in every booking webhook.
- `GET /staff.json` lists the studio's staff with their `id`, `code`, `name`, `email`, `job_title`, and whether each is a `practitioner` (bookable onto bookings), an `admin` or `deleted`. It is ordered by name and paginated with the usual `jammed-*` headers.
- Filter the list with `email` (an exact address, ignoring case) or `q` (part of a name or email). Removed staff are left out unless you send `include_deleted=true`, so the staff on older bookings can still be matched.
- `GET /staff.json` needs `staff.read` on OAuth tokens. API-key auth is unaffected.
- The booking's `source_data` is now fully documented. Alongside `source`, `platform` and `referrer`, online bookings carry the marketing attribution of the visit they came from: the UTM tags (`utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`) and any ad click ID (`gclid`, `gbraid`, `wbraid`, `msclkid`, `ttclid`, `fbclid`). These were already returned on bookings and in booking webhooks; any key can be missing.
- No breaking changes: the booking fields are new and nothing was removed.

## `2.6.1`: 25 November 2026

**Staff booking anchors**

Studios can now make sticky bookings follow staff instead of rooms, and the booking anchor endpoints cover both.

- An anchor belongs to either a room or a staff member. Each anchor has a new `kind` (`room` or `staff`), along with `staff_id` and a `staff` summary; `room_id` and `room` are `null` on staff anchors.
- `POST /booking_anchors` takes either `room_id` or `staff_id`, whichever kind the studio currently uses. An anchor of the other kind is stored but has no effect until the studio switches. Sending both, or neither, is a `422`.
- `GET /booking_anchors` still lists only the kind the studio currently uses by default. A new `kind` parameter (`room`, `staff` or `all`) reaches the others, and `staff_id` filters alongside `room_id`.
- `DELETE /booking_anchors/{id}` deletes an anchor of either kind.

## `2.6.0`: 3 November 2026

**Partial booking updates, email lookups and fixes for integrations**

- `PATCH /bookings/{code}.json` is now a partial update. Any field you leave out keeps its current value, including the time, room, price, customer, group, extras, assigned staff and studio notes. Before, leaving out `booking_details` failed the request and leaving out extras, staff or notes cleared them. Sending `extras` or `staff_ids` still replaces the whole list, and an empty list clears it. The price is never recalculated, so send `price` when moving or resizing a booking should change it. The request schema is corrected too: it had documented the time, room and price at the top level of `booking`, where they were ignored, instead of inside `booking_details`.
- `GET /customers.json` takes an `email` parameter to look a customer up by their exact email address, ignoring case. Deleted customers never match. `GET /customers/search` is still there for partial matches, but it truncates emails, so use `email` for exact lookups.
- `GET /bookings.json` now honours `sort_order`, as documented. It used to read only an undocumented `sort_direction` (still accepted), so the order was always descending. `sort_by=updated_at` now works as documented.
- Fixed `GET /bookings/search` answering every query with the results of whichever search had been cached first while the bookings were unchanged.
- Fixed `GET /coupons/{coupon_id}/promocodes.json` sometimes returning another coupon's promo codes.

**Documented existing endpoints and webhooks**

- Export endpoints: `GET /exports`, `GET /exports/{id}` and `GET /exports/{id}/download`, for monthly exports a studio admin has opened to API access.
- Webhooks that were already being sent but were not documented: `booking.payment`, `export.ready`, `enquiry.created`, `enquiry.approved` and `enquiry.rejected`, with new `export` and `enquiry` schemas.
- No breaking changes, apart from omitted update fields now being kept instead of cleared.

**Let customers cancel from your own app**

Two ways to help a customer cancel their booking without sending them hunting through their emails.

- `GET /bookings/{code}?include=cancellation_link` adds `cancellation_link` to the booking: a pre-validated link that takes the customer straight to the step where they confirm cancelling. It is valid for 30 minutes and lets whoever holds it cancel as the customer, so only give it to the customer. Each request mints a fresh link and is never answered with `304`. It is `null` when the customer can no longer cancel.
- `POST /bookings/{code}/cancellation_email` emails the customer the same cancellation link they get from the cancel button on their booking page. It answers `422` when the customer can no longer cancel or the email cannot be sent.
- Both need `bookings.write` on OAuth tokens. API-key auth is unaffected.
- Booking lists, other booking endpoints and webhooks never include the link.
- Refunds and credit follow the studio's cancellation policy, exactly as when the customer cancels from their booking page.

**Coupon redemptions and single promocodes**

See every time a coupon or promocode was used, and on which booking, without pulling a monthly export.

- `GET /coupons/{coupon_id}/redemptions.json` lists all of a coupon's redemptions, newest first: those made with any of its promocodes and those made without a code, such as a coupon a staff member applied or one assigned to the customer.
- `GET /coupons/{coupon_id}/promocodes/{promocode_id}/redemptions.json` lists only the redemptions made with that promocode.
- `GET .../redemptions/{id}.json` under either path returns a single redemption.
- Both lists filter by `customer_id`, `booking_code` and the day the redemption was made (`from` and `to`, YYYY-MM-DD in the studio's timezone), and are paginated with the usual `jammed-*` headers.
- Each redemption carries the discount `amount`, the promocode used, a summary of the customer and booking, and whether the booking was cancelled. Redemptions on cancelled bookings are still listed, with `counted_against_coupon_limit` and `counted_against_promocode_limit` saying whether each one still uses up the coupon or code, so the totals add up to `number_of_times_used`.
- `GET /coupons/{coupon_id}/promocodes/{id}.json` returns a single promocode with its usage.
- The promocode schema now documents `redemption_limit`, `number_of_times_used` and `fully_used`, which were already returned, and the create body documents `first_time_use_only` and `redemption_limit`, which were already accepted.
- All of these need `bookings.read` on OAuth tokens. API-key auth is unaffected.

## `2.5.0`: 16 October 2026

**Booking anchor endpoints**

Booking anchors mark time that is already taken in a room, so that with sticky bookings on only the slots immediately before and after stay bookable. Integrations can now manage them the same way admins do in Booking Settings.

- `GET /booking_anchors` lists anchors (today onwards by default), filterable by `date`, `room_id` and start `time`, and paginated with the usual `jammed-*` headers.
- `POST /booking_anchors` creates an anchor from a `room_id`, `start_at` and `end_at`, the same fields as the admin form. Its `date` and `duration` are worked out for you, and its `source` is always `api`, which the admin shows as "API".
- `DELETE /booking_anchors/{id}` deletes any anchor, whatever its source.
- There is deliberately no update endpoint: delete the anchor and create a new one.
- All three return `422` unless sticky bookings are turned on for the studio or a room.
- OAuth tokens need `bookings.read` to list and `bookings.write` to create or delete, and must belong to an admin; staff accounts get a `403`. API-key auth is unaffected.

## `2.4.0`: 27 August 2026

**New checkout webhook: `booking.proceeding_to_payment`**

Between "a booking was made" and "a booking was paid for" there was nothing to listen to, so an integration could not tell that a customer had reached the checkout page. This webhook closes that gap.

- `booking.proceeding_to_payment` fires the moment a booking that has to be paid for is sent to the hosted checkout page. It does not wait for the payment, so pair it with `booking.payment` to find out whether the checkout was completed.
- Bookings that skip checkout entirely (free bookings, unpaid reservations, pay on arrival) never send it.
- It carries the standard `booking` payload, so existing booking mappings work unchanged.
- No breaking changes: existing webhooks fire exactly as before. A booking abandoned at checkout still sends `booking.abandoned` as it always has.

## `2.3.0`: 11 July 2026

**Invite an existing customer to register**

New endpoint: `POST /customers/{id}/invite` — send a registration invitation to an existing customer who hasn't created their account yet.

Previously the only way to trigger an invitation through the API was the `invite` action on `POST /customers.json`, which creates a *new* customer — so there was no way to invite someone who already exists (for example, a customer who has already made a booking) without producing a duplicate record.

- Sends the customer an email with a link to set their password, and their `status` becomes `invited`.
- Invitation links are valid for 2 days; once expired, calling the endpoint again issues a fresh invitation.
- Returns `422` if the customer has already registered, or still has a valid (unexpired) invitation outstanding.
- Returns `404` if the customer does not exist or has been deleted.
- Requires the `customers.write` scope when using OAuth tokens (API-key auth is unaffected).

## `2.2.1`: 8 June 2026

**Documented the customer billing address**

The `customer` schema now documents the `address` object that the API already returns on `GET /customers`, `GET /customers/{id}`, and the `customer.created` / `customer.updated` webhooks.

- New `customer_billing_address` schema with `company`, `address_1`, `address_2`, `town`, `state`, `postcode`, `country` (ISO 3166-1 alpha-2), and a `formatted_address` convenience string (the full address as a single comma-separated line, with the country name expanded).
- `address` is `null` when the customer has not provided a billing address.
- No breaking changes — this documents an existing response field.

## `2.2.0`: 24 March 2026

**ePOS API — 51 new endpoints for point-of-sale operations**

This release adds all the V2 API endpoints needed to power the Jammed ePOS app for front-of-house studio staff.

### New resources
- **Dashboard**: `GET /dashboard` — composite endpoint returning rooms, bookings, blocked times, opening time, slot length, and timezone in one call
- **Extras**: `GET /extras`, `GET /extras/{id}` — equipment and add-on items with pricing
- **Notifications**: `GET /notifications`, `POST /notifications/{id}/read`, `POST /notifications/{id}/archive`, `POST /notifications/clear`
- **Blocked Times**: Full CRUD — `GET /blocked_times`, `POST /blocked_times`, `PATCH /blocked_times/{id}`, `DELETE /blocked_times/{id}`
- **Reporting**: `GET /recent_transactions`, `GET /money_ledger`

### Booking management extensions
- `DELETE /bookings/{code}` — cancel a booking
- `PATCH /bookings/{code}/uncancel` — restore cancelled booking
- `GET /bookings/search` — search by customer, room, date, code, status
- `GET /bookings/by_dates` — bookings for a date range (schedule view)
- `GET /bookings/awaiting_approval` — pending approval queue
- `POST /bookings/{code}/approve` and `POST /bookings/{code}/reject`
- `GET /bookings/{code}/pdf` — generate receipt PDF
- `POST /bookings/{code}/resend_confirmation`
- `POST /bookings/{code}/credit_notes`, `DELETE /bookings/{code}/credit_notes/{id}` — RESTful credit note management
- `POST /bookings/{code}/refund_transaction`, `POST /bookings/{code}/refunds`
- `POST /bookings/{code}/credit_payments`, `POST /bookings/{code}/credit_balances`
- `PATCH /bookings/{code}/notes` — staff notes and colour override
- `GET /bookings/{code}/notifications`
- Payment requests: create, charge, mark_as_paid, cancel
- `GET /bookings/{code}/settlement_supported`

### Customer management extensions
- `PUT /customers/{id}` — update customer details
- `GET /customers/search` — autocomplete search
- `PATCH /customers/{id}/notes`
- `GET/PATCH /customers/{id}/credit_balance`
- `GET /customers/{id}/credit_movements`
- `GET /customers/{id}/bookings`
- `GET /customers/{id}/status`
- `GET /customers/{id}/payment_methods`

### Pricing & availability
- `POST /booking_price` — real-time price calculation with extras, tax, staff
- `POST /slot_projection` — preview cost and check conflicts

### Rooms
- `GET /rooms/{id}` — room detail (extends existing index)

### New schemas
- `notification`, `blocked_time`, `extra`, `dashboard_booking`, `credit_movement`, `money_ledger_entry`, `transaction_summary`, `status_response`

## `2.1.0`: 16 March 2026

- **Added sorting and ordering support** to `GET /bookings.json` (getBookings) endpoint
- New query parameters:
  - `sort_by`: Field to sort by (`created_at`, `updated_at`, `start_at`, `end_at`, `customer_name`, `room_name`)
  - `sort_order`: Sort order (`asc` or `desc`)
  - `page`: Page number for pagination
  - `per_page`: Number of items per page (1-100, default 25)
- **Backward compatible**: Existing API calls continue to work unchanged (defaults to `created_at desc`)
- Enhanced API documentation with comprehensive parameter descriptions and examples

## `2.0.10`: 15 March 2026

- Added `PATCH /bookings/{code}.json` endpoint for updating existing bookings via the API (uses admin booking update flow)
- Added `GET /bookings/{code}/transactions.json` endpoint for retrieving all financial transactions for a booking
- Added `POST /bookings/{code}/transactions.json` endpoint for creating new transactions (credit notes) on bookings
- Added `GET /bookings/{code}/studio_notes.json` endpoint for retrieving internal studio notes for a booking
- Added `PATCH /bookings/{code}/studio_notes.json` endpoint for updating internal studio notes on bookings
- Documented new money log transaction schema with transaction details, refund status, and display formatting

## `2.0.9`: 24 February 2026

- Added `POST /bookings.json` endpoint for creating bookings via the API (uses "make booking as an admin" flow)
- Added `GET /bookings/{code}.json` endpoint for fetching a single booking by code
- Documented booking creation request body schema including `booking_details`, `customer_details`, `band_details`, `extra_ids`, and `customer_id` for existing customers

## `2.0.8`: 23 April 2025

- Added `booking.abandoned` webhook that triggers when a customer abandons their booking during checkout

## `2.0.7`: 14 March 2025

More booking fields added to the API:

- Added `custom_answers` booking responses
- Added `source_data` for how and where the booking came to be made (online/app/staff/regular etc)

## `2.0.6`: 13 January 2025

Just a few attribute additions to the API, no breaking changes

- Added `cancelled`, `online_booking` boolean to bookings
- Added `approved_at` and `rejected_at` timestamps to bookings
- Added `activity_name` string to bookings
- Added `status` enum to customers
- Added `credit_balance` integer to customers

## `2.0.5`: 6 May 2022

- Allow Coupons to be assigned Customer via API

## `2.0.4`: 5 May 2022

- Added Coupons and Promocodes API, which allows you to create and manage coupons and promocodes on Jammed

## `2.0.3`: 9 April 2022

- Added Customer creation endpoints, allowing Customers to be created via the API
- Added Customer invitation endpoint, allowing Customers to be created and invited to Jammed via the API

## `2.0.2`: 22 March 2022

- Added `duration_hours` to bookings: float duration in hours
- Added `duration_full_hours` to bookings: int duration in whole hours, rounded up to each full hour

## `2.0.1`: 9 March 2022

- Added `reminders_opt_in` and `mailing_list_opt_in` booleans to bookings, and customers

## `2.0.0`: 6 March 2022

- Initial release, published API