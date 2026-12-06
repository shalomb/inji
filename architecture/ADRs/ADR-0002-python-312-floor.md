[← AGENTS](../../AGENTS.md)

# ADR-0002: Python 3.12 is the minimum supported version

**Status:** Accepted · **Guards:** `pyproject.toml` (`requires-python`, `[tool.ruff] target-version`)

## Context

Until 0.5.x inji supported Python 3.5+. The 0.6 modernisation (uv, hatchling, ruff, ty) dropped every version older than 3.12 in one step, and no changelog entry or migration note recorded it.

## Decision

In the context of modernising the toolchain, facing end-of-life interpreters and the cost of testing a wide matrix, we decided to require Python 3.12+, and neglected a gradual 3.8/3.10 floor, to achieve modern syntax and typing with a small CI matrix, accepting that users on older Pythons must pin `inji<0.6`.

## Enforced by

`requires-python = ">=3.12"`; CI matrix in `.github/workflows/test.yml`.
