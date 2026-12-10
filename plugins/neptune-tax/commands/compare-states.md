---
description: Compare U.S. states side by side on income tax rates, capital gains, PTET elections, IRC/OBBBA conformity, local taxes, and estate or inheritance taxes.
---

Compare the U.S. states requested by the user (or screen all 51 jurisdictions with `screen_tax_jurisdictions` if the user wants recommendations based on criteria). Keep all inputs zero-PII.

1. Call `compare_state_taxes` for the target states and tax year (default 2026).
2. Call `query_state_conformity` (`irc_section="overall"` plus any specific IRC sections relevant to the user's question) to highlight rolling vs. static conformity and OBBBA decoupling differences.
3. Call `query_local_taxes` for any major city or county mentioned.
4. If the user provides income figures, run `calculate_federal_state_tax` for each state under identical assumptions.
5. Present a crisp side-by-side comparison table covering top rate, capital gains treatment, PTET election, IRC/OBBBA conformity posture, local tax exposure, estate/inheritance tax, and modeled net tax difference.
