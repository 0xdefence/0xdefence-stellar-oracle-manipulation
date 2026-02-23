# Collateral listing rubric (lending protocols)

> Use this as a go/no-go checklist before accepting any new collateral asset.

## 1) Market structure (where does the price come from?)
- What venues contribute to the oracle price?
- Is there **sufficient depth** for the intended borrow limits?
- Is volume organic or easily spoofed?
- Can a single actor move the price significantly with low capital?

## 2) Oracle design
- Is it spot/last price, TWAP, or multi-source median?
- What is the sampling window?
- Are there **quality gates** (min volume/depth/trades)?
- Are there **circuit breakers** on large deltas/outliers?

## 3) Asset-specific risk
- Centralization / admin keys / freeze / clawback?
- Upgradeability and governance surface?
- Bridge risk if the asset is bridged?
- Redemption mechanism (if any) and peg stability (if applicable)?

## 4) Risk limits & caps (must exist even with good oracles)
- Per-asset borrow cap
- Per-account cap
- Borrow rate limits / velocity limits
- Collateral factor / haircut with stress tests

## 5) Adapter and integration review
- Does the adapter compute a robust statistic or expose `latest`?
- Are decimals / scaling factors correct and tested?
- Are stale-price conditions handled fail-closed?

## 6) Testing
- Adversarial oracle tests (manipulated prices within plausible bounds)
- Fork/simulation tests around low-liquidity conditions
- Invariants around maximum extractable value under oracle error

## Decision
- **Approve** only if the asset remains safe under reasonable manipulation assumptions OR caps make it safe.
- Otherwise: reject listing or set extremely conservative caps/haircuts.
