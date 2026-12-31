---
name: international-tax-planning
description: Research and model non-U.S. and cross-border taxes across 45 global jurisdictions (38 European countries plus Canada, Australia, New Zealand, Singapore, Hong Kong, Japan, and South Africa), EU Tax Directives, bilateral double taxation agreements (DTAs), cross-border withholding taxes, and international relocation. Use whenever the user asks about foreign personal/corporate/capital gains/wealth taxes, tax treaties, or cross-border moves.
---

Use the separate international (`intl`) toolset on the `neptune-tax` MCP connector for non-U.S. and cross-border tax analysis. Keep all inputs zero-PII.

## Portfolio Tax Optimization

When assigned, call `compare_intl_portfolio_tax_scenarios` for non-US client portfolios. For a UK resident individual supply `jurisdiction=GB`, GBP, one opening Section 104 pool per share class, same-day and following 30-day purchases, taxable income, annual exemption eligibility and current and brought-forward losses. Verify TCGA 1992 sections 104, 105 and 106A. Explain how many shares match each rule and when the window closes. Check partial-sale alternatives and confirm that any same-day shares used to meet a target were available to sell. Compare the best single-position cash sale with the ranked basket.

For other countries obtain locally adjusted disposal costs and explicit rate, loss and exemption assumptions from the professional. Label the result as an illustrative sensitivity. Confirm the local annual period with the professional and supply `local.period_start`. Australia defaults to 1 July. Other local models omit the tax year when the period is unknown. Never infer domestic rules from the advisor’s location. Set `history_complete=false` for coverage gaps. If unavailable, check the named grant, international seat and scope.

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
