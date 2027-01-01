# MVP traceability

**Proposed — Pending Backend Developer Review**

Source: ../pre-defense/Prob_Period.docx. All eleven are in scope, including FR-09 and FR-10
marked Should in the report. FR-07 includes calendar queries. These are proposed acceptance
checks, not evidence of implementation. Operation IDs refer to [OpenAPI](openapi.yaml).

| Requirement | Scope | Operations | Acceptance check |
|---|---|---|---|
| FR-01 | Account access | `register`, `login`, `logout`, `getSession` | Reject duplicate email, wrong password and expired sessions. |
| FR-02 | Venue discovery | `listHalls`, `getHall`, `listTables`, `getAvailability` | Search by city, inspect source and schedule, explain no matches. |
| FR-03 | Reservation | `getAvailability`, `createBooking`, `getBooking`, `listMyBookings` | Require a future window and a committed owner-visible ID. |
| FR-04 | Conflict recovery | `createBooking`, `getAvailability` | Race overlapping requests, accept adjacent times, refresh on 409. |
| FR-05 | Profile ownership | `getProfile`, `updateProfile` | Only the owner edits personal settings. |
| FR-06 | Partner discovery | `listPlayers`, `getPlayer`, `updateProfile` | Filter by city and skill. Hidden profiles never appear. |
| FR-07 | Event calendar | `listTournaments`, `getTournament` | Show overlapping events, location, organizer and missing data labels. |
| FR-08 | Venue administration | `listManagedHalls`, `updateHall`, `listManagedTables`, `createTable`, `updateTable`, `getSchedule`, `replaceSchedule` | Deny unassigned writes and preserve bookings. |
| FR-09 | Cancellation | `listMyBookings`, `getBooking`, `cancelBooking` | Release only an owned future reservation. |
| FR-10 | Feedback and retry | `listHalls`, `listPlayers`, `listTournaments`, `getAvailability`, `createBooking` | Check loading, empty, success, error and safe retry in UI. |
| FR-11 | Event publication | `createTournament`, `updateTournament`, `getTournament` | Verify permission, source and update time. |
