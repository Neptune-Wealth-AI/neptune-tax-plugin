---
name: citation-audit
description: Audit and verify U.S. or international tax citations in a draft memo, research note, client email, or tax position against IRS OPR Alert 2026-19 and IRC § 6662 substantial-authority standards. Use whenever the user asks to fact-check, verify, or audit tax citations, or before finalizing any written tax memorandum.
---

Use `neptune-tax` citation-verification tools to screen draft tax writing for hallucinated, misquoted, expired, or repealed authorities.

## Workflow

1. **Strip PII First**
   - Before calling any tool, ensure the text sent for verification contains no client names, SSNs, EINs, addresses, or account numbers. Redact identifying strings to neutral placeholders if needed.

2. **Run Primary Citation Verification**
   - For U.S. domestic text, call `verify_tax_citations` with `text` and the applicable `tax_year`.
   - For international tax text (45 supported non-U.S. jurisdictions), call `verify_intl_tax_citations` with `text`, `country_code`, and `tax_year`.

3. **Resolve Flagged Findings**
   - For each unverified, repealed, superseded, or mis-cited authority returned by the verifier, look up the controlling authority with `search_primary_tax_law` or `get_statutory_node` (or `search_intl_tax_law` / `get_intl_statutory_node` for international text).
   - Check `resolve_golsen_precedent` if a Tax Court case is cited for a taxpayer in a specific state to confirm whether the governing circuit has reversed or diverged.

4. **Present an Audit Report**
   - Group results into:
     - **Verified** (confirmed active for the target tax year, with IRC § 6662 substantial-authority tier when applicable)
     - **Needs Revision / Repealed / Expired** (exact issue and recommended replacement authority)
     - **Unverified / Manual Check Required** (citations absent from the corpus that require manual practitioner verification against official primary sources)
   - Offer a clean revised version of the text with corrected citations when revisions are needed.
