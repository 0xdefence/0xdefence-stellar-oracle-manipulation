# Stellar Blend V2 / YieldBlox Pool Incident — Oracle Manipulation Case Study (Feb 2026)

> **Scope & intent**: This repository is a **defensive** technical case study. It explains what happened, what went wrong, and concrete prevention patterns. It intentionally avoids operational exploit instructions.

## Executive summary (TL;DR)
A lending pool on **Stellar** (reported as **Blend V2 — YieldBlox DAO Pool**) suffered an estimated **~$10.86M** loss when an attacker manipulated the on-chain DEX price of an **illiquid collateral asset (USTRY)**. The manipulated DEX prints were ingested by **Reflector** (an oracle sourcing from SDEX trading activity) and propagated through an **oracle adapter** that returned a fragile statistic (**“latest” price**) rather than a robust aggregate. The inflated oracle price increased the borrower’s apparent collateral value by ~**100×**, allowing the attacker to borrow **~61.25M XLM** and **~1.0M USDC** against collateral whose real economic value was orders of magnitude smaller.

**Category:** Oracle manipulation (illiquid venue / spot-price oracle)

**Failure mode:** *Market structure weakness (thin liquidity) + oracle design weakness (spot/last-price) + risk-engine weakness (insufficient caps/guardrails)*

## Primary reference (technical PoC / evidence)
- DK27ss / Pashov Audit Group write-up: https://github.com/DK27ss/YieldBlox-10M-PoC

This repo builds a prevention-oriented explanation from that source and adds a security-engineering lens.

## What happened (high-level narrative)
1. **USTRY** was accepted as collateral in the pool.
2. The price path was effectively: **SDEX prints → Reflector → Oracle Adapter → Blend health factor**.
3. The USTRY market on SDEX was **extremely illiquid** (thin order book depth).
4. The attacker manipulated the USTRY price upward on SDEX by ~**100×**.
5. Reflector ingested the manipulated price; the adapter returned the **latest** price.
6. The pool’s health-factor check passed (because it trusted the inflated oracle price).
7. The attacker borrowed XLM and USDC, leaving the pool with bad debt.

## Root cause (technical)
### 1) Manipulable price feed input
If an oracle’s source market is thin, *price becomes a function of attacker budget*, not collective market consensus.

### 2) Fragile aggregation / consumption ("latest" price)
Even if an oracle exposes a window of recent observations, returning **latest** effectively reduces to **spot**. Spot prices from illiquid venues are not safe for collateral valuation.

### 3) Risk model missing guardrails
Lending protocols need guardrails that assume *oracles can be wrong*:
- per-asset borrow caps
- per-account caps
- per-interval rate limits
- oracle anomaly circuit breakers

## Why the health-factor check didn’t save the pool
Health factor checks are only as good as their oracle inputs.

If the oracle price is wrong by ~100×, the health factor computation can still be internally “correct” while being economically meaningless.

## Prevention: actionable controls (checklist)
See: **docs/prevention-checklist.md**

## Oracle hardening patterns
See: **docs/oracle-design-patterns.md**

## Timeline
See: **docs/timeline.md**

## References / bibliography
See: **references/links.md** (deduped URLs + access dates).
