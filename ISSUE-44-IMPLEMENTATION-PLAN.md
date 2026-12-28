# Issue #44 Implementation Plan: Calendar export (.ics) for bookings

Source issue: [`ISSUE-44.md`](ISSUE-44.md) (from `issues/bodies/044-calendar-export.md`).

## Overview

**Goal:** a traveller can click "Add to calendar" on an active boarding pass and download an `.ics` file with one VEVENT for that flight.

**Scope:** one new backend service function, one new REST route (which fastapi-mcp turns into an MCP tool), tests, and one button in `BookingCard.tsx`. No schema change, no new dependencies.

**Out of scope (from the issue):** Google Calendar deep-links, several events for multi-leg trips.

**Approach:** build the iCalendar text by hand (RFC 5545). Follow the repo's existing pattern: the service returns `str | ErrorResponse`, and the route turns an `ErrorResponse` into an `HTTPException(404)`.

## Findings that shape the plan

- **The older demo plan is stale.** [`demos/beginner-implementation-tasks/issue-44-implementation-plan.md`](demos/beginner-implementation-tasks/issue-44-implementation-plan.md) mentions `@mcp.tool()`, `mcp_app = mcp.http_app()` and `root_path="/api"`. None of these exist in the current code. [`server.py`](booking_system_backend/server.py:336) uses `FastApiMCP(app)` and there are no hand-written MCP tools. Do not follow that file for the MCP or URL details.
- **No route collision.** `GET /bookings/{user_id}` ([`server.py`](booking_system_backend/server.py:169)) matches a single path segment. `/bookings/{booking_id}/export.ics` has an extra segment, so the two cannot clash.
- **Two timestamp formats.** Tests use `"2099-01-01 09:00"` (see [`test_rest.py`](booking_system_backend/tests/test_rest.py:336)). The seed uses `"2099-01-01T09:00:00Z"` ([`seed.py`](booking_system_backend/seed.py:38)). `Flight.departure_time` and `arrival_time` are plain `String` columns ([`models.py`](booking_system_backend/models.py:25)). Parsing must accept both. A naive value is treated as UTC.
- **The flight row can be missing.** `cancel_booking` guards with `if flight:` ([`booking.py`](booking_system_backend/services/booking.py:112)). The export needs the same guard.
- **The frontend base URL is `VITE_API_URL || '/api'`** ([`api.ts`](booking_system_frontend/src/services/api.ts:15)). The Vite dev proxy rewrites `/api` away ([`vite.config.ts`](booking_system_frontend/vite.config.ts:12)), and nginx proxies `/api/`. The download link must use the same base so it works in dev and in production.
- **Button component:** [`Button.tsx`](booking_system_frontend/src/components/common/Button.tsx:7) supports `variant` of `primary`, `secondary`, `danger` or `link`. The existing "Cancel booking" button uses `link`.
- **The booking card has no passenger email or flight number.** `Flight` has only `flight_id`, origin, destination and times. The `DESCRIPTION` can use booking id, flight id, seat class and price.
- **Verification** (per `verify` skill and the issue): `cd booking_system_backend && .venv/bin/python -m pytest`, then `cd booking_system_frontend && npm run lint && npm run build`. The lifecycle hooks also run mypy, pytest and `tsc` after edits.

## Sub-tasks

### 1. Backend service: build the iCalendar text

**Intent:** put all `.ics` logic in the service layer, with no I/O beyond the DB, matching the existing structure.

**Expected outcomes:**
- `booking.get_booking_ics(db, booking_id)` returns a valid iCalendar string, or an `ErrorResponse`.
- It handles both timestamp formats.

**Todo list:**
1. Add `get_booking_ics(db, booking_id) -> str | ErrorResponse` to [`services/booking.py`](booking_system_backend/services/booking.py).
2. Look up the `Booking`. If it is missing, return `ErrorResponse(error_code="BOOKING_NOT_FOUND", ...)`, using the same shape as `cancel_booking`.
3. Look up the `Flight`. If it is missing, return an `ErrorResponse` with `error_code="FLIGHT_NOT_FOUND"`.
4. Add a small private helper that parses a flight time string. It accepts both `YYYY-MM-DD HH:MM` and ISO 8601 with a trailing `Z`. It treats a naive value as UTC and formats the result as `YYYYMMDDTHHMMSSZ`.
5. Build a `VCALENDAR` (`VERSION:2.0`, `PRODID`) with one `VEVENT`: `UID` (e.g. `booking-{id}@galaxium-travels`), `DTSTAMP`, `SUMMARY`, `LOCATION` (origin → destination), `DTSTART`, `DTEND` and `DESCRIPTION`.
6. Join lines with `\r\n` and end with a trailing `\r\n`. Escape `,`, `;`, `\` and newlines in text values per RFC 5545.
7. Add a private helper `_fold_line(line: str) -> str` implementing RFC 5545 §3.1 line folding. Content lines longer than 75 octets are split with `\r\n` followed by a single space. Count octets on the UTF-8 encoding, and never cut inside a multi-byte character. Continuation lines carry the leading space in their 75-octet budget, so their content is at most 74 octets. Apply it to every content line (notably `SUMMARY`, `LOCATION` and `DESCRIPTION`) after escaping and before joining with `\r\n`.

**Relevant context:** [`services/booking.py`](booking_system_backend/services/booking.py) (`cancel_booking` is the model for the lookup and `ErrorResponse` pattern), [`models.py`](booking_system_backend/models.py), [`schemas.py`](booking_system_backend/schemas.py:83) (`ErrorResponse`).

**Status:** [x] done

### 2. Backend REST route

**Intent:** expose the service over HTTP. fastapi-mcp then exposes it as an MCP tool automatically.

**Expected outcomes:**
- `GET /bookings/{booking_id}/export.ics` returns 200 with `Content-Type: text/calendar` and `Content-Disposition: attachment`.
- It returns 404 when the booking does not exist.
- The route is registered above `FastApiMCP(app)`.

**Todo list:**
1. Import `Response` from `fastapi` in [`server.py`](booking_system_backend/server.py:6).
2. Add the route in the Bookings section, after `/cancel/{booking_id}` and well above line 336. Use `Depends(get_db)` and `tags=["Bookings"]`.
3. On `ErrorResponse`, raise `HTTPException(404, detail=result.model_dump())`. This follows `cancel_booking_endpoint`.
4. On success, return `Response(content=ics, media_type="text/calendar", headers={"Content-Disposition": 'attachment; filename="booking-{id}.ics"'})`.
5. Write a docstring, because fastapi-mcp uses it as the tool description.
6. Check that the generated MCP tool still builds with a non-JSON response (see Risks).

**Relevant context:** [`server.py`](booking_system_backend/server.py:175) (`cancel_booking_endpoint`) and [`server.py`](booking_system_backend/server.py:336) (`FastApiMCP(app)`).

**Status:** [x] done

### 3. Backend tests

**Intent:** cover both acceptance criteria that can be tested automatically, including the seed timestamp format the issue requires.

**Expected outcomes:**
- Service and REST tests pass.
- At least one test uses an ISO 8601 `Z` timestamp as in `seed.py`.

**Todo list:**
1. In [`tests/test_services.py`](booking_system_backend/tests/test_services.py), add a `TestBookingIcsService` class:
   - valid output contains all required fields and `\r\n` line endings;
   - a booking with a `2099-01-01 09:00` fixture format gives the expected `DTSTART` and `DTEND`;
   - a flight with `2099-01-01T09:00:00Z` gives the same `DTSTART` value as the space-separated form;
   - an unknown booking gives `BOOKING_NOT_FOUND`;
   - a booking whose flight is missing gives `FLIGHT_NOT_FOUND`;
   - a long `DESCRIPTION` (over 75 octets, including a multi-byte UTF-8 character such as `→` at a fold boundary) is folded: every physical line is at most 75 octets, continuation lines start with a single space, and unfolding (removing `\r\n `) restores the original text and decodes as valid UTF-8.
2. In [`tests/test_rest.py`](booking_system_backend/tests/test_rest.py), add a `TestExportIcsEndpoint` class:
   - 200, `text/calendar` content type, `Content-Disposition` attachment and `BEGIN:VCALENDAR` in the body;
   - 404 for an unknown booking, with `error_code == "BOOKING_NOT_FOUND"`.
3. Reuse the existing `client`, `db_session` and `sample_user_data` fixtures and the inline `Flight(...)` / `Booking(...)` setup used in `TestBookingsEndpoint`.

**Relevant context:** [`tests/test_rest.py`](booking_system_backend/tests/test_rest.py:323), [`tests/conftest.py`](booking_system_backend/tests/conftest.py), [`seed.py`](booking_system_backend/seed.py:38).

**Status:** [x] done

### 4. Frontend "Add to calendar" button

**Intent:** let the user download the file from an active boarding pass without going through Axios.

**Expected outcomes:**
- An "Add to calendar" button appears next to "Cancel booking", under the same `canCancel` condition.
- Clicking it downloads `booking-{id}.ics`.

**Todo list:**
1. In [`BookingCard.tsx`](booking_system_frontend/src/components/bookings/BookingCard.tsx:114), add a handler that creates a temporary `<a>` element. It sets `href` to `${VITE_API_URL || '/api'}/bookings/{id}/export.ics` and `download` to `booking-{id}.ics`. It appends the element, clicks it, then removes it.
2. Keep the base URL logic consistent with [`api.ts`](booking_system_frontend/src/services/api.ts:15). Prefer not duplicating the fallback string if a small shared export is trivial. Otherwise duplicate the single line.
3. Render the button in the footer row at line 112, next to "Cancel booking" and inside `{canCancel && ...}`. Put both in a `flex` container. Use the existing `Button` component.
4. Do not change `MyBookings.tsx`, because the card already has what it needs.

**Relevant context:** [`BookingCard.tsx`](booking_system_frontend/src/components/bookings/BookingCard.tsx), [`Button.tsx`](booking_system_frontend/src/components/common/Button.tsx), [`vite.config.ts`](booking_system_frontend/vite.config.ts), [`nginx.conf`](booking_system_frontend/nginx.conf).

**Status:** [x] done

### 5. Verification

**Intent:** confirm the full change passes before it is committed.

**Expected outcomes:**
- Backend tests, frontend lint and the build all pass with no new warnings.

**Todo list:**
1. Run the `verify` skill, which covers the cheap checks: ruff, mypy, pytest, frontend lint and build.
2. Run the issue's own commands: `cd booking_system_backend && .venv/bin/python -m pytest`, then `cd booking_system_frontend && npm run lint && npm run build`.
3. Manually fetch `GET /bookings/{id}/export.ics` from a locally started backend with seeded data. Check the headers and body.
4. The acceptance criterion "opens correctly in Apple Calendar and Google Calendar" needs a manual import. It cannot be automated here.
5. e2e is not needed, because no cross-service boundary changes. Docker is also not reachable in this environment, per the preflight.

**Status:** [x] done

## Risks and open questions

- **fastapi-mcp and a non-JSON response.** The route has no `response_model`. Confirm the MCP tool still generates and that the server starts. If the generated tool misbehaves, this needs a decision before merging.
- **Cancelled and completed bookings (decided).** The backend serves any existing booking and returns only 404 for a missing one. The UI gate (`canCancel`) alone restricts the button to active passes.
- **`DTSTART` timezone.** Times are treated as UTC, including naive fixture times. This matches the seed data, which is `Z`.
- **No `ORGANIZER` or `ATTENDEE`.** The plan leaves them out, because the issue does not list them and the booking has no email.
