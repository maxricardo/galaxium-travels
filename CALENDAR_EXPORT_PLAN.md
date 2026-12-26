# Calendar export (.ics) for bookings — implementation plan

Source: GitHub issue #44 ([`issues/bodies/044-calendar-export.md`](issues/bodies/044-calendar-export.md)). The issue is open and has no comments.

## Overview

Add `GET /bookings/{booking_id}/export.ics`. It returns an iCalendar (RFC 5545) file with one VEVENT for the booked flight. Add an "Add to calendar" button to the boarding pass in `BookingCard.tsx`. The button sits next to "Cancel booking" and shows under the same condition. There is no schema change and no new dependency. The MCP tool is generated from the route by `FastApiMCP(app)`, so no hand-written tool is needed.

**Decisions confirmed with the user**
- Only bookings with `status == "booked"` are exported.
- A missing booking returns 404 with `BOOKING_NOT_FOUND`.
- A cancelled or completed booking returns 409 with a new `BOOKING_NOT_ACTIVE` error code. This follows the 404/409 mapping in `cancel_booking_endpoint`.

**Out of scope** (from the issue): Google Calendar deep-links and multi-leg trips.

## Findings that shape the plan

- `GET /bookings/{user_id}` exists at `server.py:169`. `/bookings/{booking_id}/export.ics` has an extra path segment, so it does not collide.
- `FastApiMCP(app)` is at `server.py:336`. The new route must be defined above it.
- `Flight.departure_time` and `Flight.arrival_time` are strings. The seed uses `2099-01-01T09:00:00Z`; the test fixtures use `2099-01-01 09:00`. The issue requires handling both and requires one test that uses the seed format.
- `Flight` already has `arrival_time`, so `DTEND` needs no derivation.
- The only existing time parser is in `services/flight.py` (around line 187). It uses `strptime("%Y-%m-%d %H:%M")`, which fails on the seed format. Do not reuse it.
- Service functions return `X | ErrorResponse`. The endpoint maps the error code to an `HTTPException`, as `cancel_booking_endpoint` does.
- `server.py` imports only `Depends, FastAPI, HTTPException` from `fastapi`, so `Response` has to be added.
- Frontend base URL: `api.ts` uses `import.meta.env.VITE_API_URL || '/api'`. `.env.example` sets `http://localhost:8001`, and the Docker build uses `/api`. The `<a href>` download URL must use the same base. Axios is not used for this download.
- `Button` has `link | secondary | primary | danger` variants. Existing cancel buttons use `variant="link"`. `lucide-react` is already used, and the project's icons are imported by name.
- The booking tests use the `db_session` and `client` fixtures plus `sample_*_data`, in `Test*Service` and `Test*Endpoint` classes.

## Stale reference doc

[`demos/beginner-implementation-tasks/issue-44-implementation-plan.md`](demos/beginner-implementation-tasks/issue-44-implementation-plan.md) is out of date. It mentions `@mcp.tool()`, `mcp.http_app()` and `SessionLocal()` MCP tools, but the code now uses `FastApiMCP(app)`. It also uses `fromisoformat` without saying how to handle the space-separated format. This plan replaces it. Do not edit the demo file, because the issue is `demo-pinned`.

## Sub-tasks

Each sub-task is independent and reviewable on its own. Do them in order.

---

### 1. Service function and service tests

**Intent:** Build the iCalendar text from a booking, in the service layer, with no I/O beyond the DB.

**Expected outcomes**
- `booking.get_booking_ics(db, booking_id)` returns an iCalendar `str`, or `ErrorResponse` with `BOOKING_NOT_FOUND` or `BOOKING_NOT_ACTIVE`.
- Both timestamp formats produce the same `DTSTART` and `DTEND` form (UTC, `YYYYMMDDTHHMMSSZ`).

**Todo list**
- [ ] Add a small private helper in `services/booking.py` that parses a flight timestamp in either format into a UTC `datetime`. Treat a naive time as UTC. Raise nothing unusual: the data is already validated elsewhere.
- [ ] Add `get_booking_ics(db, booking_id) -> str | ErrorResponse`. Look up the booking, then the flight, as `cancel_booking` does.
- [ ] Return `BOOKING_NOT_FOUND` if the booking is missing. Return `BOOKING_NOT_ACTIVE` if `status != "booked"`.
- [ ] Build `VCALENDAR` (`VERSION:2.0`, `PRODID`) with one `VEVENT` containing `UID`, `DTSTAMP`, `SUMMARY`, `LOCATION` (`origin → destination`), `DTSTART`, `DTEND` and `DESCRIPTION`. `DTSTAMP` is required by RFC 5545, so Apple and Google Calendar expect it even though the issue's list omits it.
- [ ] Use `\r\n` line endings and end the file with a trailing `\r\n`. Escape `\`, `;`, `,` and newlines in text values. Keep lines under 75 octets or fold them.
- [ ] Make `UID` stable per booking so re-importing updates the event instead of duplicating it.
- [ ] In `tests/test_services.py` add a `TestBookingIcsService` class covering:
  - the happy path: all required properties are present
  - the seed timestamp format (`2099-01-01T09:00:00Z`): the issue requires this test
  - the fixture format (`2099-01-01 09:00`)
  - a missing booking: `BOOKING_NOT_FOUND`
  - a cancelled booking: `BOOKING_NOT_ACTIVE`

**Relevant context**
- [`booking_system_backend/services/booking.py`](booking_system_backend/services/booking.py): `cancel_booking` is the pattern for lookups and `ErrorResponse`.
- [`booking_system_backend/tests/conftest.py`](booking_system_backend/tests/conftest.py): `db_session`, `sample_user_data`, `sample_flight_data`, `sample_booking_data`.
- [`booking_system_backend/seed.py`](booking_system_backend/seed.py): the ISO 8601 timestamp format.
- Edit hook: editing a backend `.py` file runs mypy (new errors only) and pytest.

**Status:** [ ] pending

---

### 2. REST endpoint and REST tests

**Intent:** Expose the service over HTTP as a file download. `FastApiMCP` picks it up as an MCP tool automatically.

**Expected outcomes**
- `GET /bookings/{id}/export.ics` returns 200 with `Content-Type: text/calendar` and `Content-Disposition: attachment; filename="booking-{id}.ics"`.
- It returns 404 for an unknown booking and 409 for an inactive one.

**Todo list**
- [ ] Add `Response` to the `fastapi` import in `server.py`.
- [ ] Add the route after `cancel_booking_endpoint` and above `FastApiMCP(app)`, with `tags=["Bookings"]` and a docstring. The docstring becomes the MCP tool description.
- [ ] If the result is an `ErrorResponse`, map `BOOKING_NOT_FOUND` to 404 and everything else to 409. Raise `HTTPException(detail=result.model_dump())`.
- [ ] Otherwise return `Response` with the `.ics` text, `media_type="text/calendar"`, and the `Content-Disposition` header.
- [ ] In `tests/test_rest.py` add a `TestExportIcsEndpoint` class covering:
  - 200 with the content type, the disposition header and `BEGIN:VCALENDAR`
  - 404 for an unknown id
  - 409 for a cancelled booking
- [ ] Check that the existing `GET /bookings/{user_id}` tests still pass.

**Relevant context**
- [`booking_system_backend/server.py`](booking_system_backend/server.py): `cancel_booking_endpoint` (around line 175) is the error-mapping pattern.
- The AGENTS.md footgun: routes defined after `FastApiMCP(app)` are not exposed as MCP tools.
- `response.json()["detail"]` holds the error body in the existing REST error tests.

**Status:** [ ] pending

---

### 3. Frontend "Add to calendar" button

**Intent:** Let the user download the file from the boarding pass.

**Expected outcomes**
- An "Add to calendar" button appears next to "Cancel booking" on active boarding passes only.
- Clicking it downloads `booking-{id}.ics` through a temporary `<a download>` element, not Axios.

**Todo list**
- [ ] Export the base URL from `src/services/api.ts` as a named constant (`import.meta.env.VITE_API_URL || '/api'`). Use it for the axios instance too, so there is one source of truth.
- [ ] In `BookingCard.tsx`, add a handler that builds `{base}/bookings/{booking_id}/export.ics`. It creates an `<a>` with `href` and `download`, appends it, clicks it and removes it.
- [ ] Render the button inside the existing `{canCancel && …}` condition, next to "Cancel booking". Wrap the two in a flex container so they sit side by side. Use `Button variant="link"` and a `CalendarPlus` icon from `lucide-react`, to match the quiet action style.
- [ ] Do not change the props of `BookingCard`, so `MyBookings.tsx` needs no change.
- [ ] Run `npm run lint` and `npm run build`.

**Relevant context**
- [`booking_system_frontend/src/components/bookings/BookingCard.tsx`](booking_system_frontend/src/components/bookings/BookingCard.tsx): `canCancel` at line 52 and the action row at lines 112-119.
- [`booking_system_frontend/src/services/api.ts`](booking_system_frontend/src/services/api.ts): line 15.
- [`booking_system_frontend/src/components/common/Button.tsx`](booking_system_frontend/src/components/common/Button.tsx): variants.
- Edit hook: editing a frontend `.ts`/`.tsx` file runs `tsc -b` and eslint.
- There are no BookingCard component tests in the repo. Do not add a test framework for this.

**Status:** [ ] pending

---

### 4. Verification

**Intent:** Confirm the acceptance criteria with the project's checks.

**Todo list**
- [ ] Run the `verify` skill (ruff, pytest, frontend lint). Use the issue's own commands: `cd booking_system_backend && .venv/bin/python -m pytest`, and `cd booking_system_frontend && npm run lint && npm run build`.
- [ ] Start the backend with seed data and call the endpoint with `curl -i`. Check the headers and the body for a seeded booking.
- [ ] Manually import the downloaded file into a calendar app. The issue's "opens in Apple Calendar and Google Calendar" criterion cannot be automated, so a human must confirm it.
- [ ] e2e is not required: no cross-service boundary is touched. Docker is also unreachable in this environment.

**Status:** [ ] pending

## Acceptance criteria mapping

| Criterion | Sub-task |
|---|---|
| 200 with `text/calendar` and a valid body | 1, 2 |
| 404 when the booking does not exist | 1, 2 |
| `SUMMARY`, `LOCATION`, `DTSTART`, `DTEND`, `DESCRIPTION`, `UID` present | 1 |
| Button downloads the file on an active boarding pass | 3 |
| Opens in Apple Calendar and Google Calendar | 4 (manual) |
| At least one test uses the seed timestamp format | 1 |
