---
description: Audit every statutory, regulatory, and Tax Court citation in a draft tax memo or client email against IRS OPR Alert 2026-19 and IRC § 6662 substantial authority.
---

Audit the tax citations in the draft text provided by the user (or ask the user to paste the anonymized text if none was provided).

1. Redact any client PII (names, SSNs, EINs, addresses) before invoking any `neptune-tax` tool.
2. Call `verify_tax_citations` (for U.S. tax text) or `verify_intl_tax_citations` (for non-U.S. jurisdictions) with the applicable tax year (default 2026).
3. For any citation flagged as unverified, repealed, expired, or mis-cited, look up the controlling authority with `search_primary_tax_law` or `get_statutory_node` (or international equivalents).
4. Return a structured audit table with three sections — **Verified**, **Needs Correction / Repealed / Expired**, and **Requires Manual Verification** — followed by clean suggested replacement language where corrections are needed.
