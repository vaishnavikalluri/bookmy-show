# ShowTime — PostgreSQL Schema (Part A)

## Overview
This file contains the complete PostgreSQL DDL for the ticketing system and a short rationale for key design choices.

---

-- VENUES
CREATE TABLE venues (
  id          SERIAL PRIMARY KEY,
  name        VARCHAR(255) NOT NULL,
  city        VARCHAR(100) NOT NULL,
  capacity    INT NOT NULL CHECK (capacity > 0),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_venues_city ON venues(city);

-- EVENTS
CREATE TABLE events (
  id            SERIAL PRIMARY KEY,
  name          VARCHAR(255) NOT NULL,
  venue_id      INT NOT NULL REFERENCES venues(id) ON DELETE CASCADE,
  starts_at     TIMESTAMPTZ NOT NULL,
  total_seats   INT NOT NULL CHECK (total_seats > 0),
  status        VARCHAR(20) NOT NULL DEFAULT 'upcoming'
                  CHECK (status IN ('upcoming','on_sale','sold_out','cancelled')),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_events_starts ON events(starts_at);
CREATE INDEX idx_events_status ON events(status);

-- USERS
CREATE TABLE users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email         VARCHAR(255) UNIQUE NOT NULL,
  phone         VARCHAR(20) UNIQUE,
  name          VARCHAR(100) NOT NULL,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- SEATS
CREATE TABLE seats (
  id            SERIAL PRIMARY KEY,
  event_id      INT NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  section       VARCHAR(50) NOT NULL,
  row_label     VARCHAR(10) NOT NULL,
  number        INT NOT NULL,
  category      VARCHAR(30) NOT NULL,
  price         DECIMAL(10,2) NOT NULL CHECK (price > 0),
  status        VARCHAR(20) NOT NULL DEFAULT 'available'
                  CHECK (status IN ('available','held','booked')),
  held_until    TIMESTAMPTZ,
  held_by       UUID,
  version       INT NOT NULL DEFAULT 0,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE UNIQUE INDEX idx_seats_event_pos
  ON seats(event_id, section, row_label, number);
CREATE INDEX idx_seats_event_status ON seats(event_id, status);

-- BOOKINGS
CREATE TABLE bookings (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  event_id      INT NOT NULL REFERENCES events(id) ON DELETE RESTRICT,
  status        VARCHAR(20) NOT NULL DEFAULT 'pending'
                  CHECK (status IN ('pending','confirmed','failed','refunded')),
  total_amount  DECIMAL(10,2) NOT NULL CHECK (total_amount >= 0),
  payment_ref   VARCHAR(100),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  confirmed_at  TIMESTAMPTZ
);
CREATE INDEX idx_bookings_user ON bookings(user_id, created_at DESC);
CREATE INDEX idx_bookings_event ON bookings(event_id);
CREATE INDEX idx_bookings_status ON bookings(status)
  WHERE status IN ('pending','failed');

-- BOOKING_SEATS (junction)
CREATE TABLE booking_seats (
  booking_id  UUID NOT NULL REFERENCES bookings(id) ON DELETE CASCADE,
  seat_id     INT NOT NULL REFERENCES seats(id) ON DELETE RESTRICT,
  PRIMARY KEY (booking_id, seat_id)
);
CREATE INDEX idx_bs_seat ON booking_seats(seat_id);

-- Final safety: enforce that a seat cannot be linked to more than one confirmed booking.
-- This is implemented as an application + DB constraint pattern: the application will ensure
-- booking_seats is only inserted when booking.status='confirmed', and the seats table
-- enforces status='booked'. As a belt-and-suspenders measure, create a partial unique index
-- that prevents multiple confirmed bookings for the same seat (Postgres syntax workaround):
-- We cannot directly create a conditional unique index across two tables, so rely on transactionality
-- and the seats.status invariant for final protection.

---

## Commentary — Why these choices?

- **Why UUID for `bookings.id` and `users.id`?**
  UUIDs are non-guessable (prevents enumeration attacks) and can be generated client-side to
  enable idempotent retries. They allow the API to accept retries without creating duplicates
  (INSERT ... ON CONFLICT DO NOTHING patterns).

- **Why `seats.version` for optimistic locking?**
  The `version` column enables optimistic concurrency: read the row and version, then
  `UPDATE seats SET status='held', version=version+1 WHERE id=$1 AND version=$2 AND status='available'`.
  If two clients attempt the same seat concurrently, only the first UPDATE succeeds (rows_affected=1).

- **Why `held_until` on `seats` instead of application-only holds?**
  Persisting `held_until` ensures held seats survive process crashes and can be released by a background
  reaper job. Relying only on in-memory holds risks permanently orphaned holds on server failure.

- **Why a partial index on `bookings.status`?**
  Most bookings are historical once `confirmed`; workers need a tiny index covering unresolved bookings
  (`pending`, `failed`) for efficient processing. A partial index keeps that index minimal and fast.

---

## Seat release transaction pattern (example)

When payment fails, perform a transaction that:

1. `UPDATE bookings SET status='failed' WHERE id=$1 AND status='pending';`
2. `DELETE FROM booking_seats WHERE booking_id=$1;` (or leave for audit — app decides)
3. `UPDATE seats SET status='available', held_until=NULL, held_by=NULL, version=version+1 WHERE id=ANY($2::int[]);`

Wrap steps in a single transaction so partial failures cannot leave seats orphaned.
