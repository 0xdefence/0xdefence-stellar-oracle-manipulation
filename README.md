# Stellar Oracle Manipulation Case Study (YieldBlox / Blend V2)

[![Status](https://img.shields.io/badge/status-defensive%20research-1f6feb)](#)
[![Focus](https://img.shields.io/badge/focus-oracle%20risk%20controls-0ea5e9)](#)

Defensive postmortem and prevention playbook for the reported **~$10.86M** Stellar lending exploit involving **illiquid-market oracle manipulation**.

## At a glance

| Field | Value |
|---|---|
| Incident class | Oracle manipulation (thin-liquidity venue poisoning) |
| Network | Stellar |
| Protocol context | Blend V2 / YieldBlox DAO pool (reported) |
| Reported impact | ~$10.86M (XLM + USDC) |
| Core failure chain | thin market → oracle ingestion → weak adapter consumption → over-trusting risk engine |
| Audience | Protocol engineers, risk teams, security researchers |

## Quick links
- [Incident report](./incident-report.md)
- [What went wrong](./what-went-wrong.md)
- [Prevention playbook](./prevention-playbook.md)
- [X article draft](./x-article.md)
- [X thread draft](./x-thread.md)

## Confidence model
This repository is evidence-based but attribution-neutral:
- **Confirmed from public evidence:** exploit class, likely mechanism pattern, risk-control failures.
- **Third-party forensic claims:** exact transaction interpretation and actor flow from referenced PoC.
- **Not asserted here:** legal attribution of attacker identity.

## Purpose
- Explain what happened in clear engineering terms.
- Translate failure into concrete prevention controls.
- Provide reusable communication artifacts for teams and community updates.

## Scope
- Incident explanation (what happened)
- Root-cause analysis (what went wrong)
- Prevention framework (what teams should implement now)
- Communication assets (X article + thread)

## References
- https://github.com/DK27ss/YieldBlox-10M-PoC
- Public chain explorers and transaction metadata cited in referenced PoC

## License
See [LICENSE](./LICENSE).

## Security Disclosure
Please use [SECURITY.md](./SECURITY.md) for responsible disclosure expectations.
