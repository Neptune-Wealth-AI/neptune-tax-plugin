---
description: Compare Schedule C, S-Corp, Partnership, and C-Corp federal, state, PTET, payroll, and QBI tax outcomes for a business owner.
---

Model business entity options for the anonymized business profit, state, filing status (default `married_filing_jointly`), SSTB status, and tax year (default 2026) provided by the user. Ask concisely for any missing essential inputs (at minimum annual net profit/EBITDA and state).

1. Call `compare_entity_and_ptet` with the anonymized business parameters, testing PTET election where available.
2. Call `query_state_conformity` for the business's state (`irc_section="overall"` and `irc_section="199A"`) and `query_local_taxes` if the business operates in a city or county with local entity or resident income taxes (such as NYC UBT/GCT or Philadelphia BIRT/NPT).
3. Present a structured comparison table across **Schedule C / Sole Prop**, **S-Corporation**, **Partnership**, and **C-Corporation** showing federal income tax, SE/payroll tax, QBI deduction, state tax + PTET federal benefit, total effective tax rate, and net cash savings vs. baseline.
4. Summarize reasonable-compensation documentation, PTET election deadlines, and state conformity caveats.
