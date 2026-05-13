# Cache Design — Keys, TTLs, and Invalidation

## Principles

- Cache aggressively for read-heavy, slowly-changing data (event details, seat map, availability counts).
- Never cache single-seat authoritative status (available/held/booked). Source of truth: Redis locks (for holds) and Postgres `seats.status` (for final state).
- Prefer targeted invalidation (delete specific keys) over global flushes.

## Cache Entries (required)

1) Event details
- Key: `event:{event_id}`
- Value: JSON { id, name, venue_id, starts_at, status, artist, metadata }
- TTL: 3600s (1 hour). Events change rarely; an hour reduces DB load.
- Invalidation: `DEL event:{event_id}` on any `events` row UPDATE (or status change). Also invalidate on venue changes.

2) Seat availability count per event per category
- Key: `availability:{event_id}:{category}`
- Value: integer count
- TTL: 30s
- Invalidation: On any seat `status` change for that `event_id`+`category`, `DEL availability:{event_id}:{category}`. Use targeted invalidation from the same DB transaction that updates `seats`.

Rationale for 30s: displays (counts) are allowed to be slightly stale, but on-ticket-sale staleness must be limited. 30s balances Redis write cost and user expectation. Targeted invalidation on writes makes counts effectively real-time while keeping read-side caching benefits.

3) Seat map layout (static layout)
- Key: `seatmap:{event_id}`
- Value: JSON describing sections, rows, seat counts
- TTL: 86400s (24 hours) or longer
- Invalidation: Only on event cancellation or venue layout change.

4) Other cached items
- `user_profile:{user_id}` — TTL: 3600s, invalidated on profile update.

## What we do NOT cache

- **Individual seat status (`seats.status`)** — caching this is unsafe during a flash sale as it creates a stale snapshot window that can lead to two users both seeing the seat as available and racing to book it. Instead, use Redis locks for the hot path.

## Invalidation pattern (cache-aside)

All write operations follow this pattern inside the DB transaction:

1. Start DB transaction.
2. Update DB (e.g., `UPDATE seats SET status='booked' WHERE id=$1`).
3. As part of the same transaction (after DB update, before commit), send a cache invalidation command to Redis (e.g., `DEL availability:{event_id}:{category}`).
4. Commit transaction. If commit fails, the invalidation was sent but the DB rolled back — acceptable because the next read repopulates from DB.

Pseudocode for availability read:

```
function getAvailability(eventId, category) {
  key = `availability:${eventId}:${category}`
  cached = redis.get(key)
  if (cached != null) return parseInt(cached)
  count = db.query('SELECT COUNT(*) FROM seats WHERE event_id=$1 AND category=$2 AND status = \"available\"', [eventId, category])
  redis.setex(key, 30, count.toString())
  return count
}
```

## Targeted invalidation vs TTL-only

- For a flash sale, targeted invalidation on every seat status change is preferred despite extra Redis writes: showing `2 seats left` when none remain is a severe UX bug.

## Cache sizing and eviction

- Use LRU eviction on Redis. Keys are small (counts, JSON blobs). Monitor memory; resize cluster if `used_memory` approaches 70%.
