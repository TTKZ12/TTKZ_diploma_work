# Permissions and ownership

**Proposed — Pending Backend Developer Review**

Roles are additive. Guest means no session. Every account receives player capabilities.
Only trusted server administration assigns extra roles and resource grants. Registration,
profile updates and event forms reject roles, owner IDs, assignments and other undeclared keys.

| Capability | Guest | Player | Venue manager | Tournament organizer | Platform admin |
|---|---|---|---|---|---|
| Read halls, availability, opted-in profiles and events | Yes | Yes | Yes | Yes | Yes |
| Register or login | Yes | Yes | Yes | Yes | Yes |
| Session, logout and profile | No | Self | Self | Self | Self |
| Book, read history or cancel | No | Own | Own | Own | Own |
| Manage halls, tables and schedules | No | No | Assigned | No | No |
| Publish tournaments | No | No | No | Yes | Yes |
| Edit tournaments | No | No | No | Authorized | All |

Admin alone does not grant venue access. A separately assigned manager role is required.
Check session, role, resource grant and parent/child membership server-side on every request.
Reject missing session with 401 and insufficient permission with 403. Hide private records
and non-owned bookings behind 404. Never infer authorization from navigation or display names.

- A new profile starts with discoverable=false. Require display_name, city and level before
  opting in (422 otherwise). Allow opt-out via PATCH /profile/me at any time. Immediately exclude
  hidden players from list and direct lookup. PublicPlayer is an allowlist. No email, phone,
  session, roles or private settings. Treat bio and preference as public when opted in.
- List only assigned halls under management. Validate table membership even for nested IDs.
  New tables default active. Public counts include active tables only. Reject disabling a table
  with future confirmed bookings (409 schedule_conflict). Use the schedule rules for edits.
- Bind event creator from session at publication. Edits require the creator or an explicit
  event grant plus organizer role, or platform admin. Override of organizer text cannot grant access.
  Enforce end after start against the merged record and refresh updated_at on every write.
