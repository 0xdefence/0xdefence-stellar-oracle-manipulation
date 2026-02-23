# Detection signals & response playbook (oracle manipulation)

## Goal
Detect the *combination* of (a) oracle anomaly and (b) rapid risk-taking, early enough to cap losses.

## High-signal detection rules
### Oracle / market structure signals
- **Price jump**: asset price increases by >X% within Y minutes.
- **Price jump vs reference**: deviation from a secondary reference feed >X%.
- **Liquidity collapse**: volume or depth in the sampling window falls below a minimum threshold.
- **Trade concentration**: a small number of trades/accounts dominate the window.

### Lending / risk-engine signals
- **Borrow immediately after spike**: a position borrows aggressively within minutes of a collateral price jump.
- **Collateral concentration**: a position’s collateral becomes dominated by a single volatile/illiquid asset.
- **Borrow velocity**: borrow amount per account per interval exceeds baseline.
- **Utilization shock**: reserve utilization changes sharply without organic inflow.

### Cross-signals (highest value)
- **(Oracle anomaly) AND (new large borrow)** => highest priority alert.
- **(Liquidity below threshold) AND (oracle still updating)** => suspicious.

## Automated responses (fail-safe)
Ordered from least to most disruptive:
1) **Raise haircuts** for the affected collateral asset.
2) **Cap collateral value** (e.g., clamp price to trailing reference).
3) **Freeze new borrows** for that collateral asset.
4) **Rate limit** borrows per account / per block / per epoch.
5) **Global pause** (only if necessary; high operational risk).

## Operational playbook
- Confirm anomaly via:
  - oracle internal logs / feed history
  - venue depth/volume snapshot
  - top borrower changes
- If confirmed:
  - enact circuit breaker
  - communicate clearly (what is paused, what still works, timeline)
  - publish an initial incident note (facts only)

## Notes
Monitoring is not a substitute for robust oracle design, but it can bound loss.
