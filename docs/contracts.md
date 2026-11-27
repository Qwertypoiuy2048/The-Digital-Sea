# Contracts inventory

Exhaustive current inventory as of 2026-11-26. HTTP/GraphQL/gRPC routes, webhooks, published events, queues, cron jobs, feature flags, and remote integrations are **N/A — none exist in the application**.

## Application and screen contracts

| Contract | Shape / invariant | Blast radius |
|---|---|---|
| `main.main()` (`main.py`) | Initializes Pygame, loads `player.json`, `modules.json`, `cached_modules.json`, `network_cache.json`, creates screens, starts `code`, dispatches events, draws at `FRAME_RATE`, then quits. | Process entry point; changes affect every run. |
| `Screen.handle_event(event)` / `Screen.draw(surface)` (`screen.py`) | Two-method screen interface. | `ScreenManager`, both screens, UI tests. |
| `ScreenManager(screens, starting_screen)` and methods in `screen_manager.py` | Screen name must exist or `KeyError`; event handler may return a screen name; optional `refresh()` runs on activation. | `main.py`, both screens, tests. |

## Public Python interfaces

`main.main() -> None`; `ScreenManager.set_screen(screen_name: str) -> None`; `ScreenManager.handle_event(event) -> None`; and `ScreenManager.draw(surface) -> None`. `ScreenManager.active_screen` is a property returning the active screen object.

`data_loader`: `load_json(filename: str) -> dict` reads `data/<filename>` as UTF-8 JSON; `update_player_data(player: dict) -> None` is a no-op; `update_network_cach(network_cache: dict) -> None` is a no-op and its spelling is compatibility-sensitive.

`program_runtime`: `_as_number(value, fallback=0)`, `_frequency(definition, allocation)`, `_scaled_extension_cost(base_cost, frequency)`, `build_program_runtime(player, module_catalog, resource_capacity=None, cached_modules=None)`, `remove_module_instance(player, instance_id)`, `remove_extension_from_instance(player, instance_id, extension_id)`, `adjust_module_compute(player, module_catalog, instance_id, direction)`, `module_compute_error(player, module_catalog, instance_id, direction)`, `module_add_error(player, module_catalog, cached_modules, definition_id)`, `add_module_instance(player, module_catalog, cached_modules, definition_id)`, `extension_add_error(player, module_catalog, cached_modules, instance_id, extension_id)`, and `add_extension_to_instance(player, module_catalog, cached_modules, instance_id, extension_id)`.

`code_layout`: `DESIGN_SIZE` plus `scale_rect(rect, surface_size)`, `screen_rects(surface_size)`, and `telemetry_rects(surface_size)`; layouts scale from `code_layout.DESIGN_SIZE` and remain inside the design surface.

`network_layout.compute_node_positions(nodes, connections, primary_id)` returns deterministic positions for every node, including disconnected nodes.

`network_screen`: `distance_to_segment(point, start, end)` and `NetworkScreen` methods in `network_screen.py` are consumed by `ScreenManager` and tests; coordinate transforms round-trip and zoom remains between `MIN_ZOOM` and `MAX_ZOOM`.

`code_screen`: `CodeScreen` methods in `code_screen.py` are consumed by `ScreenManager`, Pygame events, and UI tests. Module/extension operations preserve runtime validation and call the current no-op persistence hook.

The complete `CodeScreen` method surface is: `__init__(state: dict)`, `close_menus()`, `is_hovered(rect)`, `handle_event(event)`, `draw(surface)`, `navigation_rect`, `draw_navigation(surface)`, `clamp_scroll(region, viewport)`, `begin_panel_content(surface, viewport, top_padding=0, bottom_padding=0)`, `end_panel_content(surface, viewport, old_clip)`, `render(text, font, color=constants.TEXT_COLOR)`, `wrapped_lines(text, font, max_width, max_lines=None)`, `draw_wrapped(surface, text, font, color, rect, max_lines=None)`, `panel(surface, rect, border=constants.CODE_PANEL_BORDER)`, `draw_telemetry(surface)`, `draw_library(surface, rect, scroll=0)`, `draw_library_items(surface, panel_rect, offset, entries)`, `library_entries()`, `library_section(surface, x, y, title, color)`, `library_item(surface, rect, offset, label, cost, color)`, `draw_library_status_bubble(surface)`, `draw_add_module_menu(surface, library_rect)`, `compatible_extension_ids(module)`, `draw_sidebar_extension_menu(surface, library_rect)`, `add_selected_extension(extension_id)`, `add_sidebar_extension_to_module(instance_id)`, `add_selected_library_module()`, `draw_workspace(surface, workspace, scroll=0)`, `draw_module_menu(surface, workspace)`, `remove_selected_module()`, `remove_selected_extension(extension_id)`, `adjust_selected_compute(direction)`, `module_card(surface, rect, module)`, `extension_box(surface, rect, extension_lines)`, `required_extension_box(surface, rect, missing_types)`, `draw_state(surface, rect, scroll=0)`, `draw_resource_bar(surface, rect, label, used, capacity, color, unit)`, `extension_state_row(surface, x, y, label, value, right=None)`, and `state_row(surface, x, y, label, value, color, right=None)`. Rendering helpers return `None` and draw on the supplied surface; event/mutation helpers update screen/player state and return `None` unless the screen route handler returns a screen name.

The complete `NetworkScreen` method surface is: `__init__(state: dict)`, `_load_network_data()`, `refresh()`, `world_to_screen(position)`, `screen_to_world(position)`, `handle_event(event)`, `select_at(position)`, `draw(surface)`, `navigation_rect`, `draw_navigation(surface)`, `draw_background(surface)`, `draw_connection(surface, connection, index)`, `draw_node(surface, node)`, `draw_help(surface)`, and `draw_readout(surface)`. Camera conversion returns `pygame.Vector2`; drawing and refresh helpers return `None`; event routing may return `"code"`.

`ScreenManager` has `__init__(screens: dict, starting_screen: str)`, read-only property `active_screen`, `set_screen(screen_name: str)`, `handle_event(event)`, and `draw(surface)`. Missing screen names raise `KeyError`; activation calls an optional `refresh()`; event routing returns `None` after applying a requested screen change. `screen.Screen` defines `handle_event(event)` and `draw(surface)` abstract stubs that raise `NotImplementedError`.

`code_screen.py` module-level public imports are `CodeScreen`; `network_screen.py` module-level public imports are `NetworkScreen` and `distance_to_segment(point, start, end) -> float`. Private helpers beginning with `_` remain internal except the compatibility-sensitive runtime helpers listed above.

`code_layout.py` exports `scale_rect(rect, surface_size) -> pygame.Rect`, `screen_rects(surface_size) -> dict[str, pygame.Rect]`, and `telemetry_rects(surface_size) -> list[pygame.Rect]`. `network_layout.py` exports `compute_node_positions(nodes, connections, primary_id) -> dict`. `drawing.py` exports `draw_transparent_line(surface, color, start, end, width=2)`, `draw_dashed_line(surface, color, start, end, width=2, dash_length=10)`, `draw_transparent_circle(surface, color, center, radius, width=0)`, `draw_fuzzy_glow(surface, color, center, radius, steps)`, `draw_cubic_curve(surface, color, points, width=1, steps=36)`, `draw_lock(surface, center, scale=1.0)`, `draw_background(surface)`, and `draw_help(surface, font)`; each draws on the supplied surface and returns `None`. `data_loader.py` exports `load_json(filename: str) -> dict`, `update_player_data(player: dict) -> None`, and `update_network_cach(network_cache: dict) -> None`.

`CodeScreen` return details: `is_hovered(rect) -> bool`; `navigation_rect` is a `pygame.Rect` property; `begin_panel_content(...) -> pygame.Rect`; `render(...) -> pygame.Surface`; `wrapped_lines(...) -> list[str]`; `draw_wrapped(...) -> None`; `library_entries() -> list`; `compatible_extension_ids(module) -> list`; `draw_library_items(...)`, `library_section(...)`, `library_item(...)`, and all remaining drawing helpers return `None`; mutating actions return `None` and update in-memory state through the documented runtime functions. `end_panel_content(...) -> None`.

`drawing`: `draw_transparent_line`, `draw_dashed_line`, `draw_transparent_circle`, `draw_fuzzy_glow`, `draw_cubic_curve`, `draw_lock`, `draw_background`, `draw_help` render on a Pygame surface without changing application data.

`constants.node_radius(size: str) -> float` returns a configured radius or `30` fallback.

## JSON contracts

`data/player.json`: top-level `playerId`; `scanner.level`; `scanner.capabilities` with `scanDistance`, `nodeSize`, `nodePower`, `nodePrograms`, `connectionBandwidth`, `connectionStability`, `connectionSecurity`; `program` list in the shipped fixture, or a single dict in the supported legacy shape; `activeNodes.primary` and `activeNodes.secondary`. Each program has `instanceId`, `modules`, `activeExtensions`, and `compile` (`state`, `progress`, `remainingSeconds`). `modules` accepts the current list of module dicts and the legacy mapping `{definition_id: allocation}`. `activeExtensions` accepts the current mapping `{module_instance_id: [extension_id]}` and the legacy flat list `[extension_id]`. Each module has `instanceId`, `definitionId`, `compute`; the runtime also accepts `allocation` and `id` fallbacks. Module definitions may contain `maxInstances`, which is read by add validation when present.

`data/modules.json`: `modules` and `extensions` mappings. Module definitions have `name`, `necessaryExtensions`, `optionalExtensions`, `description`, `lowCompute`, `mediumCompute`, `highCompute`, `replicable`, `cooldown`, `automatic`, `compileTime`, `size`, with `scan` additionally using `distance` and `details`. Extension definitions have `name`, `type`, `description`, `computeCost`, `compileTime`, `effects`, `size`; effects may contain `details`, `cooldown`, `automatic`, `distance`, `size`, `cores`, or `highCompute`.

`data/cached_modules.json`: `modules` and `extensions` lists of catalog IDs; validation treats them as availability.

`data/network_cache.json`: `nodes` with `id`, `state`, `size`, `label`, `monitored`; `connections` with `from`, `to`, `bandwidth`, `stability`, `security`, `monitored`.

`build_program_runtime(...) -> dict` returns `modules` (derived module records with `id`, `instanceId`, `definitionId`, `name`, `allocation`, `frequency`, `minimumCompute`, `maximumCompute`, `extensions`, `extensionCosts`, `extensionCost`, `computeCost`, `memoryCost`, `details`, `missingExtensions`, `state`, `automatic`, `cooldown`), `extensions` (active extension IDs), `compute`, `memory`, and `cores` resource objects each with `used`, `capacity`, and `available`, plus `capacity` (the selected capacity mapping), `compile` (the source compile mapping), and `warnings` (strings). The function must not mutate `player`; unknown/malformed containers normalize to empty derived data. Compute frequency is permissive and can be `"below-minimum"` when allocation is below the definition's low threshold.

Runtime mutation return contracts are: `remove_module_instance(player, instance_id) -> bool`; `remove_extension_from_instance(player, instance_id, extension_id) -> bool`; `adjust_module_compute(player, module_catalog, instance_id, direction) -> bool`; `module_compute_error(...) -> str | None`; `module_add_error(...) -> str | None`; `extension_add_error(...) -> str | None`; `add_module_instance(...) -> str | None` (new instance ID on success, `None` on failure); and `add_extension_to_instance(...) -> bool`. Mutating functions operate on the supplied in-memory player and do not persist it.

The canonical validation/error strings returned by `module_compute_error`, `module_add_error`, and `extension_add_error` are: `No editable module is available.`, `No editable program instance is available.`, `Module instance was not found.`, `Already at the highest compute tier.`, `Already at the lowest compute tier.`, `Module is not available in the code cache.`, `Module definition is missing.`, `Program module data is invalid.`, `This module cannot be duplicated.`, `Maximum module instances reached.`, `Extension is not available in the code cache.`, `Extension definition is missing.`, `This extension is incompatible with the selected module.`, and `This extension is already attached.`. `module_compute_error` formats capacity failures as `Needs <n> additional CU, but only <n> CU is available.`; module/extension add validation formats them as `Needs <n> CU, but only <n> CU is available.`. Warning strings are formatted as `<module_id> missing: <types>` and `unattached extensions: <ids>`. These strings are user-visible through `CodeScreen` and tests and must be updated here with any intentional change.

## Configuration, integrations, and invariants

- Application environment variables, feature flags, persistence, auth, secrets, telemetry, background jobs, and external integrations: N/A. Tests set `SDL_VIDEODRIVER=dummy` for headless Pygame.
- Runtime derivation must not mutate player input.
- Missing required extensions block modules and produce warnings; missing/duplicate/incompatible selections return errors.
- Compute changes move only across low/medium/high tiers and stop at limits.
- Cached memory counts only known catalog IDs.
- `build_program_runtime` accepts both current and legacy program/module/extension container shapes described above; mutation and add paths require the current list-based module representation and mapped extensions where documented, and legacy dict-module removal is rejected (`tests/test_runtime.py`).
- Layout/drawing works at tested sizes; network zoom is bounded.

## Configuration constants

`constants.py` is the source of truth for these complete configuration names: `WINDOW_SIZE`, `FRAME_RATE`, `STARTING_CAMERA`, `STARTING_ZOOM`, `MIN_ZOOM`, `MAX_ZOOM`, `ZOOM_STEP`, `NETWORK_CENTER`, `NETWORK_LAYER_SPACING`, `BACKGROUND_COLOR`, `GRID_COLOR`, `BACKGROUND_TOP_COLOR`, `BACKGROUND_BOTTOM_COLOR`, `CURRENT_LINE_COLOR`, `CURRENT_GLOW_COLOR`, `CURRENT_GLOW_STEPS`, `CURRENT_COLOR`, `CONNECTION_COLOR`, `PLAYER_CONNECTION_COLOR`, `PLAYER_CONNECTION_CORE_COLOR`, `UNSTABLE_CONNECTION_COLOR`, `MONITORED_CONNECTION_COLOR`, `MONITORED_NODE_STROKE`, `MONITORED_NODE_FILL`, `MONITOR_MARKER_COLOR`, `LOCK_COLOR`, `CACHED_NODE_FILL`, `CACHED_NODE_STROKE`, `CACHED_NODE_MARKER`, `ACTIVE_NODE_GLOW`, `ACTIVE_NODE_STROKE`, `ACTIVE_NODE_CORE`, `ACTIVE_NODE_INNER`, `ACTIVE_NODE_CENTER`, `PRIMARY_NODE_RING`, `SECONDARY_NODE_GLOW`, `SECONDARY_NODE_STROKE`, `SECONDARY_NODE_CORE`, `SECONDARY_NODE_INNER`, `SECONDARY_NODE_CENTER`, `SELECTED_NODE_COLOR`, `TEXT_COLOR`, `MUTED_TEXT_COLOR`, `PANEL_COLOR`, `CODE_PANEL_COLOR`, `CODE_PANEL_BORDER`, `CODE_HEADER`, `CODE_ITEM_COLOR`, `CODE_TEAL`, `CODE_BLUE`, `CODE_PURPLE`, `CODE_AMBER`, `CODE_ERROR`, `CODE_MUTED`, `CODE_DISABLED`, `NODE_RADII`, `STRONG_CONNECTION_WIDTH`, `WEAK_CONNECTION_WIDTH`, `CONNECTION_SELECTION_DISTANCE`, `LOCK_MARKER_SIZE`, `WINDOW_TITLE`, and `DEFAULT_DEVICE_RESOURCES`. `code_layout.py` owns `DESIGN_SIZE`. Changing any of these can affect `main.py`, both screens, layout/drawing tests, and visual behavior; update this inventory and run the UI suite.

## Verification and maintenance

Inventory derived by enumerating definitions/imports with `rg`, reading all application modules, JSON fixtures, design notes, tests, requirements, CI, and CODEOWNERS; behavior was cross-checked against both test modules. Update this file in the same change as any route (future), JSON key/return field, public signature, event contract, integration, environment read, flag, job, or invariant change.
