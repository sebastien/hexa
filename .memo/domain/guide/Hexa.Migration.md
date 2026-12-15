---
identity: 0dff3bc0-c130-45c2-b597-574bda64c086
created: 2026-12-15T00:49:26.940038+00:00
updated: 2026-12-15T01:01:33.458115+00:00
---
# Hexa migration guide

Policy: [domain/decision:Hexa.Migration]. Baseline `3d5d700` (Python `0.2.1`, JavaScript `0.1.0`). No migration required by the audit itself.

## Recording a breaking change

For each change record status (proposed, unreleased, released), affected binding and first affected version or revision, impacted consumers, old and new imports or behavior, and concrete before/after examples. Include steps for any stored configuration, registry names and journal replay, or explicitly state that persisted data is unaffected. Link the relevant spec and regression test. Give a verification command and fallback for consumers who cannot upgrade immediately. Move entries to released only after the corresponding binding ships.

## Released changes

None recorded since baseline.

## Unreleased — working tree after `3d5d700`

No version bump or import moves. Keep the baseline available until both updated bindings pass `make test` and your consumer fixtures. If an upgrade must be deferred, keep the matched baseline code and its original data together. Do not downgrade a writer and assume a newer journal is safe to edit or discard.

### Tests and releases

`make test` and the `make release` prerequisite now run both suites. Add Bun and Node to Python-only build environments, or use `make test-py` for a local Python check. `make test-js` and `make test-all` remain available. Publishing still targets Python only. See `Makefile` and `README.md`.

### Runtime and journal consumers (spec-005; tests/fixtures/replay-parity.json)

- Both bindings: when a failed join cancels a sibling, replay now surfaces the recorded failure, not the sibling cancellation. For example, handle `Failure.Gap` rather than `Failure.Cancel` for `failedJoin` in the shared fixture. Do not infer cause from array position or `index`.
- Python writers: a cancelled effect now uses `{"cancelled":true}` rather than `{"failure":{"kind":"Cancel",...}}`. Consumers reading raw entries must handle both forms. Both readers still accept the old form. A throwing classifier now records a replayable defect. Check archived entries for missing outcomes, `cancelled: false` and non-object failures; recover invalid entries from trusted originals, never fabricate outcomes. No conversion needed for valid journals. See `tests/test_runtime.py` and `tests/js/runtime.test.js`.

### HTTP hosts (spec-003, spec-005; tests/fixtures/http-parity.json)

- Both bindings: pass a string API name or null, not an array or number. Invalid method/API types fail as `Failure.Contract` before sending. For example, replace `api: []` with `api: null` for the default endpoint.
- Python: custom transports receive one lowercase key per header. Read `headers["authorization"]` rather than `headers["Authorization"]`; request values override host defaults. Numeric query `1e-06` is sent as `0.000001`. Pass the string `"1e-06"` if that spelling is part of a signature. Recheck URL signing and caches. No stored journal or registry conversion.

### Codec declarations and vocabulary (spec-001, spec-004; structure-parity tests)

Python now reuses an identical concrete code codec when given the same callbacks. Reuse the original functions rather than creating new lambdas to redeclare a name. JavaScript table codecs accept `params: {}` like omission. Python accepts zero-padded decimal exponents without converting thousands of leading zeros. No stored data changes.

### Profiles, decoding and selection (spec-004; tests/fixtures/configuration-parity.json)

- Python: a slot with a matching namespace prefix is no longer implicitly allowed. If `N.Other` was declared separately from `N`, list that slot explicitly alongside `N` in the profile. Registered declarations compare JSON types: replace a boolean such as `maxDepth: true` with the actual numeric budget, not a new declaration under the same name.
- Both bindings: run stored configuration through `decode` before upgrading. Use `{"$tuple":["a","b"]}` instead of `{"$tuple":"ab"}`, `$Text` instead of `xText` for a registered type, and an object rather than an array for `requests` and `budgets`. Omit empty profile sections. Use `{Name}` instead of `{Name:}`. Keep the original configuration until both decoders accept the corrected form.
- Python selection diagnostics now follow supplied and required key order. Compare issues by code and path. JavaScript plans retain an explicitly present empty capability; omit the `capability` key if no permission is intended. See both profile and configuration regression suites.
- Internal imports only: `CONSTRUCTOR_NAMES` is now `CONSTRUCTOR_BY_NAME`; `CONSTRUCTORS` is now `NAME_BY_CONSTRUCTOR` (private to the JS profile module). Prefer public `describe(profile)` to inspect permitted constructors. Registry names and canonical encodings did not change.

### Stage contracts and instructions (spec-005; tests/test_combinators.py and tests/js/combinators.test.js)

- Python: `stage(source, output=None)` now requires literal null. Use `stage(source)` to omit that check. Likewise omit `input` instead of passing `None` for an unspecified input contract. Use plain lists or dictionaries for `join` and `race`; convert custom containers first.
- JavaScript: late stage references retain output contracts through composition. For an `Int` source use `Policy.Substitute(0)`, not `Policy.Substitute("0")`. In both bindings provide a numeric policy value for every `bound` key; missing or nonnumeric limits now cause a defect. `choose` exposes inferred input metadata, not a new call-time check. Review consumers of inferred shapes. No persisted format change.

### Collections and templates (spec-004; tests/test_shapes.py and tests/js/shapes.test.js)

- Both bindings compare a completed gathered list with an earlier capture. Different lists now produce `Issue.CaptureConflict` instead of replacing the earlier list. For independent values use distinct slots, e.g. `Original` and `Parts`, instead of reusing `Items`. Nested tuple rests accumulate across rows; expect `["a","b"]` rather than just `["b"]`. Recheck projections from stored shapes and selectors; malformed capture blocks now fail even for empty input.
- Handle `parsed` collection metadata as a list of per-item codec names (possibly null entries) or one whole-collection codec name. Nested singleton templates no longer require a workaround. Python transform redeclarations reuse identical callbacks and declarations. No journal conversion; check inferred output contracts in consuming applications.

### Competing join failures — reader upgrade first (both bindings, spec-005)

Unreleased after `3d5d700`. Previously, if multiple participants failed independently, the effect entries alone could not identify which failure the live join propagated. New writers add a decision such as `{"instruction":"join","strand":"","ordinal":1,"keys":["A","B"],"failed":"B"}` after draining the join. Ordinary successes and single failures, including sibling cancellations, do not emit this record.

Upgrade replay readers and journal sinks before enabling new writers. Dispatch by `instruction`: handle `join` using `failed`, `race` using `winner` or `cancelled`, and effects using `seq`. Older readers reject new join decisions. Keep baseline writers if readers cannot yet be upgraded. Do not strip decisions or guess them from `index`. Valid legacy journals remain readable without conversion but cannot guarantee original selection among competing failures. Verify `competingFailures` in `tests/fixtures/replay-parity.json` with both runtime suites via `make test`.
