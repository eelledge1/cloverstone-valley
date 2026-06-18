# ARCHITECTURE.md

## 1. Document Purpose

This document defines the approved technical architecture for **Cloverstone Valley: First Harvest**.

It is the source of truth for:

- project structure
- scene composition
- autoload responsibilities
- runtime state
- static game data
- gameplay systems
- dependency direction
- signals and communication
- persistence
- offline crop timing
- error handling
- mobile constraints
- implementation boundaries

All implementation must also follow:

1. `AGENTS.md`
2. `PRODUCT.md`
3. this `ARCHITECTURE.md`
4. `DESIGN.md`
5. `TASKS.md`
6. `TESTING.md`

When architecture work is required, prefer the smallest design that supports the approved product scope.

Do not add architecture for future features that are excluded from the first release.

---

## 2. Architecture Goals

The architecture must support a complete playable game within approximately 10 implementation hours.

The design prioritizes:

1. fast implementation
2. low debugging risk
3. clear ownership of state
4. reliable save and load
5. offline crop growth
6. simple mobile UI
7. predictable AI-agent changes
8. testable gameplay rules
9. minimal dependencies
10. future readability

The architecture intentionally avoids:

- networking
- backend services
- dependency injection frameworks
- third-party addons
- entity-component frameworks
- complex state machines
- event buses with unknown message types
- deep inheritance
- multiple gameplay scenes
- speculative abstraction
- dynamic mod systems
- service locators
- editor tooling that is not required for release

---

## 3. Technology Baseline

```text
Engine: Godot 4.6.3 stable
Language: Typed GDScript
Renderer: Compatibility
Primary platform: Android
Secondary test platform: Windows
Orientation: Landscape
Main scene model: One persistent gameplay scene
Static data: Custom Godot Resources
Runtime state: Typed RefCounted state classes
Persistence: Versioned JSON in user://
Time source: UTC Unix timestamps
Source control: Git
```

Do not change this baseline without explicit approval.

---

## 4. Architectural Style

Cloverstone Valley uses a small command-oriented architecture.

The player interface sends an intent to `GameManager`.

`GameManager` delegates rule enforcement to focused gameplay systems.

The systems update one authoritative `GameState`.

`GameManager` requests persistence and emits typed signals.

UI scenes react to those signals and refresh their presentation.

```mermaid
flowchart TD
    UI[UI Scenes and Controllers]
    GM[GameManager Autoload]
    SYS[Gameplay Systems]
    STATE[GameState]
    DATA[DataCatalog Autoload]
    SAVE[SaveManager Autoload]
    AUDIO[AudioManager Autoload]

    UI -->|player intent| GM
    GM --> SYS
    SYS --> STATE
    SYS --> DATA
    GM --> SAVE
    SAVE --> STATE
    GM -->|typed signals| UI
    UI --> AUDIO
    GM --> AUDIO
```

The architecture has one authoritative mutable state object.

No UI controller, scene component, Resource, or save service may create a second authoritative copy of player progress.

---

## 5. Core Architectural Decisions

### ADR-001: Use Godot and typed GDScript

Status: Accepted

Reason:

- Godot is already installed.
- The project is a lightweight 2D game.
- Typed GDScript reduces mobile export complexity.
- Godot scenes and signals support rapid development.
- The 10-hour limit does not justify switching engines.

Consequence:

- Do not introduce C#.
- Do not use Godot 3 syntax.
- Use explicit types whenever practical.

---

### ADR-002: Use one primary gameplay scene

Status: Accepted

Reason:

- Farm, store, orders, bridge, tutorial, and settings are tightly connected.
- Loading multiple scenes adds navigation and state-restoration risk.
- Panels can be shown and hidden immediately.
- One scene keeps the first release easy to debug.

Consequence:

- Use `Main.tscn` as the only gameplay scene.
- Reusable components remain separate packed scenes.
- Navigation changes visible panels instead of replacing the scene tree.

---

### ADR-003: Use one authoritative runtime state

Status: Accepted

Reason:

- Duplicate state causes lost progress and inconsistent UI.
- All gameplay systems need the same current values.
- Save and load are simpler when one root object owns progress.

Consequence:

- `GameState` is the authoritative player-progress object.
- UI may read state through `GameManager`.
- UI must never mutate state directly.
- Gameplay changes must go through `GameManager` commands.

---

### ADR-004: Use custom Resources for static definitions

Status: Accepted

Reason:

- Crop, order, villager, and progression values are static content.
- Godot Resources are editable and reusable.
- Static definitions should not be mixed with player progress.

Consequence:

- Resources contain configuration only.
- Resources never contain mutable save state.
- Save files store stable IDs, not Resource object references.

---

### ADR-005: Use focused systems, not many autoloads

Status: Accepted

Reason:

- Too many autoloads create hidden dependencies.
- The first release has a small domain.
- Focused RefCounted systems are easy to instantiate and test.

Consequence:

- Only true application-wide services are autoloads.
- Farming, orders, progression, bridge, and economy are system classes owned by `GameManager`.
- Do not create `InventoryManager`, `FarmManager`, or `OrderManager` autoloads in the first release.

---

### ADR-006: Use versioned JSON saves

Status: Accepted

Reason:

- JSON is inspectable during development.
- The save data is small.
- The game is offline and uses one save slot.
- Complex binary serialization is unnecessary.

Consequence:

- Every save contains `save_version`.
- Save models convert themselves to and from dictionaries.
- Static Resource references are represented by stable string IDs.
- Save loading validates and repairs safe omissions.

---

### ADR-007: Derive crop readiness from UTC timestamps

Status: Accepted

Reason:

- Crops must grow while the app is closed.
- Persisting only a countdown is unreliable.
- Unix time is compact and easy to compare.

Consequence:

- Plot state stores `planted_at_unix` and `ready_at_unix`.
- Ready state is derived from `ready_at_unix <= current_unix`.
- No per-plot background timer is required for persistence.

---

### ADR-008: Use direct commands plus typed signals

Status: Accepted

Reason:

- Direct method calls are easier for a small model to trace.
- Signals keep UI decoupled from gameplay implementation.
- A generic event bus would reduce type safety and visibility.

Consequence:

- UI calls public `GameManager` command methods.
- `GameManager` emits explicit signals after successful changes.
- Do not introduce a string-based global event bus.

---

## 6. Project Directory Structure

Use this structure unless an approved task requires a focused addition.

```text
res://
├── project.godot
├── icon.svg
│
├── assets/
│   ├── audio/
│   │   ├── music/
│   │   └── sfx/
│   ├── fonts/
│   ├── icons/
│   ├── crops/
│   ├── environment/
│   ├── bridge/
│   ├── ui/
│   └── villagers/
│
├── data/
│   ├── crops/
│   │   ├── wheat.tres
│   │   ├── carrot.tres
│   │   └── strawberry.tres
│   ├── orders/
│   │   ├── basic_wheat.tres
│   │   ├── large_wheat.tres
│   │   ├── carrot_basket.tres
│   │   ├── market_mix.tres
│   │   ├── berry_delivery.tres
│   │   └── valley_feast.tres
│   ├── villagers/
│   │   ├── mara.tres
│   │   ├── rowan.tres
│   │   └── elsie.tres
│   └── progression/
│       └── progression_definition.tres
│
├── scenes/
│   ├── main/
│   │   └── Main.tscn
│   ├── farm/
│   │   ├── FarmScreen.tscn
│   │   ├── FarmBoard.tscn
│   │   └── CropPlot.tscn
│   ├── store/
│   │   ├── StorePanel.tscn
│   │   └── CropStoreCard.tscn
│   ├── orders/
│   │   ├── TownBoardPanel.tscn
│   │   └── OrderCard.tscn
│   ├── bridge/
│   │   ├── BridgePanel.tscn
│   │   └── ContributionCard.tscn
│   └── ui/
│       ├── TopBar.tscn
│       ├── BottomNavigation.tscn
│       ├── SeedSelector.tscn
│       ├── SettingsPanel.tscn
│       ├── TutorialOverlay.tscn
│       ├── CompletionPanel.tscn
│       └── ToastMessage.tscn
│
├── scripts/
│   ├── core/
│   │   ├── game_manager.gd
│   │   ├── save_manager.gd
│   │   ├── data_catalog.gd
│   │   ├── audio_manager.gd
│   │   ├── action_result.gd
│   │   └── game_constants.gd
│   │
│   ├── data/
│   │   ├── crop_definition.gd
│   │   ├── order_requirement.gd
│   │   ├── order_template.gd
│   │   ├── villager_definition.gd
│   │   └── progression_definition.gd
│   │
│   ├── state/
│   │   ├── game_state.gd
│   │   ├── inventory_state.gd
│   │   ├── plot_state.gd
│   │   ├── active_order_state.gd
│   │   ├── bridge_state.gd
│   │   ├── tutorial_state.gd
│   │   └── settings_state.gd
│   │
│   ├── systems/
│   │   ├── farming_system.gd
│   │   ├── economy_system.gd
│   │   ├── order_system.gd
│   │   ├── progression_system.gd
│   │   └── bridge_system.gd
│   │
│   └── ui/
│       ├── main_controller.gd
│       ├── farm_screen.gd
│       ├── farm_board.gd
│       ├── crop_plot_view.gd
│       ├── store_panel.gd
│       ├── crop_store_card.gd
│       ├── town_board_panel.gd
│       ├── order_card.gd
│       ├── bridge_panel.gd
│       ├── contribution_card.gd
│       ├── top_bar.gd
│       ├── bottom_navigation.gd
│       ├── seed_selector.gd
│       ├── settings_panel.gd
│       ├── tutorial_controller.gd
│       ├── completion_panel.gd
│       └── toast_controller.gd
│
└── tests/
    ├── test_farming_system.gd
    ├── test_economy_system.gd
    ├── test_order_system.gd
    ├── test_progression_system.gd
    └── test_save_round_trip.gd
```

Not every test file must exist during the first implementation pass.

Create tests where they protect high-risk logic.

Do not add empty folders or placeholder scripts solely to match this tree.

---

## 7. Autoload Configuration

Approved autoload order:

```text
1. DataCatalog
2. SaveManager
3. AudioManager
4. GameManager
```

Suggested paths:

```text
DataCatalog -> res://scripts/core/data_catalog.gd
SaveManager -> res://scripts/core/save_manager.gd
AudioManager -> res://scripts/core/audio_manager.gd
GameManager -> res://scripts/core/game_manager.gd
```

The order matters because `GameManager` depends on the other three services.

### Autoload rules

- Autoloads must not reference specific UI nodes.
- Autoloads must not search the scene tree for presentation components.
- UI may connect to autoload signals.
- Autoloads may survive the full application lifetime.
- Do not add another autoload without updating this document.

---

## 8. Main Scene Composition

`Main.tscn` is a `Control` root that fills the viewport.

Recommended scene tree:

```text
Main (Control) [main_controller.gd]
├── Background (TextureRect)
├── SafeArea (MarginContainer)
│   └── MainLayout (VBoxContainer)
│       ├── TopBar (TopBar instance)
│       ├── ScreenHost (Control)
│       │   ├── FarmScreen (FarmScreen instance)
│       │   ├── StorePanel (StorePanel instance)
│       │   ├── TownBoardPanel (TownBoardPanel instance)
│       │   └── BridgePanel (BridgePanel instance)
│       └── BottomNavigation (BottomNavigation instance)
├── OverlayLayer (CanvasLayer)
│   ├── SettingsPanel (SettingsPanel instance)
│   ├── TutorialOverlay (TutorialOverlay instance)
│   ├── CompletionPanel (CompletionPanel instance)
│   ├── ConfirmationDialog (ConfirmationDialog)
│   └── ToastRoot (Control)
└── UiRefreshTimer (Timer)
```

### Main scene responsibilities

`main_controller.gd` may:

- wait for `GameManager.game_ready`
- show the default Farm screen
- coordinate screen visibility
- open and close Settings
- route top-level toast messages
- coordinate completion presentation
- apply safe-area margins
- subscribe to top-level game signals

`main_controller.gd` must not:

- calculate crop growth
- modify inventory
- award reputation
- generate orders
- serialize saves
- contain crop or economy values

---

## 9. Screen Navigation

Navigation uses an enum.

```gdscript
enum GameScreen {
    FARM,
    STORE,
    TOWN_BOARD,
    BRIDGE
}
```

Only one primary screen is visible at a time.

`BottomNavigation` emits:

```gdscript
signal screen_requested(screen: GameScreen)
```

`MainController` handles the signal and changes visibility.

Do not instantiate and free primary panels on every navigation action.

Keep them loaded and toggle visibility.

Settings, Tutorial, Completion, and Confirmation are overlays, not primary screens.

---

## 10. Reusable Scene Responsibilities

### FarmScreen.tscn

Owns:

- FarmBoard
- SeedSelector
- optional farm-status label
- one UI update timer for visible countdowns

Does not own authoritative plot state.

---

### FarmBoard.tscn

Owns:

- a `GridContainer`
- 12 `CropPlot` instances
- mapping between plot index and view

It receives state and updates views.

It does not plant or harvest directly.

---

### CropPlot.tscn

Displays one plot.

Required presentation states:

- locked
- empty
- growing
- ready

Suggested tree:

```text
CropPlot (TextureButton) [crop_plot_view.gd]
├── SoilTexture (TextureRect)
├── CropTexture (TextureRect)
├── LockOverlay (Control)
├── ReadyIndicator (Control)
├── TimerLabel (Label)
└── CostLabel (Label)
```

`CropPlot` emits:

```gdscript
signal plot_pressed(plot_index: int)
```

It receives data through a method such as:

```gdscript
func display_state(
    plot_state: PlotState,
    crop_definition: CropDefinition,
    current_unix: int,
    can_purchase: bool,
    purchase_cost: int
) -> void
```

The view must not directly alter inventory or plot state.

---

### StorePanel.tscn

Owns:

- one `CropStoreCard` per crop
- close behavior when used as an overlay
- current coin display if required by design

It calls `GameManager.buy_seed()` after a card emits purchase intent.

---

### CropStoreCard.tscn

Displays:

- crop icon
- crop name
- seed cost
- grow time
- owned seed count
- unlock requirement
- Buy button

Emits:

```gdscript
signal buy_requested(crop_id: StringName, quantity: int)
```

The card does not subtract coins.

---

### TownBoardPanel.tscn

Owns:

- three `OrderCard` instances
- empty or loading presentation
- refresh after `orders_changed`

It calls `GameManager.complete_order()`.

---

### OrderCard.tscn

Displays:

- villager portrait
- villager name
- request phrase
- requirements
- current owned amounts
- coin reward
- reputation reward
- Deliver button

Emits:

```gdscript
signal delivery_requested(order_instance_id: String)
```

The card does not consume inventory.

---

### BridgePanel.tscn

Owns:

- bridge image
- progress bar
- progress text
- one `ContributionCard` per crop
- restored-state presentation

It calls `GameManager.contribute_to_bridge()`.

---

### ContributionCard.tscn

Displays:

- crop icon
- contribution quantity
- restoration point gain
- current owned quantity
- Contribute button

Emits:

```gdscript
signal contribution_requested(crop_id: StringName)
```

The card does not consume crops or update bridge progress directly.

---

### TutorialOverlay.tscn

Displays only the current tutorial instruction.

It may:

- block unrelated input when required
- highlight a target using simple overlays
- provide Skip
- call `GameManager.advance_tutorial()`
- call `GameManager.skip_tutorial()`

It must not implement a generalized tutorial scripting framework.

---

## 11. Static Data Model

Static data uses custom `Resource` classes.

Every static object requires a stable ID.

IDs must not change after they are included in a save.

Approved IDs:

```text
Crops:
wheat
carrot
strawberry

Villagers:
mara
rowan
elsie

Orders:
basic_wheat
large_wheat
carrot_basket
market_mix
berry_delivery
valley_feast
```

Use `StringName` in runtime code for stable IDs.

Convert IDs to plain strings when writing JSON.

---

## 12. CropDefinition

File:

```text
res://scripts/data/crop_definition.gd
```

Required shape:

```gdscript
class_name CropDefinition
extends Resource

@export var crop_id: StringName
@export var display_name: String
@export var seed_cost: int
@export var grow_seconds: int
@export var harvest_quantity: int
@export var base_value: int
@export var unlock_level: int
@export var icon: Texture2D
@export var growing_texture: Texture2D
@export var ready_texture: Texture2D
```

Validation rules:

- `crop_id` is not empty
- `seed_cost` is greater than or equal to 0
- `grow_seconds` is greater than 0
- `harvest_quantity` is greater than 0
- `unlock_level` is greater than or equal to 1

Static crop values must come from these Resources.

Do not repeat crop values in UI scripts.

---

## 13. OrderRequirement

File:

```text
res://scripts/data/order_requirement.gd
```

Required shape:

```gdscript
class_name OrderRequirement
extends Resource

@export var crop_id: StringName
@export var quantity: int
```

Rules:

- quantity must be greater than 0
- crop ID must exist in `DataCatalog`
- an order must not contain duplicate requirement entries for the same crop

---

## 14. OrderTemplate

File:

```text
res://scripts/data/order_template.gd
```

Required shape:

```gdscript
class_name OrderTemplate
extends Resource

@export var order_id: StringName
@export var display_name: String
@export var requirements: Array[OrderRequirement]
@export var coin_reward: int
@export var reputation_reward: int
@export var minimum_unlock_level: int
@export var preferred_villager_ids: Array[StringName]
@export var request_phrases: Array[String]
@export var generation_weight: int = 1
@export var is_basic_order: bool = false
```

Rules:

- rewards must not be negative
- requirements must not be empty
- `generation_weight` must be at least 1
- every required crop must be available by `minimum_unlock_level`
- request phrases must not be empty

---

## 15. VillagerDefinition

File:

```text
res://scripts/data/villager_definition.gd
```

Required shape:

```gdscript
class_name VillagerDefinition
extends Resource

@export var villager_id: StringName
@export var display_name: String
@export_multiline var short_description: String
@export var portrait: Texture2D
```

Villager Resources contain presentation and identity only.

They do not store relationship state.

---

## 16. ProgressionDefinition

File:

```text
res://scripts/data/progression_definition.gd
```

Recommended supporting Resource:

```gdscript
class_name ReputationLevelDefinition
extends Resource

@export var level: int
@export var minimum_reputation: int
@export var unlocked_crop_ids: Array[StringName]
@export var purchasable_plot_indices: Array[int]
```

Root progression Resource:

```gdscript
class_name ProgressionDefinition
extends Resource

@export var levels: Array[ReputationLevelDefinition]
@export var plot_purchase_costs: Dictionary[int, int]
@export var bridge_required_points: int = 100
```

Progression data must match `PRODUCT.md`.

`DataCatalog` validates thresholds at startup.

---

## 17. DataCatalog Autoload

File:

```text
res://scripts/core/data_catalog.gd
```

Responsibilities:

- preload approved Resources
- build lookup dictionaries
- expose read-only query methods
- validate duplicate or missing IDs
- validate cross-references
- report data configuration errors clearly

Suggested public API:

```gdscript
func get_crop(crop_id: StringName) -> CropDefinition
func get_all_crops() -> Array[CropDefinition]
func get_order_template(order_id: StringName) -> OrderTemplate
func get_all_order_templates() -> Array[OrderTemplate]
func get_villager(villager_id: StringName) -> VillagerDefinition
func get_progression() -> ProgressionDefinition
func has_crop(crop_id: StringName) -> bool
func has_order_template(order_id: StringName) -> bool
func validate_catalog() -> bool
```

`DataCatalog` must not:

- modify player state
- create active orders
- unlock content
- write save files
- reference UI scenes

---

## 18. Runtime State Model

Runtime state uses typed `RefCounted` classes.

Each state class supports:

```gdscript
func to_dict() -> Dictionary
static func from_dict(data: Dictionary) -> StateType
```

State classes must:

- use safe defaults
- tolerate missing optional keys
- validate numeric ranges
- convert JSON strings back to `StringName`
- avoid references to Nodes or Resources
- contain only saveable player state

---

## 19. GameState

File:

```text
res://scripts/state/game_state.gd
```

Required shape:

```gdscript
class_name GameState
extends RefCounted

var save_version: int = 1
var coins: int = 50
var reputation: int = 0
var unlocked_crop_ids: Array[StringName] = [&"wheat"]
var inventory: InventoryState
var plots: Array[PlotState] = []
var active_orders: Array[ActiveOrderState] = []
var bridge: BridgeState
var tutorial: TutorialState
var settings: SettingsState
var bridge_completion_reward_granted: bool = false
```

The current reputation level is derived from `reputation`.

Do not store a second authoritative reputation level field.

GameState responsibilities:

- own all persistent progress
- create new-game defaults
- serialize the full save
- deserialize the full save
- normalize missing collections
- enforce non-negative basic values

GameState must not:

- generate orders
- decide rewards
- know UI nodes
- load Resources
- write files

---

## 20. InventoryState

File:

```text
res://scripts/state/inventory_state.gd
```

Recommended shape:

```gdscript
class_name InventoryState
extends RefCounted

var seeds: Dictionary[StringName, int] = {}
var crops: Dictionary[StringName, int] = {}
```

Required methods:

```gdscript
func get_seed_quantity(crop_id: StringName) -> int
func get_crop_quantity(crop_id: StringName) -> int
func has_seeds(crop_id: StringName, quantity: int) -> bool
func has_crops(crop_id: StringName, quantity: int) -> bool
func add_seeds(crop_id: StringName, quantity: int) -> void
func remove_seeds(crop_id: StringName, quantity: int) -> bool
func add_crops(crop_id: StringName, quantity: int) -> void
func remove_crops(crop_id: StringName, quantity: int) -> bool
func to_dict() -> Dictionary
static func from_dict(data: Dictionary) -> InventoryState
```

All quantity mutation goes through methods.

Methods must reject:

- empty IDs
- negative quantity requests
- removal that would produce a negative quantity

New-game inventory:

```text
wheat seeds: 5
carrot seeds: 0
strawberry seeds: 0
all harvested crops: 0
```

---

## 21. PlotState

File:

```text
res://scripts/state/plot_state.gd
```

Required shape:

```gdscript
class_name PlotState
extends RefCounted

enum Status {
    LOCKED,
    EMPTY,
    GROWING,
    READY
}

var plot_index: int
var is_purchased: bool = false
var crop_id: StringName = &""
var planted_at_unix: int = 0
var ready_at_unix: int = 0
```

Required methods:

```gdscript
func get_status(current_unix: int) -> Status
func is_empty() -> bool
func clear_crop() -> void
func to_dict() -> Dictionary
static func from_dict(data: Dictionary) -> PlotState
```

Status rules:

```text
If is_purchased is false -> LOCKED
If crop_id is empty -> EMPTY
If ready_at_unix <= current_unix -> READY
Otherwise -> GROWING
```

Do not persist `Status`.

It is derived from authoritative fields.

New-game plots:

- indices 0 through 3 are purchased
- indices 4 through 11 are not purchased
- all plots start without crops

Use zero-based indices in code.

UI may display plot numbers as one-based values.

---

## 22. ActiveOrderState

File:

```text
res://scripts/state/active_order_state.gd
```

Required shape:

```gdscript
class_name ActiveOrderState
extends RefCounted

var instance_id: String
var template_id: StringName
var villager_id: StringName
var phrase_index: int = 0
var created_at_unix: int = 0
```

Static requirements and rewards are resolved through `DataCatalog`.

The save stores IDs instead of duplicating full order definitions.

Required methods:

```gdscript
func to_dict() -> Dictionary
static func from_dict(data: Dictionary) -> ActiveOrderState
```

`instance_id` must be unique among active orders.

A UUID-quality identifier is not required.

A safe value can be generated from:

- current Unix time
- an incrementing session counter
- a random integer

---

## 23. BridgeState

File:

```text
res://scripts/state/bridge_state.gd
```

Required shape:

```gdscript
class_name BridgeState
extends RefCounted

var restoration_points: int = 0
var is_completed: bool = false
```

Rules:

- points remain between 0 and 100
- `is_completed` becomes true at 100
- completion does not revert
- completion presentation is triggered once per transition

Required methods:

```gdscript
func get_visual_stage() -> int
func to_dict() -> Dictionary
static func from_dict(data: Dictionary) -> BridgeState
```

Visual stages:

```text
0: 0 to 24
1: 25 to 49
2: 50 to 74
3: 75 to 99
4: 100
```

---

## 24. TutorialState

File:

```text
res://scripts/state/tutorial_state.gd
```

Required shape:

```gdscript
class_name TutorialState
extends RefCounted

var current_step: int = 0
var is_completed: bool = false
var is_skipped: bool = false
```

The first release uses fixed numeric tutorial steps.

Do not create a generic tutorial graph.

---

## 25. SettingsState

File:

```text
res://scripts/state/settings_state.gd
```

Required shape:

```gdscript
class_name SettingsState
extends RefCounted

var music_enabled: bool = true
var sfx_enabled: bool = true
```

Settings are part of the same save file.

A separate configuration file is not required.

---

## 26. ActionResult

File:

```text
res://scripts/core/action_result.gd
```

Purpose:

Provide a consistent result for player commands.

Required shape:

```gdscript
class_name ActionResult
extends RefCounted

var success: bool
var code: StringName
var message: String

static func ok(message: String = "") -> ActionResult
static func fail(code: StringName, message: String) -> ActionResult
```

Approved error codes may include:

```text
invalid_crop
invalid_plot
plot_locked
plot_not_empty
plot_not_ready
crop_locked
no_seeds
not_enough_coins
invalid_quantity
order_not_found
order_requirements_missing
contribution_requirements_missing
bridge_already_completed
save_failed
load_failed
invalid_state
```

UI may display `message`.

Logic should branch on `code`, not parse message text.

---

## 27. Gameplay System Pattern

Gameplay systems are typed `RefCounted` classes.

They are created and owned by `GameManager`.

They receive references to:

- current `GameState`
- `DataCatalog`
- other focused systems only when necessary

They do not:

- become autoloads
- reference UI nodes
- write save files
- play animations
- show messages
- emit global UI signals

Each public mutation returns `ActionResult`.

---

## 28. FarmingSystem

File:

```text
res://scripts/systems/farming_system.gd
```

Responsibilities:

- validate planting
- consume one seed
- store crop ID and timestamps
- determine readiness
- validate harvesting
- grant harvest quantity
- clear harvested plots
- expose plot status queries

Suggested API:

```gdscript
func plant_crop(
    state: GameState,
    plot_index: int,
    crop_id: StringName,
    current_unix: int
) -> ActionResult

func harvest_crop(
    state: GameState,
    plot_index: int,
    current_unix: int
) -> ActionResult

func get_plot_status(
    state: GameState,
    plot_index: int,
    current_unix: int
) -> PlotState.Status
```

Planting transaction:

1. validate plot index
2. validate plot is purchased
3. validate plot is empty
4. validate crop exists
5. validate crop is unlocked
6. validate seed quantity
7. remove exactly one seed
8. set crop ID
9. set planted UTC time
10. set ready UTC time
11. return success

If any validation fails, state remains unchanged.

Harvest transaction:

1. validate plot index
2. validate plot is ready
3. resolve crop definition
4. add harvest quantity
5. clear crop
6. return success

Harvest rewards must be granted exactly once.

---

## 29. EconomySystem

File:

```text
res://scripts/systems/economy_system.gd
```

Responsibilities:

- validate seed purchases
- validate plot purchases
- subtract coins
- add seeds
- mark plots purchased
- prevent negative balances

Suggested API:

```gdscript
func buy_seeds(
    state: GameState,
    crop_id: StringName,
    quantity: int
) -> ActionResult

func buy_plot(
    state: GameState,
    plot_index: int,
    current_level: int
) -> ActionResult
```

Seed purchase total:

```text
crop seed cost * quantity
```

Plot purchase rules:

- plot exists
- plot is not already purchased
- progression level makes it available
- configured cost exists
- player has enough coins

A failed purchase changes nothing.

---

## 30. OrderSystem

File:

```text
res://scripts/systems/order_system.gd
```

Responsibilities:

- create initial orders
- maintain three active orders
- filter templates by unlocked content
- prevent impossible orders
- select villagers and phrases
- validate delivery
- consume required crops
- award coins and reputation
- replace completed orders

Suggested API:

```gdscript
func ensure_active_orders(
    state: GameState,
    current_unix: int
) -> bool

func complete_order(
    state: GameState,
    order_instance_id: String,
    current_unix: int
) -> ActionResult

func can_complete_order(
    state: GameState,
    order: ActiveOrderState
) -> bool
```

`ensure_active_orders()` returns true when it repaired or added orders.

Generation rules:

- target exactly three active orders
- use templates whose required crops are unlocked
- avoid duplicate template IDs when practical
- guarantee at least one basic accessible order
- use `basic_wheat` in the initial order set
- avoid all three orders being high-cost templates
- never create an order with an unknown crop
- never create an order with an unavailable crop

Completion transaction:

1. find active order by instance ID
2. resolve template
3. verify every crop requirement
4. remove all required crops
5. grant coins
6. grant reputation
7. remove completed order
8. generate replacement
9. return success

Inventory validation must complete before any crops are removed.

---

## 31. ProgressionSystem

File:

```text
res://scripts/systems/progression_system.gd
```

Responsibilities:

- derive reputation level
- reconcile unlocked crops
- determine plot availability
- report newly unlocked content
- prevent duplicate unlock grants

Suggested API:

```gdscript
func get_level(reputation: int) -> int

func reconcile_unlocks(state: GameState) -> Array[StringName]

func is_crop_unlocked(
    state: GameState,
    crop_id: StringName
) -> bool

func is_plot_available_for_purchase(
    state: GameState,
    plot_index: int
) -> bool

func get_plot_cost(plot_index: int) -> int
```

`reconcile_unlocks()` adds any crops that should be unlocked at the current reputation level.

It does not remove existing unlocks.

Reputation level thresholds come from `ProgressionDefinition`.

UI does not calculate levels independently.

---

## 32. BridgeSystem

File:

```text
res://scripts/systems/bridge_system.gd
```

Responsibilities:

- define approved contribution values
- validate inventory
- consume crops
- increase bridge progress
- clamp progress
- detect first completion transition

Suggested API:

```gdscript
func contribute(
    state: GameState,
    crop_id: StringName
) -> ActionResult

func get_contribution_quantity(crop_id: StringName) -> int
func get_contribution_points(crop_id: StringName) -> int
```

Approved contribution values:

```text
wheat: consume 5, add 5 points
carrot: consume 3, add 8 points
strawberry: consume 3, add 12 points
```

A failed contribution changes nothing.

When a contribution reaches 100:

- set `is_completed`
- do not exceed 100
- let `GameManager` emit the completion signal
- do not show UI directly

---

## 33. GameManager Autoload

File:

```text
res://scripts/core/game_manager.gd
```

`GameManager` is the application coordinator.

It owns:

- current `GameState`
- `FarmingSystem`
- `EconomySystem`
- `OrderSystem`
- `ProgressionSystem`
- `BridgeSystem`
- a session-level order ID counter
- initialization status

It does not own:

- UI nodes
- static art
- direct file access
- audio files
- screen layout

---

## 34. GameManager Signals

Recommended signals:

```gdscript
signal game_ready
signal game_reset

signal state_changed
signal coins_changed(new_value: int)
signal inventory_changed
signal plot_changed(plot_index: int)
signal orders_changed
signal reputation_changed(new_value: int, new_level: int)
signal unlocks_changed(new_unlock_ids: Array[StringName])
signal bridge_progress_changed(points: int, visual_stage: int)
signal bridge_completed
signal tutorial_changed(step: int, completed: bool, skipped: bool)
signal settings_changed(music_enabled: bool, sfx_enabled: bool)

signal action_failed(code: StringName, message: String)
signal save_failed(message: String)
signal load_recovered(message: String)
```

Use focused signals when a local refresh is enough.

Use `state_changed` only when several areas require refresh or after load.

Do not emit success signals before state mutation is complete.

---

## 35. GameManager Public Commands

Suggested API:

```gdscript
func initialize_game() -> void
func start_new_game() -> void
func reset_game() -> ActionResult

func plant_crop(plot_index: int, crop_id: StringName) -> ActionResult
func harvest_crop(plot_index: int) -> ActionResult
func buy_seeds(crop_id: StringName, quantity: int = 1) -> ActionResult
func buy_plot(plot_index: int) -> ActionResult
func complete_order(order_instance_id: String) -> ActionResult
func contribute_to_bridge(crop_id: StringName) -> ActionResult

func advance_tutorial(expected_step: int) -> ActionResult
func skip_tutorial() -> ActionResult

func set_music_enabled(enabled: bool) -> ActionResult
func set_sfx_enabled(enabled: bool) -> ActionResult

func save_game() -> bool
func get_current_unix() -> int
func get_reputation_level() -> int
```

Each successful state-changing command must:

1. delegate validation and mutation
2. reconcile progression if reputation changed
3. repair active orders if unlocks changed
4. request a save
5. emit relevant signals
6. return `ActionResult`

Each failed command must:

1. leave state unchanged
2. emit `action_failed`
3. return failed `ActionResult`
4. avoid unnecessary save writes

---

## 36. Game Initialization Flow

Initialization sequence:

```text
1. Godot loads autoloads in configured order.
2. DataCatalog preloads and validates static Resources.
3. SaveManager becomes available.
4. AudioManager initializes audio buses and players.
5. GameManager creates gameplay systems.
6. GameManager asks SaveManager to load the save.
7. If load succeeds, GameState is normalized.
8. If load fails safely, GameManager creates a new GameState.
9. ProgressionSystem reconciles unlocks.
10. OrderSystem ensures three valid active orders.
11. Crop readiness remains derived from timestamps.
12. AudioManager applies saved settings.
13. Repaired or new state is saved.
14. GameManager sets initialization complete.
15. GameManager emits game_ready and state_changed.
16. Main scene refreshes all visible UI.
```

The game must remain playable if no save exists.

The game must not wait for network access.

---

## 37. SaveManager Autoload

File:

```text
res://scripts/core/save_manager.gd
```

Approved paths:

```text
Primary save: user://cloverstone_valley_save.json
Temporary save: user://cloverstone_valley_save.tmp
Backup save: user://cloverstone_valley_save.bak
```

Current save version:

```gdscript
const CURRENT_SAVE_VERSION: int = 1
```

Responsibilities:

- convert `GameState` to JSON
- write temporary save
- replace primary save safely
- retain one backup when practical
- read primary save
- fall back to backup
- parse JSON
- validate root structure
- call save migration
- create `GameState`
- delete saves during confirmed reset

`SaveManager` must not:

- calculate rewards
- modify inventory
- generate orders
- unlock crops
- show dialogs
- reference UI nodes

---

## 38. Save File Shape

Recommended JSON shape:

```json
{
  "save_version": 1,
  "coins": 50,
  "reputation": 0,
  "unlocked_crop_ids": ["wheat"],
  "inventory": {
    "seeds": {
      "wheat": 5,
      "carrot": 0,
      "strawberry": 0
    },
    "crops": {
      "wheat": 0,
      "carrot": 0,
      "strawberry": 0
    }
  },
  "plots": [
    {
      "plot_index": 0,
      "is_purchased": true,
      "crop_id": "",
      "planted_at_unix": 0,
      "ready_at_unix": 0
    }
  ],
  "active_orders": [
    {
      "instance_id": "order_1710000000_1",
      "template_id": "basic_wheat",
      "villager_id": "mara",
      "phrase_index": 0,
      "created_at_unix": 1710000000
    }
  ],
  "bridge": {
    "restoration_points": 0,
    "is_completed": false
  },
  "tutorial": {
    "current_step": 0,
    "is_completed": false,
    "is_skipped": false
  },
  "settings": {
    "music_enabled": true,
    "sfx_enabled": true
  },
  "bridge_completion_reward_granted": false
}
```

The example is illustrative.

The actual file must contain all 12 plot records and three active orders after normalization.

---

## 39. Save Write Strategy

Minimum safe write procedure:

1. call `GameState.to_dict()`
2. add the current save version
3. serialize with `JSON.stringify`
4. write to the temporary path
5. confirm the temporary file can be opened and parsed
6. move the previous primary save to backup when practical
7. replace the primary save with the temporary file
8. report failure without deleting the last valid primary or backup

Do not write directly over the only valid save if a temporary write can be used.

A save failure must not crash the game.

A save failure must be visible in the debugger and through `GameManager.save_failed`.

---

## 40. Save Load Strategy

Load order:

1. try primary save
2. if primary fails, try backup save
3. if backup succeeds, emit a recovery notice
4. if both fail, create a new game
5. do not repeatedly crash on the same malformed save

Load validation includes:

- root is a Dictionary
- save version is supported
- numeric values are clamped to safe ranges
- inventory collections exist
- exactly 12 plot states are normalized
- duplicate plot indices are repaired
- unknown crop IDs are removed from mutable state
- unknown order templates are discarded
- missing active orders are regenerated
- bridge points are clamped
- tutorial values use safe defaults
- settings use safe defaults

Do not silently grant large quantities or rewards during repair.

---

## 41. Save Migration

The first release supports save version 1.

Provide a migration function even if it currently returns the original data.

Suggested shape:

```gdscript
func migrate_save_data(data: Dictionary) -> Dictionary:
    var version: int = int(data.get("save_version", 1))

    if version > CURRENT_SAVE_VERSION:
        push_error("Save file is newer than this build.")
        return {}

    return data
```

Do not build speculative migrations.

Add migrations only when the schema changes.

---

## 42. New Game Factory

Create new state through one method:

```gdscript
static func create_new_game() -> GameState
```

It must produce:

- 50 coins
- 0 reputation
- wheat unlocked
- 5 wheat seeds
- no harvested crops
- 12 plots
- first 4 plots purchased
- remaining 8 plots locked
- 0 bridge points
- tutorial at step 0
- music enabled
- sound effects enabled
- no completion reward granted

`OrderSystem` adds the initial three orders after state creation.

Do not duplicate new-game values in several files.

---

## 43. UTC Time Rules

Use:

```gdscript
int(Time.get_unix_time_from_system())
```

This value is treated as UTC Unix seconds.

Do not use:

- frame time for persistence
- local formatted date strings
- a decreasing timer as saved truth
- `Time.get_ticks_msec()` for offline progression

`Time.get_ticks_msec()` may be used for temporary UI animation timing only.

When device time is earlier than a stored planted time:

- do not create a negative countdown
- clamp displayed remaining time safely
- do not add advanced anti-cheat behavior in the first release

---

## 44. Crop Countdown Refresh

Do not create one Timer node per plot.

Use one Timer in `FarmScreen` or `Main`.

Recommended:

```text
wait_time: 1.0
one_shot: false
autostart: true
```

On timeout:

1. get current Unix time once
2. refresh visible growing plot countdown labels
3. detect views that have transitioned to ready
4. update those plot views
5. do not save solely because time passed

No state write is required when a crop becomes ready because readiness is derived.

---

## 45. Signal and Command Flow Examples

### Plant Crop

```text
Player taps empty plot
-> CropPlot emits plot_pressed
-> FarmScreen resolves selected crop
-> FarmScreen calls GameManager.plant_crop
-> GameManager calls FarmingSystem.plant_crop
-> FarmingSystem validates and updates GameState
-> GameManager saves
-> GameManager emits inventory_changed
-> GameManager emits plot_changed
-> FarmScreen refreshes plot and seed counts
-> AudioManager plays plant SFX
```

UI feedback is based on `ActionResult`.

---

### Harvest Crop

```text
Player taps ready plot
-> CropPlot emits plot_pressed
-> FarmScreen calls GameManager.harvest_crop
-> FarmingSystem validates readiness
-> FarmingSystem adds harvest quantity
-> FarmingSystem clears plot
-> GameManager saves
-> GameManager emits inventory_changed
-> GameManager emits plot_changed
-> FarmScreen refreshes
-> AudioManager plays harvest SFX
```

---

### Complete Order

```text
Player taps Deliver
-> OrderCard emits delivery_requested
-> TownBoardPanel calls GameManager.complete_order
-> OrderSystem validates all requirements
-> OrderSystem removes required crops
-> OrderSystem awards coins and reputation
-> OrderSystem removes completed order
-> ProgressionSystem reconciles unlocks
-> OrderSystem creates replacement order
-> GameManager saves
-> GameManager emits inventory_changed
-> GameManager emits coins_changed
-> GameManager emits reputation_changed
-> GameManager emits unlocks_changed when needed
-> GameManager emits orders_changed
-> UI refreshes
-> AudioManager plays completion SFX
```

All order requirements are validated before any crop is removed.

---

### Bridge Contribution

```text
Player taps Contribute
-> ContributionCard emits contribution_requested
-> BridgePanel calls GameManager.contribute_to_bridge
-> BridgeSystem validates inventory
-> BridgeSystem consumes crops
-> BridgeSystem adds restoration points
-> BridgeSystem detects completion
-> GameManager saves
-> GameManager emits inventory_changed
-> GameManager emits bridge_progress_changed
-> GameManager emits bridge_completed on first completion
-> UI refreshes bridge art and progress
```

---

## 46. AudioManager Autoload

File:

```text
res://scripts/core/audio_manager.gd
```

Responsibilities:

- maintain music playback
- play named SFX
- apply music and SFX settings
- avoid overlapping background tracks
- keep audio calls independent from game rules

Suggested API:

```gdscript
func apply_settings(settings: SettingsState) -> void
func set_music_enabled(enabled: bool) -> void
func set_sfx_enabled(enabled: bool) -> void
func play_sfx(sfx_id: StringName) -> void
func play_music() -> void
func stop_music() -> void
```

Approved SFX IDs:

```text
button_click
plant
harvest
order_complete
bridge_contribution
bridge_complete
error
```

Unknown SFX IDs should log a warning and fail safely.

Audio settings are authoritative in `GameState.settings`.

AudioManager only applies them.

---

## 47. UI State Access

UI may read:

```gdscript
GameManager.game_state
```

Only for presentation.

UI must treat the object as read-only.

UI must never do this:

```gdscript
GameManager.game_state.coins -= 5
GameManager.game_state.inventory.crops[&"wheat"] = 999
```

UI must call:

```gdscript
GameManager.buy_seeds(&"wheat", 1)
GameManager.complete_order(order_id)
```

If repeated direct state reads become error-prone, add narrow query methods.

Do not add a full view-model layer for the first release.

---

## 48. UI Refresh Strategy

Use signal-driven refresh.

Each panel connects only to relevant signals.

Examples:

```text
TopBar:
- game_ready
- coins_changed
- reputation_changed

FarmScreen:
- game_ready
- inventory_changed
- plot_changed
- unlocks_changed

StorePanel:
- game_ready
- coins_changed
- inventory_changed
- unlocks_changed

TownBoardPanel:
- game_ready
- inventory_changed
- orders_changed

BridgePanel:
- game_ready
- inventory_changed
- bridge_progress_changed
- bridge_completed

TutorialOverlay:
- game_ready
- tutorial_changed
```

Avoid rebuilding every screen after every action.

A full refresh after initial load or reset is acceptable.

---

## 49. Error Handling

### Player-facing errors

Use `ActionResult.fail()` for expected invalid actions.

Examples:

- insufficient coins
- no seeds
- locked plot
- crop still growing
- missing order crops
- missing contribution crops

Expected invalid actions should not call `push_error`.

They should produce normal UI feedback.

### Developer-facing errors

Use `push_error` for:

- duplicate static IDs
- missing required Resources
- malformed state that cannot be repaired
- save write failure
- unsupported save version
- unknown references in static content

Use `push_warning` for recoverable configuration concerns.

Do not hide errors with empty branches.

---

## 50. Atomic State Changes

Every gameplay mutation must behave atomically.

An action either:

- completes fully, or
- makes no state change

Example for order completion:

Incorrect:

1. remove wheat
2. discover carrots are missing
3. return failure

Correct:

1. validate wheat
2. validate carrots
3. validate all other requirements
4. remove all requirements
5. grant rewards

The same rule applies to:

- seed purchases
- plot purchases
- planting
- harvesting
- bridge contributions

---

## 51. Data Validation

`DataCatalog.validate_catalog()` runs during startup.

It must validate:

- exactly three approved crops exist
- crop IDs are unique
- all order IDs are unique
- all villager IDs are unique
- order crop references exist
- order villager references exist
- crop unlock levels are valid
- progression levels are ordered
- reputation thresholds are increasing
- plot indices are between 0 and 11
- plot costs are non-negative
- bridge required points equals approved product value

If static data is invalid:

- log clear errors
- avoid silent fallback to unrelated values
- keep development build diagnosis straightforward

The release build should not ship with catalog validation failures.

---

## 52. Dependency Rules

Allowed dependencies:

```text
UI -> GameManager
UI -> DataCatalog for read-only display definitions
UI -> AudioManager for presentation sounds

GameManager -> Gameplay Systems
GameManager -> GameState
GameManager -> SaveManager
GameManager -> DataCatalog
GameManager -> AudioManager

Gameplay Systems -> GameState
Gameplay Systems -> DataCatalog
Gameplay Systems -> static data classes

SaveManager -> GameState and state classes
DataCatalog -> static Resource classes
AudioManager -> audio assets and SettingsState
```

Forbidden dependencies:

```text
GameState -> UI
GameState -> Nodes
GameState -> DataCatalog
GameState -> SaveManager

SaveManager -> UI
SaveManager -> gameplay systems
SaveManager -> economy rules

Static Resources -> GameState
Static Resources -> UI
Static Resources -> save files

Gameplay Systems -> UI scenes
Gameplay Systems -> scene-tree searches

UI -> SaveManager
UI -> direct state mutation
```

---

## 53. Dependency Diagram

```mermaid
flowchart LR
    Main[Main Controller]
    Panels[UI Panels]
    Views[Reusable Views]
    GM[GameManager]
    Farm[FarmingSystem]
    Econ[EconomySystem]
    Orders[OrderSystem]
    Prog[ProgressionSystem]
    Bridge[BridgeSystem]
    State[GameState]
    Save[SaveManager]
    Catalog[DataCatalog]
    Audio[AudioManager]

    Main --> GM
    Panels --> GM
    Panels --> Catalog
    Views --> Panels

    GM --> Farm
    GM --> Econ
    GM --> Orders
    GM --> Prog
    GM --> Bridge
    GM --> State
    GM --> Save
    GM --> Catalog
    GM --> Audio

    Farm --> State
    Farm --> Catalog
    Econ --> State
    Econ --> Catalog
    Orders --> State
    Orders --> Catalog
    Prog --> State
    Prog --> Catalog
    Bridge --> State
    Bridge --> Catalog

    Save --> State
    Catalog --> Data[Static Resources]
```

No arrows should point from systems or state back to UI.

---

## 54. Mobile and Resolution Architecture

Project display settings should follow `DESIGN.md`.

Architecture requirements:

- landscape orientation
- stretch mode configured for responsive 2D UI
- one baseline reference resolution
- safe-area margins applied at root
- no mouse-hover requirement
- all controls usable through touch
- no keyboard required for normal gameplay
- no platform-specific gameplay branches unless necessary

Use `Control` nodes for UI.

Use `CanvasLayer` for overlays that must remain above the active screen.

Do not use 3D nodes.

---

## 55. Performance Constraints

The first release is small and should not require advanced optimization.

Required performance practices:

- one countdown Timer instead of one per plot
- no per-frame polling when a signal or one-second timer is sufficient
- cache node references with `@onready`
- preload frequently used scenes and Resources
- avoid loading assets repeatedly during button presses
- keep textures mobile-appropriate
- avoid large transparent images when smaller assets work
- avoid spawning and freeing primary panels repeatedly
- avoid uncontrolled signal duplication
- disconnect or guard signals when rebuilding repeated cards

Object pooling is not required.

Multithreading is not required.

Addressables are not applicable in Godot and no equivalent content system is needed.

---

## 56. Scene Instancing Rules

Repeated cards and plots should be PackedScene instances.

Approved repeated scenes:

- CropPlot
- CropStoreCard
- OrderCard
- ContributionCard
- ToastMessage

Parent panels create or bind instances.

Instances receive IDs or state through explicit setup methods.

Example:

```gdscript
func setup(order_state: ActiveOrderState) -> void:
    _order_instance_id = order_state.instance_id
    refresh(order_state)
```

Do not make child cards find their parent manager through arbitrary scene-tree paths.

---

## 57. Signal Connection Rules

Prefer scene-defined signal connections for fixed parent-child relationships.

Prefer code connections for dynamically instantiated cards.

Before connecting dynamically:

```gdscript
if not card.delivery_requested.is_connected(_on_delivery_requested):
    card.delivery_requested.connect(_on_delivery_requested)
```

Do not reconnect the same callable every refresh.

Do not use anonymous lambdas when a named handler is clearer and avoids capture issues.

---

## 58. Selected Crop State

The currently selected seed is temporary UI state.

It belongs to `FarmScreen`, not `GameState`.

Recommended field:

```gdscript
var selected_crop_id: StringName = &""
```

It is not persisted.

After a successful plant:

- keep selection active for rapid planting, unless `DESIGN.md` says otherwise
- update seed counts
- clear selection only when seeds reach zero or the player cancels

The choice must remain consistent across the Farm UI.

---

## 59. Tutorial Architecture

Tutorial progression is persistent, but highlight presentation is UI-owned.

`GameManager` owns:

- current step
- completed flag
- skipped flag
- save after step change

`TutorialController` owns:

- instruction text
- overlay visibility
- highlight placement
- temporary input blocking

Gameplay actions may notify the tutorial after success.

Example:

```text
Successful first wheat planting
-> GameManager updates farm state
-> TutorialController observes plot_changed
-> TutorialController requests advance for the expected step
-> GameManager validates expected step
-> Tutorial state advances and saves
```

Do not advance tutorial steps from unsuccessful actions.

---

## 60. Bridge Completion Reward

The product requires a completion badge or marker.

The first release does not require a separate inventory item system.

Represent the completion marker through:

```gdscript
bridge.is_completed == true
```

and, if a separate once-only presentation flag is required:

```gdscript
bridge_completion_reward_granted
```

Do not create an achievement framework.

---

## 61. Recovery from Economy Dead-End

Do not implement recovery grants unless testing confirms a real permanent dead-end.

If required, add one narrow method to `EconomySystem`:

```gdscript
func evaluate_recovery_grant(state: GameState) -> bool
```

It may grant one wheat seed only when all approved conditions are true.

Any recovery behavior must be added to `PRODUCT.md` before release.

Do not hide broad recurring free-resource generation inside load logic.

---

## 62. Logging

Use consistent prefixes:

```text
[DataCatalog]
[SaveManager]
[GameManager]
[FarmingSystem]
[EconomySystem]
[OrderSystem]
[ProgressionSystem]
[BridgeSystem]
[AudioManager]
```

Examples:

```gdscript
print("[GameManager] Game initialized.")
push_warning("[SaveManager] Primary save failed. Trying backup.")
push_error("[DataCatalog] Duplicate crop ID: wheat")
```

Do not log every frame or every countdown update.

Do not log sensitive information because the game has no user accounts.

---

## 63. Testing Seams

Systems should accept explicit state and time values.

This allows deterministic tests.

Good:

```gdscript
farming_system.plant_crop(state, 0, &"wheat", 1000)
farming_system.harvest_crop(state, 0, 1020)
```

Avoid hiding all time access inside the system.

`GameManager` obtains current time and passes it to systems.

High-priority test seams:

- new game creation
- planting validation
- harvest timing
- seed purchase arithmetic
- plot purchase requirements
- order generation eligibility
- order atomic completion
- reputation thresholds
- unlock reconciliation
- bridge contribution clamping
- JSON round trip
- malformed save defaults

---

## 64. Implementation Sequence

The architecture should be built in this order:

### Phase 1: Foundation

- project settings
- folder structure
- static data classes
- state classes
- DataCatalog
- SaveManager
- GameManager skeleton
- Main scene skeleton

### Phase 2: Farming

- CropDefinition Resources
- PlotState
- InventoryState
- FarmingSystem
- FarmBoard
- CropPlot
- SeedSelector
- crop countdown refresh

### Phase 3: Persistence

- GameState serialization
- new-game factory
- save write
- save load
- offline crop verification
- reset progress

### Phase 4: Economy and Store

- EconomySystem
- StorePanel
- CropStoreCard
- seed purchasing
- plot purchasing

### Phase 5: Orders and Progression

- Villager Resources
- Order Resources
- ActiveOrderState
- OrderSystem
- TownBoardPanel
- reputation thresholds
- unlock reconciliation

### Phase 6: Bridge

- BridgeState
- BridgeSystem
- BridgePanel
- visual milestones
- completion panel

### Phase 7: Tutorial, Audio, and Polish

- TutorialState
- TutorialOverlay
- AudioManager
- SettingsPanel
- toast feedback
- mobile layout verification

Do not build later phases before required foundation behavior works.

---

## 65. Architecture Completion Checklist

The architecture is correctly implemented when:

```text
[ ] Main.tscn is the only primary gameplay scene.
[ ] Approved autoloads exist in the correct order.
[ ] GameState is the only authoritative mutable progress object.
[ ] UI never writes save files.
[ ] UI never directly mutates GameState.
[ ] Static definitions use stable IDs.
[ ] Resources contain no player progress.
[ ] Gameplay systems are not autoloads.
[ ] GameManager owns and coordinates gameplay systems.
[ ] SaveManager contains no gameplay rules.
[ ] Crop readiness derives from UTC timestamps.
[ ] One timer refreshes visible crop countdowns.
[ ] Orders store template IDs, not copied Resource data.
[ ] Failed transactions leave state unchanged.
[ ] Successful state changes save immediately.
[ ] Signals refresh only relevant UI.
[ ] New game creation is centralized.
[ ] Save files include a version.
[ ] Primary save failure can fall back safely.
[ ] Static data is validated at startup.
[ ] No excluded feature architecture has been added.
```

---

## 66. Prohibited Architecture Changes

Do not introduce:

- a second authoritative state object
- direct save access from UI
- a generic global event bus
- a dependency injection container
- an inventory autoload
- a farm autoload
- an order autoload
- an achievement framework
- a quest framework
- a dialogue framework
- a world map manager
- a scene transition manager
- a backend abstraction
- an API client
- cloud synchronization
- an ECS framework
- object pooling without a demonstrated need
- one Timer per crop plot
- one save file per subsystem
- direct Resource references inside JSON
- mutable progress inside `.tres` files
- duplicated economy constants in UI code
- broad base classes for unrelated panels
- reflection-style method dispatch
- string-parsed command routing

Any change to these restrictions requires explicit architectural approval.

---

## 67. Final Architecture Principle

The correct architecture for this release is not the most abstract architecture.

It is the smallest architecture that:

- keeps state consistent
- makes player actions atomic
- makes saves reliable
- makes offline growth correct
- keeps UI separate from game rules
- remains understandable to a smaller coding model
- allows the game to be completed within the schedule

When uncertain, choose explicit code, stable IDs, small typed classes, and direct control flow.
