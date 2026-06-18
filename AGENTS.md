# AGENTS.md

## Project

**Project name:** Cloverstone Valley  
**Engine:** Godot 4.6.3 stable  
**Language:** Typed GDScript  
**Renderer:** Compatibility  
**Primary target:** Android  
**Secondary test target:** Windows  
**Game type:** Offline 2D farming and community-management game  
**Development constraint:** Approximately 10 total implementation hours for the first complete playable version

This file is the primary operating contract for all AI coding agents working on Cloverstone Valley.

The goal is not to build every possible farming-game feature. The goal is to deliver a small, complete, stable game with a clear gameplay loop, offline progression, persistence, progression, and a finishable community objective.

---

## Required Reading Order

Before starting any implementation task:

1. Read this `AGENTS.md`.
2. Read the current task in `TASKS.md`.
3. Read `PRODUCT.md` when product behavior, scope, economy, progression, or feature intent is relevant.
4. Read `ARCHITECTURE.md` before creating or changing scripts, scenes, resources, autoloads, save models, or system boundaries.
5. Read `DESIGN.md` before changing UI, screen layout, touch interactions, visual states, accessibility, or navigation.
6. Read `TESTING.md` before marking any task complete.
7. Inspect the existing project files related to the task before proposing or writing changes.

Do not assume a document requirement from memory when the document is available.

If two documents appear to conflict, use this priority order:

1. `AGENTS.md`
2. `PRODUCT.md`
3. `ARCHITECTURE.md`
4. `DESIGN.md`
5. `TASKS.md`
6. `TESTING.md`

Report the conflict clearly. Do not silently choose a new direction.

---

## Core Working Rules

### One Task at a Time

Work only on the current task from `TASKS.md`.

Do not begin the next task automatically.

Do not add unrelated improvements while completing the current task.

Do not expand scope because another feature seems useful.

When the current task is complete:

1. Verify every acceptance criterion.
2. Run the relevant tests.
3. Check the Godot debugger for errors and warnings.
4. Update the task status and notes in `TASKS.md`.
5. Stop.

### Inspect Before Editing

Before modifying code or scenes:

- Search for existing implementations.
- Identify related scripts, scenes, resources, signals, and autoloads.
- Confirm that a similar manager, service, model, or UI component does not already exist.
- Prefer extending the current design over creating a parallel implementation.

Never create duplicate systems such as a second inventory manager, save manager, game manager, or progression service.

### Make the Smallest Valid Change

Prefer the smallest change that fully satisfies the task.

Do not perform broad refactoring unless the task explicitly requires it or the existing code prevents a correct implementation.

When refactoring is necessary:

- Keep behavior unchanged unless the task says otherwise.
- Keep the refactor limited to directly related files.
- Explain why the refactor is required.
- Verify all affected behavior afterward.

---

## Hard Scope Boundaries

The first complete version includes only the features defined in `PRODUCT.md`.

Unless explicitly added to the approved scope, do not implement:

- Character movement
- Player avatars
- Animals
- Barns
- Crafting machines
- Recipes
- Decorations
- Terrain editing
- Free-form building placement
- Weather
- Seasons
- Day and night cycles
- Festivals
- Dialogue trees
- NPC schedules
- Relationship simulation
- Multiplayer
- Social features
- Cloud saves
- Remote services
- Analytics
- Advertisements
- In-app purchases
- Premium currency
- Daily rewards
- Push notifications
- Procedural maps
- Multiple farms
- Multiple community restoration projects
- Mod support
- Localization frameworks
- Addressable or downloadable content systems

Do not create placeholder architecture for excluded features.

Future-proof only where it is low-cost and does not complicate the current build.

---

## Godot Project Rules

### Engine and Language

- Use Godot 4.6.3 stable APIs.
- Use typed GDScript.
- Do not introduce C#.
- Do not use deprecated Godot 3 syntax or APIs.
- Do not install addons or plugins without explicit approval.
- Do not change the renderer from Compatibility.
- Do not add third-party frameworks when built-in Godot features are sufficient.

### GDScript Standards

Use static typing wherever practical.

Preferred:

```gdscript
var coins: int = 0
var crop_id: StringName
var active_orders: Array[ActiveOrder] = []
```

Avoid untyped variables when the type is known.

Use:

- `class_name` for reusable domain types when appropriate
- `@export` for editor-configurable values
- `@onready` for node references initialized from the scene tree
- signals for communication between loosely coupled systems
- enums or typed constants for stable state values
- early returns to reduce nested conditionals
- descriptive names instead of abbreviations

Avoid:

- large untyped dictionaries for core game state
- string-based state logic when an enum or typed object is clearer
- hard-coded node paths repeated across scripts
- direct scene-tree searches from unrelated systems
- hidden side effects inside getter methods
- deeply nested conditional logic
- scripts that combine unrelated responsibilities

### Naming Conventions

Use Godot conventions consistently:

```text
Files and folders: snake_case
Scripts: snake_case.gd
Scenes: PascalCase.tscn
Classes: PascalCase
Variables and functions: snake_case
Constants: UPPER_SNAKE_CASE
Signals: snake_case
Private helper methods: _snake_case
```

Examples:

```text
crop_plot.gd
CropPlot.tscn
class_name CropDefinition
func plant_crop(...)
signal crop_harvested(...)
const SAVE_VERSION: int = 1
```

### Scene Rules

- Use reusable scenes for repeated components.
- Prefer `Control` containers for UI layout.
- Use anchors and containers instead of hard-coded pixel positioning.
- Keep scene trees readable and shallow where practical.
- Do not place all game logic directly in `Main.tscn`.
- Do not make manual bulk edits to `.tscn` files unless necessary.
- Prefer editing scenes through focused changes that preserve existing node names and references.
- Do not rename nodes referenced by scripts without updating and verifying every reference.
- Do not remove serialized or exported fields without handling the impact.

### Autoload Rules

Autoloads are allowed only for true application-wide services.

Approved categories may include:

- game coordination
- save and load
- inventory
- progression
- audio

Before creating a new autoload:

1. Confirm the responsibility cannot reasonably belong to an existing service.
2. Confirm the service must exist across the full application lifetime.
3. Add it to `ARCHITECTURE.md`.
4. Avoid direct UI references from the autoload.

Do not use autoloads as a shortcut for every shared object.

---

## Architecture Boundaries

Follow these responsibility boundaries:

### UI Scenes and UI Controllers

UI code may:

- display state
- collect player input
- validate immediate presentation concerns
- call gameplay services or managers
- react to signals
- show feedback, errors, confirmations, and disabled states

UI code must not:

- write save files directly
- independently calculate economy rules
- independently grant rewards
- modify unrelated systems
- duplicate progression logic
- own persistent game state

### Gameplay Managers and Services

Gameplay systems may:

- enforce rules
- validate actions
- update runtime state
- emit domain signals
- request saves after successful state changes
- coordinate farming, orders, economy, progression, and restoration

Gameplay systems must not:

- depend on specific UI node paths
- own visual animation details
- directly manipulate unrelated scene presentation

### Resources

Godot `Resource` objects should contain static definitions such as:

- crop definitions
- order templates
- villager definitions
- progression thresholds
- unlock definitions

Resources must not contain mutable player progress.

### Runtime State

Runtime state should contain:

- player currency
- inventory quantities
- crop plot state
- active orders
- reputation
- unlocked content
- bridge restoration progress
- tutorial progress
- settings

Runtime state must not directly reference scene nodes.

### Save System

The save system may:

- serialize player state
- deserialize player state
- validate save format and version
- recover from missing or malformed save data
- write safely to `user://`

The save system must not:

- decide gameplay rewards
- generate orders
- calculate crop yields
- directly control UI
- silently discard valid progress

---

## Farming Rules

Each crop plot must have a clear state:

- locked
- empty
- growing
- ready

Do not add watering, fertilizing, crop failure, weeds, soil quality, or tool durability.

When planting:

1. Confirm the plot is unlocked.
2. Confirm the plot is empty.
3. Confirm the crop is unlocked.
4. Confirm the player owns at least one matching seed.
5. Consume exactly one seed.
6. Store the crop identifier.
7. Store the planted time in UTC.
8. Store or calculate the ready time in UTC.
9. update the visual state.
10. Save immediately.

When harvesting:

1. Confirm the plot is ready.
2. Grant the defined harvest quantity exactly once.
3. Clear the crop state.
4. Return the plot to empty.
5. Update inventory and UI.
6. Play feedback.
7. Save immediately.

Never use a countdown value as the only persisted crop timer.

Use absolute UTC timestamps so crops can finish while the game is closed.

---

## Inventory and Economy Rules

- Inventory quantities must never be negative.
- Coin balance must never become negative through a valid action.
- Every purchase must validate affordability before changing state.
- Every order delivery must validate required inventory before consuming items.
- Every bridge contribution must validate required inventory before consuming items.
- State changes must be atomic from the player's perspective.
- Rewards must be granted exactly once.
- Failed actions must not partially modify state.

Do not place economy constants directly in UI scripts.

Use approved data definitions or centralized rules.

---

## Orders and Progression Rules

- Generate orders only from unlocked crops.
- Never generate an impossible order.
- Do not allow all active orders to require unavailable content.
- Order completion must consume the required inventory exactly once.
- Coin and reputation rewards must be granted exactly once.
- Completed orders must be replaced according to the approved product rules.
- Active orders must persist through save and load.

Progression unlocks must:

- use the thresholds defined in approved data
- be deterministic
- remain unlocked after saving and loading
- avoid duplicate unlock rewards
- refresh affected UI and available content

---

## Save and Offline Progress Rules

Use `user://` for save data.

The save system must support:

- first launch with no save file
- normal save and load
- application pause or focus loss
- application shutdown where supported
- malformed or incomplete save data
- save-version tracking
- safe defaults
- reset progress from settings

Save immediately after meaningful state changes, including:

- planting
- harvesting
- buying seeds
- buying plots
- completing orders
- gaining reputation
- unlocking content
- contributing to the bridge
- completing the bridge
- changing persistent settings
- completing or skipping tutorial steps

Do not save every frame.

Do not trust device time beyond what is necessary for offline crop completion. Advanced anti-cheat and clock-tampering detection are outside the first release scope.

---

## UI and Mobile Rules

- Design for touch first.
- Use landscape orientation unless `DESIGN.md` explicitly changes it.
- Use responsive containers and anchors.
- Respect mobile safe areas.
- Use readable text at phone resolution.
- Use sufficiently large touch targets.
- Provide clear pressed, disabled, locked, growing, ready, and selected states.
- Do not rely on hover behavior.
- Do not require keyboard input for normal gameplay.
- Keep primary actions reachable and visually distinct.
- Avoid unnecessary animation that slows interaction.
- Ensure the game remains understandable with placeholder art.

Use `TextureButton`, `Button`, `PanelContainer`, `MarginContainer`, `VBoxContainer`, `HBoxContainer`, `GridContainer`, and other standard Godot UI nodes where appropriate.

---

## Error Handling

Player-facing invalid actions should fail safely and provide clear feedback.

Examples:

- not enough coins
- no seeds available
- crop is still growing
- plot is locked
- required inventory is missing
- feature is not yet unlocked

Developer-facing failures should:

- produce a clear error or warning
- avoid corrupting state
- avoid continuing with partially valid data
- include enough context to diagnose the problem

Do not use empty exception-style handling or silent failure patterns.

Do not claim a task works if the debugger contains related errors.

---

## Testing and Verification

Before marking a task complete:

1. Re-read the task acceptance criteria.
2. Run the project.
3. Exercise the changed behavior manually.
4. Test at least one valid path.
5. Test at least one invalid or boundary path.
6. Confirm no new debugger errors.
7. Confirm no related warnings remain unexplained.
8. Confirm save and load if persistent state changed.
9. Confirm existing adjacent behavior still works.
10. Update `TASKS.md`.

For logic-heavy code, prefer small testable functions.

Prioritize tests for:

- crop-time calculations
- inventory validation
- purchase validation
- order eligibility
- order rewards
- reputation thresholds
- unlock logic
- bridge contributions
- save serialization
- save migration or defaults

Do not build an elaborate testing framework unless explicitly requested.

---

## Task Status Rules

Use these statuses in `TASKS.md`:

```text
Not Started
In Progress
Blocked
Ready for Review
Complete
```

A task may be marked `Complete` only when:

- implementation is present
- acceptance criteria are satisfied
- relevant tests pass
- no related debugger errors remain
- documentation is updated when required
- no placeholder behavior remains in the completed path

If a task is blocked:

- mark it `Blocked`
- state the exact blocker
- state what was attempted
- state the smallest action needed to unblock it
- do not fabricate completion

---

## Prohibited Agent Behavior

Do not:

- redesign the game without instruction
- rewrite the project from scratch
- replace working code because another pattern is preferred
- create duplicate managers or state models
- install addons without approval
- change engine versions
- switch to C#
- change the renderer
- introduce networking
- introduce cloud dependencies
- add monetization SDKs
- add excluded features
- ignore acceptance criteria
- mark unfinished work complete
- leave empty methods or fake implementations
- add TODO comments instead of completing required behavior
- suppress errors instead of fixing them
- change unrelated files
- perform large cosmetic refactors during feature work
- manually regenerate the full project file
- invent missing product requirements when a safe minimal interpretation is available
- continue to another task after finishing the requested one

---

## Decision Rules

When several implementation options are valid, choose the option that:

1. is easiest to understand
2. uses built-in Godot features
3. adds the fewest dependencies
4. produces the least code
5. is easiest to test
6. is easiest for another small model to continue
7. protects the 10-hour schedule
8. preserves future maintainability without speculative architecture

When uncertain, prefer a direct and explicit solution over a clever abstraction.

---

## Completion Standard

The first version is considered complete only when the player can:

- start a new game
- complete or skip the tutorial
- buy seeds
- plant crops
- close and reopen the game while crops continue growing
- harvest crops
- complete valid villager orders
- earn coins and reputation
- unlock crops or plots through progression
- contribute crops to Cloverstone Bridge
- complete the bridge restoration objective
- retain all meaningful progress after restarting
- reset progress from settings
- play the Android build without editor-only dependencies

The player must not be able to reach a permanent dead-end through normal play.

---

## Final Agent Checklist

Before ending any implementation session, confirm:

```text
[ ] I worked only on the requested task.
[ ] I inspected existing related code and scenes first.
[ ] I did not add excluded features.
[ ] I did not create a duplicate system.
[ ] I used typed GDScript.
[ ] I followed the documented architecture.
[ ] I handled invalid actions safely.
[ ] I saved after persistent state changes.
[ ] I tested the valid path.
[ ] I tested a boundary or failure path.
[ ] I checked the Godot debugger.
[ ] I updated TASKS.md.
[ ] I stopped after the current task.
```
