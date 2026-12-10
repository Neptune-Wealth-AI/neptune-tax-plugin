---
name: state-conformity-and-salt
description: Analyze U.S. state and local taxes, IRC and OBBBA (P.L. 119-21) rolling vs. static conformity, state decoupling adjustments, PTET elections, local city/county taxes, SALT apportionment, state trust nexus, and relocation comparisons across all 50 states plus DC. Use whenever a user asks about state tax differences, state conformity, multistate residency, or local taxes.
---

Use the `neptune-tax` MCP connector to evaluate state and local tax rules across all 51 U.S. jurisdictions without relying on memorized state rates or conformity dates.

## Workflow

1. **IRC & OBBBA Conformity First**
   - Call `query_state_conformity` with `states` and `irc_section="overall"` to establish each state's conformity regime (rolling, static fixed-date, or selective) before evaluating individual provisions.
   - Follow up with targeted `irc_section` queries (for example `168(k)`, `174A`, `163(j)`, `199A`, `1202`, `164(b)(7)`, `224-225`, `529`) to identify specific state add-backs or decoupling adjustments.

2. **Rate, PTET & Death-Tax Comparison**
   - Use `compare_state_taxes` to compare specific states side by side on top income rates, capital gains treatment, PTET availability, and state estate or inheritance taxes.
   - Use `screen_tax_jurisdictions` when the user wants a shortlist of states matching quantitative thresholds (such as no income tax, PTET availability, or no estate/inheritance tax).

3. **Local Taxes, Multistate SALT & Fiduciary Trust Nexus**
   - Always call `query_local_taxes` when the taxpayer lives or works in a jurisdiction with municipal, county, or school-district income taxes (such as NYC, Yonkers, Philadelphia, Ohio RITA/CCA cities, Indiana counties, Maryland counties, Kentucky, or Michigan cities).
   - For corporate, passthrough, or multistate sourcing questions (apportionment, combined reporting, SaaS taxability, throwback rules, gross receipts taxes, or resident credits), call `query_salt_matrix_and_multistate`.
   - For nongrantor trust situs and state fiduciary income tax exposure, call `query_state_fiduciary_trust_nexus`.

4. **Quantify & Verify**
   - When comparing total after-tax impact across states, run `calculate_federal_state_tax` (or `compare_entity_and_ptet` for business owners) for each candidate state using identical anonymized assumptions.
   - Call `verify_tax_citations` before delivering any written memo containing state or federal statutory citations.
