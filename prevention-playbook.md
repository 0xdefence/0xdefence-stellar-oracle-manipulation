# Prevention Playbook for Lending Protocols

## Oracle Hardening
1. **Multi-source pricing** (independent venues, independent operators).
2. **Liquidity-aware acceptance**: reject/discount prices below depth threshold.
3. **Robust aggregation**: median-of-medians or bounded TWAP windows.
4. **Outlier rejection**: hard deviation caps versus rolling baseline.
5. **Freshness checks**: stale data quarantine.

## Risk Engine Hardening
1. **Confidence-weighted collateral factors**.
2. **Dynamic LTV cuts** when oracle confidence drops.
3. **Per-asset borrow caps** tied to on-chain liquidity and liquidation capacity.
4. **Rate-limit borrow growth** during abnormal volatility windows.

## Safety Switches
1. Circuit breaker if collateral reprices beyond threshold in short interval.
2. Auto-pause borrowing for affected asset pair.
3. Incident mode: conservative fallback price source + temporary haircuts.

## Monitoring and Detection
- Realtime alerts on:
  - abrupt cross-venue divergence,
  - depth collapse,
  - concentrated borrow spikes after price jumps,
  - repeated oracle update anomalies.

## Testing and Assurance
- Adversarial simulations for thin-book manipulation.
- Chaos tests for stale/poisoned oracle feeds.
- Independent audit focused on oracle-to-risk-engine boundary.

## Operational Runbook
1. Detect anomaly.
2. Freeze affected collateral market.
3. Switch to fallback pricing mode.
4. Recompute account health under conservative assumptions.
5. Publish transparent incident update.
6. Patch, retest, and staged reopen.

## Governance Policy
Pre-approve emergency parameter changes so response does not wait on slow governance paths.
