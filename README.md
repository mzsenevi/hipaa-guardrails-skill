# HIPAA Guardrails Skill

HIPAA guardrails for AI coding agents. A skill that helps Claude Code, Codex, Cursor, Gemini CLI and other agents build health software more safely.

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Version](https://img.shields.io/badge/version-0.1.0-informational)
![Status: beta](https://img.shields.io/badge/status-beta-orange)

[日本語版 README](README.ja.md)

> **Not legal advice.** This skill does not make software "HIPAA compliant" and is not a certification. HIPAA compliance also depends on Business Associate Agreements (BAAs), a risk analysis, policies and training. Use this as a development aid alongside your compliance lead, not instead of one.

## What it does

AI agents write code fast, and they will happily send patient names to a log file, an analytics tool or the wrong user role. This skill gives your agent a short, written record of how your project handles patient data, and checks every relevant change against it.

On first run it scans your repo and creates a `docs/hipaa/` folder: where patient data lives, which role may see what, which vendors it reaches, and which safeguards are in place. After that, whenever you change code that touches patient data, it reviews the change, reports findings in plain language and keeps the docs up to date.

![How hipaa-guardrails works: setup mode creates docs/hipaa once, check mode reviews every change](media/workflow.svg)

[![Watch the demo](https://img.youtube.com/vi/NUhIb6LRe44/maxresdefault.jpg)](https://www.youtube.com/watch?v=NUhIb6LRe44)

## Quick start

Install with the skills CLI:

```
npx skills add mzsenevi/hipaa-guardrails-skill
```

Or copy the `skills/hipaa-guardrails/` folder into your tool's skills folder (see Supported setups).

Then, in your project, ask your agent:

> Set up HIPAA docs for this project.

The agent scans the repo without changing anything and shows you a plan: where patient data appears to live, the roles and vendors it found, its first concerns and the questions it can't answer from code. Nothing is written until you confirm.

After setup, ask for checks whenever you work on patient data:

> Check the export feature for HIPAA issues.

> I want to add a new user role.

## Supported setups

### AI tools

The skill follows the open Agent Skills format (a folder with a `SKILL.md` file), so it should work in any tool that supports it.

| Tool | Skills folder | Status |
|---|---|---|
| Claude Code | `.claude/skills/` | Tested |
| Codex CLI | `.codex/skills/` | Expected to work, not yet tested |
| Cursor | `.cursor/skills/` | Expected to work, not yet tested |
| Gemini CLI | `.gemini/skills/` | Expected to work, not yet tested |
| Antigravity | `.agent/skills/` | Expected to work, not yet tested |
| GitHub Copilot | see Copilot docs | Expected to work, not yet tested |
| Claude.ai and the Claude apps | upload in Settings | Works for planning and reviews; cannot write files in your repo |

Folder locations can change between tool versions, so check your tool's docs if the skill isn't picked up.

### Stacks

| Stack | Coverage |
|---|---|
| Any stack | Generic checks: authorization, minimum necessary, exports, logging, third parties, notifications, caching, files, background jobs, sessions, audit trails |
| Supabase + Next.js | Platform HIPAA settings, Row Level Security, service role key, views and functions that bypass RLS, Storage, server actions, caching, server logs |
| AWS | BAA and eligible services, Lambda, API Gateway, S3, RDS and Aurora, DynamoDB, KMS, messaging, Cognito, Amplify Hosting |

If your stack isn't listed, the skill falls back to the generic checks.

## What it creates

```
docs/hipaa/
  README.md          purpose, mode, owner, last reviewed
  phi-inventory.md   where patient data lives
  access-matrix.md   which role can see which data, and where that's enforced
  safeguards.md      status of each safeguard
  vendors.md         services patient data may reach, with BAA status
  open-issues.md     known gaps and who owns them
  reviews/           one short note per check
```

All files are plain markdown tables, written to be read by people and agents. Unknowns are marked "Unknown, confirm with team" instead of guessed.

## How it works

**Setup mode** runs when `docs/hipaa/` doesn't exist yet: scan, show the plan, wait for your confirmation, create the docs, then offer to add a short reminder to `AGENTS.md` or `CLAUDE.md` so every agent knows the docs exist.

**Check mode** runs when you change or review code that touches patient data, roles, exports, logging, storage, notifications or a vendor. It compares the change with the docs, writes a review note in `docs/hipaa/reviews/`, and updates the docs if the change adds something new.

**Severity levels**

- **Blocker**: patient data is likely exposed now to the wrong people or to a service without a BAA.
- **Warning**: a safeguard is weak or missing, but there's no clear exposure yet.
- **Info**: good practice, documentation gaps, or future rule changes.

When a finding depends on something the agent can't see from code, such as database policies or dashboard settings, it adds a "Needs verification" line saying exactly what to check.

**Advisory and strict mode** are set per project in `docs/hipaa/README.md`. Advisory (the default) reports findings and lets the developer decide. Strict stops at a Blocker until it is fixed or the risk is explicitly accepted and recorded.

## What it won't do

- Commit, push, create branches or open pull requests, unless you explicitly ask. Changes are left for you to review.
- Claim your project is compliant, or mark a BAA as signed without your confirmation.
- Copy real patient data into docs, review notes or chat. It works with field names only.
- Refactor unrelated code.

## Regulations it follows

The checks are based on the HIPAA Security Rule currently in force (45 CFR Part 164, Subpart C), plus the parts of the Privacy and Breach Notification Rules that developers touch, such as minimum necessary and de-identification. Every reference file has a "Last reviewed" date and links to its sources.

HHS has proposed a major update to the Security Rule, with final action currently projected for July 2027. The proposed changes are kept in a separate file and only ever reported as Info, since they are not in force.

## Roadmap and future support

Planned:

- Testing across Codex, Cursor, Gemini CLI, Antigravity and Copilot, with results recorded in this README
- A small demo app with planted issues, plus the docs the skill generated for it
- More stacks: Firebase, Django, Rails, Vercel, Azure and Google Cloud
- An update when the Security Rule final rule is published

Want support for your stack or tool? Open an issue, or contribute a stack file. See [CONTRIBUTING.md](CONTRIBUTING.md). Quality matters more than coverage here, so new stack files should cite their sources and be checked against current vendor docs.

## Contributing

Issues and pull requests are welcome, especially for new stacks, tool test results and regulation updates. Please never include real patient data in issues, examples or tests.

## License

MIT. See [LICENSE](LICENSE).
