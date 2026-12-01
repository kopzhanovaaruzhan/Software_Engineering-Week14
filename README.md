# Smart Campus Room Availability

A campus room availability checker. Pick a room, choose a time slot, and get an
instant verdict on whether the room is available — with clear, plain-language
reasons whenever it is not. The verdict comes from deterministic booking rules;
an optional AI-generated explanation can rephrase the result, but it is never
the authoritative status.

## Features

- Room filtering by minimum capacity, required equipment, and blocked status
- Availability check with clear rejection reasons (past start time, duration
  limits, existing bookings, blocked rooms)
- Optional AI explanation of any verdict (mock adapter, cosmetic only)
- Read-only list of existing bookings per room
- Responsive layout for desktop and narrow screens

## Install

```bash
npm install
```

## Run

```bash
npm run dev
```

## Test

```bash
npm test
```

## Acceptance criteria

- **AC1** — The start time must be in the future: a request starting at or
  before the current time is rejected.
- **AC2** — The duration must be greater than zero and at most 120 minutes.
- **AC3** — A request that overlaps an existing booking is unavailable;
  touching endpoints (e.g. ending exactly when a booking starts) are allowed.
- **AC4** — A blocked room is always unavailable.
- **AC5** — A clear decision is shown, and existing bookings are never
  modified by the availability check.
- **AC6** — Invalid input (e.g. malformed times) gets understandable feedback.

All data (rooms, bookings, people) is fictional.
