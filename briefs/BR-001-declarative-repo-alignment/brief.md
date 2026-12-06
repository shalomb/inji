[← Vision](../../product/vision.md)

# BR-001: Align the repo with the declarative-repository spec (L1)

**Status:** landed · **Serves:** all outcomes (legibility for humans and agents) · **Supersedes:** none

## Outcome
inji declares itself at level L1: manifest, routing, glossary, vision, ADRs and briefs are in their fixed planes.

## Done signal
`catalog-info.yaml` declares `level: L1`; every link from `AGENTS.md` resolves; the commit and merge stations run green.

## Constraints
- Must not change runtime behaviour.
- Keep the stack's idiomatic layout (`inji/`, `tests/`); map it, don't move it.
- Changelog stays generated ([ADR-0003](../../architecture/ADRs/ADR-0003-release-please.md)).

## Know · Believe · Unknown
- Know: ADRs lived in `docs/adr/`; README badges pointed at Travis and Python 3.5–3.9.
- Unknown: whether an org catalog will ingest `catalog-info.yaml`.

## Open questions
- L2: tag e2e tests to briefs, add ADR-ID guard comments and link gates in the commit station.

## Settled
- Manifest at L1: `catalog-info.yaml`; routing: `AGENTS.md`; terms: `GLOSSARY.md`; intent: `product/vision.md`.
- ADRs moved to `architecture/ADRs/`; new [ADR-0002](../../architecture/ADRs/ADR-0002-python-312-floor.md), [ADR-0003](../../architecture/ADRs/ADR-0003-release-please.md).
