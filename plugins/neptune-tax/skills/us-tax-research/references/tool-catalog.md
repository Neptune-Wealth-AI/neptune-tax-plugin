# Neptune Tax Intelligence — MCP Tool Catalog

All 49 tools on the Neptune Tax Intelligence MCP server are strictly **read-only** and **zero-PII**, partitioned into two permission regions:

- **U.S. Domestic (`us`)**: U.S. read, calculate, and verify scopes (39 tools)
- **International (`intl`)**: International read, calculate, and verify scopes (10 tools)

## U.S. Domestic Research, Law & Screening (17 tools)

- `research_tax_question` — End-to-end citation-grounded U.S. tax research and conformity synthesis
- `search_primary_tax_law` — Search primary IRC, Treasury Regs, IRS rulings, and Tax Court authorities
- `get_statutory_node` — Retrieve verbatim statutory node text, child nodes, and citator graph
- `verify_tax_citations` — Audit text for hallucinated, expired, or repealed citations (IRS OPR Alert 2026-19 & IRC § 6662)
- `resolve_golsen_precedent` — Determine binding federal appellate circuit precedent by taxpayer `state_code`
- `query_tax_parameters` — Query federal brackets, deductions, limits, and § 7520, § 6621, COLA, and FPL rate series (2024–2040)
- `query_historical_and_statute_diff` — Query historical tax parameters and compare statutory versions across years
- `get_tax_methodology` — Inspect engine version, tax-table fingerprint, provenance, and freshness
- `search` — Universal 7-domain BM25F tax data search
- Canonical record lookup — Retrieve canonical tax records by ID prefix (parameter, state, conformity, local, rate, law, node, or fiduciary nexus)
- `compare_state_taxes` — Compare 51-jurisdiction state income, PTET, and estate or inheritance taxes
- `query_state_conformity` — Query 51-jurisdiction IRC and OBBBA (Public Law 119-21) conformity matrix
- `query_local_taxes` — Query local income tax schedules and estimate resident or nonresident local tax
- `screen_tax_jurisdictions` — Screen all 51 U.S. jurisdictions by quantitative rate, PTET, death-tax, and conformity criteria
- `query_salt_matrix_and_multistate` — Extended 51-state SALT matrix (apportionment, combined reporting, SaaS, throwback, gross receipts, multistate credits)
- `query_state_fiduciary_trust_nexus` — 51-jurisdiction state fiduciary trust income tax nexus matrix
- `query_tax_treaties` — U.S. bilateral income, estate, and totalization tax treaties

## U.S. Domestic Pure-Decimal Calculators (22 tools)

- `calculate_federal_state_tax` — Comprehensive federal, state, and local income tax projection
- `run_marginal_rate_range` — Marginal effective tax rate sweep and solve-for-max bracket headroom
- `calculate_qbi_199a` — IRC § 199A QBI deduction, W-2 and UBIA wage caps, and SSTB phaseouts
- `calculate_qsbs_1202` — IRC § 1202 Qualified Small Business Stock exclusion (including post-OBBBA issuance rules)
- `compare_entity_and_ptet` — Schedule C vs. S-Corp vs. Partnership vs. C-Corp with state PTET and QBI
- `calculate_startup_expenses_195` — IRC § 195 startup and §§ 248 and 709 organizational expense amortization
- `calculate_backdoor_roth` — Form 8606 pro-rata tax for Backdoor Roth conversions
- `calculate_ira_and_roth_planning` — IRA deductibility, Roth conversion modeling, 529-to-Roth, and § 72(t) SEPP
- `calculate_rmd` — Required Minimum Distributions (SECURE 2.0) and QCD limits
- `calculate_irmaa` — CMS Medicare Part B & D IRMAA surcharge tiers and cliff analysis
- `calculate_paystub_projection` — Year-end paystub, W-2, and withholding adequacy projection
- `calculate_depreciation_and_179` — IRC § 179 expensing, § 168(k) bonus depreciation, MACRS, and recapture
- `calculate_passive_activity_469` — IRC § 469 PAL limits, $25k rental allowance, REPS, and short-term rental rules
- `calculate_real_estate_deferral` — IRC § 1031 like-kind exchange boot and basis or § 1400Z-2 Opportunity Zone deferral
- `calculate_equity_and_intl_tax` — ISO, AMT, § 83(b), ESPP, and U.S. outbound international calculations
- `calculate_lots_charitable_2210` — Tax-lot harvesting, § 170 charitable deduction AGI limits, § 2210 safe harbor, and Saver's Match
- `lookup_wash_sale_security_pairs` — IRC § 1091 substantially identical or same-index ETF and fund pair lookup
- `calculate_estate_and_7520_trust` — Federal and state estate tax, DSUE portability, and § 7520 GRAT, CRAT, CRUT, QPRT, and CLAT modeling
- `calculate_fiduciary_1041_subchapter_j` — Form 1041 trust and estate DNI, distribution deduction, and compressed brackets
- `calculate_partnership_subchapter_k` — Subchapter K § 704(b), (c), and (d), § 754, § 743(b), and § 751 hot assets
- `calculate_corporate_subchapter_c_ma` — Subchapter C tax, § 351, § 382 NOL limits, CAMT, and § 338(h)(10)
- `calculate_tax_controversy` — Failure-to-File and Failure-to-Pay penalties, § 6621 underpayment interest, First-Time Abate, and OIC RCP

## International Tax Database — 45 Global Jurisdictions (10 tools)

- `query_intl_tax_parameters` — Country-level PIT, CGT, CIT, VAT, wealth, inheritance, and subnational parameters
- `compare_intl_jurisdictions` — Side-by-side comparison of global jurisdictions
- `screen_intl_jurisdictions` — Quantitative screener across 45 jurisdictions (38 European plus CA, AU, NZ, SG, HK, JP, and ZA)
- `query_eu_directives` — EU Tax Directives and global transposition matrix
- `query_intl_tax_treaties` — Bilateral double taxation agreements (DTAs)
- `search_intl_tax_law` — Multi-domain BM25F search across international tax law corpus
- `get_intl_statutory_node` — International statutory nodes and citator graphs
- `verify_intl_tax_citations` — International citation verification
- `calculate_intl_personal_tax` — Global personal income, capital gains, and wealth tax calculator
- `calculate_intl_cross_border` — Cross-border withholding tax, relocation comparison, estate and wealth, CIT and VAT, and UK deep-dive
