---
description: Draft a citation-verified U.S. federal and multi-state tax research memorandum backed by Neptune primary authority and pure-Decimal modeling.
---

Draft a practitioner-ready U.S. tax research memorandum for the topic, tax year (default 2026), state(s), and anonymized fact pattern provided by the user. If the user has not provided the topic or key assumptions, ask concisely before proceeding.

Never send client PII (names, SSNs, EINs, addresses) to any `neptune-tax` tool.

1. **Primary Authority Research**: Call `research_tax_question` (and `search_primary_tax_law` / `get_statutory_node` where verbatim statutory text or citator edges strengthen the analysis). If a taxpayer state is specified, check `resolve_golsen_precedent` for binding appellate circuit authority.
2. **State & Local Conformity**: Call `query_state_conformity` (`irc_section="overall"` plus any relevant IRC section) and `query_local_taxes` for any named state or locality.
3. **Quantitative Illustration**: If dollar figures are supplied, run the matching `neptune-tax` pure-Decimal calculator(s) and present a clear numerical summary table.
4. **Citation Verification (IRS OPR Alert 2026-19)**: Run `verify_tax_citations` on the drafted memorandum before finalizing, and resolve or flag any unverified, repealed, or expired authorities.

Structure the final memorandum with: **Issue**, **Short Conclusion**, **Assumptions (Zero-PII)**, **Primary Federal Authority**, **State & Local Conformity**, **Quantitative Analysis** (when applicable), **Substantiation & Compliance Risks**, and **Citation Audit Summary**.
