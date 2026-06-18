# TASKS.md

## 1. Document Purpose

This document is the authoritative implementation backlog for **Cloverstone Valley: First Harvest**.

It converts the approved requirements from:

- `AGENTS.md`
- `PRODUCT.md`
- `ARCHITECTURE.md`
- `DESIGN.md`
- `TESTING.md`

into small, ordered, testable development tasks.

OpenCode and all coding agents must:

1. work on one task at a time
2. respect task dependencies
3. inspect existing files before editing
4. complete every acceptance criterion
5. run the listed verification steps
6. update task status and notes
7. stop before starting another task

Do not add new tasks for excluded features.

---

## 2. Project Goal

Deliver a complete, playable, offline 2D farming and community-management game in approximately 10 implementation hours.

The game is complete when the player can:

- start a new game
- complete or skip the tutorial
- buy seeds
- plant crops
- close and reopen the game while crops continue growing
- harvest crops
- complete villager orders
- earn coins and reputation
- unlock crops and plots
- contribute crops to Cloverstone Bridge
- complete the bridge restoration
- continue playing after completion
- retain progress after restarting
- reset progress
- run the Android build on a physical device

---

## 3. Status Values

Use only these statuses:

```text
Not Started
In Progress
Blocked
Ready for Review
Complete
```

A task may be marked `Complete` only when:

- implementation exists
- every acceptance criterion passes
- required verification is complete
- no related debugger errors remain
- no fake or placeholder behavior remains in the completed path
- task notes are updated

---

## 4. Priority Values

```text
P0: Required for a playable release
P1: Required for a complete first release
P2: Polish that may be cut if schedule is at risk
```

No P2 task may begin while a P0 or P1 task remains incomplete.

---

## 5. Time Budget

The target implementation budget is 10 hours.

Recommended phase budget:

| Phase | Target Time |
|---|---:|
| Phase 0. Project setup | 30 minutes |
| Phase 1. Data and state foundation | 60 minutes |
| Phase 2. Farming loop | 90 minutes |
| Phase 3. Save and offline progression | 75 minutes |
| Phase 4. Store and economy | 60 minutes |
| Phase 5. Orders and reputation | 90 minutes |
| Phase 6. Bridge objective | 60 minutes |
| Phase 7. Tutorial, settings, and feedback | 60 minutes |
| Phase 8. Mobile integration and stabilization | 75 minutes |
| Final reserve | 60 minutes |
| Total | 10 hours |

These are control limits, not promises.

If a phase exceeds its budget, apply the scope-cut rules in Section 12 before continuing.

---

## 6. Critical Path

The critical path is:

```text
SETUP
-> static data
-> runtime state
-> farming
-> save/load
-> economy
-> orders
-> progression
-> bridge
-> tutorial
-> Android build
```

The following must work before visual polish:

- new game state
- plant
- offline grow
- harvest
- save/load
- buy seeds
- complete orders
- gain reputation
- unlock crops
- contribute to bridge
- complete bridge

---

## 7. Task Execution Template

Every task follows this structure:

```text
Task ID
Title
Status
Priority
Timebox
Dependencies
Objective
Files likely involved
Requirements
Acceptance criteria
Verification
Notes
```

When a task begins:

- change status to `In Progress`
- record start notes if needed

When a task is blocked:

- change status to `Blocked`
- document the exact blocker
- document what was attempted
- document the smallest action needed to continue

When a task is complete:

- change status to `Complete`
- record files changed
- record verification performed
- record any approved limitation

---

# PHASE 0. PROJECT SETUP

## SETUP-001: Verify Godot project baseline

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 10 minutes  
**Dependencies:** None

### Objective

Confirm that the project uses the approved Godot version and rendering configuration.

### Files likely involved

```text
project.godot
```

### Requirements

- Project opens in Godot 4.6.3 stable.
- Renderer is Compatibility.
- Project uses typed GDScript.
- No C# project files exist.
- No third-party addons are installed.
- Main project directory is under Git source control.

### Acceptance Criteria

- Godot opens the project without import failure.
- The project runs an empty or temporary scene.
- The debugger contains no startup errors.
- Compatibility renderer is active.
- No excluded plugin or framework is present.

### Verification

1. Open the project.
2. Run the current scene.
3. Check the debugger.
4. Inspect `project.godot`.
5. Confirm source control sees the project files.

### Notes

Not started.

---

## SETUP-002: Configure display and mobile settings

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 10 minutes  
**Dependencies:** SETUP-001

### Objective

Configure the project for landscape mobile UI.

### Files likely involved

```text
project.godot
```

### Requirements

- Reference resolution is 1920 x 1080.
- Stretch mode is `canvas_items`.
- Stretch aspect is `expand`.
- Handheld orientation is landscape.
- Main background color is set to a neutral temporary color.
- Input supports mouse and touch.

### Acceptance Criteria

- Project runs at 1920 x 1080.
- Resizing the desktop window does not destroy aspect handling.
- Landscape orientation is configured for Android.
- Basic button input works with mouse.

### Verification

1. Run at 1920 x 1080.
2. Run at 1280 x 720.
3. Test a wide desktop window.
4. Confirm project settings.

### Notes

Not started.

---

## SETUP-003: Create approved folder structure

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 10 minutes  
**Dependencies:** SETUP-001

### Objective

Create only the directories needed for the first release.

### Files likely involved

```text
assets/
data/
scenes/
scripts/
tests/
```

### Requirements

Create the folder structure defined in `ARCHITECTURE.md`.

Do not create empty placeholder scripts.

Do not create folders for excluded features.

### Acceptance Criteria

- Required folders exist.
- Folder names use snake_case.
- No duplicate folders exist.
- No excluded-feature folders exist.

### Verification

Inspect the FileSystem panel and Git changes.

### Notes

Not started.

---

# PHASE 1. DATA AND STATE FOUNDATION

## DATA-001: Create crop definition Resource class

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 10 minutes  
**Dependencies:** SETUP-003

### Objective

Create the typed Resource used for static crop definitions.

### Files likely involved

```text
scripts/data/crop_definition.gd
```

### Requirements

Create `CropDefinition` with:

- crop ID
- display name
- seed cost
- grow seconds
- harvest quantity
- base value
- unlock level
- icon
- growing texture
- ready texture

Use typed exported properties.

### Acceptance Criteria

- Script parses without errors.
- Resource can be created in the editor.
- Invalid default values are not used for approved crops.
- Class name is available globally.

### Verification

1. Create a temporary Resource instance.
2. Assign sample values.
3. Reload the project.
4. Confirm no parser errors.

### Notes

Not started.

---

## DATA-002: Create crop Resource assets

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 10 minutes  
**Dependencies:** DATA-001

### Objective

Create static definitions for wheat, carrot, and strawberry.

### Files likely involved

```text
data/crops/wheat.tres
data/crops/carrot.tres
data/crops/strawberry.tres
```

### Requirements

Use the exact product values:

```text
Wheat:
seed cost 2
grow time 20
harvest quantity 2
base value 2
unlock level 1

Carrot:
seed cost 5
grow time 60
harvest quantity 2
base value 5
unlock level 2

Strawberry:
seed cost 10
grow time 180
harvest quantity 3
base value 6
unlock level 4
```

Use stable IDs:

```text
wheat
carrot
strawberry
```

Placeholder textures may be null during this task.

### Acceptance Criteria

- All three Resources load.
- IDs are unique.
- Values match `PRODUCT.md`.
- No game logic duplicates these values.

### Verification

Load each Resource from a temporary script and print its approved values once.

### Notes

Not started.

---

## STATE-001: Create InventoryState

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 15 minutes  
**Dependencies:** SETUP-003

### Objective

Create the authoritative typed inventory state.

### Files likely involved

```text
scripts/state/inventory_state.gd
```

### Requirements

Support:

- seed quantities by crop ID
- harvested crop quantities by crop ID
- add
- validated remove
- quantity query
- `to_dict`
- `from_dict`

Reject invalid quantities.

Never permit negative values.

### Acceptance Criteria

- Adding seeds and crops works.
- Valid removal works.
- Excess removal returns false and changes nothing.
- JSON-safe dictionary conversion works.
- Missing keys load as zero.

### Verification

Test:

```text
add 5 wheat seeds
remove 1
attempt to remove 10
serialize
deserialize
compare values
```

### Notes

Not started.

---

## STATE-002: Create PlotState

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 15 minutes  
**Dependencies:** SETUP-003

### Objective

Represent one farm plot and derive its current status.

### Files likely involved

```text
scripts/state/plot_state.gd
```

### Requirements

Support:

- plot index
- purchased flag
- crop ID
- planted UTC timestamp
- ready UTC timestamp
- locked, empty, growing, and ready states
- `clear_crop`
- `to_dict`
- `from_dict`

Do not persist the derived status enum.

### Acceptance Criteria

- Unpurchased plot returns Locked.
- Purchased plot without crop returns Empty.
- Crop with future ready time returns Growing.
- Crop with elapsed ready time returns Ready.
- `clear_crop` returns plot to Empty.
- Round-trip serialization works.

### Verification

Use fixed Unix times to test every state.

### Notes

Not started.

---

## STATE-003: Create remaining state classes

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** STATE-001, STATE-002

### Objective

Create the remaining typed save-state classes.

### Files likely involved

```text
scripts/state/active_order_state.gd
scripts/state/bridge_state.gd
scripts/state/tutorial_state.gd
scripts/state/settings_state.gd
```

### Requirements

Create:

- `ActiveOrderState`
- `BridgeState`
- `TutorialState`
- `SettingsState`

Every class supports `to_dict` and `from_dict`.

Bridge points clamp from 0 to 100.

### Acceptance Criteria

- Every script parses.
- Every class serializes and deserializes.
- Missing keys use safe defaults.
- Bridge visual stage returns 0 through 4.
- Tutorial and settings defaults match the approved product.

### Verification

Round-trip each state class.

### Notes

Not started.

---

## STATE-004: Create GameState and new-game factory

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** STATE-001, STATE-002, STATE-003

### Objective

Create the single authoritative runtime state and one centralized new-game factory.

### Files likely involved

```text
scripts/state/game_state.gd
```

### Requirements

New game includes:

- save version 1
- 50 coins
- 0 reputation
- wheat unlocked
- 5 wheat seeds
- no harvested crops
- 12 plots
- plots 0 through 3 purchased
- plots 4 through 11 locked
- empty active orders
- 0 bridge points
- incomplete tutorial
- music enabled
- SFX enabled

Support full `to_dict` and `from_dict`.

### Acceptance Criteria

- New game values match `PRODUCT.md`.
- Exactly 12 plots exist.
- Exactly 4 plots are purchased.
- State serializes and reloads without data loss.
- Runtime state contains no Node or Resource references.

### Verification

Create new state, serialize, deserialize, and compare all required values.

### Notes

Not started.

---

## CORE-001: Create DataCatalog

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** DATA-002

### Objective

Create read-only access to static game data.

### Files likely involved

```text
scripts/core/data_catalog.gd
project.godot
```

### Requirements

- Configure as first autoload.
- Load all three crop Resources.
- Expose typed crop lookup.
- Validate duplicate and missing crop IDs.
- Provide `get_all_crops`.
- Log clear data errors.

Order, villager, and progression data may be added in later tasks.

### Acceptance Criteria

- `DataCatalog.get_crop(&"wheat")` returns wheat.
- Unknown crop returns null and logs appropriately.
- All three crops are returned exactly once.
- No player state is stored.

### Verification

Run a temporary startup query and check debugger output.

### Notes

Not started.

---

# PHASE 2. FARMING LOOP

## CORE-002: Create ActionResult

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 5 minutes  
**Dependencies:** SETUP-003

### Objective

Provide a consistent success and failure result for game commands.

### Files likely involved

```text
scripts/core/action_result.gd
```

### Requirements

Support:

- success flag
- code
- message
- static success factory
- static failure factory

### Acceptance Criteria

- Success result uses `success == true`.
- Failure result uses `success == false`.
- Failure code is a `StringName`.
- Script parses without error.

### Verification

Create one success and one failure result.

### Notes

Not started.

---

## FARM-001: Create FarmingSystem

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 25 minutes  
**Dependencies:** CORE-001, CORE-002, STATE-004

### Objective

Implement planting and harvesting rules without UI.

### Files likely involved

```text
scripts/systems/farming_system.gd
```

### Requirements

Planting must validate:

- plot index
- purchased plot
- empty plot
- valid crop
- unlocked crop
- at least one seed

Planting must:

- consume exactly one seed
- store crop ID
- store planted Unix time
- calculate ready Unix time
- make no partial change on failure

Harvesting must validate:

- plot index
- ready state
- valid crop definition

Harvesting must:

- add harvest quantity
- clear crop
- grant reward once

### Acceptance Criteria

- Wheat can be planted in purchased empty plot.
- One wheat seed is consumed.
- Ready time equals planted time plus 20 seconds.
- Locked plot cannot be planted.
- Empty seed inventory prevents planting.
- Growing crop cannot be harvested.
- Ready wheat grants exactly 2 wheat.
- Second harvest attempt fails without reward.

### Verification

Use fixed Unix timestamps to run all acceptance cases.

### Notes

Not started.

---

## CORE-003: Create GameManager foundation

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** CORE-001, CORE-002, FARM-001, STATE-004

### Objective

Create the central coordinator and expose farming commands.

### Files likely involved

```text
scripts/core/game_manager.gd
project.godot
```

### Requirements

- Configure as the final autoload.
- Own one `GameState`.
- Own `FarmingSystem`.
- Provide temporary new-game initialization.
- Expose `plant_crop`.
- Expose `harvest_crop`.
- Emit:
  - `game_ready`
  - `state_changed`
  - `inventory_changed`
  - `plot_changed`
  - `action_failed`
- Use current Unix time.
- Do not write saves yet.

### Acceptance Criteria

- GameManager initializes a valid new game.
- Planting through GameManager works.
- Harvesting through GameManager works.
- Failed commands emit failure.
- UI is not referenced.

### Verification

Call commands from a temporary test scene.

### Notes

Not started.

---

## UI-001: Create Main scene skeleton

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** SETUP-002, CORE-003

### Objective

Create the persistent primary scene with safe layout and panel placeholders.

### Files likely involved

```text
scenes/main/Main.tscn
scripts/ui/main_controller.gd
project.godot
```

### Requirements

Create:

- root Control
- background
- safe-area MarginContainer
- top bar placeholder
- screen host
- Farm screen placeholder
- Store placeholder
- Town Board placeholder
- Bridge placeholder
- bottom navigation placeholder
- overlay CanvasLayer
- one UI refresh Timer

Set `Main.tscn` as the main scene.

### Acceptance Criteria

- Main scene runs.
- Root fills viewport.
- Safe margins exist.
- Farm placeholder is visible.
- Other primary placeholders are hidden.
- No debugger errors.

### Verification

Run at 1920 x 1080 and 1280 x 720.

### Notes

Not started.

---

## UI-002: Create CropPlot scene

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** UI-001, STATE-002

### Objective

Create one reusable plot view with all required visual states.

### Files likely involved

```text
scenes/farm/CropPlot.tscn
scripts/ui/crop_plot_view.gd
```

### Requirements

Display:

- locked
- empty
- growing
- ready

Include:

- soil visual
- crop visual
- lock icon or text
- timer label
- Ready badge
- cost or requirement label

Emit:

```gdscript
signal plot_pressed(plot_index: int)
```

### Acceptance Criteria

- Each state can be displayed through one setup or refresh method.
- Locked state cannot appear active.
- Ready state is obvious.
- Tap emits the correct index.
- View does not mutate GameState.

### Verification

Create a temporary scene showing all four states.

### Notes

Not started.

---

## UI-003: Create FarmBoard with 12 plots

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** UI-002, CORE-003

### Objective

Display all 12 plots in a 4 by 3 grid.

### Files likely involved

```text
scenes/farm/FarmBoard.tscn
scripts/ui/farm_board.gd
```

### Requirements

- Use `GridContainer`.
- Four columns.
- Twelve `CropPlot` instances.
- Map plot index to view.
- Refresh all plots from GameState.
- Refresh one plot after `plot_changed`.
- Forward plot presses to Farm screen.

### Acceptance Criteria

- Exactly 12 plots appear.
- Plot indices 0 through 11 are unique.
- First 4 appear empty.
- Remaining 8 appear locked.
- Layout fits 1280 x 720.
- No scrolling is required.

### Verification

Run FarmBoard at supported resolutions.

### Notes

Not started.

---

## UI-004: Create SeedSelector

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** CORE-001, CORE-003

### Objective

Allow the player to select wheat, carrot, or strawberry for planting.

### Files likely involved

```text
scenes/ui/SeedSelector.tscn
scripts/ui/seed_selector.gd
```

### Requirements

Each crop button displays:

- crop name
- seed count
- selected state
- lock state

Include Clear selection.

Selection is temporary and not saved.

### Acceptance Criteria

- Wheat is selectable at new game.
- Carrot and strawberry appear locked.
- Selected crop is visually distinct.
- Clear removes selection.
- Zero-seed state provides clear feedback.
- Selector does not mutate inventory.

### Verification

Test selection, clear, locked tap, and zero seeds.

### Notes

Not started.

---

## UI-005: Connect Farm screen planting and harvesting

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 25 minutes  
**Dependencies:** UI-003, UI-004, CORE-003

### Objective

Complete the visible farming loop.

### Files likely involved

```text
scenes/farm/FarmScreen.tscn
scripts/ui/farm_screen.gd
scenes/main/Main.tscn
```

### Requirements

- Display FarmBoard and SeedSelector.
- Empty plot with selected crop calls `GameManager.plant_crop`.
- Growing plot shows remaining time.
- Ready plot calls `GameManager.harvest_crop`.
- Locked plot shows requirement or future purchase message.
- One Timer refreshes countdown labels each second.
- Keep crop selected after planting until seed count reaches zero.

### Acceptance Criteria

- Player can select wheat and plant it.
- Seed count updates.
- Countdown updates.
- Plot becomes Ready after 20 seconds.
- Player can harvest.
- Crop inventory updates.
- Plot returns to Empty.
- No plot-specific Timer exists.

### Verification

Complete the full wheat plant-to-harvest loop twice.

### Notes

Not started.

---

# PHASE 3. SAVE AND OFFLINE PROGRESSION

## SAVE-001: Create SaveManager write path

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** STATE-004

### Objective

Write versioned JSON save data safely.

### Files likely involved

```text
scripts/core/save_manager.gd
project.godot
```

### Requirements

- Configure after DataCatalog.
- Save to `user://cloverstone_valley_save.json`.
- Use temporary file.
- Preserve one backup when practical.
- Serialize full GameState.
- Include save version.
- Report failure.
- Do not contain gameplay rules.

### Acceptance Criteria

- New GameState writes successfully.
- JSON is valid.
- Save contains all required top-level sections.
- Failed write does not crash.
- SaveManager does not reference UI.

### Verification

Write a save, inspect it, parse it again.

### Notes

Not started.

---

## SAVE-002: Create SaveManager load and recovery path

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 25 minutes  
**Dependencies:** SAVE-001

### Objective

Load primary save, recover from backup, or create a new game safely.

### Files likely involved

```text
scripts/core/save_manager.gd
scripts/state/game_state.gd
```

### Requirements

- Load primary save.
- Fall back to backup.
- Parse JSON.
- Validate supported save version.
- Normalize missing values.
- Restore exactly 12 plots.
- Clamp invalid numeric values.
- Return failure cleanly when unrecoverable.

### Acceptance Criteria

- Valid save loads.
- Missing save returns no-state result without crash.
- Malformed primary can fall back to backup.
- Negative coins load as zero.
- Missing settings use defaults.
- Unknown crop state does not crash.

### Verification

Test valid, missing, malformed, and partial save files.

### Notes

Not started.

---

## SAVE-003: Integrate persistence into GameManager

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** SAVE-002, CORE-003

### Objective

Load state at startup and save after every farming mutation.

### Files likely involved

```text
scripts/core/game_manager.gd
scripts/ui/main_controller.gd
```

### Requirements

Initialization:

- load valid save
- otherwise create new game
- emit `game_ready`
- emit `state_changed`

Save after:

- planting
- harvesting

Save on application pause or focus loss when practical.

### Acceptance Criteria

- Planting survives application restart.
- Harvested inventory survives restart.
- Game starts correctly with no save.
- Failed save reports error.
- UI does not call SaveManager directly.

### Verification

1. Plant wheat.
2. Close game.
3. Reopen.
4. Confirm crop remains.
5. Harvest.
6. Reopen.
7. Confirm harvested inventory remains.

### Notes

Not started.

---

## SAVE-004: Verify offline crop progression

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 10 minutes  
**Dependencies:** SAVE-003, UI-005

### Objective

Confirm crops become ready while the game is closed.

### Files likely involved

```text
scripts/state/plot_state.gd
scripts/systems/farming_system.gd
scripts/ui/farm_screen.gd
```

### Requirements

- Ready state derives from saved UTC timestamp.
- No active countdown is required while closed.
- Negative remaining time never appears.
- No duplicate harvest reward occurs.

### Acceptance Criteria

- Plant wheat.
- Close before 20 seconds.
- Wait until after ready time.
- Reopen.
- Plot appears Ready.
- Harvest grants exactly 2 wheat.

### Verification

Perform the physical close-and-reopen test.

### Notes

Not started.

---

## SAVE-005: Implement reset progress

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 15 minutes  
**Dependencies:** SAVE-003

### Objective

Allow a confirmed full reset to a clean new game.

### Files likely involved

```text
scripts/core/save_manager.gd
scripts/core/game_manager.gd
```

### Requirements

- Delete primary, temporary, and backup saves.
- Create clean new GameState.
- Emit `game_reset`.
- Emit `state_changed`.
- Save clean state.
- Do not reset without explicit confirmation from UI.

### Acceptance Criteria

- Reset returns to 50 coins and 5 wheat seeds.
- Plots return to starting state.
- Inventory clears.
- Reputation clears.
- Bridge clears.
- Reset survives restart.

### Verification

Create progress, reset, restart, verify clean state.

### Notes

Not started.

---

# PHASE 4. STORE AND ECONOMY

## DATA-003: Create progression definition

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 15 minutes  
**Dependencies:** CORE-001

### Objective

Create static reputation thresholds and plot costs.

### Files likely involved

```text
scripts/data/progression_definition.gd
data/progression/progression_definition.tres
scripts/core/data_catalog.gd
```

### Requirements

Configure levels:

```text
Level 1: 0
Level 2: 5
Level 3: 12
Level 4: 22
Level 5: 35
Level 6: 50
```

Configure plot costs:

```text
plots 4 and 5: 25
plots 6 and 7: 50
plots 8 through 11: 100
```

Use zero-based plot indices.

### Acceptance Criteria

- Progression Resource loads.
- Thresholds are ordered.
- Plot costs match `PRODUCT.md`.
- DataCatalog exposes the definition.

### Verification

Query each level and plot cost.

### Notes

Not started.

---

## PROG-001: Create ProgressionSystem

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** DATA-003, STATE-004

### Objective

Derive reputation level and unlock crops or plots.

### Files likely involved

```text
scripts/systems/progression_system.gd
```

### Requirements

Support:

- derive level from reputation
- check crop unlock
- reconcile crop unlock IDs
- check plot availability
- get plot cost

Unlock rules:

- wheat at level 1
- carrot at level 2
- plots 4 and 5 at level 3
- strawberry at level 4
- plots 6 and 7 at level 5
- plots 8 through 11 at level 6

### Acceptance Criteria

- Reputation 0 returns level 1.
- Reputation 5 returns level 2.
- Reputation 22 returns level 4.
- Carrot unlocks once.
- Strawberry unlocks once.
- Existing unlocks never disappear.

### Verification

Test every threshold boundary.

### Notes

Not started.

---

## ECON-001: Create EconomySystem

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** PROG-001, CORE-002

### Objective

Implement seed and plot purchases as atomic actions.

### Files likely involved

```text
scripts/systems/economy_system.gd
```

### Requirements

Seed purchase:

- validate crop
- validate unlocked
- validate positive quantity
- calculate exact total
- validate coins
- subtract coins
- add seeds

Plot purchase:

- validate index
- validate not purchased
- validate level
- validate cost
- validate coins
- subtract coins
- mark purchased

### Acceptance Criteria

- Buying one wheat seed costs 2 coins.
- Buying five wheat seeds costs 10 coins.
- Insufficient coins changes nothing.
- Locked carrot cannot be purchased.
- Available plot can be purchased.
- Locked-by-level plot cannot be purchased.
- Duplicate plot purchase fails.

### Verification

Run all valid and invalid purchase cases.

### Notes

Not started.

---

## CORE-004: Integrate economy and progression commands

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 15 minutes  
**Dependencies:** ECON-001, CORE-003, SAVE-003

### Objective

Expose buying and progression queries through GameManager.

### Files likely involved

```text
scripts/core/game_manager.gd
```

### Requirements

Add:

- `buy_seeds`
- `buy_plot`
- `get_reputation_level`
- `is_crop_unlocked`
- `is_plot_available_for_purchase`
- signals for coins, inventory, unlocks, and plot changes
- save after successful purchase

### Acceptance Criteria

- UI can buy seeds without direct state mutation.
- UI can buy plots without direct state mutation.
- Failed purchase does not save unnecessary state.
- Successful purchase survives restart.

### Verification

Call both commands from a temporary UI button or debugger.

### Notes

Not started.

---

## UI-006: Create TopBar

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 15 minutes  
**Dependencies:** UI-001, CORE-004

### Objective

Display coins, reputation level, and Settings access.

### Files likely involved

```text
scenes/ui/TopBar.tscn
scripts/ui/top_bar.gd
scenes/main/Main.tscn
```

### Requirements

Display:

- coin icon or placeholder
- coin count
- reputation icon or placeholder
- level
- Settings button

React to relevant signals.

### Acceptance Criteria

- Starting coins show 50.
- Coin count updates after purchase.
- Reputation displays Level 1.
- Layout fits safe area.
- Settings button emits request.

### Verification

Buy seeds and confirm immediate top-bar refresh.

### Notes

Not started.

---

## UI-007: Create Store screen

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 25 minutes  
**Dependencies:** CORE-004, UI-006

### Objective

Provide visible seed purchases for all three crops.

### Files likely involved

```text
scenes/store/StorePanel.tscn
scenes/store/CropStoreCard.tscn
scripts/ui/store_panel.gd
scripts/ui/crop_store_card.gd
scenes/main/Main.tscn
```

### Requirements

Each card displays:

- crop name
- grow time
- harvest amount
- cost
- owned seeds
- lock state
- Buy button

Use one row of three cards when possible.

### Acceptance Criteria

- Wheat card is available.
- Carrot and strawberry are visible and locked.
- Wheat purchase updates coins and seeds.
- Insufficient coins disables or rejects Buy.
- No confirmation is required for one seed.
- Store UI does not mutate GameState directly.

### Verification

Purchase wheat until coins are insufficient.

### Notes

Not started.

---

## UI-008: Implement locked plot purchase flow

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 20 minutes  
**Dependencies:** CORE-004, UI-005

### Objective

Allow eligible locked plots to be purchased with confirmation.

### Files likely involved

```text
scripts/ui/farm_screen.gd
scripts/ui/crop_plot_view.gd
scenes/main/Main.tscn
```

### Requirements

On locked plot tap:

- show required reputation if not eligible
- show purchase confirmation if eligible
- show cost
- confirm or cancel
- call GameManager only after confirm

### Acceptance Criteria

- Level-locked plot explains requirement.
- Eligible plot shows correct cost.
- Cancel changes nothing.
- Confirm purchases once.
- Purchased plot becomes Empty.
- State survives restart.

### Verification

Use temporary reputation adjustment only in development to test eligibility.

### Notes

Not started.

---

# PHASE 5. ORDERS AND REPUTATION

## DATA-004: Create villager and order Resource classes

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** SETUP-003

### Objective

Create typed static definitions for villagers and order templates.

### Files likely involved

```text
scripts/data/villager_definition.gd
scripts/data/order_requirement.gd
scripts/data/order_template.gd
```

### Requirements

Implement fields defined in `ARCHITECTURE.md`.

Use stable IDs.

### Acceptance Criteria

- All scripts parse.
- Requirements can reference crop IDs.
- Order template supports rewards and unlock level.
- Villager definition supports portrait and display name.
- No runtime progress exists in Resources.

### Verification

Create one temporary order Resource.

### Notes

Not started.

---

## DATA-005: Create villager Resources

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 10 minutes  
**Dependencies:** DATA-004

### Objective

Create Mara, Rowan, and Elsie definitions.

### Files likely involved

```text
data/villagers/mara.tres
data/villagers/rowan.tres
data/villagers/elsie.tres
scripts/core/data_catalog.gd
```

### Requirements

Stable IDs:

```text
mara
rowan
elsie
```

Portraits may use placeholders.

### Acceptance Criteria

- All three villagers load.
- Names are correct.
- IDs are unique.
- DataCatalog exposes them.

### Verification

Query every villager by ID.

### Notes

Not started.

---

## DATA-006: Create six order template Resources

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** DATA-004, DATA-005, CORE-001

### Objective

Create the six approved order templates.

### Files likely involved

```text
data/orders/basic_wheat.tres
data/orders/large_wheat.tres
data/orders/carrot_basket.tres
data/orders/market_mix.tres
data/orders/berry_delivery.tres
data/orders/valley_feast.tres
scripts/core/data_catalog.gd
```

### Requirements

Use exact product requirements and rewards.

Include:

- valid crop IDs
- minimum unlock level
- preferred villagers
- request phrases
- generation weight
- basic-order flag where appropriate

### Acceptance Criteria

- All six templates load.
- Rewards match `PRODUCT.md`.
- Crop requirements match `PRODUCT.md`.
- No template references unknown data.
- DataCatalog validates all templates.

### Verification

Print a compact validation summary at startup in development.

### Notes

Not started.

---

## ORDER-001: Create OrderSystem generation

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 25 minutes  
**Dependencies:** DATA-006, STATE-003, PROG-001

### Objective

Generate and maintain three valid active orders.

### Files likely involved

```text
scripts/systems/order_system.gd
```

### Requirements

- Target three active orders.
- First order set includes `basic_wheat`.
- Use only unlocked crops.
- Avoid duplicate templates when practical.
- Guarantee one accessible basic order.
- Persist template ID, villager ID, phrase index, instance ID.
- Repair invalid saved orders.

### Acceptance Criteria

- New game receives three orders.
- At least one is Basic Wheat.
- Level 1 orders require only wheat.
- Three identical orders are not generated.
- Unknown saved template is discarded and replaced.
- Order instance IDs are unique.

### Verification

Generate 50 order sets at level 1 and verify constraints.

### Notes

Not started.

---

## ORDER-002: Implement order completion

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** ORDER-001

### Objective

Complete orders atomically and grant exact rewards.

### Files likely involved

```text
scripts/systems/order_system.gd
```

### Requirements

- Find order by instance ID.
- Validate all requirements before removal.
- Remove required crops.
- Add coin reward.
- Add reputation reward.
- Remove completed order.
- Generate replacement.
- Return ActionResult.

### Acceptance Criteria

- Missing inventory changes nothing.
- Valid Basic Wheat consumes exactly 4 wheat.
- Valid Basic Wheat grants exactly 12 coins.
- Valid Basic Wheat grants exactly 1 reputation.
- Completed order is removed.
- Replacement order appears.
- Repeating the old order ID grants nothing.

### Verification

Test valid, invalid, and duplicate-delivery cases.

### Notes

Not started.

---

## CORE-005: Integrate orders and reputation

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** ORDER-002, CORE-004

### Objective

Expose active orders and completion through GameManager.

### Files likely involved

```text
scripts/core/game_manager.gd
```

### Requirements

At initialization:

- reconcile unlocks
- ensure three valid orders
- save repairs

On order completion:

- call OrderSystem
- reconcile progression
- repair orders for newly unlocked crops
- save
- emit inventory, coins, reputation, unlocks, and orders signals

### Acceptance Criteria

- New game has three orders after startup.
- Completed order survives restart as replaced.
- Reputation updates.
- Carrot unlocks at 5 reputation.
- No duplicate reward occurs.
- UI has no direct order-state mutation.

### Verification

Complete enough Basic Wheat orders to reach Level 2.

### Notes

Not started.

---

## UI-009: Create Town Board screen

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 30 minutes  
**Dependencies:** CORE-005, DATA-005

### Objective

Display and complete three villager orders.

### Files likely involved

```text
scenes/orders/TownBoardPanel.tscn
scenes/orders/OrderCard.tscn
scripts/ui/town_board_panel.gd
scripts/ui/order_card.gd
scenes/main/Main.tscn
```

### Requirements

Each card displays:

- portrait
- villager name
- request phrase
- owned and required crop amounts
- coin reward
- reputation reward
- Deliver button

Deliver enabled only when requirements are met.

### Acceptance Criteria

- Exactly three cards display.
- Requirements show owned versus required.
- Incomplete order cannot be delivered.
- Complete order can be delivered.
- Rewards update immediately.
- Replacement card appears.
- Layout remains usable at 1280 x 720.

### Verification

Complete one order through UI.

### Notes

Not started.

---

## UI-010: Create BottomNavigation

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** UI-001

### Objective

Allow immediate navigation among Farm, Store, Town Board, and Bridge.

### Files likely involved

```text
scenes/ui/BottomNavigation.tscn
scripts/ui/bottom_navigation.gd
scripts/ui/main_controller.gd
scenes/main/Main.tscn
```

### Requirements

- Four labeled tabs.
- One selected state.
- Switch visible panel.
- Preserve loaded panels.
- No scene changes.
- No hover dependency.

### Acceptance Criteria

- Each tab opens correct panel.
- Only one primary panel is visible.
- Selected state is obvious.
- Farm is default.
- Navigation works with mouse and touch.

### Verification

Cycle through all tabs repeatedly.

### Notes

Not started.

---

# PHASE 6. BRIDGE OBJECTIVE

## BRIDGE-001: Create BridgeSystem

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** STATE-003, CORE-002

### Objective

Implement valid bridge contributions and completion.

### Files likely involved

```text
scripts/systems/bridge_system.gd
```

### Requirements

Approved contributions:

```text
5 wheat -> 5 points
3 carrots -> 8 points
3 strawberries -> 12 points
```

Rules:

- validate inventory first
- consume exact crops
- add exact points
- clamp to 100
- set complete at 100
- no duplicate completion reward

### Acceptance Criteria

- Insufficient inventory changes nothing.
- Wheat contribution consumes 5 and adds 5.
- Progress never exceeds 100.
- Completion changes once from false to true.
- Contributions fail after completion.

### Verification

Test all three crops and a near-100 contribution.

### Notes

Not started.

---

## CORE-006: Integrate bridge commands

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 15 minutes  
**Dependencies:** BRIDGE-001, CORE-005

### Objective

Expose bridge contribution through GameManager and persist progress.

### Files likely involved

```text
scripts/core/game_manager.gd
```

### Requirements

Add:

- `contribute_to_bridge`
- bridge progress signal
- bridge completed signal
- save after valid contribution

### Acceptance Criteria

- Contribution updates inventory and progress.
- Progress survives restart.
- Completion survives restart.
- Completion signal emits only on first transition.

### Verification

Contribute, restart, confirm values.

### Notes

Not started.

---

## UI-011: Create Bridge screen

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 30 minutes  
**Dependencies:** CORE-006, UI-010

### Objective

Display bridge progress and allow crop contributions.

### Files likely involved

```text
scenes/bridge/BridgePanel.tscn
scenes/bridge/ContributionCard.tscn
scripts/ui/bridge_panel.gd
scripts/ui/contribution_card.gd
scenes/main/Main.tscn
```

### Requirements

Display:

- bridge visual
- point text
- progress bar
- milestone text
- wheat contribution
- carrot contribution
- strawberry contribution

Contribution card shows:

- quantity required
- points gained
- owned quantity
- disabled state

### Acceptance Criteria

- Starting progress shows 0 / 100.
- Wheat contribution state reflects inventory.
- Successful contribution updates immediately.
- Correct visual stage appears at 25, 50, 75, and 100.
- Locked crops remain visible but disabled.
- UI fits supported resolutions.

### Verification

Use development state adjustments to inspect all five stages.

### Notes

Not started.

---

## UI-012: Create bridge completion overlay

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 15 minutes  
**Dependencies:** UI-011

### Objective

Show the completion message once and allow continued play.

### Files likely involved

```text
scenes/ui/CompletionPanel.tscn
scripts/ui/completion_panel.gd
scripts/ui/main_controller.gd
```

### Requirements

Display:

- completion title
- approved message
- completion badge or placeholder
- Continue button

### Acceptance Criteria

- Overlay appears when bridge first reaches 100.
- Continue dismisses overlay.
- Farming and orders remain available.
- Overlay does not reappear on every restart.
- Restored bridge remains visible.

### Verification

Complete bridge, dismiss, restart, inspect.

### Notes

Not started.

---

# PHASE 7. TUTORIAL, SETTINGS, AND FEEDBACK

## UI-013: Create Settings overlay

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 20 minutes  
**Dependencies:** UI-006, SAVE-005

### Objective

Provide music, SFX, tutorial skip, and reset controls.

### Files likely involved

```text
scenes/ui/SettingsPanel.tscn
scripts/ui/settings_panel.gd
scripts/ui/main_controller.gd
```

### Requirements

Controls:

- Music On or Off
- SFX On or Off
- Skip Tutorial when applicable
- Reset Progress
- Close

Reset requires confirmation.

### Acceptance Criteria

- Settings opens from TopBar.
- Close returns to prior screen.
- Toggle states are visible.
- Reset confirmation copy is correct.
- Cancel changes nothing.
- Confirm resets game.

### Verification

Test every control.

### Notes

Not started.

---

## AUDIO-001: Create AudioManager

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 20 minutes  
**Dependencies:** STATE-003

### Objective

Provide persistent music and SFX behavior.

### Files likely involved

```text
scripts/core/audio_manager.gd
project.godot
assets/audio/
```

### Requirements

- Configure as autoload before GameManager.
- Support background music.
- Support named SFX.
- Apply saved Music and SFX settings.
- Fail safely when placeholder audio is missing.
- Do not restart music on screen navigation.

### Acceptance Criteria

- Music toggle applies immediately.
- SFX toggle applies immediately.
- Settings survive restart.
- Unknown SFX logs warning without crash.
- Navigation does not restart music.

### Verification

Toggle audio, restart, confirm.

### Notes

Not started.

---

## CORE-007: Integrate persistent settings

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 15 minutes  
**Dependencies:** AUDIO-001, SAVE-003, UI-013

### Objective

Route settings changes through GameManager.

### Files likely involved

```text
scripts/core/game_manager.gd
scripts/core/audio_manager.gd
scripts/ui/settings_panel.gd
```

### Requirements

Add:

- `set_music_enabled`
- `set_sfx_enabled`
- settings-changed signal
- save after changes
- apply settings during initialization

### Acceptance Criteria

- UI never mutates SettingsState directly.
- Toggle survives restart.
- AudioManager reflects loaded values.

### Verification

Change both toggles, restart, verify.

### Notes

Not started.

---

## UI-014: Create toast feedback system

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 15 minutes  
**Dependencies:** UI-001, CORE-003

### Objective

Show brief success and failure messages.

### Files likely involved

```text
scenes/ui/ToastMessage.tscn
scripts/ui/toast_controller.gd
scenes/main/Main.tscn
```

### Requirements

- One visible toast at a time.
- Short queue optional.
- 1.5 to 2.5 second normal duration.
- Error duration up to 3 seconds.
- Consistent location.
- Plain approved copy.

### Acceptance Criteria

- No-seed failure shows message.
- Insufficient-coins failure shows message.
- Harvest success may show reward.
- Toasts do not cover navigation or primary actions.
- Repeated actions do not create uncontrolled overlap.

### Verification

Trigger several success and failure messages.

### Notes

Not started.

---

## TUTORIAL-001: Implement tutorial state commands

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 15 minutes  
**Dependencies:** SAVE-003, CORE-003

### Objective

Persist fixed tutorial progression.

### Files likely involved

```text
scripts/core/game_manager.gd
scripts/state/tutorial_state.gd
```

### Requirements

Add:

- advance expected step
- complete tutorial
- skip tutorial
- save after step changes
- tutorial changed signal

Reject unexpected step advancement.

### Acceptance Criteria

- Correct step advances.
- Wrong expected step fails.
- Skip persists.
- Completion persists.
- Restart resumes current step.

### Verification

Advance, restart, skip, reset.

### Notes

Not started.

---

## TUTORIAL-002: Create Tutorial overlay and guided flow

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 35 minutes  
**Dependencies:** TUTORIAL-001, UI-005, UI-009, UI-010, UI-011

### Objective

Guide the player through the approved first-run sequence.

### Files likely involved

```text
scenes/ui/TutorialOverlay.tscn
scripts/ui/tutorial_controller.gd
scripts/ui/main_controller.gd
```

### Requirements

Implement the fixed steps from `DESIGN.md`.

Action-based steps advance only after successful actions.

Allow Skip.

Do not build a generalized tutorial framework.

### Acceptance Criteria

- Welcome appears on new game.
- Wheat selection advances correctly.
- Planting advances correctly.
- Crop explanation appears.
- Harvest step advances after harvest.
- Town Board step advances after navigation.
- Order step advances after valid completion.
- Bridge step advances after navigation.
- Finish marks tutorial complete.
- Restart resumes correct step.
- Skip works.

### Verification

Run tutorial from clean save without debug shortcuts.

### Notes

Not started.

---

# PHASE 8. ART, MOBILE, AND STABILIZATION

## ART-001: Add consistent placeholder art

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 25 minutes  
**Dependencies:** UI-005, UI-007, UI-009, UI-011

### Objective

Replace blank controls with a coherent minimum visual set.

### Files likely involved

```text
assets/crops/
assets/environment/
assets/bridge/
assets/ui/
assets/villagers/
```

### Requirements

Minimum:

- empty soil
- locked plot
- growing and ready crop visuals
- crop icons
- coin icon
- reputation icon
- three villager portraits
- five bridge states
- navigation icons
- completion badge

Simple shapes and temporary illustrations are acceptable.

### Acceptance Criteria

- All required states have visible assets.
- Style is consistent.
- No critical button depends on a missing image.
- Text fallback remains readable.
- Assets are mobile-appropriate in size.

### Verification

Inspect every screen and state.

### Notes

Not started.

---

## POLISH-001: Add minimum interaction animation

**Status:** Not Started  
**Priority:** P2  
**Timebox:** 20 minutes  
**Dependencies:** ART-001

### Objective

Add brief feedback without delaying interactions.

### Requirements

Add only:

- button press feedback
- plant feedback
- harvest feedback
- ready crop pulse
- bridge progress tween
- completion overlay entrance

### Acceptance Criteria

- No normal animation exceeds 500 milliseconds.
- Harvest and plant remain responsive.
- Ready state is understandable without animation.
- No rapid flashing exists.

### Verification

Test repeated planting and harvesting.

### Notes

Cut first if schedule is at risk.

---

## MOBILE-001: Configure Android export

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** SETUP-002

### Objective

Create a working Android export preset.

### Files likely involved

```text
export_presets.cfg
project.godot
```

### Requirements

- Android export templates installed.
- Package identifier configured.
- Landscape orientation.
- App name configured.
- Required icon configured.
- No unnecessary permissions.
- Debug APK can be built.

### Acceptance Criteria

- Android debug build completes.
- No missing export-template error.
- No C# runtime dependency.
- No internet permission is required by game code.

### Verification

Build debug APK.

### Notes

Not started.

---

## MOBILE-002: Test on physical Android device

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 25 minutes  
**Dependencies:** MOBILE-001, UI-010, SAVE-004

### Objective

Verify the actual mobile experience.

### Requirements

Test:

- launch
- landscape orientation
- touch input
- safe area
- text readability
- planting
- closing and reopening
- harvesting
- navigation
- Store
- Town Board
- Bridge
- Settings
- reset

### Acceptance Criteria

- App launches on device.
- No required control is hidden.
- Touch targets work.
- Crop grows while app is closed.
- Save persists.
- No blocker crash occurs.

### Verification

Complete the full device checklist in `TESTING.md`.

### Notes

Not started.

---

## QA-001: Run new-game critical path

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** All P0 implementation tasks

### Objective

Verify the full player loop from a clean save.

### Requirements

Complete:

1. new game
2. plant wheat
3. close and reopen
4. harvest
5. buy seed
6. complete order
7. earn reputation
8. unlock carrot
9. purchase eligible plot
10. contribute to bridge
11. save and reopen

### Acceptance Criteria

- Every step works.
- No permanent dead-end occurs.
- No duplicate rewards occur.
- No related debugger errors remain.
- State remains correct after restart.

### Verification

Record pass or failure for each step.

### Notes

Not started.

---

## QA-002: Run invalid-action regression

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 15 minutes  
**Dependencies:** QA-001

### Objective

Verify invalid actions fail safely.

### Requirements

Test:

- plant locked plot
- plant without seeds
- harvest growing crop
- buy without coins
- buy locked crop
- buy unavailable plot
- deliver without crops
- repeat old order delivery
- contribute without crops
- contribute after completion
- cancel reset

### Acceptance Criteria

- No invalid action changes state.
- No quantity becomes negative.
- No duplicate reward occurs.
- Feedback is clear.
- No crash occurs.

### Verification

Run every case and inspect state.

### Notes

Not started.

---

## QA-003: Run persistence regression

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 15 minutes  
**Dependencies:** QA-001

### Objective

Verify every persistent system survives restart.

### Requirements

Confirm persistence of:

- coins
- reputation
- seeds
- harvested crops
- planted crops
- ready timestamps
- purchased plots
- active orders
- bridge progress
- bridge completion
- tutorial state
- audio settings

### Acceptance Criteria

All listed values survive restart without duplication or loss.

### Verification

Modify each system, save, restart, compare.

### Notes

Not started.

---

## QA-004: Run save corruption recovery

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 15 minutes  
**Dependencies:** SAVE-002

### Objective

Verify malformed save data does not permanently break the game.

### Requirements

Test:

- missing primary save
- malformed JSON
- partial JSON
- negative values
- missing settings
- unknown order template
- unknown crop ID
- duplicate plot index

### Acceptance Criteria

- Game does not crash.
- Valid backup is used when available.
- Otherwise a playable new state is created.
- Debugger reports recovery.
- No large unintended resource grant occurs.

### Verification

Test prepared save fixtures manually.

### Notes

Not started.

---

## QA-005: Final responsive UI review

**Status:** Not Started  
**Priority:** P1  
**Timebox:** 15 minutes  
**Dependencies:** ART-001

### Objective

Verify all screens at supported resolutions.

### Requirements

Test:

- 1920 x 1080
- 1280 x 720
- one wide mobile aspect

Inspect:

- top bar
- bottom navigation
- farm grid
- seed selector
- Store cards
- Order cards
- Bridge screen
- Settings
- Tutorial
- Completion

### Acceptance Criteria

- No clipped text.
- No overlapping controls.
- All touch targets remain usable.
- All 12 farm plots remain visible.
- Safe areas are respected.

### Verification

Capture screenshots for each resolution when practical.

### Notes

Not started.

---

## RELEASE-001: Remove blockers and freeze scope

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** QA-001, QA-002, QA-003, MOBILE-002

### Objective

Prepare the first complete build without adding features.

### Requirements

- Fix blocker defects only.
- Remove dead debug controls.
- Remove test resource grants.
- Remove fake completion paths.
- Confirm excluded features are absent.
- Confirm version and app name.
- Freeze feature scope.

### Acceptance Criteria

- No known blocker remains.
- No test cheat is reachable.
- No parser or runtime error remains.
- Game can complete the bridge.
- Android build succeeds.

### Verification

Run final clean build.

### Notes

Not started.

---

## RELEASE-002: Produce release candidate

**Status:** Not Started  
**Priority:** P0  
**Timebox:** 20 minutes  
**Dependencies:** RELEASE-001

### Objective

Create the first complete Android release candidate.

### Requirements

- Build Android package.
- Install on physical device.
- Launch from device home screen.
- Complete a short smoke test.
- Record build version and known non-blocking limitations.

### Acceptance Criteria

- Build installs.
- Build launches.
- Save works.
- Core loop works.
- No editor dependency exists.
- No blocker is known.

### Verification

Perform smoke test:

```text
launch
plant
navigate
buy
close
reopen
harvest
```

### Notes

Not started.

---

# 8. OPTIONAL TASKS

These tasks are allowed only after all P0 and P1 tasks are complete.

## OPTIONAL-001: Add Buy 5 seed button

**Status:** Not Started  
**Priority:** P2  
**Timebox:** 10 minutes  
**Dependencies:** UI-007

### Acceptance Criteria

- Total price is exact.
- Insufficient coins changes nothing.
- Card remains readable.
- Buy 1 behavior remains correct.

### Notes

Do not implement if schedule is at risk.

---

## OPTIONAL-002: Add reputation progress bar

**Status:** Not Started  
**Priority:** P2  
**Timebox:** 10 minutes  
**Dependencies:** UI-006, PROG-001

### Acceptance Criteria

- Displays progress to next level.
- Level 6 state is handled.
- Text remains visible.
- Level calculation remains centralized.

### Notes

Do not implement if schedule is at risk.

---

## OPTIONAL-003: Add stronger completion polish

**Status:** Not Started  
**Priority:** P2  
**Timebox:** 15 minutes  
**Dependencies:** UI-012, AUDIO-001

### Acceptance Criteria

- Does not replay after restart.
- Does not block continued play.
- Does not introduce long animation.

### Notes

Do not implement if schedule is at risk.

---

# 9. DEVELOPMENT CHECKPOINTS

## Checkpoint A: Farming proof

Required complete tasks:

```text
SETUP-001
SETUP-002
SETUP-003
DATA-001
DATA-002
STATE-001
STATE-002
STATE-003
STATE-004
CORE-001
CORE-002
FARM-001
CORE-003
UI-001
UI-002
UI-003
UI-004
UI-005
```

Exit condition:

- player can plant wheat
- wait
- harvest wheat
- no persistence required yet

Do not continue if the farming loop is broken.

---

## Checkpoint B: Persistent game proof

Required complete tasks:

```text
SAVE-001
SAVE-002
SAVE-003
SAVE-004
```

Exit condition:

- crop survives restart
- crop finishes while app is closed
- harvest persists

Do not continue if offline progression is unreliable.

---

## Checkpoint C: Economy proof

Required complete tasks:

```text
DATA-003
PROG-001
ECON-001
CORE-004
UI-006
UI-007
UI-008
```

Exit condition:

- player can buy seeds
- player can purchase eligible plots
- state persists
- invalid purchases are safe

---

## Checkpoint D: Community proof

Required complete tasks:

```text
DATA-004
DATA-005
DATA-006
ORDER-001
ORDER-002
CORE-005
UI-009
UI-010
```

Exit condition:

- three valid orders exist
- orders complete correctly
- reputation increases
- carrot unlocks

---

## Checkpoint E: Completion proof

Required complete tasks:

```text
BRIDGE-001
CORE-006
UI-011
UI-012
```

Exit condition:

- bridge accepts contributions
- bridge reaches 100
- completion persists
- player continues playing

---

## Checkpoint F: Release proof

Required complete tasks:

```text
MOBILE-001
MOBILE-002
QA-001
QA-002
QA-003
RELEASE-001
RELEASE-002
```

Exit condition:

- Android build installs
- full core loop works on device
- save works
- no blocker remains

---

# 10. DEFECT SEVERITY

Use these severities during stabilization:

## Blocker

The game cannot:

- launch
- save
- load
- plant
- harvest
- complete orders
- progress
- complete bridge
- build for Android

Blockers must be fixed before release.

## Critical

Examples:

- resource duplication
- negative inventory
- duplicate order rewards
- save corruption during normal play
- permanent dead-end
- bridge completion cannot persist

Critical defects must be fixed before release.

## Major

Examples:

- one screen unusable at target resolution
- incorrect unlock threshold
- invalid order generation
- reset fails
- tutorial blocks normal play

Major defects should be fixed before release.

## Minor

Examples:

- small alignment issue
- non-blocking animation issue
- placeholder icon mismatch
- wording inconsistency

Minor defects may be documented if schedule is exhausted.

---

# 11. TASK CUT RULES

If the project exceeds the time budget, cut in this order:

1. advanced animation
2. Buy 5 seed option
3. reputation progress bar
4. nonessential audio variations
5. decorative farm background elements
6. complex tutorial highlighting
7. toast queue
8. bridge progress tween
9. portrait polish

Do not cut:

- farming
- save/load
- offline growth
- Store
- orders
- reputation
- crop unlocks
- plot unlocks
- bridge contribution
- bridge completion
- reset progress
- Android build
- invalid-action safety

---

# 12. STOP CONDITIONS

Stop implementation and fix the current issue before continuing when:

- Godot has parser errors
- the project cannot run
- GameState has duplicate ownership
- save data cannot round-trip
- planting can duplicate or lose resources
- harvesting can reward twice
- invalid actions partially change state
- orders request locked crops
- order rewards can repeat
- bridge progress can exceed 100
- Android build fails
- a task exceeds twice its timebox without a clear path

Do not hide a blocker by moving to another feature.

---

# 13. DAILY OR SESSION START CHECKLIST

Before starting a work session:

```text
[ ] Read AGENTS.md.
[ ] Read the current task.
[ ] Confirm dependencies are Complete.
[ ] Read relevant PRODUCT, ARCHITECTURE, and DESIGN sections.
[ ] Inspect current related files.
[ ] Run the project once.
[ ] Check the debugger.
[ ] Mark the task In Progress.
```

---

# 14. TASK COMPLETION CHECKLIST

Before marking any task Complete:

```text
[ ] Every acceptance criterion passes.
[ ] Valid behavior was tested.
[ ] At least one invalid or boundary behavior was tested.
[ ] No related debugger errors remain.
[ ] No unrelated files were changed.
[ ] No excluded feature was added.
[ ] Persistent changes survive restart.
[ ] TASKS.md notes are updated.
[ ] The next task was not started.
```

---

# 15. CURRENT EXECUTION POINTER

**Current phase:** Phase 0  
**Current task:** SETUP-001  
**Current task status:** Not Started

The coding agent must begin with `SETUP-001`.

Do not skip directly to UI construction.

---

# 16. PROJECT COMPLETION CHECKLIST

The first release is complete only when:

```text
[ ] New game starts correctly.
[ ] Tutorial completes or skips.
[ ] Seeds can be purchased.
[ ] Crops can be planted.
[ ] Crops grow offline.
[ ] Crops can be harvested.
[ ] Inventory is correct.
[ ] Three valid orders remain available.
[ ] Orders consume crops exactly once.
[ ] Orders grant rewards exactly once.
[ ] Reputation unlocks crops.
[ ] Reputation unlocks plot purchases.
[ ] Purchased plots persist.
[ ] Bridge accepts valid contributions.
[ ] Bridge progress persists.
[ ] Bridge can be completed.
[ ] Completion appears once.
[ ] Continued play works.
[ ] Reset progress works.
[ ] Invalid actions do not corrupt state.
[ ] Android build installs and launches.
[ ] Full critical path passes on physical device.
[ ] No blocker or critical defect remains.
```
