# Architecture

Descriptive of the current local prototype. Sources: `main.py`, `screen_manager.py`, `screen.py`, `code_screen.py`, `network_screen.py`, `program_runtime.py`, `data_loader.py`, and `constants.py`.

## Runtime shape

```text
data/*.json -> load_json -> main.py shared state -> ScreenManager -> CodeScreen
                                                     \-> NetworkScreen
                         Pygame event loop / resizable window
```

`main.main()` initializes Pygame, opens a resizable `1000x800` window, loads four JSON files, constructs both screens with the same state dictionary, starts on `code`, dispatches events, draws the active screen, flips the display, and caps the loop at 60 FPS. `pygame.quit()` runs after the loop.

The Code screen derives program state through `program_runtime.py` and mutates the in-memory player fixture for module/extension actions. The Network screen derives node positions from the network cache and maintains camera, selection, drag, and zoom state locally. `data_loader.py` exposes persistence hooks, but both update functions are currently no-ops.

## Responsibilities and failure domains

The application has one runtime service: the local Python process launched by `main.py`. `data_loader.py` reads repository-local fixtures; `program_runtime.py` derives and validates program resources; `CodeScreen` and `NetworkScreen` render and handle input; `ScreenManager` routes between them. There is no separate backend, database, queue, worker, or hosted service.

The failure domain is the local process and its fixture files. Missing or malformed JSON can prevent startup; Pygame initialization or display errors can prevent rendering; runtime validation returns user-facing warnings/errors for invalid module operations; and persistence is not available because the update hooks are no-ops. There is no failover or multi-region behavior.

## Identity, secrets, cost, and residency

No identity, authentication, authorization, secret, encryption, or user-account model is implemented. The only identifier in the fixtures is the game-domain `playerId` (`data/player.json`), not an authenticated identity. Pygame is the only runtime dependency declared in `requirements.txt`; there are no external service integrations or cross-region data flows. Runtime cost is local compute/storage only; hosting, licensing budget, distribution cost, and future scale targets are UNKNOWN — needs human confirmation.

## Verification

The service and dependency map was checked against Python imports in `main.py`, `screen_manager.py`, both screens, runtime/data modules, `requirements.txt`, all four `data/*.json` files, `.github/workflows/checks.yml`, and `azure-pipelines.yml`. No socket, HTTP, database-driver, cloud-SDK, or OS-service dependency was found.

## Boundaries and security

- Presentation: `Screen` defines `handle_event(event)` and `draw(surface)`; `ScreenManager` routes to the active implementation.
- Data: `load_json()` joins the caller-provided filename to the repository `data/` directory. Current callers pass fixed fixture names; the exported interface does not independently validate traversal segments, so it must not receive untrusted filenames without a contract/security change.
- Runtime: `program_runtime.py` calculates derived resources and validates/mutates program state.
- External: no sockets, HTTP clients, cloud services, database drivers, secrets, or OS services exist in the application.

This is an offline prototype. No identity, authorization, secret, PII, or remote trust boundary is implemented. JSON files are trusted local fixtures; `load_json()` propagates missing-file and JSON parsing errors.

The current scale is one local process with small JSON fixtures. Persistence, multiplayer, remote content, or online services would be architectural changes requiring a threat model and ADR.

## Update this document when

Update when entry-point flow, screen routing, screen implementations, runtime boundaries, data loading/persistence, dependencies, or trust boundaries change.
