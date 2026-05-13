# ShowTime — BookMyShow Competitor: Architecture Design (Part A)

> **Scenario:** Exclusive ticketing rights for 3 Coldplay India shows. First sale goes live in 4 weeks.  
> **Mission:** Design a backend that handles 5 lakh concurrent users at 12:00:00 noon, guarantees zero double-bookings, and costs under $2,000/month on AWS.

---

## Repository Structure

```
bookmy-show/
├── README.md                  ← Constraint analysis & project overview (this file)
├── docs/
│   ├── SCHEMA.md              ← Complete PostgreSQL schema with commentary
│   ├── CONCURRENCY.md         ← Concurrency strategy, RPS math, tradeoff analysis
│   ├── CACHE.md               ← Cache design: keys, TTL, invalidation triggers
│   ├── QUEUE.md               ← Async order flow: messages, worker logic, edge cases
│   ├── ARCHITECTURE.md        ← Full system diagram (Part B)
│   ├── DESIGN-DECISIONS.md    ← Decision log (Part B)
│   └── DESIGN-UPDATES.md      ← Post-roast updates (Part B)
└── assets/                    ← Diagrams and supporting visuals
```

---

## Part 1 — Constraint Analysis

Before writing a single line of schema or code, every good architect spends time understanding *why* the constraints make this problem hard. These are not soft guidelines. They are the shape of the problem.

---

### Constraint 1: 5 Lakh Concurrent Users at T+0

**What is the peak RPS?**

At 12:00:00 noon, 500,000 users simultaneously attempt to book. In practice, the spike isn't one request per user — each user session triggers multiple API calls:

| Action | API Calls |
|--------|-----------|
| Load event detail page | 1 (GET /events/:id) |
| Load seat map | 1 (GET /events/:id/seats) |
| Select seat + hold | 1 (POST /bookings/hold) |
| Submit payment | 1 (POST /bookings/:id/pay) |

Worst case: all 5L users hit the hold endpoint simultaneously in the first 60 seconds.

```
Peak RPS = 500,000 users × 1 hold request / 5 seconds spread
         = 100,000 requests per second (peak burst)

Sustained RPS (first 5 min) = 500,000 × 4 calls / 300 seconds
                             ≈ 6,667 RPS average
```

**What hits its limit first at this RPS?**

The DB connection pool. PostgreSQL with PgBouncer maxes at ~500 pooled connections. At 100K RPS each holding a connection for even 5ms:

```
Connections in use at any instant = RPS × avg_hold_time
                                  = 100,000 × 0.005s
                                  = 500 connections → pool exhausted immediately
```

This is why the architecture must push as much work as possible to Redis (for locking) and keep DB connection hold times in the single-digit milliseconds.

---

### Constraint 2: Zero Acceptable Double-Bookings

**What does a double-booking mean technically?**

A double-booking is when two rows exist in `booking_seats` with the same `seat_id`, both linked to bookings in `confirmed` status. Concretely:

```sql
-- A double-booking exists if this query returns any rows:
SELECT seat_id, COUNT(*) 
FROM booking_seats bs
JOIN bookings b ON bs.booking_id = b.id
WHERE b.status = 'confirmed'
GROUP BY seat_id
HAVING COUNT(*) > 1;
```

**What mechanisms prevent this?**

Three layers form a defense-in-depth strategy:

1. **Redis SETNX lock** — The first line of defense. Before touching the DB, attempt to acquire `seat_lock:{seat_id}` in Redis. Only one request gets the lock; all others get an immediate `SEAT_UNAVAILABLE` response.

2. **PostgreSQL optimistic locking (version column)** — Even if two requests somehow slip past Redis simultaneously, the `UPDATE seats SET status='held', version=version+1 WHERE id=$1 AND version=$2 AND status='available'` check ensures only the first writer wins. The second writer gets 0 rows updated and rolls back.

3. **UNIQUE constraint on booking_seats(seat_id) scoped to confirmed bookings** — A database-level final safety net. Even a bug in application logic cannot create a duplicate confirmed booking for the same seat.

---

### Constraint 3: $2,000/Month AWS Budget

**What does $2,000 actually buy?**

| Component | Instance | Qty | Cost/mo |
|-----------|----------|-----|---------|
| EC2 API Servers | t3.xlarge (4 vCPU, 16GB) | 6 | $719 |
| RDS Primary | db.r6g.xlarge (4 vCPU, 32GB) | 1 | $262 |
| RDS Read Replicas | db.r6g.large (2 vCPU, 16GB) | 2 | $262 |
| ElastiCache Redis | cache.r6g.large (2 vCPU, 13GB) | 3 | $359 |
| ECS Fargate Workers | 0.25 vCPU / 0.5GB avg | 10 | $73 |
| ALB + CloudFront + SQS | — | — | $165 |
| **TOTAL** | | | **$1,840** |

Budget headroom: **$160/month** for data transfer, CloudWatch logs, and unexpected spikes.

**What would change at $500/month?**

| Current Choice | $500/month Replacement | Tradeoff |
|----------------|------------------------|---------|
| Redis SETNX (3-node cluster) | PostgreSQL FOR UPDATE only | Lower throughput ceiling (~5K RPS vs 100K RPS) |
| 6× EC2 t3.xlarge API servers | 2× EC2 t3.medium | 60% less compute, needs aggressive rate limiting |
| 2 RDS read replicas | 0 read replicas | All reads hit primary; higher DB load |
| ECS Fargate workers | Lambda for payment workers | Cold start latency on payment processing |

At $500/month the system would handle ~5,000 concurrent users max — viable for a smaller venue, not for a 5L Coldplay sale.

---

## Design Decisions Summary

| Decision | Choice | Primary Reason |
|----------|--------|---------------|
| Primary key (bookings, users) | UUID v4 | Security (non-enumerable) + client-side generation for idempotency |
| Concurrency strategy | Redis SETNX + optimistic locking | DB pool exhausts at ~500 connections; Redis handles 100K+ ops/sec |
| Cache TTL (seat availability) | 30 seconds | Acceptable staleness for count display; invalidated immediately on status change |
| Payment processing | Async via SQS | Sync payment holds DB connections for 200–2,000ms; pool collapses at ~250 concurrent payments |
| Lock TTL (Redis seat lock) | 30 seconds | ≥2× max payment processing time (2,000ms); prevents orphaned locks |
| Seat hold duration | 10 minutes | Long enough to complete payment; short enough to not strand seats from abandoned carts |
| Read replicas | 2 | Route all SELECT queries (event detail, seat map, availability) off primary |

---

*This document represents the constraint analysis and design foundation for the ShowTime ticketing system. See individual docs/ files for detailed design in each area.*
