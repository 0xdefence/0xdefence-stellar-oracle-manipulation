# Oracle design patterns for lending (manipulation-resistant)

## Core principle
**Price oracles are adversarial interfaces.** If an oracle can be moved cheaply, it must not gate large amounts of real liquidity.

## Pattern A — Liquidity-aware pricing (minimum viable)
Use a DEX-derived feed only if you enforce:
- minimum depth
- minimum volume over window
- max price delta per unit time

**Failure mode:** attackers manipulate during low-liquidity periods.

## Pattern B — TWAP with quality gates
Compute TWAP over a window long enough that manipulation becomes capital-intensive.

Quality gates:
- minimum volume
- maximum deviation from external reference
- “stale” detection

**Failure mode:** slow-grind manipulation if caps are absent.

## Pattern C — Multi-source median (robust default)
Use multiple independent sources (venues/oracles) and take median or trimmed mean.

**Failure mode:** correlated failure or shared dependency.

## Pattern D — Bounded borrowing under oracle uncertainty
Even with a robust oracle, treat price as a distribution, not a point estimate.

Mechanisms:
- conservative haircuts
- caps
- rate limits
- dynamic collateral factors under volatility

**This is the only pattern that remains safe even if the oracle is partially compromised.**

## Pattern E — “Pause on anomaly” (circuit-breaker)
If price jumps by >X% in Y minutes, automatically:
- pause borrows for that collateral
- require manual confirmation

**Failure mode:** governance key risk / operational delays.

## Implementation note: adapters
A secure oracle can be defeated by an insecure adapter.

Rule: if the oracle exposes a history/window, the adapter must not default to `latest`. It must compute a robust statistic or require a robust endpoint.

## References
- Primary incident write-up: https://github.com/DK27ss/YieldBlox-10M-PoC
