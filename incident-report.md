# Incident Report: Reported ~$10.86M Drain via Oracle Manipulation

## Executive Summary
A reported attack on a Stellar lending pool exploited a weak oracle pathway: an illiquid SDEX orderbook for USTRY/XLM was manipulated, the manipulated price was ingested by oracle infrastructure, and borrowing health checks passed using inflated collateral values. The attacker then borrowed large amounts of XLM and USDC against effectively overvalued collateral.

## Attack Pattern
1. Identify low-liquidity collateral market (USTRY/XLM).
2. Push spot/observable price up sharply with relatively low capital.
3. Get manipulated prints accepted by oracle path (Reflector/adapter).
4. Borrow against inflated collateral valuation.
5. Extract value and move funds.

## Why It Matters
This is not just a “price bug”; it is a systems failure across:
- market microstructure awareness,
- oracle source quality,
- adapter aggregation logic,
- risk controls in lending checks.

## Observable Impact (Reported)
- ~1,000,196 USDC borrowed
- ~61,249,278 XLM borrowed
- Combined reported impact around ~$10.86M at time-of-attack pricing

## Technical Mechanism
Health factor-based lending assumes price integrity:

`HF = collateral_value / liability_value`

If collateral price is inflated by oracle poisoning, HF appears safe even when true collateralization is deeply unsafe. The exploit leverages this mismatch.

## Root Trigger
Oracle consumed data from a manipulable venue without sufficient anti-manipulation controls (depth/quality checks, robust time-weighting, source diversity, and outlier rejection).

## Incident Class
**Oracle Manipulation / Thin-Liquidity Price Poisoning / Over-Borrow Attack**
