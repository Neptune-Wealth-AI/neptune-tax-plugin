---
name: us-tax-research
description: Research U.S. federal, state, multi-state, or local tax law, deductions, business-owner strategies (such as IRC § 280A(g) Augusta Rule, entity structuring, Roth conversions, real estate, or estate/gift trusts), state conformity, and Tax Court precedent. Use whenever the user asks a U.S. tax question or needs a citation-grounded tax analysis or client memorandum.
---

Use the `neptune-tax` MCP connector to ground every U.S. tax answer in primary authority, deterministic pure-Decimal calculations, and verified citations.

## Privacy Rule (Zero-PII)

Never send client names, SSNs, ITINs, EINs, street addresses, emails, or account numbers to any `neptune-tax` tool. Strip or anonymize all identifying details into hypothetical labels (such as "Taxpayer A" or "Client LLC") before invoking any tool.

## Default 3-Step Workflow

1. **Research & Conformity**
   - Start with `research_tax_question` for multi-issue or strategy questions, or combine `search_primary_tax_law` and `get_statutory_node` for targeted statutory text and citator graphs.
   - When a state is involved, call `query_state_conformity` (start with `irc_section="overall"` for foundational rolling, static, or selective conformity rules, plus the specific IRC section if tracked) and `query_local_taxes` when a city, county, or school district may apply.
   - When Tax Court or appellate precedent matters for a taxpayer's state of residence, call `resolve_golsen_precedent` with `state_code` to check binding circuit precedent.
   - Use the universal `search` tool and canonical record-lookup tool (`fetch`) for broad 7-domain lookups when connected with `?profile=full`; on `?profile=core` sessions (18 U.S. / 24 Global Core tools), prefer `research_tax_question`, `search_primary_tax_law`, and `get_statutory_node` as canonical entry points (see `references/tool-catalog.md`).

2. **Quantitative Modeling**
   - Never compute federal brackets, phaseouts, QBI, QSBS, IRMAA, RMDs, PTET, or estate tax by mental math. Call the matching pure-Decimal calculator tool (see `references/tool-catalog.md` for the full tool map).
   - State the tax year, filing status, state/locality, and key assumptions explicitly alongside every modeled figure.

3. **Citation Audit (IRS OPR Alert 2026-19)**
   - Before finalizing any memorandum, research note, or answer that cites IRC sections, Treasury Regulations, IRS Revenue Rulings/Procedures, state statutes, or Tax Court cases, call `verify_tax_citations` on the drafted text.
   - Remove, correct, or clearly qualify any citation flagged as unverified, repealed, expired, or lacking IRC § 6662 substantial authority.

## Output Standards

- Lead with a concise executive conclusion, followed by primary-authority analysis (IRC, Treasury Regulations, IRS guidance, and case law), state/local conformity impact, quantitative modeling table (when applicable), risks/documentation requirements, and a brief citation-verification summary.
- When quoting statutory parameters or rate series (such as § 7520 rates, § 6621 interest rates, or inflation adjustments), cite the exact tax year and call `get_tax_methodology` if the user asks about engine provenance or freshness.
- Do not fabricate citations or tax-table numbers if a niche local ordinance or memorandum opinion is absent from the corpus; state the gap clearly.
