# Booking protocol

**Proposed — Pending Backend Developer Review**

All examples are fictional. Paths below include the API prefix. Times use the server clock.

## Select

GET /api/v1/halls/00000000-0000-4000-8000-000000000002/availability?date=2030-03-12

Example 200 response for the venue-local day (14:00–15:00 in the pilot zone).

```json
{
  "hall_id": "00000000-0000-4000-8000-000000000002",
  "date": "2030-03-12",
  "freshness": "verified",
  "as_of": "2030-03-10T07:59:00Z",
  "intervals": [
    {
      "table_id": "00000000-0000-4000-8000-000000000003",
      "starts_at": "2030-03-12T09:00:00Z",
      "ends_at": "2030-03-12T10:00:00Z"
    }
  ]
}
```

Show only verified future intervals for active tables. Stale or unverified responses must have
empty intervals and a visible warning. Refresh when reopening availability and before submission
if the snapshot has aged beyond the agreed limit (proposed 60 seconds). A preview holds no inventory.
An empty verified day means no free slots. Opening hours text is informational.

## Reserve

POST /api/v1/bookings with session, Content-Type application/json and
`Idempotency-Key: 00000000-0000-4000-8000-000000000005`.

```json
{
  "table_id": "00000000-0000-4000-8000-000000000003",
  "starts_at": "2030-03-12T09:00:00Z",
  "ends_at": "2030-03-12T10:00:00Z"
}
```

Use half-open [start, end). Require now < start < end within a single verified opening
window for that table and venue-local day. Invalid bounds or hours return 422.
Determine owner, hall and price on the server. Recheck freshness, table state and availability
inside the transaction. Prevent overlapping confirmed reservations for the same table even
under concurrent submissions. 14:00–15:00 and 15:00–16:00 may coexist.
Only after durable commit return 201 with the persisted booking ID.

```json
{
  "id": "00000000-0000-4000-8000-000000000004",
  "hall_id": "00000000-0000-4000-8000-000000000002",
  "table_id": "00000000-0000-4000-8000-000000000003",
  "starts_at": "2030-03-12T09:00:00Z",
  "ends_at": "2030-03-12T10:00:00Z",
  "status": "confirmed",
  "created_at": "2030-03-10T08:00:00Z",
  "currency": "KZT",
  "amount": 3000
}
```

## Conflict and uncertain outcomes

Example 409 for a slot taken before commit or no longer verifiable.

```json
{
  "error": {
    "code": "booking_conflict",
    "message": "This time is no longer available."
  }
}
```

- On booking_conflict preserve venue and local day, invalidate the selected interval,
  explain that the time is no longer available, fetch availability again and allow a new
  selection. Never render success from a click, cached availability or a mock.
- Generate one random UUID per logical booking attempt and disable submission while pending.
  Scope keys to user and operation. Reserve the key atomically with a canonical request fingerprint.
  Keep completed outcomes for at least 24 hours. Same key and same body replay the stored
  201 or terminal booking_conflict without a second booking. Re-read current booking status
  before presenting a replay, as cancellation may have followed.
- Different body under the same key returns 409 idempotency_mismatch. Concurrent duplicate
  returns 409 request_in_progress. Wait, then reconcile with the same key. Never retry a
  changed selection under an old key.
- On timeout, lost connection or 5xx show pending verification. Restore the same account,
  retry the identical payload with the same key within the retention period, then check
  GET /bookings/me and detail by ID. If the key was lost or expired, reconcile history
  before a user starts another attempt. Never automatically resubmit with a new key.

## History and cancellation

Owner-only GET /api/v1/bookings/me?page=1&page_size=20 includes past and cancelled rows.
POST /api/v1/bookings/00000000-0000-4000-8000-000000000004/cancel has no body.
Before start, atomically transition confirmed to cancelled, set cancelled_at, release the
interval and return 200 with the updated Booking. Repeated cancellation returns the existing
cancelled booking. A started confirmed booking returns 409 cancellation_closed. No reverse
transition. Past is derived from ends_at, not a new status. Refresh history and availability.
After network failure check GET /bookings/{booking_id} before repeating cancellation.

## Manager schedule

GET and PUT /management/halls/{hall_id}/tables/{table_id}/schedule?date=YYYY-MM-DD
use complete opening windows for that day, including occupied times. PUT replaces a future
local day's schedule only. Empty intervals close the day. Reject overlaps, wrong-day windows
or invalid times with 422. Serialize with concurrent booking changes. Reject any edit
that would invalidate confirmed bookings with 409 schedule_conflict and preserve existing data.
Public availability subtracts active bookings from verified windows.

## Integration tests to run

Race two accounts on overlapping intervals with different starts. Expect exactly one committed
booking and one 409. Test adjacent intervals, retries after response loss, cancellation races,
unauthorized cancellation and manager edits against confirmed bookings on real PostgreSQL.
