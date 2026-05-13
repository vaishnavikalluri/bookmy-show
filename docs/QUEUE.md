# Async Order Processing — SQS Payment Queue & Worker Flow

## Why Async?

Payment gateways introduce high and variable latency (200–2,000ms). If API servers call payment gateways synchronously while holding DB connections, the DB pool will be exhausted under load.

Example (pool math):

Connections held = RPS_payment × avg_payment_time_s

If 1,000 payments/sec occur and avg_payment_time = 0.5s → 500 connections held continuously.

Async pattern: API holds seats and creates a `pending` booking, publishes an SQS message, and immediately returns `202 Accepted`. Payment workers process the message and update booking & seats.

## SQS Message Format (JSON)

```
{
  "bookingId": "<uuid>",
  "userId": "<uuid>",
  "eventId": <int>,
  "seatIds": [<int>,...],
  "totalAmount": 0.00,
  "paymentToken": "<opaque-token>",
  "idempotencyKey": "<uuid-or-client-generated>",
  "timestamp": "2026-..."
}
```

Field rationale:
- `bookingId`, `userId`, `eventId`, `seatIds` — worker can update DB without extra lookups.
- `paymentToken` — token required by gateway.
- `idempotencyKey` — ensure payment retry safety at the gateway and worker level.
- `timestamp` — debugging and ordering.

## Payment Worker Logic (step-by-step)

On message receive:

1. Parse JSON. Validate `bookingId` exists and `bookings.status = 'pending'`.
2. Acquire a short DB connection.
3. Optionally re-check that seats are still `held` and `held_by` matches booking user.
4. Call payment gateway with `paymentToken` and `idempotencyKey`.

If payment SUCCESS:
5a. Begin DB transaction.
6a. Update `bookings` SET `status='confirmed', payment_ref=... , confirmed_at=NOW()` WHERE id=bookingId AND status='pending'.
7a. Update `seats` SET `status='booked', held_until=NULL, held_by=NULL, version=version+1` WHERE id=ANY(seatIds).
8a. Commit transaction.
9a. Send confirmation (SMS/email) to user.
10a. Delete SQS message.

If payment FAILURE (declined):
5b. Begin DB transaction.
6b. Update `bookings` SET `status='failed'` WHERE id=bookingId.
7b. Update `seats` SET `status='available', held_until=NULL, held_by=NULL, version=version+1` WHERE id=ANY(seatIds).
8b. Commit transaction.
9b. Notify user of failure.
10b. Delete SQS message.

If payment TIMEOUT / NO-DECISION:
- Retry according to exponential backoff. Do not immediately mark as `failed` until max retries reached.
- Use `visibilityTimeout` to protect processing window.

## SQS Configuration

- Visibility Timeout: **120 seconds** — chosen as 2× a conservative expected max payment processing time (including gateway retries and third-party timeouts). This avoids message re-delivery while the worker is still processing.
- Max Receive Count (before DLQ): **3** — move to DLQ after 3 failed processing attempts.
- DLQ: Monitor via CloudWatch; manual inspection required for DLQ messages.

## Edge Cases

- API server crashes after publishing to SQS but before responding: booking is already `pending` and the SQS message will be processed by a worker; the user may see a timeout but will receive confirmation via email/SMS once processed.
- Worker crashes during payment call: message becomes visible after `visibilityTimeout` and another worker will pick it up. Use idempotency keys at the gateway to avoid double-charging.
- SQS unavailable: degrade gracefully — return 503 to clients with a clear retry policy and postpone payment processing until queue recovers. Persist critical messages locally as a fallback only if absolutely necessary.

## Idempotency

- Booking creation is idempotent via client-generated `bookingId` UUID.
- Payment worker uses `idempotencyKey` when calling the gateway and records `payment_ref` to ensure retries do not cause duplicate charges.
