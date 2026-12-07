# Changelog

All notable changes to this project are listed here. Versions follow [Semantic Versioning](https://semver.org/): patch for wording and link fixes, minor for new checks or stack files, major for changes to how the skill works.

## [0.1.0] - Unreleased

First public release (beta).

### Added

- Setup mode: read-only scan, plan shown before anything is written, then a docs/hipaa/ folder with PHI inventory, access matrix, safeguards, vendors, open issues and review notes
- Check mode: reviews changes against the docs, writes a review note and keeps the docs current
- Severity levels (Blocker, Warning, Info) with a separate "Needs verification" line for findings that depend on things outside the repo
- Advisory and strict modes, set per project
- Stack references: generic, Supabase + Next.js, AWS
- Reference summary of the current HIPAA Security Rule, plus the proposed changes kept separate
- Rules against committing, pushing or changing branches unless explicitly asked
