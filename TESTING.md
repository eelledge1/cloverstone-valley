# TESTING.md

## 1. Document Purpose

This document defines the testing strategy, test cases, release gates, defect handling, and verification standards for **Cloverstone Valley: First Harvest**.

It is the source of truth for:

- unit-level gameplay checks
- manual functional testing
- persistence testing
- offline crop timing
- order-generation validation
- progression validation
- bridge completion
- tutorial verification
- responsive UI testing
- Android device testing
- save corruption recovery
- regression testing
- release acceptance

All testing must also follow:

1. `AGENTS.md`
2. `PRODUCT.md`
3. `ARCHITECTURE.md`
4. `DESIGN.md`
5. `TASKS.md`
6. this `TESTING.md`

The goal is not to build a large testing framework.

The goal is to detect the failures most likely to make the game unplayable, corrupt progress, duplicate rewards, or block release.

---

## 2. Testing Principles

Testing must prioritize:

1. player progress safety
2. correct resource transactions
3. offline crop growth
4. repeatable progression
5. prevention of duplicate rewards
6. prevention of permanent dead-ends
7. mobile usability
8. release stability

Every state-changing action must be tested for:

- valid use
- invalid use
- repeated use
- save and reload
- boundary values

A feature is not complete because it works once in the editor.

A feature is complete only when its acceptance criteria pass and adjacent behavior remains stable.

---

## 3. Testing Scope

The first release requires testing for:

- project startup
- new-game initialization
- crop data
- inventory
- plot state
- planting
- crop timing
- harvesting
- save and load
- malformed save recovery
- seed purchases
- plot purchases
- reputation levels
- crop unlocks
- order generation
- order completion
- bridge contribution
- bridge completion
- tutorial progression
- audio settings
- reset progress
- screen navigation
- responsive layout
- touch input
- Android export
- physical Android device behavior

The first release does not require testing for excluded features.

---

## 4. Test Levels

Use four test levels.

### Level 1: Logic checks

Small deterministic checks for:

- inventory arithmetic
- crop timing
- economy calculations
- order eligibility
- reputation thresholds
- bridge contribution
- serialization round trips

These may run through lightweight GDScript test files.

### Level 2: Scene and integration checks

Checks that verify:

- GameManager coordination
- signals
- UI refresh
- scene wiring
- state changes
- save requests
- navigation

### Level 3: Manual workflow checks

Checks that follow realistic player actions in the running game.

### Level 4: Device and release checks

Checks performed on an exported Android build.

---

## 5. Testing Tooling Rules

Do not install a testing addon during the first release unless explicitly approved.

Do not add GUT, WAT, or another framework by default.

Use:

- typed GDScript
- small test scripts
- fixed input data
- explicit assertions
- manual checklists
- Godot debugger
- Android device testing

A lightweight local test runner is allowed.

The test runner must not become a production dependency.

---

## 6. Lightweight Test Harness

Recommended files:

```text
tests/
├── test_runner.gd
├── test_inventory_state.gd
├── test_plot_state.gd
├── test_farming_system.gd
├── test_economy_system.gd
├── test_order_system.gd
├── test_progression_system.gd
├── test_bridge_system.gd
└── test_save_round_trip.gd
```

Recommended base pattern:

```gdscript
extends Node

var _passed: int = 0
var _failed: int = 0

func assert_true(condition: bool, message: String) -> void:
    if condition:
        _passed += 1
        print("[PASS] ", message)
    else:
        _failed += 1
        push_error("[FAIL] " + message)

func assert_equal(actual: Variant, expected: Variant, message: String) -> void:
    if actual == expected:
        _passed += 1
        print("[PASS] ", message)
    else:
        _failed += 1
        push_error(
            "[FAIL] %s. Expected: %s. Actual: %s"
            % [message, str(expected), str(actual)]
        )

func print_summary() -> void:
    print(
        "[TEST SUMMARY] Passed: %d. Failed: %d."
        % [_passed, _failed]
    )
```

The exact implementation may vary.

Required behavior:

- failures are visible in the debugger
- tests use deterministic input
- tests do not modify the normal player save
- tests do not remain connected to the release main scene
- a failing test prevents marking the related task complete

---

## 7. Test Data Isolation

Automated tests must not use:

```text
user://cloverstone_valley_save.json
```

Preferred test paths:

```text
user://test_cloverstone_valley_save.json
user://test_cloverstone_valley_save.tmp
user://test_cloverstone_valley_save.bak
```

Tests must delete temporary test files after completion.

Manual save-corruption tests may copy the production-format save after preserving a backup.

Never destroy a real player save during testing.

---

## 8. Test Environment Matrix

Minimum environments:

| Environment | Purpose |
|---|---|
| Godot editor at 1920 x 1080 | Primary development |
| Godot editor at 1280 x 720 | Minimum supported layout |
| Godot editor at a wide mobile ratio | Responsive layout |
| Windows test build | Export sanity |
| Android debug build | Mobile runtime |
| Physical Android device | Final touch and persistence verification |

The physical Android device is mandatory before release.

---

## 9. Standard Test Result Format

Record failures with:

```text
Test ID:
Build:
Environment:
Preconditions:
Steps:
Expected:
Actual:
Severity:
Reproducibility:
Evidence:
Notes:
```

Example:

```text
Test ID: FARM-MAN-004
Build: 0.1.0-rc1
Environment: Android physical device
Preconditions: 1 wheat seed, empty purchased plot
Steps:
1. Select wheat.
2. Tap plot 1.
3. Close the app.
4. Wait 25 seconds.
5. Reopen.
Expected: Plot is ready.
Actual: Plot displays 20 seconds remaining.
Severity: Blocker
Reproducibility: 3 of 3
Evidence: Screenshot and debugger log
Notes: Saved countdown instead of UTC timestamp.
```

---

# 10. PROJECT STARTUP TESTS

## START-001: Project opens

**Type:** Manual  
**Priority:** P0

### Preconditions

- Godot 4.6.3 stable installed
- project files available

### Steps

1. Open the project.
2. Wait for imports.
3. Open `Main.tscn`.
4. Run the project.

### Expected

- project opens
- no parser error
- main scene runs
- no missing script error
- no required Resource fails to load

### Pass Criteria

No startup blocker appears.

---

## START-002: Correct renderer and orientation

**Type:** Manual  
**Priority:** P0

### Steps

1. Inspect project settings.
2. Confirm Compatibility renderer.
3. Confirm 1920 x 1080 reference resolution.
4. Confirm landscape handheld orientation.
5. Run at 1280 x 720.

### Expected

- renderer is correct
- landscape layout is active
- UI remains visible
- no required control clips

---

## START-003: Autoload order

**Type:** Manual  
**Priority:** P0

### Expected order

```text
DataCatalog
SaveManager
AudioManager
GameManager
```

### Pass Criteria

- all approved autoloads exist
- order is correct
- no extra gameplay autoload exists
- GameManager initializes after dependencies

---

# 11. STATIC DATA TESTS

## DATA-TEST-001: Crop definitions

**Type:** Automated  
**Priority:** P0

### Expected values

| Crop | Seed Cost | Grow Seconds | Harvest | Base Value | Unlock Level |
|---|---:|---:|---:|---:|---:|
| wheat | 2 | 20 | 2 | 2 | 1 |
| carrot | 5 | 60 | 2 | 5 | 2 |
| strawberry | 10 | 180 | 3 | 6 | 4 |

### Assertions

- exactly three crops exist
- IDs are unique
- values match
- grow time is positive
- harvest quantity is positive
- every required definition loads

---

## DATA-TEST-002: Villager definitions

**Type:** Automated or manual  
**Priority:** P1

### Expected IDs

```text
mara
rowan
elsie
```

### Assertions

- exactly three villagers exist
- IDs are unique
- display names are non-empty
- portraits may be placeholder but references must not break UI

---

## DATA-TEST-003: Order templates

**Type:** Automated  
**Priority:** P0

### Expected templates

```text
basic_wheat
large_wheat
carrot_basket
market_mix
berry_delivery
valley_feast
```

### Assertions

- exactly six templates exist
- IDs are unique
- every crop reference exists
- every preferred villager exists
- every reward is non-negative
- every requirement is positive
- every request phrase collection is non-empty

---

## DATA-TEST-004: Progression definition

**Type:** Automated  
**Priority:** P0

### Expected thresholds

```text
Level 1: 0
Level 2: 5
Level 3: 12
Level 4: 22
Level 5: 35
Level 6: 50
```

### Expected plot costs

```text
Plot indices 4 and 5: 25
Plot indices 6 and 7: 50
Plot indices 8 through 11: 100
```

### Assertions

- thresholds increase
- no duplicate level exists
- every plot index is valid
- no negative cost exists

---

# 12. NEW-GAME STATE TESTS

## STATE-TEST-001: New-game defaults

**Type:** Automated  
**Priority:** P0

### Assertions

```text
save version == 1
coins == 50
reputation == 0
wheat unlocked == true
carrot unlocked == false
strawberry unlocked == false
wheat seeds == 5
carrot seeds == 0
strawberry seeds == 0
all harvested crops == 0
plot count == 12
purchased plot count == 4
bridge points == 0
bridge completed == false
tutorial completed == false
tutorial skipped == false
music enabled == true
SFX enabled == true
```

### Pass Criteria

Every assertion passes.

---

## STATE-TEST-002: New-game plots

**Type:** Automated  
**Priority:** P0

### Assertions

- indices 0 through 3 are purchased
- indices 4 through 11 are not purchased
- every crop ID is empty
- every planted timestamp is zero
- every ready timestamp is zero
- no duplicate plot index exists

---

## STATE-TEST-003: GameState round trip

**Type:** Automated  
**Priority:** P0

### Steps

1. Create new state.
2. Modify coins, inventory, one plot, bridge, tutorial, and settings.
3. Convert to dictionary.
4. Convert back to GameState.
5. Compare every modified field.

### Expected

No value is lost or changed unexpectedly.

---

# 13. INVENTORY TESTS

## INV-TEST-001: Add seeds

**Type:** Automated  
**Priority:** P0

### Steps

1. Start with 5 wheat seeds.
2. Add 3.
3. Query quantity.

### Expected

Quantity is 8.

---

## INV-TEST-002: Remove valid seeds

**Type:** Automated  
**Priority:** P0

### Steps

1. Start with 5 wheat seeds.
2. Remove 2.

### Expected

- operation succeeds
- quantity becomes 3

---

## INV-TEST-003: Reject excess removal

**Type:** Automated  
**Priority:** P0

### Steps

1. Start with 3 wheat seeds.
2. Attempt to remove 4.

### Expected

- operation fails
- quantity remains 3

---

## INV-TEST-004: Reject invalid quantity

**Type:** Automated  
**Priority:** P0

### Cases

- add negative quantity
- remove negative quantity
- remove zero if zero is not allowed by API
- empty crop ID

### Expected

No invalid mutation occurs.

---

## INV-TEST-005: Inventory serialization

**Type:** Automated  
**Priority:** P0

### Expected

Seed and crop dictionaries survive a round trip.

---

# 14. PLOT STATE TESTS

## PLOT-TEST-001: Locked state

**Type:** Automated  
**Priority:** P0

### Given

```text
is_purchased == false
```

### Expected

Status is Locked.

---

## PLOT-TEST-002: Empty state

**Type:** Automated  
**Priority:** P0

### Given

```text
is_purchased == true
crop_id == empty
```

### Expected

Status is Empty.

---

## PLOT-TEST-003: Growing state

**Type:** Automated  
**Priority:** P0

### Given

```text
current time == 1000
ready time == 1020
```

### Expected

Status is Growing.

---

## PLOT-TEST-004: Ready state

**Type:** Automated  
**Priority:** P0

### Cases

```text
current time == ready time
current time > ready time
```

### Expected

Status is Ready.

---

## PLOT-TEST-005: Clear crop

**Type:** Automated  
**Priority:** P0

### Expected after clear

```text
crop ID empty
planted time 0
ready time 0
status Empty when purchased
```

---

# 15. FARMING SYSTEM TESTS

## FARM-TEST-001: Plant wheat successfully

**Type:** Automated  
**Priority:** P0

### Preconditions

- new game
- plot 0 empty
- wheat unlocked
- 5 wheat seeds
- current time 1000

### Action

Plant wheat in plot 0.

### Expected

```text
success == true
wheat seeds == 4
plot crop ID == wheat
planted time == 1000
ready time == 1020
plot status == Growing
```

---

## FARM-TEST-002: Reject locked plot

**Type:** Automated  
**Priority:** P0

### Action

Plant wheat in plot 4.

### Expected

- action fails
- seed count unchanged
- plot unchanged

---

## FARM-TEST-003: Reject occupied plot

**Type:** Automated  
**Priority:** P0

### Action

Plant a second crop in a growing plot.

### Expected

- action fails
- no second seed consumed
- original crop unchanged

---

## FARM-TEST-004: Reject locked crop

**Type:** Automated  
**Priority:** P0

### Action

Plant carrot at reputation level 1.

### Expected

- action fails
- carrot seed count unchanged
- plot remains empty

---

## FARM-TEST-005: Reject missing seed

**Type:** Automated  
**Priority:** P0

### Action

Plant a crop with zero matching seeds.

### Expected

- action fails
- plot remains empty
- no other inventory changes

---

## FARM-TEST-006: Reject invalid plot index

**Type:** Automated  
**Priority:** P0

### Cases

```text
-1
12
100
```

### Expected

Action fails without crash.

---

## FARM-TEST-007: Reject early harvest

**Type:** Automated  
**Priority:** P0

### Given

```text
ready time == 1020
current time == 1019
```

### Expected

- harvest fails
- no crop granted
- plot remains growing

---

## FARM-TEST-008: Harvest exactly at ready time

**Type:** Automated  
**Priority:** P0

### Given

```text
wheat ready time == 1020
current time == 1020
```

### Expected

- harvest succeeds
- exactly 2 wheat granted
- plot becomes empty

---

## FARM-TEST-009: Prevent duplicate harvest

**Type:** Automated  
**Priority:** P0

### Steps

1. Harvest ready wheat.
2. Attempt harvest again.

### Expected

- first succeeds
- second fails
- total wheat granted remains 2

---

## FARM-TEST-010: Crop timing values

**Type:** Automated  
**Priority:** P0

### Assertions

```text
wheat ready time = planted + 20
carrot ready time = planted + 60
strawberry ready time = planted + 180
```

---

# 16. FARM UI MANUAL TESTS

## FARM-MAN-001: Plot grid

**Type:** Manual  
**Priority:** P0

### Steps

1. Open Farm screen.
2. Count visible plots.
3. Resize to 1280 x 720.
4. Resize to wide mobile ratio.

### Expected

- 12 plots visible
- 4 columns and 3 rows
- no scrolling
- plots remain tappable
- no overlap

---

## FARM-MAN-002: Seed selection

**Type:** Manual  
**Priority:** P0

### Expected

- wheat selectable
- selected state clear
- carrot locked
- strawberry locked
- clear selection works
- seed counts visible

---

## FARM-MAN-003: Plant interaction

**Type:** Manual  
**Priority:** P0

### Steps

1. Select wheat.
2. Tap empty plot.

### Expected

- one wheat seed consumed
- growing crop appears
- countdown appears
- plant feedback occurs
- no confirmation dialog

---

## FARM-MAN-004: Growing plot interaction

**Type:** Manual  
**Priority:** P0

### Steps

Tap growing plot.

### Expected

- crop name appears
- remaining time appears
- crop remains unchanged

---

## FARM-MAN-005: Ready plot interaction

**Type:** Manual  
**Priority:** P0

### Steps

Tap ready plot.

### Expected

- crop harvested
- reward feedback visible
- plot returns empty
- inventory updates once

---

## FARM-MAN-006: Zero-seed feedback

**Type:** Manual  
**Priority:** P1

### Expected

- player receives clear message
- no plot change
- no negative seed count

---

# 17. SAVE WRITE TESTS

## SAVE-TEST-001: Save new game

**Type:** Automated or manual  
**Priority:** P0

### Expected

- save file created
- JSON parses
- `save_version` exists
- required sections exist
- exactly 12 plots saved

---

## SAVE-TEST-002: Temporary write strategy

**Type:** Manual inspection  
**Priority:** P1

### Expected

- temporary file used
- valid primary is not destroyed by failed temporary write
- backup retained when practical

---

## SAVE-TEST-003: Save after planting

**Type:** Manual  
**Priority:** P0

### Steps

1. Plant wheat.
2. Close game immediately.
3. Reopen.

### Expected

- planted crop exists
- seed count reflects planting
- timestamp remains correct

---

## SAVE-TEST-004: Save after harvest

**Type:** Manual  
**Priority:** P0

### Steps

1. Harvest wheat.
2. Close game.
3. Reopen.

### Expected

- crop inventory persists
- plot remains empty
- reward is not duplicated

---

## SAVE-TEST-005: Save after purchase

**Type:** Manual  
**Priority:** P0

### Expected

Coins, seeds, and purchased plot state survive restart.

---

## SAVE-TEST-006: Save after order completion

**Type:** Manual  
**Priority:** P0

### Expected

- consumed crops remain consumed
- rewards remain granted
- completed order does not return
- replacement order remains

---

## SAVE-TEST-007: Save after bridge contribution

**Type:** Manual  
**Priority:** P0

### Expected

- consumed crops remain consumed
- bridge points persist
- contribution does not duplicate

---

# 18. OFFLINE PROGRESSION TESTS

## OFFLINE-001: Wheat completes while app is closed

**Type:** Manual  
**Priority:** P0

### Steps

1. Plant wheat.
2. Confirm countdown starts near 20 seconds.
3. Close the application.
4. Wait at least 25 seconds.
5. Reopen.

### Expected

- wheat is Ready
- countdown does not restart
- seed remains consumed
- crop can be harvested once

---

## OFFLINE-002: Crop remains growing when reopened early

**Type:** Manual  
**Priority:** P0

### Steps

1. Plant carrot.
2. Close app after 5 seconds.
3. Reopen before 60 total seconds.

### Expected

- carrot remains Growing
- remaining time is approximately correct
- timer did not reset

---

## OFFLINE-003: Multiple crops complete offline

**Type:** Manual  
**Priority:** P0

### Steps

1. Plant crops in multiple plots.
2. Close app.
3. Wait past all ready times.
4. Reopen.

### Expected

Every elapsed crop appears Ready independently.

---

## OFFLINE-004: Negative remaining time prevention

**Type:** Automated and manual  
**Priority:** P0

### Given

Current time is far past ready time.

### Expected

- status is Ready
- no negative countdown text
- no overflow
- no crash

---

## OFFLINE-005: Device restart

**Type:** Physical device  
**Priority:** P1

### Steps

1. Plant wheat.
2. fully close app
3. restart device
4. wait past ready time
5. reopen

### Expected

Crop appears Ready.

---

## OFFLINE-006: Clock rollback safety

**Type:** Manual development test  
**Priority:** P1

### Scenario

Current device time is earlier than planted time.

### Expected

- no negative display
- game does not crash
- crop remains in a safe growing state
- no large reward is granted

Advanced anti-cheat is not required.

---

# 19. ECONOMY TESTS

## ECON-TEST-001: Buy one wheat seed

**Type:** Automated  
**Priority:** P0

### Given

```text
coins == 50
wheat seeds == 5
```

### Expected after purchase

```text
coins == 48
wheat seeds == 6
```

---

## ECON-TEST-002: Buy multiple seeds

**Type:** Automated  
**Priority:** P1

### Action

Buy 5 wheat seeds.

### Expected

```text
cost == 10
seed increase == 5
```

Only required if Buy 5 is implemented.

---

## ECON-TEST-003: Reject insufficient coins

**Type:** Automated  
**Priority:** P0

### Given

```text
coins == 1
```

### Action

Buy wheat seed.

### Expected

- action fails
- coins remain 1
- seeds unchanged

---

## ECON-TEST-004: Reject locked crop purchase

**Type:** Automated  
**Priority:** P0

### Action

Buy carrot at level 1.

### Expected

No state change.

---

## ECON-TEST-005: Buy eligible plot

**Type:** Automated  
**Priority:** P0

### Given

- level 3
- sufficient coins
- plot index 4 not purchased

### Expected

- exact cost removed
- plot purchased
- plot becomes Empty

---

## ECON-TEST-006: Reject level-locked plot

**Type:** Automated  
**Priority:** P0

### Expected

- action fails
- coins unchanged
- plot remains locked

---

## ECON-TEST-007: Reject duplicate plot purchase

**Type:** Automated  
**Priority:** P0

### Expected

Second purchase fails without spending coins.

---

## ECON-MAN-001: Store presentation

**Type:** Manual  
**Priority:** P1

### Expected

- all three crops visible
- locked crops show unlock level
- cost visible
- owned seed count visible
- Buy button state accurate

---

# 20. PROGRESSION TESTS

## PROG-TEST-001: Level boundaries

**Type:** Automated  
**Priority:** P0

### Assertions

```text
0 -> Level 1
4 -> Level 1
5 -> Level 2
11 -> Level 2
12 -> Level 3
21 -> Level 3
22 -> Level 4
34 -> Level 4
35 -> Level 5
49 -> Level 5
50 -> Level 6
100 -> Level 6
```

---

## PROG-TEST-002: Carrot unlock

**Type:** Automated  
**Priority:** P0

### Given

Reputation changes from 4 to 5.

### Expected

- carrot added once
- carrot remains unlocked
- no duplicate unlock entry

---

## PROG-TEST-003: Strawberry unlock

**Type:** Automated  
**Priority:** P0

### Given

Reputation changes from 21 to 22.

### Expected

Strawberry unlocks once.

---

## PROG-TEST-004: Plot availability

**Type:** Automated  
**Priority:** P0

### Assertions

- plots 4 and 5 available at level 3
- plots 6 and 7 available at level 5
- plots 8 through 11 available at level 6
- no later plot available early

---

## PROG-TEST-005: Unlock persistence

**Type:** Manual  
**Priority:** P0

### Steps

1. Unlock carrot.
2. Close game.
3. Reopen.

### Expected

Carrot remains unlocked.

---

# 21. ORDER GENERATION TESTS

## ORDER-TEST-001: Initial order count

**Type:** Automated  
**Priority:** P0

### Expected

Exactly three active orders.

---

## ORDER-TEST-002: Initial basic order

**Type:** Automated  
**Priority:** P0

### Expected

At least one active order uses `basic_wheat`.

---

## ORDER-TEST-003: Level 1 eligibility

**Type:** Automated  
**Priority:** P0

### Procedure

Generate at least 50 Level 1 order sets.

### Expected

- every requirement uses wheat
- no carrot requirement
- no strawberry requirement
- at least one accessible basic order in every set

---

## ORDER-TEST-004: Level 2 eligibility

**Type:** Automated  
**Priority:** P0

### Expected

- wheat and carrot orders allowed
- strawberry orders excluded

---

## ORDER-TEST-005: Level 4 eligibility

**Type:** Automated  
**Priority:** P0

### Expected

All approved crops may appear.

---

## ORDER-TEST-006: Avoid identical active orders

**Type:** Automated  
**Priority:** P1

### Expected

Three identical templates do not appear together.

---

## ORDER-TEST-007: Unique instance IDs

**Type:** Automated  
**Priority:** P0

### Expected

All three active order instance IDs are unique.

---

## ORDER-TEST-008: Repair unknown template

**Type:** Automated  
**Priority:** P0

### Given

Saved active order references unknown template.

### Expected

- invalid order removed
- valid replacement generated
- game remains playable

---

# 22. ORDER COMPLETION TESTS

## ORDER-TEST-009: Complete Basic Wheat

**Type:** Automated  
**Priority:** P0

### Given

```text
wheat inventory == 4
order == basic_wheat
coins == 50
reputation == 0
```

### Expected

```text
wheat inventory == 0
coins == 62
reputation == 1
order removed
replacement generated
```

---

## ORDER-TEST-010: Missing inventory is atomic

**Type:** Automated  
**Priority:** P0

### Given

Player lacks one required crop.

### Expected

- no crop removed
- no coin reward
- no reputation reward
- order remains

---

## ORDER-TEST-011: Mixed order validation

**Type:** Automated  
**Priority:** P0

### Given

Market Mix requires wheat and carrots.

### Expected

All requirements are validated before any removal.

---

## ORDER-TEST-012: Prevent duplicate delivery

**Type:** Automated  
**Priority:** P0

### Steps

1. Complete order.
2. Repeat completion using old instance ID.

### Expected

Second attempt fails with no reward.

---

## ORDER-TEST-013: Order persistence

**Type:** Manual  
**Priority:** P0

### Steps

1. Record active order IDs.
2. Close game.
3. Reopen.

### Expected

Same active orders remain unless one was completed.

---

## ORDER-MAN-001: Town Board cards

**Type:** Manual  
**Priority:** P1

### Expected

- three cards visible
- villager identity visible
- request text readable
- requirements show owned and required
- reward values readable
- Deliver state accurate

---

# 23. BRIDGE SYSTEM TESTS

## BRIDGE-TEST-001: Wheat contribution

**Type:** Automated  
**Priority:** P0

### Given

```text
wheat == 5
bridge points == 0
```

### Expected

```text
wheat == 0
bridge points == 5
```

---

## BRIDGE-TEST-002: Carrot contribution

**Type:** Automated  
**Priority:** P0

### Expected

```text
3 carrots consumed
8 points added
```

---

## BRIDGE-TEST-003: Strawberry contribution

**Type:** Automated  
**Priority:** P0

### Expected

```text
3 strawberries consumed
12 points added
```

---

## BRIDGE-TEST-004: Reject missing crops

**Type:** Automated  
**Priority:** P0

### Expected

- no crops removed
- no points added

---

## BRIDGE-TEST-005: Clamp to 100

**Type:** Automated  
**Priority:** P0

### Given

Bridge points are 96.

### Action

Contribute strawberries.

### Expected

Bridge points become 100, not 108.

---

## BRIDGE-TEST-006: Completion transition

**Type:** Automated  
**Priority:** P0

### Expected

- `is_completed` changes to true once
- completion signal emitted once
- no duplicate completion reward

---

## BRIDGE-TEST-007: Reject post-completion contribution

**Type:** Automated  
**Priority:** P0

### Expected

- contribution fails
- crops unchanged
- bridge remains 100

---

## BRIDGE-TEST-008: Visual stage boundaries

**Type:** Automated  
**Priority:** P1

### Assertions

```text
0 -> stage 0
24 -> stage 0
25 -> stage 1
49 -> stage 1
50 -> stage 2
74 -> stage 2
75 -> stage 3
99 -> stage 3
100 -> stage 4
```

---

## BRIDGE-MAN-001: Bridge screen

**Type:** Manual  
**Priority:** P1

### Expected

- progress text visible
- progress bar visible
- current stage art visible
- contribution costs visible
- owned quantities visible
- invalid buttons disabled
- completion presentation correct

---

# 24. TUTORIAL TESTS

## TUT-TEST-001: New-game tutorial starts

**Type:** Manual  
**Priority:** P1

### Expected

Welcome step appears on clean save.

---

## TUT-TEST-002: Action-based progression

**Type:** Manual  
**Priority:** P1

### Expected

- wheat selection advances only after selecting wheat
- plant step advances only after successful planting
- harvest step advances only after successful harvest
- order step advances only after successful delivery
- bridge step advances after opening Bridge

---

## TUT-TEST-003: Invalid action does not advance

**Type:** Manual  
**Priority:** P1

### Examples

- tapping locked crop
- failed planting
- failed order delivery

### Expected

Tutorial remains on current step.

---

## TUT-TEST-004: Tutorial persistence

**Type:** Manual  
**Priority:** P1

### Steps

1. Advance to middle step.
2. Close game.
3. Reopen.

### Expected

Tutorial resumes correct step.

---

## TUT-TEST-005: Skip tutorial

**Type:** Manual  
**Priority:** P1

### Expected

- overlay closes
- state marks skipped
- normal gameplay available
- skip persists
- no unearned resource grant

---

## TUT-TEST-006: Tutorial completion

**Type:** Manual  
**Priority:** P1

### Expected

- completion persists
- tutorial does not restart
- reset progress restores tutorial

---

# 25. SETTINGS AND AUDIO TESTS

## SET-TEST-001: Music toggle

**Type:** Manual  
**Priority:** P1

### Expected

- state changes immediately
- music playback reflects state
- state survives restart

---

## SET-TEST-002: SFX toggle

**Type:** Manual  
**Priority:** P1

### Expected

- SFX state changes immediately
- muted state suppresses SFX
- state survives restart

---

## SET-TEST-003: Unknown audio ID

**Type:** Automated or manual  
**Priority:** P1

### Expected

- warning logged
- no crash

---

## SET-TEST-004: Reset confirmation cancel

**Type:** Manual  
**Priority:** P0

### Expected

Cancel preserves all progress.

---

## SET-TEST-005: Reset confirmation accept

**Type:** Manual  
**Priority:** P0

### Expected

- progress erased
- new-game defaults restored
- reset survives restart
- tutorial starts again

---

# 26. NAVIGATION TESTS

## NAV-TEST-001: Default screen

**Type:** Manual  
**Priority:** P0

### Expected

Farm screen is visible after startup.

---

## NAV-TEST-002: Tab navigation

**Type:** Manual  
**Priority:** P0

### Steps

Open:

- Farm
- Store
- Town Board
- Bridge

### Expected

- correct screen shown
- one primary screen visible
- selected tab clear
- no scene reload
- no lost state

---

## NAV-TEST-003: Repeated navigation

**Type:** Manual  
**Priority:** P1

### Steps

Cycle through all tabs 20 times.

### Expected

- no duplicated cards
- no duplicated signals
- no increasing input response
- no debugger errors

---

## NAV-TEST-004: Android Back behavior

**Type:** Physical device  
**Priority:** P1

### Expected order

1. close confirmation
2. close Settings
3. return to Farm from other primary screen
4. exit or use platform behavior from Farm

---

# 27. UI AND RESPONSIVE TESTS

## UI-TEST-001: 1920 x 1080

**Type:** Manual  
**Priority:** P1

### Inspect

- Top Bar
- Farm
- Store
- Town Board
- Bridge
- Bottom Navigation
- Settings
- Tutorial
- Completion

### Expected

No clipping or overlap.

---

## UI-TEST-002: 1280 x 720

**Type:** Manual  
**Priority:** P0

### Expected

- all 12 plots visible
- text readable
- buttons tappable
- cards remain usable
- modal controls reachable

---

## UI-TEST-003: Wide mobile ratio

**Type:** Manual  
**Priority:** P1

### Example

```text
2400 x 1080
```

### Expected

- layout expands cleanly
- content does not stretch excessively
- safe margins remain
- no required control drifts offscreen

---

## UI-TEST-004: Touch-target size

**Type:** Manual inspection  
**Priority:** P1

### Expected

Primary interactive controls meet the approved minimum size.

---

## UI-TEST-005: Locked-state clarity

**Type:** Manual  
**Priority:** P1

### Inspect

- carrot
- strawberry
- locked plots
- unavailable contribution cards

### Expected

Every locked state includes more than color alone.

---

## UI-TEST-006: Disabled-state clarity

**Type:** Manual  
**Priority:** P1

### Expected

Disabled buttons do not appear active.

---

## UI-TEST-007: Text scaling and clipping

**Type:** Manual  
**Priority:** P1

### Expected

- no truncated reward values
- no clipped villager text
- no overlapping countdowns
- no invisible button labels

---

## UI-TEST-008: No hover dependency

**Type:** Manual  
**Priority:** P0

### Expected

Every required action and explanation is available through touch or visible text.

---

## UI-TEST-009: Sound-independent feedback

**Type:** Manual  
**Priority:** P1

### Steps

Disable SFX and music.

### Expected

The player can still understand every action and state.

---

## UI-TEST-010: Animation-independent state

**Type:** Manual  
**Priority:** P1

### Expected

Ready, selected, locked, completed, and disabled states remain understandable when animation is not observed.

---

# 28. SAVE CORRUPTION AND RECOVERY TESTS

Use test copies only.

## RECOVERY-001: Missing save

**Type:** Manual  
**Priority:** P0

### Expected

A valid new game starts.

---

## RECOVERY-002: Malformed JSON

**Type:** Manual  
**Priority:** P1

### Input example

```text
{ this is not valid JSON
```

### Expected

- primary load fails safely
- backup attempted
- new game created if no valid backup
- no crash

---

## RECOVERY-003: Partial save

**Type:** Manual  
**Priority:** P1

### Input example

```json
{
  "save_version": 1,
  "coins": 20
}
```

### Expected

- coins load as 20
- missing state uses safe defaults
- exactly 12 plots exist
- game remains playable

---

## RECOVERY-004: Negative resource values

**Type:** Manual  
**Priority:** P0

### Input

- negative coins
- negative seeds
- negative crops
- negative reputation

### Expected

Values clamp to safe non-negative values.

---

## RECOVERY-005: Unknown crop ID

**Type:** Manual  
**Priority:** P1

### Expected

- unknown mutable crop data ignored or safely removed
- valid data remains
- no crash

---

## RECOVERY-006: Unknown order template

**Type:** Manual  
**Priority:** P0

### Expected

Invalid order is replaced with a valid order.

---

## RECOVERY-007: Duplicate plot indices

**Type:** Manual  
**Priority:** P1

### Expected

State normalizes to exactly one record per index from 0 through 11.

---

## RECOVERY-008: Bridge points above 100

**Type:** Manual  
**Priority:** P1

### Expected

Bridge points clamp to 100 and completed state becomes consistent.

---

## RECOVERY-009: Newer save version

**Type:** Manual  
**Priority:** P1

### Expected

- unsupported version reported
- no unsafe interpretation
- game does not crash
- fallback or clean state behavior is clear

---

# 29. DEAD-END TESTS

## DEADEND-001: Zero coins and zero seeds

**Type:** Manual or automated  
**Priority:** P0

### Scenario

Player has:

```text
0 coins
0 seeds
0 harvested crops
```

### Expected

Testing determines whether a permanent dead-end is possible.

If possible, release is blocked until an approved recovery rule is added to `PRODUCT.md`.

---

## DEADEND-002: All active orders unavailable

**Type:** Automated  
**Priority:** P0

### Expected

Order generation always leaves at least one realistically achievable order using unlocked crops.

---

## DEADEND-003: Locked crop order

**Type:** Automated  
**Priority:** P0

### Expected

No order requests a locked crop.

---

## DEADEND-004: Progression stall

**Type:** Manual  
**Priority:** P0

### Expected

A player can reach every reputation threshold through valid orders.

---

# 30. ANDROID EXPORT TESTS

## ANDROID-001: Export preset

**Type:** Manual  
**Priority:** P0

### Expected

- Android preset exists
- package identifier valid
- app name correct
- landscape orientation
- icon assigned
- no unnecessary permission

---

## ANDROID-002: Debug build

**Type:** Manual  
**Priority:** P0

### Expected

APK builds without error.

---

## ANDROID-003: Install

**Type:** Physical device  
**Priority:** P0

### Expected

App installs and appears in launcher.

---

## ANDROID-004: Launch

**Type:** Physical device  
**Priority:** P0

### Expected

- app launches
- correct orientation
- no immediate crash
- Farm screen appears

---

## ANDROID-005: Touch input

**Type:** Physical device  
**Priority:** P0

### Test

- select seed
- plant
- open panels
- buy
- complete order
- contribute
- open Settings

### Expected

Every target responds reliably.

---

## ANDROID-006: App pause and resume

**Type:** Physical device  
**Priority:** P0

### Steps

1. Plant crop.
2. Press Home.
3. Wait.
4. Return.

### Expected

- app resumes
- crop state updates
- no duplicate initialization
- no lost state

---

## ANDROID-007: Full close and reopen

**Type:** Physical device  
**Priority:** P0

### Expected

Saved state loads correctly.

---

## ANDROID-008: Safe area

**Type:** Physical device  
**Priority:** P1

### Expected

No required control overlaps:

- camera cutout
- rounded corner
- gesture area
- system navigation

---

## ANDROID-009: Performance

**Type:** Physical device  
**Priority:** P1

### Expected

- no obvious input lag
- no repeated stutter
- no runaway animation
- no steadily increasing slowdown during navigation

Formal profiling is not required unless a visible issue exists.

---

# 31. WINDOWS EXPORT TESTS

## WINDOWS-001: Build

**Type:** Manual  
**Priority:** P1

### Expected

Windows test build succeeds.

---

## WINDOWS-002: Launch outside editor

**Type:** Manual  
**Priority:** P1

### Expected

- build launches
- save path works
- mouse input works
- no editor dependency exists

---

# 32. FULL PLAYER WORKFLOW TESTS

## FLOW-001: First session

**Type:** Manual  
**Priority:** P0

### Steps

1. Start clean game.
2. Complete or skip welcome.
3. Select wheat.
4. Plant wheat.
5. wait or close
6. harvest
7. open Town Board
8. inspect order
9. open Store
10. buy seed
11. plant again

### Expected

No blocker and no unclear state.

---

## FLOW-002: Reach carrot unlock

**Type:** Manual  
**Priority:** P0

### Steps

1. Complete enough valid orders to reach 5 reputation.
2. Open Store.
3. Open Farm.

### Expected

- Level 2 shown
- carrot unlocked
- carrot available for purchase
- carrot selectable when seeds owned
- order generation may include carrot

---

## FLOW-003: Reach plot unlock

**Type:** Manual  
**Priority:** P0

### Steps

Reach Level 3 and purchase plot 5 or 6.

### Expected

- eligible locked plot indicates purchase
- correct cost
- confirmation required
- plot remains unlocked after restart

---

## FLOW-004: Reach strawberry unlock

**Type:** Manual  
**Priority:** P0

### Expected

Strawberry unlocks at Level 4 and works through Store, Farm, Orders, and Bridge.

---

## FLOW-005: Complete bridge

**Type:** Manual  
**Priority:** P0

### Steps

1. Gather crops.
2. Contribute until bridge reaches 100.
3. dismiss completion.
4. restart.

### Expected

- correct visual stages
- completion overlay once
- restored state persists
- contribution disabled after completion
- continued farming works

---

## FLOW-006: Continue after completion

**Type:** Manual  
**Priority:** P0

### Expected

Player can:

- buy seeds
- plant
- harvest
- complete orders
- navigate normally

---

# 33. REGRESSION SUITES

## Smoke Suite

Run after every major code change.

```text
[ ] Project launches.
[ ] Main scene appears.
[ ] Wheat can be selected.
[ ] Wheat can be planted.
[ ] Wheat can be harvested with test time.
[ ] Store opens.
[ ] Town Board opens.
[ ] Bridge opens.
[ ] Settings opens and closes.
[ ] No debugger error appears.
```

Target duration:

```text
5 minutes or less
```

---

## Farming Regression Suite

Run after changes to:

- state
- time
- save
- inventory
- crop data
- Farm UI

```text
[ ] New game has 5 wheat seeds.
[ ] Four plots are available.
[ ] Locked plot rejects planting.
[ ] Plant consumes one seed.
[ ] Ready time is correct.
[ ] Early harvest fails.
[ ] Ready harvest succeeds.
[ ] Harvest grants exact quantity.
[ ] Second harvest fails.
[ ] Crop survives restart.
```

---

## Economy Regression Suite

Run after changes to:

- Store
- coins
- inventory
- progression
- plot purchasing

```text
[ ] Wheat purchase costs 2.
[ ] Insufficient coins changes nothing.
[ ] Locked crop purchase fails.
[ ] Eligible plot purchase succeeds.
[ ] Duplicate plot purchase fails.
[ ] Purchases persist.
```

---

## Order Regression Suite

Run after changes to:

- orders
- inventory
- reputation
- progression
- save

```text
[ ] Three orders exist.
[ ] Level 1 orders use wheat only.
[ ] At least one basic order exists.
[ ] Missing inventory changes nothing.
[ ] Valid delivery consumes exact crops.
[ ] Exact rewards are granted.
[ ] Old order ID cannot reward twice.
[ ] Replacement order appears.
[ ] Orders persist.
```

---

## Bridge Regression Suite

Run after changes to:

- inventory
- bridge
- save
- completion

```text
[ ] Contribution values are correct.
[ ] Missing crops change nothing.
[ ] Progress clamps to 100.
[ ] Visual stage boundaries are correct.
[ ] Completion occurs once.
[ ] Completion persists.
[ ] Continued play works.
```

---

## Persistence Regression Suite

Run after changes to any state or system.

```text
[ ] Coins persist.
[ ] Reputation persists.
[ ] Seeds persist.
[ ] Crops persist.
[ ] Plots persist.
[ ] Timestamps persist.
[ ] Orders persist.
[ ] Bridge persists.
[ ] Tutorial persists.
[ ] Settings persist.
[ ] No reward duplicates on reload.
```

---

## Release Regression Suite

Run before every release candidate.

```text
[ ] All P0 automated tests pass.
[ ] Smoke Suite passes.
[ ] Farming Regression passes.
[ ] Economy Regression passes.
[ ] Order Regression passes.
[ ] Bridge Regression passes.
[ ] Persistence Regression passes.
[ ] 1280 x 720 UI check passes.
[ ] Android export succeeds.
[ ] Physical device critical path passes.
[ ] No blocker or critical defect remains.
```

---

# 34. DEFECT SEVERITY

## Blocker

Examples:

- project does not launch
- save cannot load
- crop cannot be planted
- crop cannot be harvested
- Android build fails
- bridge cannot complete
- player cannot continue
- normal action corrupts save

Release is prohibited.

---

## Critical

Examples:

- duplicate coin reward
- duplicate reputation reward
- duplicate harvest
- negative inventory
- permanent dead-end
- unlocked content relocks
- progress lost after normal restart
- all active orders impossible

Release is prohibited.

---

## Major

Examples:

- one required screen unusable
- wrong economy value
- wrong unlock threshold
- tutorial blocks gameplay
- reset does not work
- one crop cannot be used correctly
- safe area hides a required control

Fix before release unless explicitly accepted as a release blocker decision.

---

## Minor

Examples:

- small alignment issue
- non-blocking animation defect
- inconsistent placeholder art
- minor text issue
- sound volume mismatch

May be documented if schedule is exhausted.

---

# 35. RELEASE GATES

## Gate 1: Farming Gate

Must pass:

- new-game defaults
- plant
- wait
- harvest
- duplicate-harvest prevention

---

## Gate 2: Persistence Gate

Must pass:

- save write
- save load
- crop survives restart
- offline crop completion
- no duplicate reward after reload

---

## Gate 3: Economy Gate

Must pass:

- seed purchase
- insufficient-coins safety
- crop lock
- plot purchase
- persistence

---

## Gate 4: Community Gate

Must pass:

- three valid orders
- atomic delivery
- exact rewards
- reputation unlock
- order persistence

---

## Gate 5: Completion Gate

Must pass:

- bridge contribution
- bridge visual milestones
- bridge completion
- completion persistence
- continued play

---

## Gate 6: Mobile Gate

Must pass:

- Android build
- install
- launch
- touch
- safe area
- pause and resume
- close and reopen

---

## Gate 7: Release Gate

Must pass:

- all P0 tests
- no Blocker
- no Critical
- physical-device critical path
- reset works
- no permanent dead-end
- final save and reload

---

# 36. TEST COMPLETION RECORD

Update this section during development.

## Automated Test Summary

```text
Last run:
Build:
Environment:
Passed:
Failed:
Skipped:
Blocking failures:
```

## Manual Test Summary

```text
Last run:
Build:
Environment:
Tester:
Passed:
Failed:
Not run:
Blocking failures:
```

## Android Device Summary

```text
Device:
Android version:
Build:
Install result:
Launch result:
Touch result:
Offline growth result:
Save result:
Safe-area result:
Blocking failures:
```

---

# 37. FINAL RELEASE CHECKLIST

```text
[ ] Project opens in Godot 4.6.3 stable.
[ ] No parser errors remain.
[ ] No required Resource is missing.
[ ] New-game defaults are correct.
[ ] Inventory never becomes negative.
[ ] Coins never become negative.
[ ] Exactly 12 plots exist.
[ ] Four plots begin purchased.
[ ] Wheat can be planted.
[ ] Offline crop growth works.
[ ] Wheat can be harvested once.
[ ] Seed purchases are atomic.
[ ] Plot purchases are atomic.
[ ] Three valid orders exist.
[ ] Orders use only unlocked crops.
[ ] Order delivery is atomic.
[ ] Rewards are exact and one-time.
[ ] Reputation thresholds are correct.
[ ] Carrot unlocks at Level 2.
[ ] Strawberry unlocks at Level 4.
[ ] Plot availability is correct.
[ ] Bridge contributions are exact.
[ ] Bridge progress clamps to 100.
[ ] Bridge completion occurs once.
[ ] Continued play works.
[ ] Tutorial completes or skips.
[ ] Settings persist.
[ ] Reset progress works.
[ ] Save recovery does not crash.
[ ] 1280 x 720 layout is usable.
[ ] Wide mobile layout is usable.
[ ] Android build succeeds.
[ ] Android install succeeds.
[ ] Android touch works.
[ ] Android offline growth works.
[ ] Android save and reload works.
[ ] No Blocker defect remains.
[ ] No Critical defect remains.
[ ] No permanent dead-end exists.
```

---

## 38. Final Testing Principle

The game is not ready because every planned feature exists.

The game is ready when the full player loop works repeatedly, invalid actions cannot corrupt progress, offline growth is reliable, saves survive restart, and the Android build behaves correctly on a physical device.

When time is limited, test the systems that can lose progress, duplicate rewards, or stop the player before spending time on visual polish.
