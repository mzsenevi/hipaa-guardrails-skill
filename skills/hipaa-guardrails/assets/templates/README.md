# HIPAA notes for [Project name]

This folder records how [Project name] handles protected health information (PHI): where it lives, who can see it, which vendors it reaches, and which safeguards are in place. It is kept up to date with the hipaa-guardrails skill and by the team.

This is working documentation, not a compliance certificate or legal advice. HIPAA compliance also depends on BAAs, a risk analysis, policies and training.

## Settings

- Mode: advisory
- Owner: [name or role]
- Last reviewed: [YYYY-MM-DD]
- Stack: [detected stack]

Mode can be advisory (findings are reported, developers decide) or strict (work stops at a Blocker until it is fixed or the risk is explicitly accepted and recorded).

## Files

- phi-inventory.md: where PHI lives
- access-matrix.md: which role can see which data, and where that is enforced
- safeguards.md: status of each safeguard
- vendors.md: services PHI may reach, with BAA status
- open-issues.md: known gaps and who owns them
- reviews/: one short note per checked change

## For people and AI agents working on this project

Before changing code that stores, shows, exports, logs or sends patient data, or before adding a vendor, role, data field or AI call, read the relevant files here and run a check with the hipaa-guardrails skill. Never put real patient data in this folder.
