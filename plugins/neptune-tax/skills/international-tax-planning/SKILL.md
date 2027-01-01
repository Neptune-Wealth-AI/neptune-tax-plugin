---
name: international-tax-planning
description: Research and model non-U.S. and cross-border taxes across 45 global jurisdictions (38 European countries plus Canada, Australia, New Zealand, Singapore, Hong Kong, Japan, and South Africa), EU Tax Directives, bilateral double taxation agreements (DTAs), cross-border withholding taxes, and international relocation. Use whenever the user asks about foreign personal/corporate/capital gains/wealth taxes, tax treaties, or cross-border moves.
---

Use the separate international (`intl`) toolset on the `neptune-tax` MCP connector for non-U.S. and cross-border tax analysis. Keep all inputs zero-PII.

## Portfolio Tax Optimization

When assigned, call `compare_intl_portfolio_tax_scenarios` for non-US client portfolios. For a UK resident individual supply `jurisdiction=GB`, GBP, one opening Section 104 pool per share class, same-day and following 30-day purchases, taxable income, annual exemption eligibility and current and brought-forward losses. Verify TCGA 1992 sections 104, 105 and 106A. Explain how many shares match each rule and when the window closes. Check partial-sale alternatives and confirm that any same-day shares used to meet a target were available to sell. Compare the best single-position cash sale with the ranked basket.

For UK 2027/28 use 6 April 2027 through 5 April 2028. Check connector support before calculating. Enter qualifying gross Gift Aid and relief-at-source pension contributions in `uk.gross_gift_aid` and `uk.gross_relief_at_source`. Confirm the exemption is unavailable for FIG or Overseas Workday Relief claims. Include eligible May 2028 acquisitions when the matching window extends past year end. Identify any special reliefs that need separate review.

For the other 44 supported markets, check that the tool schema includes `international`. Use that model by default for ordinary listed minority shares held by a private resident in a taxable account. Check the returned `country_rule.version` and supported period for the sale date. Coverage starts on 1 January 2026. For version 2027.1 report the exact period, evidence status and review date. Distinguish standing law from year-specific guidance. South Africa’s 2027 assessment ends on 28 February 2027. Stop if the server rejects the period. Use the taxpayer's residence and local reporting currency. Provide one locally matched block per share class with acquisition date and total adjusted basis. Verify eligibility, currency conversions and year-to-date balances before treating omitted amounts as zero. Ask for taxpayer facts when required. The calculator supplies the rates, thresholds and holding tests.

- Supply `international.taxable_income` before share gains for AU, CA, CZ, LT, LU, LV, NO, PT, SK and ZA. Include CA province or territory, BG or SK regulated venue status, SK listing date when regulated, NL opening investments, RO withholding intermediary status and BE year-end values for pre-2026 holdings where applicable.
- In version 2027.1, Belgium requires `be_2026_net` before annual relief, including explicit zero. Flag Belgian indexation as provisional and Dutch Box 3 as a preliminary investment-only assessment. Confirm final figures before reliance. Leave Ireland’s earlier 2026 rate period out of 2027 balances.
- From 1 July 2027 in AU, supply `au_june_values` by lot ID for earlier holdings. Separate deferred and subsequent results. Use published `au_september_cpi` and `au_sale_cpi` when required for eligible indexed gains. If a required observation is unavailable, stop and explain what is missing. Never invent an index or valuation.
- Include relevant purchases for AU, CA, ES, IE, SI and ZA. For Canada include only surviving replacements at the end of the review window. Use an empty purchases list elsewhere after local cost matching. Mark incomplete histories with `history_complete=false`.
- Read the returned scope, authorities and exclusions. Explain economic and recognized losses separately. Compare tax changes for feasible cash strategies. Never claim immediate relief from a zero change. Highlight missing information, any excluded positions, and cases that need a separate calculation.
- Use `local` only when the user expressly requests a custom sensitivity. Never invent a tax rate for uncovered dates, assets or older connector versions. If the tool is unavailable, check the named grant, international seat and scope.

> Note: International tools require international OAuth scopes. If the user's connected Neptune account only has U.S. domestic scopes (`us`), inform them clearly that international database access requires an international plan or scope rather than falling back to unverified memory. Under the compact core profile, the 6 International Core tools (`query_intl_tax_parameters`, `compare_intl_jurisdictions`, `query_intl_tax_treaties`, `search_intl_tax_law`, `verify_intl_tax_citations`, `calculate_intl_personal_tax`) are listed first while all 10 international tools remain directly callable.

## Workflow

1. **Jurisdiction Parameters & Screening**
   - Use `query_intl_tax_parameters` for a single country's PIT, CGT, CIT, VAT, wealth, inheritance, or subnational rules.
   - Use `compare_intl_jurisdictions` for side-by-side multi-country comparisons, or `screen_intl_jurisdictions` to filter all 45 jurisdictions by quantitative rate, EU/Eurozone membership, or regime criteria.

2. **Treaties, EU Directives & Foreign Statutory Law**
   - Call `query_intl_tax_treaties` for bilateral double taxation agreements (DTAs) between two non-U.S. jurisdictions, or `query_tax_treaties` (domestic toolset) for U.S. bilateral income, estate, and totalization treaties.
   - Call `query_eu_directives` for EU Tax Directives and country-level transposition status.
   - Call `search_intl_tax_law` and `get_intl_statutory_node` for primary foreign statutory provisions and citator links.

3. **Deterministic Cross-Border Modeling**
   - Use `calculate_intl_personal_tax` to model personal income, capital gains, dividend/interest, and wealth tax in a target jurisdiction.
   - Use `calculate_intl_cross_border` for cross-border withholding tax (WHT), international relocation comparisons, foreign estate/wealth tax, CIT/VAT modeling, and UK deep-dive scenarios.

4. **Audit International Citations**
   - Call `verify_intl_tax_citations` on any drafted cross-border memorandum citing foreign statutes, EU directives, or treaty articles before finalizing.
