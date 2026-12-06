[← AGENTS](../../AGENTS.md)

# ADR-0003: Releases and changelog come from release-please

**Status:** Accepted · **Guards:** `release-please-config.json`, `.github/workflows/release-please.yml`

## Context

Hand-written release notes drifted from the code. The spec asks that each changelog entry links its brief.

## Decision

In the context of releasing to PyPI, facing release notes that went stale, we decided to generate `CHANGELOG.md`, tags (`vX.Y.Z`) and GitHub Releases with release-please from Conventional Commits, and neglected hand-edited changelog entries, to achieve notes that always match what shipped, accepting that brief links travel in the commit `Refs:` trailer instead of the changelog text.

## Enforced by

Release PR review; Dependabot commit prefixes (`fix(deps)`, `chore(deps)`) in `.github/dependabot.yml`.
