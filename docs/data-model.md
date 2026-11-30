# Data model

The current model is four repository-local JSON documents, not a database. Tables, collections, indexes, foreign keys, migrations, replication, and partitioning are N/A. No obvious personal data is present; formal PII classification is UNKNOWN — needs human confirmation.

- `data/player.json`: top-level `playerId`, `scanner`, `program`, and `activeNodes`; the exact nested keys and invariants are enumerated in `contracts.md` and can be inspected in `data/player.json`.
- `data/modules.json`: five module definitions and ten extension definitions keyed by definition ID. `scan` additionally has `distance` and `details`; extension `effects` is polymorphic.
- `data/cached_modules.json`: cached module and extension definition-ID lists.
- `data/network_cache.json`: node records and connection records; connection endpoints reference node IDs.

Definition IDs must resolve across files; active-extension keys should name module instances; node IDs and connection endpoints should be referentially valid. Module compute is permissive at runtime: allocations below the low threshold produce `below-minimum`, while UI adjustment moves through the defined low/medium/high thresholds. The shipped fixture has two Signal Disrupter instances without the required `combatType` extension; the runtime marks them blocked and the Code screen displays the required-extension error state (`program_runtime.py`, `code_screen.py`, `tests/test_runtime.py`).

`load_json()` performs no schema validation, migration, versioning, or error normalization. Runtime mutations are in memory; `update_player_data()` and `update_network_cach()` are currently no-ops. Any fixture-shape change must update normalization, tests, design notes, and `contracts.md` together.

## Verification

The inventory was checked against all four files under `data/`, `data_loader.py`, `program_runtime.py`, and the runtime tests. No database schema, migration directory, index, foreign key, replication, or partitioning exists in the repository.

## Update this document when

Update when any `data/*.json` schema, `data_loader.py`, `program_runtime.py`, persistence hook, or related mutation call site changes.
