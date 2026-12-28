# Release Notes

## Add to calendar: .ics export for bookings (#44)

Travellers can now add a booked flight to their calendar app straight from My Bookings.

### What's new

- **"Add to calendar" button** on each active boarding pass, next to "Cancel booking" and shown under the same condition. Clicking it downloads `booking-<id>.ics`.
- **New endpoint `GET /bookings/{booking_id}/export.ics`** returns an iCalendar (RFC 5545) file with a single event for the flight:
  - `SUMMARY`: `Flight <origin> to <destination>`
  - `LOCATION`: `<origin> to <destination>`
  - `DTSTART` / `DTEND`: departure and arrival, in UTC
  - `DESCRIPTION`: booking number, flight number, seat class and price paid
  - `UID`: `booking-<id>@galaxium-travels`
- The endpoint responds with `Content-Type: text/calendar` and `Content-Disposition: attachment`.
- Because the route sits above `FastApiMCP(app)` in `server.py`, it is also exposed automatically as an MCP tool.

### Behaviour notes

- Departure and arrival times are accepted in both formats used in the project: `YYYY-MM-DD HH:MM` (test fixtures) and ISO 8601 such as `2099-01-01T09:00:00Z` (seeded data). Times without a timezone are treated as UTC.
- Text values are escaped per RFC 5545 (backslash, semicolon, comma, newline).
- Unknown bookings return **404** with the standard error body (`BOOKING_NOT_FOUND`). A booking whose flight is missing returns 404 with `FLIGHT_NOT_FOUND`.
- No new dependencies and no database schema change.

### Internal changes

- `booking_system_backend/services/booking.py`: new `get_booking_ics()` plus helpers `_to_ics_utc()` and `_escape_ics_text()`. It returns `str | ErrorResponse`, in line with the other service functions.
- `booking_system_frontend/src/services/api.ts`: `API_BASE_URL` is now exported so the download link uses the same base URL as the Axios client. The download uses a temporary `<a download>` element, not Axios.
- Tests added in `tests/test_rest.py` and `tests/test_services.py`, including one that uses the seed-style ISO 8601 timestamp.

### Out of scope

Google Calendar deep-links and multiple events for multi-leg trips.
