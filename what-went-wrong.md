# What Went Wrong

## 1) Oracle Source Quality Failure
A thin orderbook was treated as reliable price discovery. If ask depth is tiny, an attacker can re-anchor price cheaply.

## 2) Aggregation/Adapter Weakness
Using latest or fragile samples without robust median/TWAP plus outlier logic allows manipulated values to pass through.

## 3) Missing Market Integrity Gates
No hard gating based on:
- minimum executable depth,
- spread quality,
- venue health,
- volatility shock detection.

## 4) Risk Engine Over-Trusting Oracle
Borrowing logic trusted a single valuation path too much. No dynamic haircut/fallback mode on confidence degradation.

## 5) Guardrail Deficiency
No emergency constraints triggered on rapid collateral repricing:
- collateral factor auto-cut,
- borrow caps tightening,
- temporary market pause.

## 6) Correlated Control Failure
Several weak assumptions failed at once. A resilient design assumes one layer will fail and forces independent backstops.

## Bottom Line
The exploit wasn’t “one bug.” It was a chain of permissive assumptions from market data to borrow approval.
