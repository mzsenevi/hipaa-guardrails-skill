# Proposed HIPAA Security Rule changes (not in force)

Last reviewed: 2026-12-03

## Status

HHS published a proposed overhaul of the Security Rule in the Federal Register on January 6, 2025 (RIN 0945-AA22). In mid 2026 HHS moved it to its long-term actions agenda with final action projected for July 2027. The projection is not binding: the rule could be finalized earlier, changed, or withdrawn. Until a final rule takes effect, the current Security Rule applies.

Separately, HHS planned a final rule updating parts of the Privacy Rule (mostly patient access and notices of privacy practices) for 2026. Check its status before relying on this file.

## How the skill should use this file

- Findings based on this file are always **Info**, labelled "future-proofing". They are never Blockers or Warnings.
- Mention them when a change is a natural place to get ahead (for example, adding MFA while touching login code), not as a checklist to complete.
- If you can browse and this file was reviewed more than 6 months ago, check the status first.

## Main proposals (summary)

Read the proposed rule itself for detail. In short, it would:

- Remove the required vs addressable distinction, making almost all specifications required with limited exceptions.
- Require a written technology asset inventory and a network map showing how ePHI moves, reviewed at least every 12 months.
- Make risk analysis more specific and written.
- Require encryption of ePHI at rest and in transit, with limited exceptions.
- Require multi-factor authentication, with limited exceptions.
- Require vulnerability scanning at least every 6 months and penetration testing at least every 12 months.
- Require network segmentation, anti-malware, removal of unneeded software, and patching within set timeframes.
- Require plans to restore critical systems and data within 72 hours, and tested incident response plans.
- Require a compliance audit at least every 12 months.
- Require business associates to verify their technical safeguards to covered entities at least every 12 months, and to notify covered entities within 24 hours of activating contingency plans.
- Require notice within 24 hours when a workforce member's access to ePHI changes or ends.

## Developer-relevant takeaways

- docs/hipaa/phi-inventory.md and vendors.md are a good start on the asset inventory and data-flow map.
- MFA, encryption everywhere, and fast access removal are cheap to add early and expensive to retrofit.

## Sources

- Federal Register, HIPAA Security Rule To Strengthen the Cybersecurity of Electronic Protected Health Information (proposed rule, January 6, 2025): search federalregister.gov for RIN 0945-AA22
- HHS fact sheet on the proposed rule: https://www.hhs.gov/hipaa/for-professionals/security/hipaa-security-rule-nprm/factsheet/index.html
- Regulatory agenda entry: search reginfo.gov for RIN 0945-AA22
