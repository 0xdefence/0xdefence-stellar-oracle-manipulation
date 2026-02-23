# Stellar Oracle Manipulation Case Study (YieldBlox / Blend V2)

[![Status](https://img.shields.io/badge/status-defensive%20research-1f6feb)](#)
[![Focus](https://img.shields.io/badge/focus-oracle%20risk%20controls-0ea5e9)](#)

Defensive postmortem and prevention playbook for the reported **~$10.86M** Stellar lending exploit involving **illiquid-market oracle manipulation**.

> **Scope & intent**: This repository is a **defensive** technical case study. It explains what happened, what went wrong, and concrete prevention patterns. It intentionally avoids operational exploit instructions.

## At a glance

| Field | Value |
|---|---|
| Incident class | Oracle manipulation (thin-liquidity venue poisoning) |
| Network | Stellar |
| Protocol context | Blend V2 / YieldBlox DAO pool (reported) |
| Reported impact | ~$10.86M (XLM + USDC) |
| Core failure chain | thin market → oracle ingestion → weak adapter consumption → over-trusting risk engine |
| Audience | Protocol engineers, risk teams, security researchers |

## Primary technical reference (evidence)
- DK27ss / Pashov Audit Group write-up: https://github.com/DK27ss/YieldBlox-10M-PoC

## Quick links (reading order)
- **Narrative / comms**
  - [Incident report](./incident-report.md)
  - [What went wrong](./what-went-wrong.md)
  - [Prevention playbook](./prevention-playbook.md)
  - [X article draft](./x-article.md)
  - [X thread draft](./x-thread.md)

- **Engineering docs**
  - RCA: `docs/root-cause.md`
  - Oracle patterns: `docs/oracle-design-patterns.md`
  - Prevention checklist: `docs/prevention-checklist.md`
  - Collateral listing rubric: `docs/collateral-listing-rubric.md`
  - Detection & response: `docs/detection-signals.md`
  - Timeline: `docs/timeline.md`

- **Diagram assets**
  - Mermaid failure-chain diagram: `assets/oracle-failure-chain.mmd`

- **Bibliography**
  - `references/links.md`

## Executive summary (TL;DR)
A lending pool on **Stellar** (reported as **Blend V2 — YieldBlox DAO Pool**) suffered an estimated **~$10.86M** loss when an attacker manipulated the on-chain DEX price of an **illiquid collateral asset (USTRY)**. The manipulated DEX prints were ingested by **Reflector** (an oracle sourcing from SDEX trading activity) and propagated through an **oracle adapter** that returned a fragile statistic (**“latest” price**) rather than a robust aggregate. The inflated oracle price increased the borrower’s apparent collateral value by ~**100×**, allowing the attacker to borrow **~61.25M XLM** and **~1.0M USDC** against collateral whose real economic value was orders of magnitude smaller.

**Category:** Oracle manipulation (illiquid venue / spot-price oracle)

**Failure mode:** *Market structure weakness (thin liquidity) + oracle design weakness (spot/last-price) + risk-engine weakness (insufficient caps/guardrails)*

## Why the health-factor check didn’t save the pool
Health factor checks are only as good as their oracle inputs.

If the oracle price is wrong by ~100×, the health factor computation can still be internally “correct” while being economically meaningless.

## License
See [LICENSE](./LICENSE).

## Security disclosure
See [SECURITY.md](./SECURITY.md).
