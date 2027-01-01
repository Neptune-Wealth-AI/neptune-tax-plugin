---
name: tax-scenario-modeling
description: Run deterministic pure-Decimal U.S. tax calculations and side-by-side scenario comparisons for federal/state income tax, Roth conversions, IRMAA cliffs, RMDs, QBI (§ 199A), QSBS (§ 1202), entity/PTET selection, depreciation (§ 179/§ 168(k)), passive losses (§ 469), 1031/QOZ exchanges, equity comp (ISO/83(b)/ESPP), Subchapter K/J/C, estate/§ 7520 trusts, and tax controversy. Use whenever a user asks to calculate, model, optimize, or compare U.S. tax numbers.
---

Use `neptune-tax` pure-Decimal calculator tools for all tax math. Never estimate brackets, phaseouts, AMT, IRMAA cliffs, or PTET savings by hand. Keep all inputs zero-PII.

## Portfolio Tax Optimization

When available, use `compare_portfolio_tax_scenarios` for U.S. individual share sales. Use the taxpayer’s jurisdiction. Ask for signed year-to-date short and long results, separate loss carryovers, income excluding the modeled gains, anonymous taxable lots and surviving replacement purchases including spouse, IRA and dividend reinvestment activity. Use adjusted totals in USD. Set `history_complete=false` when coverage is incomplete.

For US 2027 use the calendar year. Check the returned rule version, evidence, dates and authorities. Separate regular federal tax, NIIT and state effects. Read `country_rule.state_review` and label projected or provisional state parameters before comparing strategies. Check the January 2028 end of the wash window for December sales. Never infer final state schedules from federal publication dates.

Recent open lots automatically contribute retained shares. Link duplicate purchase records with `lot_id`. Supply known `disposition_order` values for the same security and `purchase_order` for same-day purchases, especially across taxable and retirement accounts. Resolve order warnings before giving an estimate. Confirm unused federal deductions and any Pennsylvania-specific basis and realized totals.

Compare no trade, harvesting, cash and gain targets. Review the best single-lot alternative alongside the ranked, FIFO and HIFO scenarios. The search does not cover every possible basket. Identify deferred versus permanent loss, target misses and the open purchase window. Treat same-index funds as review items. Follow `next_detail_offset` with the complete unchanged inputs. Never present gross loss as tax saved or submit orders. A missing comparison tool requires a regional seat and a named Portfolio Tax Optimization grant.

## Choosing the Right Calculator

Prefer the consolidated **Core** calculators listed first in each group (available in both core and full profile sessions); call the specialist calculators directly when a narrow standalone schema is needed:

- **Baseline Federal/State/Local Projection**: `calculate_federal_state_tax` *(Core)*, plus `run_marginal_rate_range` *(Core)* to map effective marginal rate spikes (phaseouts, NIIT, IRMAA, QBI) and solve for optimal bracket-fill amounts.
- **Business Owners & Entities**: `compare_entity_and_ptet` *(Core)* (Schedule C vs. S-Corp vs. Partnership vs. C-Corp + PTET + QBI), plus specialists `calculate_qbi_199a`, `calculate_qsbs_1202`, `calculate_startup_expenses_195`, `calculate_partnership_subchapter_k`, `calculate_corporate_subchapter_c_ma`.
- **Retirement & Healthcare Planning**: `calculate_ira_and_roth_planning` *(Core)* (Roth conversions, IRA eligibility, 529-to-Roth, § 72(t) SEPP), plus specialists `calculate_backdoor_roth` (Form 8606 pro-rata rule), `calculate_rmd`, `calculate_irmaa`.
- **Real Estate & Depreciation**: `calculate_depreciation_and_179` *(Core)*, `calculate_passive_activity_469` *(Core)* (REPS, STR loophole, $25k allowance), plus specialist `calculate_real_estate_deferral` (§ 1031 and § 1400Z-2 QOZ).
- **Investments, Equity & Paychecks**: `calculate_equity_and_intl_tax` *(Core)* (ISO/AMT, § 83(b), ESPP), `calculate_lots_charitable_2210` *(Core)* (tax-lot harvesting, § 170 charitable limits, § 2210 safe harbor), plus specialists `lookup_wash_sale_security_pairs`, `calculate_paystub_projection`.
- **Estates, Trusts & Controversy**: `calculate_estate_and_7520_trust` *(Core)* (estate tax, DSUE portability, GRAT/CRAT/CRUT/QPRT/CLAT), `calculate_tax_controversy` *(Core)* (penalties, § 6621 interest, FTA, OIC RCP), plus specialist `calculate_fiduciary_1041_subchapter_j`.

## Modeling Standards

1. Confirm or explicitly state the `tax_year` (default 2026 when unspecified), `filing_status`, and `state` before presenting numbers.
2. When optimizing a threshold (such as a Roth conversion amount, S-Corp reasonable salary, or charitable bunching target), run a baseline plus at least one alternative scenario or `run_marginal_rate_range` sweep so the user sees marginal cliffs clearly.
3. Present results in a clean comparison table showing assumptions, federal tax, state/local tax, payroll/NIIT/IRMAA impacts, total effective rate, marginal rate, and net dollar savings.
4. Note state conformity caveats via `query_state_conformity` whenever modeling provisions with frequent state decoupling (bonus depreciation, QSBS, PTET, SALT cap, or QBI).
