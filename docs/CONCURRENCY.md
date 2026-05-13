# Concurrency Strategy — Redis SETNX + Postgres Fallback (Hybrid)

## Goal
Guarantee zero double-bookings for any seat while serving very high concurrent traffic (peak: 500k simultaneous users), under a $2,000/month AWS budget.

## Options evaluated

### Option A — PostgreSQL `SELECT ... FOR UPDATE` (pessimistic row locks)
- Acquire a DB transaction and `SELECT ... FOR UPDATE` the seat rows, then `UPDATE` to `held` and `INSERT` the booking, then `COMMIT`.

Pros:
- No extra infrastructure.
- Uses DB ACID guarantees.

Cons:
- DB connections are scarce; locks require holding a DB connection for the lock duration.
- At high RPS this exhausts the connection pool.

Hard limit math (example):

Connections held = RPS × avg_hold_time_s

Assume worst-case burst where 100,000 hold attempts arrive and average DB hold time is 5ms (0.005s):

Connections = 100,000 × 0.005 = 500 connections → pool exhausted if max_connections ≈ 500

With payments synchronous (200–2000ms), this number explodes and the DB pool collapses.

Deadlock risk: multi-seat bookings may acquire rows in different orders causing deadlocks. Mitigation: order seat IDs deterministically and retry on deadlock.

### Option B — Redis `SETNX` Distributed Lock (optimistic, in-memory lock)
- Acquire `SETNX seat_lock:{event_id}:{seat_id}` with a TTL. On acquire, check DB and mark `held`.

Pros:
- Sub-millisecond lock acquisition, highly scalable (100K+ ops/sec per Redis cluster).
- Offloads lock pressure from DB.

Cons:
- Additional infrastructure (ElastiCache) cost.
- Risk of stale locks if TTL too long or Redis partitions.

Important implementation details:
- Use a unique `lockValue` (e.g., `userId:timestamp`) and release with a Lua script that only deletes if owner matches.
- Lock key: `seat_lock:{event_id}:{seat_id}`. Scoped to event reduces accidental key collisions across events.
- Choose TTL ≥ round-trip time to update DB + buffer. Typical: 10–30s depending on payment flow; avoid too short TTLs.

## Hybrid choice (recommended)

We choose a hybrid strategy:

- **Hot path (initial seat acquisition at sale time):** Redis SETNX locks per seat. Very fast, avoids DB pool pressure during the spike.
- **Confirmation path (finalize booking after payment):** PostgreSQL transaction with optimistic `version` check to guarantee final ACID transition from `held`→`booked`.

Why hybrid?
- With a $2,000/month budget we can afford an ElastiCache cluster (3× r6g.large in the budget estimate). Redis handles the hot 100K RPS burst. Final booking uses DB ACID guarantees to be correct.

What hybrid cannot handle:
- If Redis is unavailable during the flash sale and cannot be replaced quickly, the system falls back to Postgres-only locking, which reduces peak throughput and increases latency. If both Redis and DB are saturated, the system will start returning temporary failures.

When to switch strategies:
- If budget drops significantly (e.g., <$800/month), remove Redis and accept lower throughput using Postgres `FOR UPDATE` with aggressive rate limiting.
- If event sizes shrink (max concurrent <10k), Postgres-only is acceptable.

## Operational details and safeguards

- **Lock TTL**: 30 seconds default for seat locks (set to 2× expected max processing time for safety). The lock is acquired before DB update. The application must refresh the lock if an operation takes longer.
- **Lua safe-release**: Use a Lua script to release the lock only if the stored `lockValue` matches, preventing accidental releases.
- **Idempotency**: Booking IDs are generated client-side (UUID). If API retries occur, `INSERT ... ON CONFLICT DO NOTHING` prevents duplicates.
- **Background reaper**: Periodic job scans `seats` with `held_until < NOW()` and releases them (status → `available`). This recovers seats from crashed workers or leaked locks.

## Example hot-path pseudocode

1. Client requests to hold seat(s).
2. For each seat: `acquired = redis.set(lockKey, lockValue, 'NX', 'EX', 30)`
3. If any lock fails: release acquired locks and return `SEAT_TEMPORARILY_UNAVAILABLE`.
4. If all locks succeeded: `UPDATE seats SET status='held', held_until=NOW()+INTERVAL '10 minutes', held_by=$user WHERE id=ANY($seatIds)` (single transaction optional).
5. Publish booking to SQS for payment processing; API returns 202 Accepted.

This keeps DB connection hold times minimal (~10ms) and shifts payment latency to workers.
