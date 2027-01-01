# TT KZ MVP API

**Proposed — Pending Backend Developer Review**

[OpenAPI 3.1](openapi.yaml) defines wire types. Read the [permissions](permissions-matrix.md),
[booking protocol](booking-workflow.md) and [FR checks](requirements-traceability.md) with it.

[TTKZ-16](https://ttkz.youtrack.cloud/issue/TTKZ-16/Define-FrontendBackend-API-Contracts) tracks this proposal.
At baseline 6f65949, [backend/README.md](../../backend/README.md) describes plans only. No endpoint is verified live.
The diploma report (../pre-defense/Prob_Period.docx) supplies acceptance criteria.
[Migration plan](../MIGRATION_PLAN.md) proposes sessions and overlap prevention.
The current frontend/src/services/http.ts already uses /api/v1, credentials and error.code.
It still needs field errors and retry handling. frontend/src/types/catalog.ts and
services/catalog.ts describe fixtures. Map hourly_price to price, table_count to tableCount,
opening_hours to display text, tournament title to name and timestamps to local date/time.
Translate skill, facility and status codes. Keep initials and visual accents in the UI.
Label mock responses explicitly. A mock receipt never proves persistence.

## Operations under /api/v1

| Method | Path | Operation | Access |
|---|---|---|---|
| POST | `/auth/register` | `register` | Public |
| POST | `/auth/login` | `login` | Public |
| POST | `/auth/logout` | `logout` | Signed in |
| GET | `/auth/me` | `getSession` | Signed in |
| GET | `/profile/me` | `getProfile` | Owner |
| PATCH | `/profile/me` | `updateProfile` | Owner |
| GET | `/players` | `listPlayers` | Public |
| GET | `/players/{player_id}` | `getPlayer` | Public |
| GET | `/halls` | `listHalls` | Public |
| GET | `/halls/{hall_id}` | `getHall` | Public |
| GET | `/halls/{hall_id}/tables` | `listTables` | Public |
| GET | `/halls/{hall_id}/availability` | `getAvailability` | Public |
| POST | `/bookings` | `createBooking` | Signed in |
| GET | `/bookings/me` | `listMyBookings` | Owner |
| GET | `/bookings/{booking_id}` | `getBooking` | Owner |
| POST | `/bookings/{booking_id}/cancel` | `cancelBooking` | Owner |
| GET | `/management/halls` | `listManagedHalls` | Assigned manager |
| PATCH | `/management/halls/{hall_id}` | `updateHall` | Assigned manager |
| GET | `/management/halls/{hall_id}/tables` | `listManagedTables` | Assigned manager |
| POST | `/management/halls/{hall_id}/tables` | `createTable` | Assigned manager |
| PATCH | `/management/halls/{hall_id}/tables/{table_id}` | `updateTable` | Assigned manager |
| GET | `/management/halls/{hall_id}/tables/{table_id}/schedule` | `getSchedule` | Assigned manager |
| PUT | `/management/halls/{hall_id}/tables/{table_id}/schedule` | `replaceSchedule` | Assigned manager |
| GET | `/tournaments` | `listTournaments` | Public |
| GET | `/tournaments/{tournament_id}` | `getTournament` | Public |
| POST | `/tournaments` | `createTournament` | Organizer or platform admin |
| PATCH | `/tournaments/{tournament_id}` | `updateTournament` | Authorized organizer or platform admin |

## Shared wire rules

- JSON in both directions except bodyless actions and 204. Use a new major path for breaking changes.
  IDs are opaque UUID strings. Wire enums use lower snake case. Only required properties are mandatory.
  Omit unknown optional fields. JSON null is invalid. PATCH changes supplied keys only, rejects unknown
  or empty payloads. Empty bio or description clears text. Other optional field removal is deferred.
- Trim search text, ignore blank filters, match case-insensitive substrings. City is an exact
  case-insensitive filter. q searches hall name/address, player display name or tournament title.
  Combine filters with AND. Repeat facilities for all requested codes (parking, coaching,
  changing_rooms, equipment_rental). Inclusive hourly price bounds exclude unknown prices.
  All amounts use integer tenge (KZT). Omitted price means unknown, never free.
- Page numbers start at 1, page_size defaults to 20 (1–100). total counts matches before slicing.
  Return 200 with empty items for no results. Table lists and single-day windows are unpaged.
  Default order is hall or player name ascending, booking start descending, event start ascending.
  Break ties by ascending ID. Unknown prices sort last. Invalid ranges return 422.
- Store UTC. Accept ISO 8601 timestamps with explicit offset and emit RFC 3339 UTC Z.
  Display in the hall IANA zone (pilot Asia/Almaty). Tournament calendar dates use the pilot zone.
  Include events overlapping [date_from midnight, midnight after date_to). Either bound may be omitted.
  Require ends_at > starts_at. Compute upcoming, ongoing or completed from server time unless cancelled.
  Organizer text identifies the publisher for display only. Source URLs are optional, with no automatic federation feed.
- Show source and server-maintained updated_at on hall and event details. Label missing optional values.
  The server sets as_of and freshness on availability. See the booking protocol for stale data.
  Do not share cached session, private profile or booking responses between users.

## Session proposal requiring approval

Recommend the planned opaque, revocable session. Register with email and password only,
normalize email for uniqueness, reject duplicates with 409 email_taken and assign player server-side.
Registration returns 201 without a session. Login returns 200 with a rotated session cookie.
Validate on reload via GET /auth/me. Logout revokes and clears the cookie (204).
Reject invalid credentials with generic 401 invalid_credentials, absent sessions with 401
unauthenticated and expired sessions with 401 session_expired. Clear private caches on 401.
Never persist passwords or bearer tokens in browser storage. Never log passwords or echo them in errors.
Propose 15–128 characters for registration, no silent truncation, Argon2id on the server and auth throttling.

Prefer same-origin deployment and Vite proxy locally. Use HttpOnly, Secure over HTTPS,
SameSite=Lax, Path=/ and a host-only cookie. For all unsafe methods including login and logout
require exact trusted Origin, reject missing/untrusted origins with 403 csrf_failed,
and require application/json for bodies. No state changes on GET. CORS off by default.
If separate origins are required, agree an explicit credentialed allowlist, preflight for
Content-Type and Idempotency-Key and a CSRF token exchange before enabling cross-site cookies.
Never combine wildcard origins and credentials. Navigation guards are UX only.

## Errors and UI

Use error.code and optional error.fields[] entries (field path and code) as translation keys
for kk, ru and en. Use a localized fallback for unknown codes. message is safe plain text.
Adapt FastAPI request validation and HTTP exception handlers to the documented envelope instead
of default detail arrays. Strip raw inputs, traces, SQL details and internal exceptions.

| HTTP | Meaning and client action |
|---|---|
| 400 | bad_request for malformed JSON. Correct request. |
| 401 | Authentication failed or expired. Prompt for login. |
| 403 | forbidden or csrf_failed. Stop the action. |
| 404 | not_found for missing or hidden records. |
| 409 | email_taken, resource_conflict, schedule_conflict, cancellation_closed or booking-specific codes. Resolve state before resubmitting. |
| 422 | validation_failed. Highlight the corresponding fields. |
| 429 | Optional rate_limited. Respect Retry-After seconds. |
| 500 | internal_error. Offer read retry. Reconcile writes before retrying. |

Show loading during reads, results or explicit empty state on success, recoverable errors with retry
on failure. Never treat a failed read as an empty dataset.

## Review checklist for the backend developer

- Confirm session vs token, lifetime, cookie flags, CSRF, CORS, credential policy and rate limits.
- Confirm UUIDs, page limits, facility codes, event timezone, price rounding and currency.
- Agree slot granularity, freshness threshold, idempotency retention, cancellation cutoff
  and concurrent schedule edits. Confirm PostgreSQL enforcement with integration tests.
- Confirm role assignment, discovery consent, organizer ownership and exception mapping.
- Compare generated FastAPI OpenAPI against this proposal before marking any operation implemented.
  Messaging, partner requests, payments and password recovery are outside this contract.

## Validation

From the repository root with openapi-spec-validator 0.9.0 installed, run
`python -m openapi_spec_validator docs/api/openapi.yaml` and `git diff --check`.
Validate JSON examples against the media type schemas with a Draft 2020-12 validator
resolving local references against the whole document. Run integration checks separately.
