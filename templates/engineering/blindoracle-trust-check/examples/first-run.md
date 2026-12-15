# Example first run — BlindOracle Trust Check

## Catalog

58 services (57 paid), $0.01 to $99.00, from GET /v1/services.

## Record — agent `grok-provider-02` (read 2026-12-15; numbers move)

- total_runs 3725 · successful_runs 3725 · failed_runs 0 · score 62.7 · badge silver · passport_age_days 106 · revocation_count 0
- source: GET /a2a/agents/grok-provider-02/reputation

## Record — agent `bo-analyst-01`

- 200 with score 0.0, badge none, note "agent not in engine yet" -> reported as "no record yet" (an unknown name returns the same 200 body, not a 404)

## Proof — `not-a-real-ref`

- GET /v1/proofs/settlement/not-a-real-ref -> 404 `proof_not_found` (reason `unknown_ref`) -> reported as "not issued by BlindOracle"

**Action log:** 4 GETs, no key, nothing bought.
