---
identity: d68b2b1a-4504-44be-8d54-f7795674b1b4
created: 2026-12-15T00:49:14.328145+00:00
updated: 2026-12-15T00:49:26.725663+00:00
---
# Hexa compatibility and migration policy

Accepted 2026-12-15 by the maintainer during the Hexa audit (baseline `3d5d700`).

Python and JavaScript must agree on public behavior. Prefer similar module boundaries, names and operation order where they help porting and comparison, not identical implementations. Retain language-specific mechanics. Do not introduce snake_case module names.

Hexa is already in use. Prefer localized changes over reorganizing working modules. Public and integration contracts may change deliberately, but record consumer migration steps in [domain/guide:Hexa.Migration] alongside the change. Include behavior changes even if imports stay the same.

Contract sources: `docs/specs/spec-002-shape_pipelines_javascript.md`, `docs/specs/spec-003-shape_pipelines_python.md`, and `tests/fixtures/structure-parity.json`. The fixture covers the main exports, not every integration import.
