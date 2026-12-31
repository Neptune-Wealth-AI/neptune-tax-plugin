# Neptune Tax Intelligence — MCP Tool Catalog & Canonical Routing

All 52 tools on the Neptune Tax Intelligence MCP server are strictly **read-only** and **zero-PII**, partitioned into two permission regions:

- **U.S. Domestic (`us`)**: U.S. read, calculate, and verify scopes (42 tools; **18 Core** + 24 Specialist)
- **International (`intl`)**: International read, calculate, and verify scopes (10 tools; **6 Core** + 4 Specialist)

## Named portfolio access

The counts below describe the base catalog. Both profiles can additionally list `compare_portfolio_tax_scenarios` for US access and `compare_intl_portfolio_tax_scenarios` for International access. Each requires a named Portfolio Tax Optimization grant and the relevant calculator scope. Enrolled firms also restrict the existing `tax_lots` mode to assigned US professionals.

## Tool Profiles

The Neptune MCP server supports two discovery profiles:

| Profile | U.S. (`us`) | Intl (`intl`) | Global (`us` and `intl`) | Schema Compaction | Best For |
| --- | --- | --- | --- | --- | --- |
| **`core`** | **18 tools** | **6 tools** | **24 tools** | Enabled by default | Low-context sessions needing a curated non-overlapping toolset |
| **`full`** *(default)* | **42 tools** | **10 tools** | **52 tools** | Optional | Specialist workflows needing every niche schema upfront |

Even under the **`core`** profile, all 52 tools permitted by the caller's region entitlements (`us` or `intl`) remain directly callable.

## Full registry

### U.S. tools (42)

- `query_tax_parameters` **[Core]** — Retrieve deterministic US federal tax brackets, LTCG thresholds, standard deductions, AMT, QBI, NIIT, SALT, OBBBA deductions, retirement/HSA/RMD limits, estate/gift exclusions, FICA, credits, trust brackets (2024–2040), and §7520/§6621/COLA/FPL series.
- `compare_state_taxes` **[Core]** — Compare US state and DC individual income tax rates, capital gains treatment, Social Security and retirement exemptions, 36-state Pass-Through Entity Tax (PTET) regimes, and 17-state estate and inheritance transfer taxes.
- `query_state_conformity` **[Core]** — Query 51-jurisdiction rolling vs. static vs. selective IRC and OBBBA (P.L. 119-21) conformity across overall tie-in and 8 key OBBBA IRC sections (168(k), 174A, 163(j), 199A, 1202, 164(b)(7), 224-225, and 529) with decoupled filtering and summary counts.
- `query_local_taxes` **[Core]** — Retrieve 140 municipal, county, and metro local income tax schedules across 10 states (NY, MD, PA, OH, IN, OR, MI, MO, DE, KY) with optional deterministic local tax estimation.
- `search_primary_tax_law` **[Core]** — Hybrid BM25F and hierarchical statutory node search across Neptune's curated tax authority provisions and verbatim primary-law corpus — covering IRC statutes, Treasury Regs, Revenue Rulings/Procs/Notices, Tax Court and federal appellate cases (including recent T.C.
- `get_statutory_node` **[Core]** — Fetch an exact statutory, regulatory, ruling, or case-law node by node_key (e.g. 'irc:199a(b)(2)(B)', 'cfr:1.6662-4(d)(3)(iii)') with verbatim text, pinned .gov URL, child subsections, and directed citator graph edges.
- `verify_tax_citations` **[Core]** — Run before finalizing any tax memo or answer containing IRC, CFR, state statute, or Tax Court citations.
- `get_tax_methodology` — Return Neptune tax engine and table versions, SHA-256 fingerprints, statutory release freshness status, official .gov source provenance matrix, corpus inventory counts, and pending state figure disclosures.
- `research_tax_question` **[Core]** — PRIMARY ENTRY POINT for any U.S. federal, state, multi-state, or local tax research question (business deductions, Augusta Rule / § 280A(g), entity structuring, state conformity, local taxes, Tax Court precedent, OBBBA).
- `search` — Federated Okapi BM25F search across all 7 zero-PII U.S. tax intelligence domains: federal parameters, 51-jurisdiction state profiles, OBBBA/IRC conformity, 140 local schedules, §7520/§6621/COLA/FPL rate series, primary law, and verbatim statutory nodes.
- `fetch` — Retrieve one canonical zero-PII U.S. tax record across all 7 domains by record ID from search (e.g. 'param:2026:salt', 'state:CA:2026', 'conformity:CA:2026:1202', 'local:OR:multnomah_pfa:2026', 'rate:section_7520:2026-11', 'law:irc:199a', 'node:irc:199a(b)(2)(B)', 'fiduciary_nexus:DE' via fiduciary_nexus:*).
- `screen_tax_jurisdictions` — Structured quantitative screener across all 50 U.S. states and DC filtering on marginal income rates, no-income-tax status, PTET mode/rates, estate and inheritance death taxes, estate cliffs, Social Security exemptions, special capital-gains taxes, IRC/OBBBA conformity or decoupling, and local income tax schedules.
- `resolve_golsen_precedent` — Determine which federal tax cases are binding vs. persuasive for a taxpayer's state/territory of residence under Golsen v.
- `query_corpus_coverage_and_freshness` — Return live zero-PII counts of U.S.
- `check_enacted_law_changes` — Stateless zero-PII enacted tax law change analyzer accepting an anonymized taxpayer scenario profile (no client names, emails, SSNs, or household IDs) and returning matched 2025-2027 federal (OBBBA P.L. 119-21, SECURE 2.0), state, and international law changes with pure-Decimal dollar impacts, official .gov URLs, and statutory citations.
- `get_tax_benchmark_scorecard` — Return Neptune's reproducible 64-case external blind practitioner tax accuracy benchmark scorecard across 8 CPA/EA domains, including SHA-256 manifest fingerprint, hallucination rejection percentage, and IRC § 6662 authority accuracy percentage.
- `calculate_federal_state_tax` **[Core]** — Stateless deterministic Decimal estimate of US federal ordinary tax, stacked LTCG, NIIT (§1411), AMT (Form 6251), FICA/SECA, Tax + FICA, OBBBA SALT cap & senior deduction, QBI, 51-jurisdiction state income tax, CMS IRMAA, local municipal/county tax, exact withholding balance due/(refund), 90%/prior-year safe harbor, and Effective Tax on Next $1,000 (Ord. & LTCG).
- `calculate_qbi_199a` — Deterministic Form 8995 / 8995-A IRC § 199A Qualified Business Income deduction with W-2 wage and UBIA phase-in limits, SSTB exclusion, multi-business aggregation, loss carryforward, and OBBBA § 199A(i) active QBI minimum.
- `calculate_qsbs_1202` — Deterministic IRC § 1202 Qualified Small Business Stock capital gain exclusion supporting pre-OBBBA (5-year / $10M / $50M) and post-OBBBA (3/4/5-year tiers and $15M/$75M limits, indexed for 2027+) rules.
- `calculate_backdoor_roth` — Deterministic IRS Form 8606 / IRC § 408(d)(2) pro-rata IRA aggregation calculation splitting a Roth conversion into nontaxable basis recovery, taxable conversion amount, and remaining IRA basis.
- `calculate_rmd` — Deterministic IRC § 401(a)(9) SECURE 2.0 Required Minimum Distribution using 26 CFR § 1.401(a)(9)-9 Uniform Lifetime, Joint Life, or Single Life tables plus annual IRC § 408(d)(8) Qualified Charitable Distribution (QCD) limit.
- `calculate_irmaa` — Deterministic CMS Medicare Part B and Part D Income-Related Monthly Adjustment Amount (IRMAA) tier lookup, annual household surcharge, and distance to the next MAGI cliff under 42 U.S.C. § 1395r(i).
- `compare_entity_and_ptet` **[Core]** — Side-by-side deterministic tax comparison of Schedule C, S-Corporation, Partnership, and C-Corporation incorporating FICA/SECA, IRC § 199A QBI, IRC § 761(a) two-owner partnership eligibility, 36-state Pass-Through Entity Tax (PTET) under IRS Notice 2020-75, and Texas Chapter 171 franchise thresholds.
- `run_marginal_rate_range` **[Core]** — Stateless deterministic marginal tax rate sweep across additional ordinary or LTCG income, identifying IRC § 86 Social Security torpedo spikes, LTCG stacking bump zones, NIIT onset, OBBBA senior/SALT phaseouts, and CMS Medicare IRMAA cliffs with solve-for-max headroom.
- `calculate_depreciation_and_179` **[Core]** — Deterministic Form 4562 and Form 4797 depreciation engine supporting IRC § 179 expensing, OBBBA permanent 100% § 168(k) bonus depreciation, IRS Pub. 946 MACRS GDS / real-property schedules, and § 1245 / unrecaptured § 1250 disposition recapture.
- `calculate_passive_activity_469` **[Core]** — Deterministic IRS Form 8582 / IRC § 469 passive activity loss calculator evaluating passive netting, suspended PAL carryforward, the $25,000 active-participation rental allowance, Real Estate Professional Status (750-hr/>50%), and the 7-day STR exception.
- `calculate_real_estate_deferral` — Deterministic real-estate and capital-gain deferral calculator supporting IRC § 1031 like-kind exchange boot netting, carryover basis, and 45/180-day deadlines (Form 8824), or IRC § 1400Z-2 Qualified Opportunity Fund TCJA vs.
- `calculate_equity_and_intl_tax` **[Core]** — Deterministic calculator for ISO AMT bargain element & qualifying dispositions (§§ 421/422), § 83(b) 30-day election comparison, ESPP (§ 423) dispositions, international compliance (§ 911 FEIE, Form 1116 FTC, FBAR FinCEN 114, FATCA Form 8938), IRC § 951A GILTI/OBBBA NCTI, and IRC § 1291 PFIC excess distributions.
- `calculate_estate_and_7520_trust` **[Core]** — Deterministic federal and 17-state estate and inheritance tax calculator with IRC § 2058 deduction, DSUE portability (§ 2010(c)(4)), and optional IRC § 7520 / Table 2010CM & Table B actuarial valuation for GRAT, CRUT, CRAT, CLAT, QPRT, and term-certain remainder / incomplete-gift trusts (IRC §§ 2501, 2503(b), 2511, 2512, 7520; Treas.
- `calculate_lots_charitable_2210` **[Core]** — Multi-mode deterministic calculator for stateless HIFO/FIFO/SpecID/TLH tax-lot selection with Rev.
- `calculate_tax_controversy` **[Core]** — Stateless pure-Decimal federal tax controversy calculator supporting 4 modes: 'penalties' (IRC §§ 6651 FTF/FTP with § 6651(c)(1) overlap, § 6662 20%/40% & QBI 5% accuracy, § 6663 75% civil fraud mutual exclusion, and Title 31 U.S.C. § 5321(a)(5) FBAR Bittner per-report vs. willful per-account), 'interest' (IRC §§ 6621/6622 daily-compounded quarterly rates with 366/365 leap-year precision & corporate GATT split), 'fta' (IRM 20.1.1.3.3.2.1 First Time Abate eligibility checker), and 'oic_rcp' (IRM 5.8.5 Offer in Compromise Reasonable Collection Potential: 12-mo Lump Sum Cash vs. 24-mo Periodic Payment, 80% QSV, and CSED full-pay check).
- `query_historical_and_statute_diff` — Query historical U.S. federal tax parameters (1986–2040), compare two tax years side-by-side, or diff IRC statute versions.
- `query_salt_matrix_and_multistate` — Query SALT apportionment, combined reporting, SaaS taxability, gross receipts taxes, local schedules, and multistate credit/reciprocity.
- `query_tax_treaties` — Look up U.S. bilateral tax treaties, withholding ceilings, estate & totalization agreements, or compute treaty withholding tax.
- `calculate_partnership_subchapter_k` — Stateless pure-Decimal Subchapter K calculator for § 704(c) built-in gain, § 752 debt basis, § 704(d) loss caps, § 754/§ 743(b) step-up, and § 751 hot assets.
- `calculate_fiduciary_1041_subchapter_j` — Stateless pure-Decimal Form 1041 calculator for DNI (§ 643), Income Distribution Deduction (§ 651/§ 661), compressed trust brackets, ESBT & § 1411 NIIT.
- `calculate_corporate_subchapter_c_ma` — Stateless pure-Decimal Subchapter C & M&A calculator for § 351 incorporation, § 382 NOL limit, 15% CAMT, § 338(h)(10) election & § 4501 buyback excise.
- `calculate_startup_expenses_195` — Pure-Decimal deterministic calculator for IRC § 195 startup costs ($5,000 immediate deduction, $50,000 dollar-for-dollar phase-out, 180-month Form 4562 Part VI amortization), separate IRC § 248 (corporate) or § 709 (partnership) organizational expense pools, IRC § 162 post-launch operating costs, and Schedule C self-employment tax savings.
- `calculate_paystub_projection` — Pure-Decimal year-end W-2 wage, FICA/Additional Medicare (Form 8959), excess Social Security credit across employers, federal & state withholding (including supplemental flat-rate tiers and Wisconsin W-166), 401(k)/HSA limits & SECURE 2.0 § 414(v)(7) Roth catch-up rules, OBBBA Schedule 1-A qualified overtime (Box 12 TT) and tips (Box 12 TP) deductions, and optional wage-only household Form 1040 withholding & safe-harbor check for up to 8 jobs.
- `lookup_wash_sale_security_pairs` — Deterministic public-domain benchmark index classification under IRC § 1091 and Rev.
- `calculate_ira_and_roth_planning` **[Core]** — Pure-Decimal deterministic retirement planning calculator covering four modes: (1) 'contribution_eligibility' for Traditional IRA deductibility (§ 219) and Roth IRA direct contribution MAGI phase-outs (§ 408A) including spousal IRA, catch-up limits, and post-70½ QCD anti-abuse warnings; (2) 'roth_conversion_optimizer' for bracket-filling Roth conversions with Form 8606 pro-rata basis, § 63(f) & OBBBA senior deductions, unused gap-year standard deduction, LTCG/NIIT stacking, optional IRC § 86 Social Security taxation torpedo, and CMS Medicare IRMAA 2-year lookback cliff awareness; (3) 'rollover_529_to_roth' for SECURE 2.0 IRC § 529(c)(3)(E) 15-year / 5-year / $35,000 lifetime rollover checks and 51-jurisdiction state conformity flags (incl.
- `query_state_fiduciary_trust_nexus` — Deterministic 51-jurisdiction (50 states + DC) state fiduciary income tax residency nexus matrix for non-grantor trusts.

### International tools (10)

- `query_intl_tax_parameters` **[Core]** — Query verified 2024–2027 statutory tax parameters, structured official sources, and subnational schedules for any of 45 global international jurisdictions (38 Europe + Canada + AU, NZ, SG, HK, JP + South Africa) across 8 topics (income_tax, capital_gains, dividends_interest, social_security, corporate_vat, inheritance_gift_wealth, tax_wrappers_pensions, residency_expat_regimes) plus topic='uk_deep_dive' for UK SDLT/LBTT/LTT, SRT, VCT/EIS/SEIS, trusts, and offshore funds.
- `compare_intl_jurisdictions` **[Core]** — Compare 2 to 10 jurisdictions side by side across 45 global international jurisdictions (38 Europe + Canada + AU, NZ, SG, HK, JP + South Africa) for headline PIT, CGT, dividend, CIT, VAT, wealth, inheritance, Pillar Two, and expat regime parameters.
- `screen_intl_jurisdictions` — Structured quantitative screener across all 45 global international jurisdictions (38 Europe + Canada + AU, NZ, SG, HK, JP + South Africa) filtering on region_group, EU/Eurozone membership, currency, top PIT/CGT/CIT/VAT rate ceilings, expat regimes, wealth/inheritance taxes, 0% long-term CGT, and Pillar Two status.
- `query_eu_directives` — Retrieve official CELEX/ELI metadata and transposition status across 45 global international jurisdictions (38 Europe + Canada + AU, NZ, SG, HK, JP + South Africa) for the 8 core EU Tax Directives: VAT (2006/112), Parent-Subsidiary (2011/96), Interest & Royalties (2003/49), ATAD I/II (2016/1164), Pillar Two (2022/2523), DAC6, DAC7, and DAC8 (CARF).
- `query_intl_tax_treaties` **[Core]** — Lookup verified bilateral tax treaties across US–Europe and 45 global international jurisdictions (38 Europe + Canada + AU, NZ, SG, HK, JP + South Africa) including portfolio/qualifying/pension dividend, interest, and royalty WHT caps, pension taxing rights, US saving clause, MLI status, and termination/pending ratification alerts.
- `search_intl_tax_law` **[Core]** — Full-text BM25F search across Neptune's international tax corpus covering 45 global international jurisdictions (38 Europe + Canada + AU, NZ, SG, HK, JP + South Africa): country profiles, 8-topic parameters, UK deep-dive rules, subnational schedules, EU directives, bilateral tax treaties, and primary statutory nodes.
- `get_intl_statutory_node` — Fetch verbatim primary statutory provisions and directed citator graph edges (e.g. 'uk:fa2025:fig', 'de:estg:s32a', 'fr:cgi:art200A'), or list indexed statutory nodes by country when node_key is omitted.
- `verify_intl_tax_citations` **[Core]** — Audit prose or tax memos for statutory citations across 45 global international jurisdictions (38 Europe + Canada + AU, NZ, SG, HK, JP + South Africa), EU Directive references, and bilateral treaty claims; flags repealed regimes (such as UK non-dom remittance basis post-2025 or terminated US-Hungary treaty).
- `calculate_intl_personal_tax` **[Core]** — Pure-Decimal deterministic personal tax calculator across 45 global international jurisdictions (38 Europe + Canada + AU, NZ, SG, HK, JP + South Africa) computing income tax, CGT, dividends/interest, social security, surcharges, expat regimes (UK FIG, IT €200k/€300k flat tax, ES Beckham, NL 30%/27%, PT IFICI, GR/MT/CY non-dom, JE HVR, GG/IM/GI tax caps), Dutch Box 3 actual-return counter-evidence, and annual wealth tax.
- `calculate_intl_cross_border` — Unified pure-Decimal cross-border & UK deep-dive tax calculator across 45 global international jurisdictions (38 Europe + Canada + AU, NZ, SG, HK, JP + South Africa) supporting 9 modes: 'treaty_wht' (domestic WHT vs bilateral DTA & EU PSD/IRD), 'relocation_compare' (FX-normalized multi-country relocation comparison), 'inheritance_wealth' (estate/inheritance & annual wealth tax), 'vat_cit' (corporate tax, SME relief, distributed-profit model, Pillar Two 15% QDMTT & VAT), 'exit_tax' (departure exit tax & temporary non-residence clawback across Europe), 'ftc_resourcing' (IRC § 904 / OECD Art. 23B FTC limitation & US treaty resourcing), 'uk_property_tax' (England/NI SDLT, Scotland LBTT/8% ADS, Wales LTT & ATED), 'uk_srt' (FA 2013 Sch. 45 Statutory Residence Test), and 'uk_pension_venture' (UK Pension Annual Allowance taper & VCT 20%/EIS 30%/SEIS 50% relief).

## Canonical Tool Routing Guide (28 Specialist Tools)

When running under the compact **`core`** profile, start with the canonical Core entry point below and invoke the specialist tool directly when you need its dedicated niche schema:

| Specialist Tool | Region | Preferred Canonical Entry Point | When to Use Directly |
| --- | --- | --- | --- |
| `query_corpus_coverage_and_freshness` | `us` | `research_tax_question` | Check source coverage and ingestion health. |
| `check_enacted_law_changes` | `us` | `research_tax_question` | Review enacted changes for the requested period. |
| `get_tax_benchmark_scorecard` | `us` | `query_tax_parameters` | Review benchmark results and calculation coverage. |
| `search` | `us` | `research_tax_question` | Raw 7-domain BM25F keyword search returning canonical record IDs for record lookup. |
| `fetch` | `us` | `get_statutory_node` | Hydrate a specific canonical record ID returned by `search`. |
| `get_tax_methodology` | `us` | `query_tax_parameters` | Audit engine version, SHA-256 tax-table fingerprints, corpus counts, or official government source freshness. |
| `screen_tax_jurisdictions` | `us` | `compare_state_taxes` | Filter all 51 states by quantitative rate, PTET, death-tax, or conformity thresholds. |
| `resolve_golsen_precedent` | `us` | `research_tax_question` | Resolve binding federal appellate circuit precedent under the Golsen rule by `state_code`. |
| `query_historical_and_statute_diff` | `us` | `query_tax_parameters` | Pre-2024 historical tax schedules or year-over-year statutory version diffs. |
| `query_salt_matrix_and_multistate` | `us` | `query_state_conformity` | 51-state SALT apportionment, combined reporting, SaaS, throwback, and multistate credits. |
| `query_tax_treaties` | `us` | `research_tax_question` | U.S. bilateral income, estate, and totalization treaty articles and withholding caps. |
| `lookup_wash_sale_security_pairs` | `us` | `calculate_lots_charitable_2210` | Check IRC § 1091 substantially identical or same-index ETF and fund pairs before tax-loss harvesting. |
| `query_state_fiduciary_trust_nexus` | `us` | `query_state_conformity` | Evaluate 51-state nongrantor trust situs and fiduciary income tax nexus exposure. |
| `calculate_qbi_199a` | `us` | `compare_entity_and_ptet` | Standalone IRC § 199A QBI deduction, W-2 and UBIA wage caps, and SSTB phaseouts. |
| `calculate_qsbs_1202` | `us` | `research_tax_question` | Standalone IRC § 1202 QSBS exclusion modeling including post-OBBBA issuance tiers. |
| `calculate_backdoor_roth` | `us` | `calculate_ira_and_roth_planning` | Quick Form 8606 pro-rata tax calculation on a Backdoor Roth conversion. |
| `calculate_rmd` | `us` | `calculate_ira_and_roth_planning` | Standalone SECURE 2.0 Required Minimum Distribution and QCD limit calculations. |
| `calculate_irmaa` | `us` | `run_marginal_rate_range` | Standalone CMS Medicare Part B & D IRMAA tier and cliff surcharge lookups. |
| `calculate_real_estate_deferral` | `us` | `calculate_passive_activity_469` | IRC § 1031 like-kind exchange boot and basis or § 1400Z-2 Opportunity Zone deferral. |
| `calculate_partnership_subchapter_k` | `us` | `compare_entity_and_ptet` | Subchapter K § 704(b), (c), and (d) basis, § 754 and § 743(b) step-ups, and § 751 hot assets. |
| `calculate_fiduciary_1041_subchapter_j` | `us` | `calculate_estate_and_7520_trust` | Form 1041 trust and estate DNI, distribution deduction, and compressed fiduciary brackets. |
| `calculate_corporate_subchapter_c_ma` | `us` | `compare_entity_and_ptet` | Subchapter C tax, § 351 transfers, § 382 NOL limits, CAMT, and § 338(h)(10). |
| `calculate_startup_expenses_195` | `us` | `calculate_depreciation_and_179` | IRC § 195 startup and §§ 248 and 709 organizational expense deduction and amortization. |
| `calculate_paystub_projection` | `us` | `calculate_federal_state_tax` | Annualize YTD paystubs, W-2 withholding adequacy, and Form W-4 adjustments. |
| `screen_intl_jurisdictions` | `intl` | `compare_intl_jurisdictions` | Filter all 45 global jurisdictions by PIT, CGT, CIT, and VAT rates, wealth tax, or EU criteria. |
| `query_eu_directives` | `intl` | `search_intl_tax_law` | EU Tax Directives (ATAD, PSD, IRD, DAC6, DAC7, DAC8, Pillar Two) and transposition status. |
| `get_intl_statutory_node` | `intl` | `search_intl_tax_law` | Retrieve a verbatim foreign statutory node, child subsections, and citator graph by key. |
| `calculate_intl_cross_border` | `intl` | `calculate_intl_personal_tax` | Cross-border WHT, relocation comparison, foreign estate and wealth, CIT and VAT, and UK deep-dive. |
