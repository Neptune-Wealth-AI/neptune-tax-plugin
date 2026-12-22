# Neptune Tax Intelligence — Claude Plugin

Official Claude plugin and marketplace repository for **Neptune Tax Intelligence**, pairing Neptune's remote, zero-PII Streamable HTTP MCP server (`https://tax.neptunewealth.ai/mcp`) with practitioner-grade skills and commands for **claude.ai**, **Cowork**, and **Claude Code**.

## What Is Included

- **Remote MCP Connector (`neptune-tax`)**: Connects over HTTPS + OAuth 2.1 (PKCE + Dynamic Client Registration) to 49 read-only, deterministic tax research and pure-Decimal calculator tools across U.S. domestic (`us`) and 45-jurisdiction international (`intl`) tax databases. Supports `?profile=core` (curated 18 U.S. / 24 Global Core tools with compact schemas, >50% smaller `tools/list` payload) and `?profile=full` (default, all 49 specialist tools).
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

## Tool Profiles (`?profile=core` vs `?profile=full`)

Neptune's MCP server supports two discovery profiles via query parameter (`?profile=core` / `?profile=full`) or HTTP header (`X-Neptune-Tool-Profile: core|full`, where the query parameter takes precedence):

- **`?profile=core` (Recommended for Claude Desktop, Cursor & low-context sessions)**: Exposes a curated, non-overlapping **18 U.S. / 6 International (24 Global)** Core toolset with compact JSON Schema descriptions — cutting `tools/list` context-window bytes by **>50%** (54.7% U.S., 67.7% Intl, 57.2% Global) while keeping all validation rules intact.
- **`?profile=full` (Default)**: Exposes all **49 specialist tools** (39 U.S. + 10 International) with full descriptions for zero breaking change.
- **Schema Compaction (`?compact=true|false`)**: Enabled automatically for `profile=core` (override with `?compact=false`) and optional for `profile=full` (`?profile=full&compact=true`).
- **Progressive Disclosure**: Even when connected with `?profile=core`, `tools/call` still permits invoking any of the 49 tools allowed by your account's region entitlements (`us` / `intl`). Responses include `X-Neptune-Tool-Profile` and `X-Neptune-Tool-Count` headers.

To enable the compact profile, append the `?profile=core` query parameter to your existing `neptune-tax` MCP endpoint URL or pass the `X-Neptune-Tool-Profile: core` HTTP header.

See [`plugins/neptune-tax/skills/us-tax-research/references/tool-catalog.md`](./plugins/neptune-tax/skills/us-tax-research/references/tool-catalog.md) for the complete 49-tool catalog and canonical routing guide.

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
