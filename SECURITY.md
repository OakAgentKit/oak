# Security

Version 0.5.3 is published on npm. The support table below describes published releases.

## Reporting a vulnerability

Report vulnerabilities privately through [GitHub private vulnerability reporting](https://github.com/OakAgentKit/oak/security/advisories/new).
Do not open a public issue, pull request or social post for a security problem.

Include the affected surface (npm add-on or core package, contracts in [`contracts/`](contracts/),
hosted service, or deployed contracts on Robinhood Chain `4663`), reproduction steps or a Foundry test,
the commit SHA or package version, and the impact against the bounds in [THREAT_MODEL.md](THREAT_MODEL.md).

We acknowledge reports within **48 hours** and give a triage assessment within **7 days**, then coordinate
the fix and public disclosure. Good-faith research on local test environments or testnet `46630` is welcome under the
safe harbor in [docs/security.md](docs/security.md#1-reporting-a-vulnerability), which is the full policy.

## Supported versions

| Version | Supported |
| --- | --- |
| 0.5.3 | Supported |
| 0.3.0–0.5.2 | Upgrade to 0.5.3 for current fixes |
| 0.2.x | Upgrade to 0.5.3 for current fixes |
| 0.1.x | Upgrade to 0.5.3 for current fixes |
| Earlier versions | Upgrade to 0.5.3 for current fixes |

The [security policy](docs/security.md) also covers local custody, confirmation and transaction checks,
and contract authority.
