# Domain

The Digital Sea is a 2D game prototype. The intended player is a newly spawned program exploring a dangerous network ecosystem (`Brainstorming.md`). Current implemented domain objects are a player, programs, modules, extensions, network nodes, and connections.

## Entity definitions

- **Player**: the local fixture owner identified by `playerId`, with scanner capabilities, configured programs, and active network-node IDs.
- **Program**: a configured container in `player.program`; the current fixture has one program containing module instances, active extensions, and compile metadata.
- **Module definition**: a catalog entry in `data/modules.json` describing a module's name, compute tiers, extension requirements, size, and behavior metadata.
- **Module instance**: a placed module record in a program with an `instanceId`, `definitionId`, and compute allocation.
- **Extension**: a catalog entry attachable to compatible module instances; its type, compute cost, size, and effects are defined in `data/modules.json`.
- **Network node**: a cached network object with an ID, state, size, label, and monitored flag; the Network screen assigns a derived world position.
- **Connection**: a cached edge between two node IDs with bandwidth, stability, security, and monitored attributes.
- **Scanner**: the player's capability record controlling scan distance, node size/power/program visibility, and connection visibility capabilities.
- **Cached inventory**: the module and extension definition IDs available for local addition/validation, stored in `data/cached_modules.json`.
- **Compile state**: program metadata (`state`, `progress`, `remainingSeconds`) used to derive whether configured modules are active or blocked.

Implemented vertical slice: configure a program on the Code screen and inspect a cached network map on the Network screen. Runtime concepts include compute, memory, cores, compile state, scanner capabilities, cached inventory, node size, connection bandwidth/stability/security, and monitored state.

## Relationships and constraints

- One player owns one or more program containers in `player.json`; the current fixture supplies one player record.
- A program contains module instances; each instance resolves a module definition by `definitionId`.
- A module instance may have zero or more compatible active extensions, keyed by module instance ID.
- A network cache contains nodes and connections; each connection references its endpoint node IDs.
- Cached inventory lists definition IDs and gates which module or extension definitions can be added.

These relationships are runtime/fixture constraints, not database cardinalities; there is no database.

Brainstorming names future concepts—resource gathering, evolution, territory, hostile programs, Admin patrols, transmission, movement, economy, copies/backups, failure, and social ecology—but their implementation and acceptance criteria are UNKNOWN and not contracts.

See `glossary.md` for canonical terms.

## Update this document when

Update when domain entities, terminology, gameplay mechanics, or the scope documented in `Brainstorming.md` changes.
