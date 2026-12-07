---
name: hipaa-guardrails
description: Developer guardrails for software that handles US health data (PHI / ePHI). Sets up a docs/hipaa/ folder recording where patient data lives, who may see it, which vendors touch it and which safeguards exist, then checks code changes against it and writes short review notes. Use this skill whenever the user builds, changes or reviews code that stores, shows, exports, logs, emails or sends patient or health information, or mentions HIPAA, PHI, ePHI, BAA, patient data, medical records, clinical or health apps, even if they do not name the skill. Also use it before adding a new data field, user role, export, report, third-party service or AI/LLM call to a health app.
---

# HIPAA Guardrails

This skill helps a development team build health software more safely by keeping a small, honest record of how patient data is handled and checking changes against it.

It is not legal advice and it cannot make anything "HIPAA compliant". HIPAA compliance also depends on contracts (BAAs), a risk analysis, policies and training that live outside the code. Never describe a project as compliant. Say what risk a change reduces or adds instead.

End every setup plan, setup summary and check report with this line, word for word:

    Reminder: this is a development aid, not legal advice or a compliance certification.

## Pick the mode

- **Setup**: the project has no `docs/hipaa/` folder. Follow "Setup mode".
- **Check**: `docs/hipaa/` exists and the user is changing or reviewing code. Follow "Check mode". The scope can be one change, a feature, or the whole project if the user asks for a full review.
- If `docs/hipaa/` exists but looks incomplete or stale (for example "Last reviewed" is more than 6 months old), mention it and offer to refresh it. Do not rewrite it without asking.

## Setup mode

Setup has four steps. Do not write any files before the user confirms the plan in step 2, because the user should decide what goes into their repository.

### Step 1: Scan (read only)

Look for:

- **Stack**: dependency files and config (package.json, requirements.txt, Gemfile, supabase/, amplify/, serverless.yml, template.yaml, cdk, terraform, firebase.json, Dockerfile). Then read the matching file in `references/stacks/`. Always also use `references/stacks/generic.md`.
- **Where data lives**: schema files, migrations, ORM models, generated database types, storage buckets, caches, search indexes, exports and reports, logs, backups.
- **PHI fields**: health information that is linked to a person. See "What counts as PHI" in `references/safeguards.md`. When unsure, treat a field as PHI and note the assumption.
- **Roles and access**: user roles, permission checks, row-level policies, admin tools, service accounts and keys that bypass normal access.
- **Vendors**: anything data leaves the system to: hosting, database, email and SMS, push notifications, error tracking, analytics, logging, AI/LLM APIs, couriers, payment, file storage.
- **Intended access**: READMEs, docs folders, usage guides, specs and architecture notes often say what each role is supposed to see. Read them before asking the user, and name the document you took a rule from. Code shows what happens; these documents show what should happen, and gaps between the two are findings.

### Step 2: Show the plan and wait

Present a short plan in plain language:

1. What will be created (the `docs/hipaa/` file list below) and where.
2. Stack detected and which stack reference was used.
3. Where PHI appears to live (locations and field names only, never values).
4. Roles found and anything that looks like it bypasses access control.
5. Vendors found that may receive PHI.
6. Up to 5 early concerns, one issue per line, each with a severity. If one area has several problems (for example an export with a long link expiry and too many columns), list them separately.
7. Questions the code and docs cannot answer (for example: which vendors have a signed BAA). Ask about a role's intended access only if no document states it.

Then ask the user to confirm or adjust. Stop here until they answer.

### Step 3: Create docs/hipaa/

Copy the templates from `assets/templates/` into the project and fill them with what the scan found:

    docs/hipaa/
      README.md          purpose, mode (advisory or strict), owner, last reviewed
      phi-inventory.md   where PHI lives
      access-matrix.md   which role can see which data, and where that is enforced
      safeguards.md      status of each safeguard
      vendors.md         every service PHI may reach, with BAA status
      open-issues.md     known gaps
      reviews/           one note per check

Write "Unknown, confirm with team" instead of guessing. Never mark a BAA as signed unless the user has said so. Set the mode in README.md to `advisory` unless the user asks for `strict`.

### Step 4: Add the agent reminder

Ask before touching agent instruction files. If the user agrees, append (never overwrite) this short block to whichever of these exist: AGENTS.md, CLAUDE.md, GEMINI.md, .cursor/rules, .github/copilot-instructions.md. If none exist, offer to create AGENTS.md.

    ## HIPAA guardrails
    This project handles patient health data. Before changing code that stores, shows, exports, logs or sends patient data, or before adding a vendor, role, data field or AI call, use the hipaa-guardrails skill and follow docs/hipaa/README.md.

Finish with a short summary: files created (left uncommitted), number of open issues by severity, and the one or two most useful next steps.

## Check mode

Use this when a change touches patient data, roles, permissions, exports, logging, storage, auth, background jobs, notifications or a third-party service.

1. **Read the project docs** you need: `docs/hipaa/README.md` (for the mode) and whichever of phi-inventory, access-matrix and vendors relate to the change.
2. **Understand the change**: read the diff or the described change. List which PHI it touches and which roles and vendors are involved.
3. **Run the checks** in `references/stacks/generic.md` that apply, plus the matching stack file. The core questions:
   - Can only the roles in the access matrix reach this data, and is that enforced on the server, not just hidden in the UI?
   - Does each role get only the fields it needs (minimum necessary)?
   - Is access or change to PHI recorded in an audit trail?
   - Is PHI encrypted in transit and stored only in private, BAA-covered places?
   - Could PHI end up in logs, error messages, URLs, caches, analytics, emails, push notifications or AI prompts?
   - Does any new vendor receive PHI, and does it have a BAA?
4. **Write a review note** at `docs/hipaa/reviews/YYYY-MM-DD-short-name.md` using `assets/templates/review-note.md`. Keep it short.
5. **Update the docs** if the change adds facts: a new PHI field goes in phi-inventory, a new vendor goes in vendors (BAA "Unknown" unless confirmed), a Blocker or Warning that is not fixed now goes in open-issues. Edit existing lines rather than adding duplicates.
6. **Report** to the user in a few lines: what was checked, findings by severity, which files were updated. Do not commit them.

### Advisory and strict

The mode lives in `docs/hipaa/README.md` so each project can tighten it without changing this skill.

- **advisory** (default): report all findings, put Blockers first and make them prominent, then let the developer decide.
- **strict**: if there is a Blocker, stop before continuing the change. Explain it and ask the developer to either fix it or explicitly accept the risk. Record the decision, the name the user gives and the date in the review note.

## Severity

- **Blocker**: PHI is likely exposed now to the wrong people or to a place without a BAA. Examples: no server-side authorization on a PHI endpoint, a role sees data the access matrix denies, PHI in a public bucket, PHI sent to a vendor without a BAA, a privileged key reachable from the browser.
- **Warning**: a safeguard is weakened or missing but there is no clear exposure yet. Examples: no audit log for PHI access, long-lived download links, PHI in server logs, extra fields returned that the role does not need.
- **Info**: good practice, documentation gaps, or items from `references/proposed-changes.md`. Proposed rules are never Blockers or Warnings because they are not in force.

Severity describes how bad the risk is if it is real. Confidence is separate. When a finding depends on something you cannot see (database policies not in the repo, dashboard settings, vendor contracts), keep the severity the risk deserves and add a "Needs verification" line saying exactly what to check. Do not write hedged labels like "Blocker (likely)".

## How to write findings

Write for a developer who has never read HIPAA. Lead with what can go wrong, then the fix, then the reference. One finding looks like:

    Warning: Report includes patient names for admins
    Where: app/reports/actions.ts, buildPatientReport
    What can happen: admins are not supposed to see identifiers (access matrix), but this report includes name, email and phone for every patient.
    Fix: select only the columns each role is allowed to see, and filter rows to the requester's scope on the server.
    Reference: minimum necessary, 45 CFR 164.502(b)

A finding that depends on something outside the repo adds one line before Reference:

    Needs verification: confirm the database policy on the reports table limits rows to the requester.

## Rules that always apply

- Never commit, push, create or switch branches, open pull requests, or change git settings unless the user explicitly asks for that in the current conversation. A request to "save", "keep" or "put on a branch" is not a request to commit. Leave your changes uncommitted and list the files you created or changed so the developer can review them. If the user does ask you to commit and something fails (for example commit signing), stop and report it; never disable a safeguard to get around it.
- Never copy real PHI into docs, review notes, examples, test data or chat. Use field names and fake data.
- Never claim a BAA exists, or that something is compliant, without the user confirming it.
- Never invent what a role is allowed to see. Take it from the user or a project document, and record which. If neither says, mark it Unknown and ask. This matters most when a new role is being planned.
- Prefer the narrowest fix that removes the risk. Do not refactor unrelated code.
- If the reference files say "Last reviewed" more than 6 months ago and you can browse, check for regulatory updates and mention anything relevant. If you cannot browse, tell the user the references may be out of date.
- If you cannot write files in this environment, show the planned file contents in the reply instead and tell the user where each file should go.
- Keep the docs short. A short file that stays current is worth more than a long one nobody updates.

## Reference files

- `references/safeguards.md`: what counts as PHI, the safeguards turned into developer checks, and sources. Read in Setup and whenever a finding needs a reference.
- `references/proposed-changes.md`: the pending Security Rule overhaul. Read only for future-proofing notes.
- `references/stacks/generic.md`: checks for any stack. Always use.
- `references/stacks/supabase-nextjs.md`: Supabase and Next.js.
- `references/stacks/aws.md`: AWS (Lambda, API Gateway, S3, RDS and related services).
- `assets/templates/`: the docs/hipaa templates and the review note template.
