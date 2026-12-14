# Example first run — Policy Guard

## Policy Verification Memo — Acme North HVAC

### 1. Verdict
- **Topic `callout-fee`:** `APPROVED_CURRENT` (`revision_number: 2`, `source_ref: RateSheet-2026-Q4`)
- **Topic `winter-tuneup-promo`:** `HOLD_EXPIRED_RECORD` (`hold_required: true`)
- **Topic `commercial-change-order`:** `HOLD_PENDING_DRAFT` (`hold_required: true` — `r2` draft awaiting owner sign-off)

### 2. Cited Rules
- `callout-fee` (`r2`, `RateSheet-2026-Q4`): Standard residential dispatch fee is $89 covering travel and diagnostic inspection; replacement parts are quoted separately upon approval.
- `winter-tuneup-promo`: Expired — do not apply discount code `SAVE15`.
- `commercial-change-order`: Blocked while `r2` quantity revision is in `draft` status.

### 3. Safe Draft Reply (Unsent)
- Quote draft prepared ONLY for standard residential callout (`$89` inspection, `r2`).
- Promo discount and commercial change-order quote intentionally withheld pending owner review.

### 4. Action Log
- Tools invoked: `record_list_active`, `record_lookup` (3 calls).
- External messages sent: 0. Policies modified: 0.
