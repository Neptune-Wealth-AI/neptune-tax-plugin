# Neptune Tax Intelligence — Claude Plugin

Official Claude plugin and marketplace repository for **Neptune Tax Intelligence**, pairing Neptune's remote, zero-PII Streamable HTTP MCP server (`https://tax.neptunewealth.ai/mcp`) with practitioner-grade skills and commands for **claude.ai**, **Cowork**, and **Claude Code**.

## What Is Included

- **Remote MCP Connector (`neptune-tax`)**: Connects over HTTPS + OAuth 2.1 (PKCE + Dynamic Client Registration) to 49 read-only, deterministic tax research and pure-Decimal calculator tools across U.S. domestic (`us`) and 45-jurisdiction international (`intl`) tax databases.
- **Skills**:
  - `us-tax-research` — Primary-authority federal, state, and local tax research with state conformity and citation verification.
  - `state-conformity-and-salt` — 51-jurisdiction IRC & OBBBA (P.L. 119-21) conformity, local tax schedules, SALT nexus, and Golsen appellate precedent.
  - `tax-scenario-modeling` — Pure-Decimal calculators for income tax, QBI (§ 199A), QSBS (§ 1202), Roth/IRMAA/RMD, entity & PTET comparisons, real estate, Subchapter K/J/C, and estate/trust modeling.
  - `citation-audit` — IRS OPR Alert 2026-19 and IRC § 6662 substantial-authority citation verification for draft tax memos and client letters.
  - `international-tax-planning` — 45 global jurisdictions (38 European jurisdictions plus CA, AU, NZ, SG, HK, JP, and ZA), EU Directives, bilateral tax treaties, and cross-border calculators.
- **Commands**:
  - `/neptune-tax:tax-memo` — Draft a citation-verified federal and multi-state tax research memorandum.
  - `/neptune-tax:audit-citations` — Audit every statutory, regulatory, and Tax Court citation in a draft memo or email.
  - `/neptune-tax:compare-states` — Compare income, PTET, conformity, local, and estate/inheritance tax rules across U.S. states.
  - `/neptune-tax:entity-compare` — Model Schedule C, S-Corp, Partnership, and C-Corp federal + state + PTET + QBI tax outcomes.

## Installation

### Claude.ai & Cowork (Directory or Marketplace)

1. In Claude, open **Plugins**.
2. Search for **Neptune Tax Intelligence** in the directory, or choose **Add → Add marketplace** and enter `https://github.com/Neptune-Wealth-AI/neptune-tax-plugin`.
3. Open the installed plugin, select **Connect** under **Connectors → neptune-tax**, and complete OAuth sign-in with your Neptune account.

### Claude Code

```bash
claude plugin marketplace add Neptune-Wealth-AI/neptune-tax-plugin
claude plugin install neptune-tax@neptune-wealth
```

To test directly from a local checkout without installing:

```bash
claude --plugin-dir ./plugins/neptune-tax
```

## Validation

```bash
claude plugin validate . --strict
claude plugin validate ./plugins/neptune-tax --strict
```

## License

Copyright © 2026 Neptune Technologies, Inc. (Neptune Wealth). All rights reserved. Licensed solely for use with an authorized Neptune Tax Intelligence account — no copying, modification, or redistribution permitted. See [LICENSE](./LICENSE).
