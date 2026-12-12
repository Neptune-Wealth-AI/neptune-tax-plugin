# Neptune Tax Intelligence — MCP Tool Catalog & Canonical Routing

All 49 tools on the Neptune Tax Intelligence MCP server are strictly **read-only** and **zero-PII**, partitioned into two permission regions:

- **U.S. Domestic (`us`)**: U.S. read, calculate, and verify scopes (39 tools; **18 Core** + 21 Specialist)
- **International (`intl`)**: International read, calculate, and verify scopes (10 tools; **6 Core** + 4 Specialist)

## Tool Profiles (`?profile=core` vs `?profile=full`)

Select the discovery profile via query parameter (`?profile=core|full`) or HTTP header (`X-Neptune-Tool-Profile: core|full`; query parameter takes precedence, and invalid values fail closed with HTTP 400):

| Profile | U.S. (`us`) | Intl (`intl`) | Global (`us+intl`) | Schema Compaction | Best For |
| --- | --- | --- | --- | --- | --- |
| **`core`** | **18 tools** | **6 tools** | **24 tools** | On by default (`?compact=false` to disable) | Claude Desktop, Cursor, low-context sessions (>50% smaller `tools/list` payload) |
| **`full`** *(default)* | **39 tools** | **10 tools** | **49 tools** | Off by default (`?compact=true` to enable) | Specialist workflows needing every niche schema upfront |

- **Progressive Disclosure & Backward Compatibility**: Even when connected with `?profile=core`, `tools/call` ALWAYS permits invoking any of the 49 tools allowed by the caller's region entitlements (`us` / `intl`).
- **Observability Headers**: Responses return `X-Neptune-Tool-Profile` and (on `tools/list`) `X-Neptune-Tool-Count`.

## U.S. Domestic Research, Law & Screening (17 tools — 7 Core)

- `research_tax_question` **[Core]** — Primary entry point for end-to-end citation-grounded U.S. tax research and conformity synthesis
- `search_primary_tax_law` **[Core]** — Search primary IRC, Treasury Regs, IRS rulings, and Tax Court authorities
- `get_statutory_node` **[Core]** — Retrieve verbatim statutory node text, child nodes, and citator graph
- `verify_tax_citations` **[Core]** — Audit text for hallucinated, expired, or repealed citations (IRS OPR Alert 2026-19 & IRC § 6662)
- `query_tax_parameters` **[Core]** — Query federal brackets, deductions, limits, and § 7520, § 6621, COLA, and FPL rate series (2024–2040)
- `query_state_conformity` **[Core]** — Query 51-jurisdiction IRC and OBBBA (Public Law 119-21) conformity matrix
- `query_local_taxes` **[Core]** — Query local income tax schedules and estimate resident or nonresident local tax
- `compare_state_taxes` **[Core]** — Compare 51-jurisdiction state income, PTET, and estate or inheritance taxes
- `resolve_golsen_precedent` — Determine binding federal appellate circuit precedent by taxpayer `state_code`
- `query_historical_and_statute_diff` — Query historical tax parameters and compare statutory versions across years
- `get_tax_methodology` — Inspect engine version, tax-table fingerprint, provenance, and freshness
- `search` — Universal 7-domain BM25F tax data search
- `fetch` — Retrieve canonical tax records by ID prefix (parameter, state, conformity, local, rate, law, node, or fiduciary nexus)
- `screen_tax_jurisdictions` — Screen all 51 U.S. jurisdictions by quantitative rate, PTET, death-tax, and conformity criteria
- `query_salt_matrix_and_multistate` — Extended 51-state SALT matrix (apportionment, combined reporting, SaaS, throwback, gross receipts, multistate credits)
- `query_state_fiduciary_trust_nexus` — 51-jurisdiction state fiduciary trust income tax nexus matrix
- `query_tax_treaties` — U.S. bilateral income, estate, and totalization tax treaties

## U.S. Domestic Pure-Decimal Calculators (22 tools — 10 Core Calculators + `compare_state_taxes` = 18 U.S. Core total)

- `calculate_federal_state_tax` **[Core]** — Comprehensive federal, state, and local income tax projection
- `run_marginal_rate_range` **[Core]** — Marginal effective tax rate sweep and solve-for-max bracket headroom
- `compare_entity_and_ptet` **[Core]** — Schedule C vs. S-Corp vs. Partnership vs. C-Corp with state PTET and QBI
- `calculate_ira_and_roth_planning` **[Core]** — IRA deductibility, Roth conversion modeling, 529-to-Roth, and § 72(t) SEPP
- `calculate_depreciation_and_179` **[Core]** — IRC § 179 expensing, § 168(k) bonus depreciation, MACRS, and recapture
- `calculate_passive_activity_469` **[Core]** — IRC § 469 PAL limits, $25k rental allowance, REPS, and short-term rental rules
- `calculate_equity_and_intl_tax` **[Core]** — ISO, AMT, § 83(b), ESPP, and U.S. outbound international calculations
- `calculate_estate_and_7520_trust` **[Core]** — Federal and state estate tax, DSUE portability, and § 7520 GRAT, CRAT, CRUT, QPRT, and CLAT modeling
- `calculate_lots_charitable_2210` **[Core]** — Tax-lot harvesting, § 170 charitable deduction AGI limits, § 2210 safe harbor, and Saver's Match
- `calculate_tax_controversy` **[Core]** — Failure-to-File and Failure-to-Pay penalties, § 6621 underpayment interest, First-Time Abate, and OIC RCP
- `calculate_qbi_199a` — IRC § 199A QBI deduction, W-2 and UBIA wage caps, and SSTB phaseouts
- `calculate_qsbs_1202` — IRC § 1202 Qualified Small Business Stock exclusion (including post-OBBBA issuance rules)
- `calculate_startup_expenses_195` — IRC § 195 startup and §§ 248 and 709 organizational expense amortization
- `calculate_backdoor_roth` — Form 8606 pro-rata tax for Backdoor Roth conversions
- `calculate_rmd` — Required Minimum Distributions (SECURE 2.0) and QCD limits
- `calculate_irmaa` — CMS Medicare Part B & D IRMAA surcharge tiers and cliff analysis
- `calculate_paystub_projection` — Year-end paystub, W-2, and withholding adequacy projection
- `calculate_real_estate_deferral` — IRC § 1031 like-kind exchange boot and basis or § 1400Z-2 Opportunity Zone deferral
- `lookup_wash_sale_security_pairs` — IRC § 1091 substantially identical or same-index ETF and fund pair lookup
- `calculate_fiduciary_1041_subchapter_j` — Form 1041 trust and estate DNI, distribution deduction, and compressed brackets
- `calculate_partnership_subchapter_k` — Subchapter K § 704(b), (c), and (d), § 754, § 743(b), and § 751 hot assets
- `calculate_corporate_subchapter_c_ma` — Subchapter C tax, § 351, § 382 NOL limits, CAMT, and § 338(h)(10)

## International Tax Database — 45 Global Jurisdictions (10 tools — 6 Core)

- `query_intl_tax_parameters` **[Core]** — Country-level PIT, CGT, CIT, VAT, wealth, inheritance, and subnational parameters
- `compare_intl_jurisdictions` **[Core]** — Side-by-side comparison of global jurisdictions
- `query_intl_tax_treaties` **[Core]** — Bilateral double taxation agreements (DTAs)
- `search_intl_tax_law` **[Core]** — Multi-domain BM25F search across international tax law corpus
- `verify_intl_tax_citations` **[Core]** — International citation verification
- `calculate_intl_personal_tax` **[Core]** — Global personal income, capital gains, and wealth tax calculator
- `screen_intl_jurisdictions` — Quantitative screener across 45 jurisdictions (38 European plus CA, AU, NZ, SG, HK, JP, and ZA)
- `query_eu_directives` — EU Tax Directives and global transposition matrix
- `get_intl_statutory_node` — International statutory nodes and citator graphs
- `calculate_intl_cross_border` — Cross-border withholding tax, relocation comparison, estate and wealth, CIT and VAT, and UK deep-dive

## Canonical Tool Routing Guide (25 Specialist Tools)

When running under `?profile=core`, start with the canonical Core entry point below; invoke the specialist tool directly via `tools/call` (or connect with `?profile=full`) when you need its dedicated niche schema:

| Specialist Tool | Region | Preferred Canonical Entry Point | When to Use Directly |
| --- | --- | --- | --- |
| `search` | `us` | `research_tax_question` | Raw 7-domain BM25F keyword search returning canonical record IDs for `fetch`. |
| `fetch` | `us` | `get_statutory_node` | Hydrate a specific canonical record ID returned by `search` (e.g., `param:2026:salt`). |
| `get_tax_methodology` | `us` | `query_tax_parameters` | Audit engine version, SHA-256 tax-table fingerprints, corpus counts, or `.gov` freshness. |
| `screen_tax_jurisdictions` | `us` | `compare_state_taxes` | Filter all 51 states by quantitative rate, PTET, death-tax, or conformity thresholds. |
| `resolve_golsen_precedent` | `us` | `research_tax_question` | Resolve binding federal appellate circuit precedent under the Golsen rule by `state_code`. |
| `query_historical_and_statute_diff` | `us` | `query_tax_parameters` | Pre-2024 historical tax schedules or year-over-year statutory version diffs. |
| `query_salt_matrix_and_multistate` | `us` | `query_state_conformity` | 51-state SALT apportionment, combined reporting, SaaS, throwback, and multistate credits. |
| `query_tax_treaties` | `us` | `research_tax_question` | U.S. bilateral income, estate, and totalization treaty articles and withholding caps. |
| `lookup_wash_sale_security_pairs` | `us` | `calculate_lots_charitable_2210` | Check IRC § 1091 substantially identical or same-index ETF/fund pairs before TLH. |
| `query_state_fiduciary_trust_nexus` | `us` | `query_state_conformity` | Evaluate 51-state nongrantor trust situs and fiduciary income tax nexus exposure. |
| `calculate_qbi_199a` | `us` | `compare_entity_and_ptet` | Standalone IRC § 199A QBI deduction, W-2/UBIA wage caps, and SSTB phaseouts. |
| `calculate_qsbs_1202` | `us` | `research_tax_question` | Standalone IRC § 1202 QSBS exclusion modeling including post-OBBBA issuance tiers. |
| `calculate_backdoor_roth` | `us` | `calculate_ira_and_roth_planning` | Quick Form 8606 pro-rata tax calculation on a Backdoor Roth conversion. |
| `calculate_rmd` | `us` | `calculate_ira_and_roth_planning` | Standalone SECURE 2.0 Required Minimum Distribution and QCD limit calculations. |
| `calculate_irmaa` | `us` | `run_marginal_rate_range` | Standalone CMS Medicare Part B & D IRMAA tier and cliff surcharge lookups. |
| `calculate_real_estate_deferral` | `us` | `calculate_passive_activity_469` | IRC § 1031 like-kind exchange boot/basis or § 1400Z-2 Opportunity Zone deferral. |
| `calculate_partnership_subchapter_k` | `us` | `compare_entity_and_ptet` | Subchapter K § 704(b)/(c)/(d) basis, § 754/§ 743(b) step-ups, and § 751 hot assets. |
| `calculate_fiduciary_1041_subchapter_j` | `us` | `calculate_estate_and_7520_trust` | Form 1041 trust/estate DNI, distribution deduction, and compressed fiduciary brackets. |
| `calculate_corporate_subchapter_c_ma` | `us` | `compare_entity_and_ptet` | Subchapter C tax, § 351 transfers, § 382 NOL limits, CAMT, and § 338(h)(10). |
| `calculate_startup_expenses_195` | `us` | `calculate_depreciation_and_179` | IRC § 195 startup and §§ 248/709 organizational expense deduction and amortization. |
| `calculate_paystub_projection` | `us` | `calculate_federal_state_tax` | Annualize YTD paystubs, W-2 withholding adequacy, and Form W-4 adjustments. |
| `screen_intl_jurisdictions` | `intl` | `compare_intl_jurisdictions` | Filter all 45 global jurisdictions by PIT/CGT/CIT/VAT rates, wealth tax, or EU criteria. |
| `query_eu_directives` | `intl` | `search_intl_tax_law` | EU Tax Directives (ATAD, PSD, IRD, DAC6/7/8, Pillar Two) and transposition status. |
| `get_intl_statutory_node` | `intl` | `search_intl_tax_law` | Fetch a verbatim foreign statutory node, child subsections, and citator graph by key. |
| `calculate_intl_cross_border` | `intl` | `calculate_intl_personal_tax` | Cross-border WHT, relocation comparison, foreign estate/wealth, CIT/VAT, and UK deep-dive. |
