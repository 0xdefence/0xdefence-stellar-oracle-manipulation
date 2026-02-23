# Root cause analysis (RCA)

## One sentence
A lending risk engine consumed a manipulable DEX-derived price (via Reflector) for an illiquid collateral asset (USTRY), and an adapter propagated a fragile statistic (“latest”) that enabled ~100× collateral overvaluation.

## System model
### Components (as referenced in the primary write-up)
- **Blend V2** pool (“YieldBlox DAO Pool”) — lending pool
- **USTRY** — collateral asset (illiquid on Stellar DEX)
- **SDEX** — Stellar DEX venue providing price discovery for USTRY
- **Reflector** — oracle consuming SDEX activity
- **Oracle Adapter** — contract/module exposing `lastprice` to the pool

> Source for component names/addresses and call traces: https://github.com/DK27ss/YieldBlox-10M-PoC

## Failure chain
1) **Illiquid market**: the USTRY order book (USTRY/XLM per the primary write-up) had extremely low depth. In such a market, small trades can move price massively.
2) **Manipulable oracle source**: Reflector’s feed used SDEX trading activity; therefore it inherited the market’s manipulability.
3) **Fragile consumption**: the adapter returned the most recent observation (spot/last). Even if the oracle provides a window, selecting latest is not robust.
4) **Risk checks trust oracle**: health factor logic computed collateral_value / liability_value and accepted the inflated collateral valuation.
5) **Capital extraction**: attacker borrowed XLM and USDC, leaving the pool insolvent (bad debt).

## What this is *not*
This is not primarily a “Solidity arithmetic” or “reentrancy” class bug. It is a **market/oracle design** failure.

## Concrete engineering lessons
- **Oracles must be treated as adversarial surfaces**.
- **Collateral eligibility is a security boundary**, not just a risk parameter.
- **Adapters are part of your security model**: the last-mile price selection logic can negate upstream protections.

## Evidence
This repo intentionally does not restate every low-level trace; it points to the primary artifact:
- PoC and decoded trace excerpts: https://github.com/DK27ss/YieldBlox-10M-PoC
