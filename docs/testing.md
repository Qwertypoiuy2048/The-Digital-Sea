# Testing

`tests/test_runtime.py` covers JSON shape, numeric/frequency helpers, derived resource totals, non-mutation, legacy inputs, validation errors, module/extension mutations, and resource rules. `tests/test_ui_and_layout.py` covers scaling, deterministic network positions, geometry, Pygame drawing at multiple sizes, coordinate conversion, selection/drag/zoom bounds, code scrolling, and screen routing.

UI tests set `SDL_VIDEODRIVER=dummy` before importing Pygame. The runner is Python `unittest` via `python -m unittest discover -v`; no separate integration, contract, end-to-end, security, dependency-scan, or coverage tool/gate is configured in `.github/` or `azure-pipelines.yml`. Fixture data is repository-local and contains no confirmed production data. Flaky tests are defects: reproduce, fix, or remove the invalid assertion with review evidence.

## Test levels and gates

- Unit-level coverage is in `tests/test_runtime.py` and pure layout/geometry portions of `tests/test_ui_and_layout.py`; the local gate is a passing unittest run.
- UI/integration-level coverage is in the Pygame portions of `tests/test_ui_and_layout.py`; the local gate is a passing headless run at the exercised sizes.
- Contract, end-to-end, security, and dependency-scan levels are N/A because no remote boundary, deployment, or configured scanner exists.
- No percentage coverage threshold is configured. GitHub Actions installs `requirements.txt` and runs the full unittest suite; its procedure job separately runs shell/deck/task-ledger checks. Azure's Python-test status is UNKNOWN.

## Contract-to-test map and test data

`tests/test_runtime.py` guards `data_loader` fixture shapes, `build_program_runtime`, numeric/frequency helpers, resource totals, non-mutation, legacy containers, validation error strings, module/extension mutation, cache availability, and compute/resource invariants. `tests/test_ui_and_layout.py` guards `code_layout`, `network_layout`, `distance_to_segment`, drawing at tested sizes, coordinate transforms, selection/drag/zoom bounds, Code-screen scrolling/click behavior, and `ScreenManager` routing. A contract change must add or update the focused test in the corresponding module and then run the full suite.

The repository uses checked-in JSON fixtures under `data/`; there are no factories, seeded environments, or production-data imports. No production data is present or permitted by the current local-only workflow. If a deployed environment is introduced, the human DRI must define scrubbing/anonymization rules before production data can enter tests.

## Regression-safety check

For data/runtime changes, inspect `contracts.md` for every touched JSON key, public function, return field, error string, and invariant; add a focused test; then run both test modules. For UI/layout changes, run the UI suite and draw at the tested sizes. For playbook/CI changes, run the relevant `scripts/test/*.sh` fixture tests and `scripts/ci-checks.sh` where available. Record any baseline failure rather than treating it as a passing gate. There are no remote route, schema, event, or integration contract tests because those boundaries do not exist; any new boundary must add a test at the level that exercises it and wire that test into CI.

## Update this document when

Update when tests, runners, headless setup, coverage gates, fixtures, or CI test commands change.
