# Timeline (publicly reported)

> Note: This timeline is reconstructed from public artifacts. If an item is not backed by a primary artifact, it is marked accordingly.

## 2026-02-22 (~00:25 UTC)
- **Reported incident time window** for the drain.
  - Source: https://github.com/DK27ss/YieldBlox-10M-PoC (README)

## Attack transactions (as referenced in primary write-up)
- Borrow USDC (~1,000,196.70 USDC)
  - Source: https://github.com/DK27ss/YieldBlox-10M-PoC (README) linking to Stellar Expert tx
- Borrow XLM (~61,249,278.31 XLM)
  - Source: https://github.com/DK27ss/YieldBlox-10M-PoC (README) linking to Stellar Expert tx

## Post-incident notes
- Portions of XLM allegedly frozen/quarantined by Stellar validators.
  - This claim appears in X trend summary pages and social posts; treat as **unverified unless corroborated by primary Stellar governance/validator communications**.

## Open questions
- Exact oracle configuration details at the time (window size, aggregation method, any sanity checks).
- Whether collateral eligibility rules existed for USTRY (caps, haircuts, whitelisting criteria).
- Whether a formal postmortem was published by protocol maintainers.

If you have an official postmortem link, add it to references/links.md and we’ll upgrade these items from “reported” to “confirmed”.
