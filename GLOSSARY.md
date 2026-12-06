# Glossary

Use these exact terms in briefs, ADRs, scenarios, code and docs.

| Term | Meaning | Avoid |
|---|---|---|
| Template | A Jinja2 source file or stdin stream that inji renders | input, source |
| Variables | Key/value data passed into a template render | params, context vars |
| Variables file | A YAML or JSON file of variables (`-v`) | config file |
| Overlay directory | A directory of variables files merged in order (`-o`) | config dir |
| Layering | Merging variables from several sources, later wins | stacking, override chain |
| Precedence | The fixed order in which variable sources are layered | priority |
| Filter | A function applied with `\|` inside a template, from `inji/filters.py` | helper |
| Global | A function or value callable by name inside a template, from `inji/globals.py` | builtin |
| Strict mode | How undefined variables render (`--strict-mode`); `strict` makes them an error | |
