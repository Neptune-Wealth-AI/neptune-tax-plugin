# Neptune Tax Intelligence

Research U.S. and global tax law, compare states and entities, model tax scenarios, and verify citations before sending client memos. Neptune Tax Intelligence connects Claude to primary-source U.S. federal, 51-state, local, and 45-jurisdiction international tax research, exact tax calculators, and citation verification for CPAs, tax attorneys, and wealth advisors.

## What It Does

This plugin pairs Neptune's remote Model Context Protocol (MCP) server with five structured tax-practice skills and four slash commands:

- **Primary-Authority Tax Research**: Searches curated Internal Revenue Code sections, Treasury Regulations, IRS guidance, verbatim statutory nodes with citator graphs, and Golsen appellate circuit precedent.
- **State & Local Conformity**: Tracks rolling, static, and selective IRC and OBBBA (P.L. 119-21) conformity across all 50 states plus DC, alongside local income tax schedules, state SALT matrices, and fiduciary trust nexus rules.
- **Deterministic Pure-Decimal Modeling**: Computes federal, state, and local tax projections, IRC § 199A QBI, IRC § 1202 QSBS, Backdoor Roth pro-rata, RMD, CMS IRMAA, entity & PTET comparisons, § 179/§ 168(k) depreciation, § 469 passive activity, § 1031/QOZ deferrals, equity compensation, Subchapter K/J/C, § 7520 estate/trust calculations, and tax controversy estimates.
- **Citation Verification (IRS OPR Alert 2026-19)**: Audits draft tax memos, research notes, and client communications against Neptune's primary-authority corpus to flag hallucinated, repealed, or miscited authorities and check IRC § 6662 substantial-authority coverage.
- **International Tax Database**: Queries and models 45 global jurisdictions (38 European jurisdictions plus Canada, Australia, New Zealand, Singapore, Hong Kong, Japan, and South Africa), EU Tax Directives, bilateral double taxation agreements, and cross-border withholding and relocation scenarios.

## How to Use It

1. Connect the bundled **neptune-tax** MCP connector under **Connectors** by signing in through Neptune's OAuth 2.1 flow.
2. Ask any U.S. or international tax research, state conformity, entity structuring, retirement, estate, or citation-verification question in natural language — Claude automatically loads the matching skill.
3. In Cowork and Claude Code, you can also invoke slash commands directly:
   - `/neptune-tax:tax-memo` — Draft a primary-authority federal and multi-state tax research memorandum.
   - `/neptune-tax:audit-citations` — Verify every statutory, regulatory, and case-law citation in a draft memo or letter.
   - `/neptune-tax:compare-states` — Compare tax rates, PTET elections, conformity, local taxes, and estate/inheritance rules across states.
   - `/neptune-tax:entity-compare` — Compare Schedule C, S-Corp, Partnership, and C-Corp outcomes with state PTET and QBI.

## Tool Profiles (`?profile=core` vs `?profile=full`)

For Claude Desktop, Cursor, or low-context sessions, append the `?profile=core` query parameter to the existing `neptune-tax` MCP endpoint URL (or send header `X-Neptune-Tool-Profile: core`). The `core` profile returns 18 U.S. / 6 International (24 Global) non-overlapping core tools with compact schemas (>50% smaller `tools/list` payload), while `tools/call` continues to allow invoking all 49 tools permitted by your region scopes. Omit `?profile=` or pass `?profile=full` to list all 49 specialist tools.

## Data & Privacy

This plugin sends only the tax parameters, statutory queries, anonymized fact patterns, and citation text you ask Claude to evaluate to Neptune's remote MCP server over encrypted TLS using your OAuth 2.1 session. All 49 MCP tools are strictly read-only and zero-PII: do not include client names, Social Security Numbers, Employer Identification Numbers, street addresses, or account numbers in prompts. The plugin runs no local binaries, does not read local files unless you ask Claude to inspect a draft document, and stores no data locally.

## License

Copyright © 2026 Neptune Technologies, Inc. (Neptune Wealth). All rights reserved. This plugin and its skills, commands, and documentation are proprietary and licensed solely for use with an active, authorized Neptune Tax Intelligence account under the Neptune Wealth Terms of Service. Copying, modification, redistribution, or reuse with other services is prohibited without prior written consent. See the included LICENSE file.
