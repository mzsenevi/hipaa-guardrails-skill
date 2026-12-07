# Contributing

Thanks for helping make health software safer to build with AI agents. Contributions of any size are welcome.

## Ground rules

- **Never include real patient data** in issues, pull requests, examples, screenshots or tests. Use made-up names and values.
- **Accuracy over coverage.** A short, correct check is better than a long list of guesses. Link a source for every regulatory or vendor claim.
- **Plain language.** Write for a developer who has never read HIPAA. Say what can go wrong and how to fix it.
- **No compliance claims.** The skill is a development aid. Avoid wording like "this makes you compliant".

## Ways to contribute

### Report a tool test result

Tried the skill in Codex, Cursor, Gemini CLI, Antigravity, Copilot or another tool? Open an issue with the "Tool test report" template. Tell us whether setup mode stopped at the plan, whether check mode wrote a review note, and anything that went wrong. These reports move tools from "expected to work" to "tested" in the README.

### Add a stack

Stack files live in `skills/hipaa-guardrails/references/stacks/`. To add one:

1. Open a "Stack request" issue first, so we can agree on scope.
2. Copy the structure of an existing file such as `aws.md`:
   - a "Last reviewed" date
   - "Detecting this stack": files and dependencies that identify it
   - platform setup: BAA availability, plan requirements, required settings
   - checks grouped by area, each with a default severity and the usual fix
   - "Sources": links to official vendor docs
3. Keep it focused on what is specific to that stack. Generic checks belong in `generic.md`.
4. Add the stack to the table in `README.md` and `README.ja.md`, and to the reference list at the end of `SKILL.md`.
5. Test it on a real or demo project and describe the result in your pull request.

### Report a regulation or vendor change

HIPAA rules and vendor programs change. If a reference file is out of date (a new final rule, a vendor changing its BAA terms, a broken link), open a "Regulation or vendor update" issue with a link to the source.

### Fix a bug or improve wording

If the skill did something it shouldn't (wrote files before confirming, committed without being asked, guessed a BAA status, used real data), open a bug report with the prompt you used and what happened.

## Pull requests

- Keep pull requests small and focused on one change.
- Update `CHANGELOG.md` under "Unreleased".
- Bump the "Last reviewed" date in any reference file you checked against its sources.
- Fill in the pull request template.

## Style

- Markdown only in the skill and docs templates.
- Short sentences, sentence case headings.
- Use colons, commas or separate sentences instead of em dashes.
