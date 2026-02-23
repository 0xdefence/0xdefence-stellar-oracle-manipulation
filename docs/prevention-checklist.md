# Prevention checklist (oracle manipulation / illiquid collateral)

This is written for protocol engineers designing lending/credit systems.

## 1) Collateral eligibility & risk limits (the highest leverage)
- **Do not list illiquid collateral** unless you can price it robustly.
- Enforce **minimum liquidity criteria** (depth + volume) *on the oracle source venues*.
- Enforce **concentration limits**:
  - per-asset max borrow
  - per-account max borrow
  - per-asset max collateral value counted (cap)
- Apply **haircuts** that reflect manipulation risk (higher haircut for weaker oracle sources).

## 2) Oracle design: make manipulation expensive
- Avoid using **spot/last price** from a single venue for collateral.
- Prefer robust aggregates:
  - median of multiple sources
  - TWAP over a sufficiently long window
  - multi-venue sampling with outlier rejection
- Require **quality constraints**:
  - minimum volume in sampling window
  - minimum unique traders / trades
  - maximum permissible price delta vs trailing reference

## 3) Circuit breakers (assume oracles will fail)
- If price changes exceed threshold(s):
  - freeze borrowing
  - increase haircuts
  - cap collateral value
  - require governance/manual intervention
- Implement **fail-closed** behavior: if the oracle cannot satisfy quality constraints, do not allow borrows that depend on it.

## 4) Adapter safety (the “last-mile” problem)
- Treat the adapter as security-critical:
  - never return `latest` if you have a window; compute a robust statistic in-adapter or require the oracle to do it.
  - expose both the price and the underlying quality metrics to the risk engine.

## 5) Monitoring and incident response
- Alert on:
  - rapid collateral price spikes
  - large borrow immediately following a price spike
  - collateral composition shifts toward a single asset
- Pre-wire incident playbooks:
  - pause borrowing
  - lower collateral factors
  - quarantine suspicious accounts

## 6) Testing (this should be a standard invariant test)
Write an invariant like:
- “No account can borrow more than X unless oracle quality metrics are satisfied.”
- “Borrow capacity must be bounded even if oracle price is adversarial within plausible manipulation limits.”

Practical approach:
- adversarial price simulations in tests (fork/simulated oracle)
- model low-liquidity venue manipulation

---

If you want this checklist turned into a reusable template for audits (“oracle listing review”), open an issue in this repo and we can structure it as a formal review rubric.
