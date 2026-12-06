[← AGENTS](../AGENTS.md)

# Context Map

```mermaid
graph LR
  jinja2["Jinja2"] -->|template engine| inji["inji"]
  ansible["ansible (test only)"] -.->|filter parity| inji
  inji -->|wheel + sdist| pypi["PyPI"]
  pypi -->|pip / uvx install| users["CLI users, CI pipelines"]
```

| Neighbour | Relation | Contract | Pinned version |
|---|---|---|---|
| Jinja2 | upstream | Python API | `>=3.1.4` (pyproject.toml) |
| PyPI | downstream | package `inji` | released by release-please |
| CLI users | downstream | `inji` command line ([README](../README.md)) | semver |
