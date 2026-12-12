---
name: international-tax-planning
description: Research and model non-U.S. and cross-border taxes across 45 global jurisdictions (38 European countries plus Canada, Australia, New Zealand, Singapore, Hong Kong, Japan, and South Africa), EU Tax Directives, bilateral double taxation agreements (DTAs), cross-border withholding taxes, and international relocation. Use whenever the user asks about foreign personal/corporate/capital gains/wealth taxes, tax treaties, or cross-border moves.
---

Use the separate international (`intl`) toolset on the `neptune-tax` MCP connector for non-U.S. and cross-border tax analysis. Keep all inputs zero-PII.

> Note: International tools require international OAuth scopes. If the user's connected Neptune account only has U.S. domestic scopes (`us`), inform them clearly that international database access requires an international plan or scope rather than falling back to unverified memory. Under `?profile=core`, the 6 International Core tools (`query_intl_tax_parameters`, `compare_intl_jurisdictions`, `query_intl_tax_treaties`, `search_intl_tax_law`, `verify_intl_tax_citations`, `calculate_intl_personal_tax`) are listed with compact schemas while all 10 international tools remain callable via `tools/call`.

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
