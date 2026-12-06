[← AGENTS](../AGENTS.md)

# Vision

**For** engineers who maintain many near-identical config files (Dockerfiles, CI pipelines, manifests)
**who** need to generate them from one source, **inji** is a command-line Jinja2 renderer
**that** turns a template plus layered variables into a file, with no project scaffolding.
**Unlike** full config-management or templating frameworks, **it** is a single Unix-style filter: stdin or file in, rendered text out.

## Outcomes

- A template and variables render identically on any machine with Python 3.12+.
- Variables layer predictably from files, overlay directories, environment and `-k` flags.
- Common shell/OS/HTTP lookups are available as filters and globals without writing Python.

## Out of scope

- Managing or deploying the rendered output.
- Templating engines other than Jinja2.
