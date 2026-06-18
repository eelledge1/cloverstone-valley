# PRODUCT.md

## Product Identity

**Product name:** Cloverstone Valley  
**Previous working name:** Cozy Homestead  
**Release name:** Cloverstone Valley: First Harvest  
**Product type:** Offline 2D farming and community-management game  
**Primary platform:** Android  
**Secondary test platform:** Windows  
**Engine:** Godot 4.6.3 stable  
**Language:** Typed GDScript  
**Target build constraint:** Approximately 10 total implementation hours for the first complete playable version

Cloverstone Valley is a calm, self-contained farming game built around short sessions, visible progress, simple decisions, and a small community restoration goal.

The first release is intentionally compact. It must feel complete rather than broad. Every included system must support the main gameplay loop and the restoration objective.

---

## Product Vision

The player arrives at an abandoned farm in Cloverstone Valley and begins restoring both the land and the surrounding community.

The player grows crops, fulfills requests from villagers, earns coins and reputation, unlocks new crops and farmland, and contributes resources toward restoring Cloverstone Bridge.

The emotional promise is:

> Make visible progress every time you visit.

The game should feel:

- calm
- approachable
- rewarding
- readable
- low-pressure
- easy to resume
- suitable for short mobile sessions
- complete without requiring online services

The game should not feel:

- stressful
- grind-heavy
- punishing
- noisy
- overloaded with systems
- dependent on social pressure
- dependent on advertisements
- dependent on premium currency
- unfinished

---

## Product Goal

Deliver a complete, playable farming game with:

- a clear beginning
- a repeatable core gameplay loop
- simple progression
- persistent offline growth
- a small community-management layer
- a visible long-term objective
- a completion state
- continued play after completion
- no permanent dead-end through normal play

This is not a prototype containing disconnected features.

This is the first complete version of Cloverstone Valley.

---

## Target Player

The initial target player is someone who:

- enjoys casual farming and management games
- prefers calm offline play
- values short sessions
- does not want social pressure
- does not want aggressive monetization
- wants clear progress without complex controls
- may play for 30 seconds to 3 minutes at a time
- may return several times per day
- may close the app while crops are growing

The game should be understandable without prior farming-game experience.

---

## Core Player Experience

The player should repeatedly experience this sequence:

1. Open the game.
2. See what has changed while away.
3. Harvest ready crops.
4. Complete one or more villager orders.
5. Earn coins and reputation.
6. Buy seeds or unlock plots.
7. Plant the next crops.
8. Contribute crops toward Cloverstone Bridge.
9. Leave knowing that progress will continue offline.

The game should provide at least one useful action during most sessions.

---

## Core Gameplay Loop

The primary gameplay loop is:

1. Purchase or select seeds.
2. Plant crops.
3. Wait in real time or leave the game.
4. Return after crops are ready.
5. Harvest crops into inventory.
6. Use crops to complete villager orders.
7. Earn coins and reputation.
8. Unlock crops and plots.
9. Contribute crops to Cloverstone Bridge.
10. Complete the bridge restoration.
11. Continue farming and completing orders after the bridge is restored.

Every major feature in the first release must support this loop.

---

## Session Design

Expected session length:

- quick check: 30 to 60 seconds
- normal session: 1 to 3 minutes
- progression session: 3 to 5 minutes

The game must support:

- opening the app
- harvesting
- completing an order
- planting new crops
- closing the app

All within a short session.

The player should not be required to remain in the app while crops grow.

---

## First-Run Experience

On first launch, the game creates a new save and introduces the player to the main loop.

Recommended starting resources:

- 50 coins
- 5 wheat seeds
- 4 unlocked crop plots
- 0 reputation
- 0 bridge restoration points
- no harvested crops
- wheat unlocked
- carrot locked
- strawberry locked

The player must always have enough starting resources to plant crops and begin progression.

The first-run tutorial should guide the player through:

1. welcoming the player to Cloverstone Valley
2. selecting wheat
3. planting wheat
4. understanding the crop timer
5. harvesting the first crop
6. opening the Town Board
7. completing an introductory order
8. viewing Cloverstone Bridge
9. understanding the restoration goal

The first crop may use a shortened tutorial timer or begin ready to harvest after planting.

The tutorial must be skippable.

Tutorial progress must be saved.

---

## Main Game Areas

The game uses one primary gameplay scene with navigable panels.

Required areas:

- Farm
- Seed Store
- Town Board
- Cloverstone Bridge
- Settings

The player should not travel through an explorable world.

Navigation should be immediate.

No loading screen should be required between these areas after the game scene is loaded.

---

# FARMING SYSTEM

## Farm Layout

The farm contains 12 fixed crop plots.

The player begins with 4 unlocked plots.

Additional plots are unlocked through reputation and purchased with coins.

The farm is a fixed board.

The player cannot:

- move plots
- resize plots
- rotate plots
- place buildings
- edit terrain
- decorate the farm
- expand the map beyond the fixed 12 plots

This keeps the farming loop clear and supports the 10-hour implementation limit.

---

## Crop Plot States

Each plot has one of four states:

1. Locked
2. Empty
3. Growing
4. Ready

### Locked

A locked plot:

- cannot be planted
- shows a clear locked visual
- shows the unlock requirement or purchase cost when tapped
- becomes purchasable only after the required reputation milestone

### Empty

An empty plot:

- can accept an unlocked crop
- shows prepared soil
- allows the player to open or use the seed selector

### Growing

A growing plot:

- shows the planted crop
- shows a growing visual state
- displays remaining time when tapped
- cannot be replanted
- cannot be harvested early

### Ready

A ready plot:

- clearly indicates harvest availability
- can be harvested with one tap
- grants the defined crop quantity
- returns to Empty after harvest

---

## Crop Interaction

When the player taps an empty unlocked plot:

- if no crop is selected, open the seed selector
- if a crop is selected and the player owns seeds, plant the crop
- if a crop is selected but no seeds remain, show a clear message
- if the crop is locked, prevent planting
- if the plot is locked, prevent planting

When the player taps a growing plot:

- show crop name
- show remaining grow time
- do not interrupt the crop

When the player taps a ready plot:

- harvest immediately
- update inventory
- provide visual and audio feedback
- save the game

---

## Crop List

The first release contains exactly three crops.

### Wheat

- unlocked at start
- seed cost: 2 coins
- grow time: 20 seconds
- harvest quantity: 2 wheat
- base crop value: 2 coins per wheat
- role: introductory and high-frequency crop

### Carrot

- unlocked at Reputation Level 2
- seed cost: 5 coins
- grow time: 60 seconds
- harvest quantity: 2 carrots
- base crop value: 5 coins per carrot
- role: mid-tier crop for progression and mixed orders

### Strawberry

- unlocked at Reputation Level 4
- seed cost: 10 coins
- grow time: 180 seconds
- harvest quantity: 3 strawberries
- base crop value: 6 coins per strawberry
- role: high-tier crop for advanced orders and bridge contributions

These times are intentionally short for the first release and testing.

Future balancing may increase grow times, but that is not part of this release.

---

## Crop Timing

Crop growth uses real-world elapsed time.

Each planted crop must track:

- crop identifier
- planted time in UTC
- ready time in UTC

The game must determine crop readiness from absolute UTC timestamps.

The game must not rely only on an active countdown.

Crops must continue growing while:

- the app is minimized
- the app is closed
- the device is restarted
- the player returns later

The first release does not require advanced clock-tampering protection.

---

# INVENTORY AND ECONOMY

## Tracked Resources

The player inventory tracks:

- coins
- reputation points
- wheat seeds
- carrot seeds
- strawberry seeds
- harvested wheat
- harvested carrots
- harvested strawberries

Bridge restoration points are tracked separately as project progress.

---

## Economy Principles

The economy must:

- always allow continued play
- never create a permanent dead-end
- reward order completion more than simple seed cost
- encourage crop variety
- provide visible progression
- remain easy to understand

The player must never lose resources due to a failed action.

All purchases and deliveries must validate before consuming anything.

---

## Seed Store

The Seed Store is a modal or panel containing one card per crop.

Each crop card displays:

- crop icon
- crop name
- seed cost
- grow time
- current seed quantity
- lock status
- Buy button

The store must support buying one seed at a time.

Optional only if implementation remains simple:

- Buy 5 button

The store must not include:

- rotating stock
- sale timers
- premium currency
- bundles
- limited offers
- dynamic pricing
- ads
- purchase limits

Locked crops remain visible but disabled.

A locked crop card should show the reputation requirement.

---

## Coin Rules

Coins are earned primarily through villager orders.

Coins are spent on:

- seeds
- plot purchases

The player must not be able to spend more coins than owned.

Coin balance must never become negative.

The first release does not require direct crop selling outside villager orders.

If a fallback sell action is later approved to prevent dead-end risk, it must be explicitly added to this document before implementation.

---

# COMMUNITY SYSTEM

## Community Management Definition

For the first release, community management is represented by:

- villager orders
- reputation progression
- Cloverstone Bridge restoration

The first release does not simulate:

- villager movement
- villager schedules
- villager relationships
- dialogue trees
- homes
- jobs
- town economy
- building placement
- social networks

The community system must remain simple and directly connected to farming.

---

## Villagers

The first release contains three villagers.

### Mara the Baker

Personality:

- warm
- practical
- encouraging

Order preferences:

- wheat
- carrots
- simple mixed orders

Example request phrases:

- “I need fresh wheat for tomorrow’s bread.”
- “A few carrots would help with the morning bake.”
- “The bakery shelves are looking a little empty.”

### Rowan the Gardener

Personality:

- thoughtful
- community-minded
- optimistic

Order preferences:

- mixed crops
- carrots
- restoration-related requests

Example request phrases:

- “The valley garden could use a little help.”
- “I’m putting together baskets for the neighbors.”
- “A mixed harvest would brighten the market.”

### Elsie the Innkeeper

Personality:

- organized
- welcoming
- business-minded

Order preferences:

- larger orders
- strawberries
- higher-value mixed orders

Example request phrases:

- “The inn is expecting a few hungry travelers.”
- “Fresh berries would make the tables feel special.”
- “I need a full pantry before the evening meal.”

Each villager needs:

- one static portrait
- one name
- a small set of request phrases
- order preferences

No animation is required.

---

## Town Board

The Town Board shows three active order cards.

Each order card displays:

- villager portrait
- villager name
- request text
- required crops
- current owned quantity
- coin reward
- reputation reward
- delivery state
- Deliver button

The Deliver button must be disabled when requirements are not met.

Completed orders are replaced immediately.

Orders do not expire in the first release.

The player cannot cancel or reroll orders in the first release.

---

## Order Templates

Use predefined order templates.

Do not generate unrestricted random crop combinations.

Approved order templates:

### Basic Wheat

- requires: 4 wheat
- reward: 12 coins
- reputation: 1
- minimum crop unlock: wheat

### Large Wheat

- requires: 8 wheat
- reward: 26 coins
- reputation: 2
- minimum crop unlock: wheat

### Carrot Basket

- requires: 4 carrots
- reward: 24 coins
- reputation: 2
- minimum crop unlock: carrot

### Market Mix

- requires: 4 wheat and 2 carrots
- reward: 30 coins
- reputation: 3
- minimum crop unlock: carrot

### Berry Delivery

- requires: 4 strawberries
- reward: 38 coins
- reputation: 3
- minimum crop unlock: strawberry

### Valley Feast

- requires: 4 wheat, 4 carrots, and 3 strawberries
- reward: 70 coins
- reputation: 5
- minimum crop unlock: strawberry

Additional templates require explicit product approval.

---

## Order Generation Rules

The order system must:

- create three active orders
- use only unlocked crops
- avoid impossible orders
- persist active orders through save and load
- replace a completed order
- avoid three identical active orders
- avoid all active orders being high-cost orders
- provide at least one reasonably achievable order

The first launch should include one simple wheat order.

The system should prefer accessible early-game orders until carrots are unlocked.

---

# REPUTATION AND UNLOCKS

## Reputation Purpose

Reputation represents the valley’s trust in the player.

Reputation is earned by completing villager orders.

Reputation is not spent.

Reputation unlocks crops and access to additional crop plots.

---

## Reputation Levels

### Level 1

Total reputation required: 0

Unlocked:

- wheat
- 4 starting plots
- Seed Store
- Town Board
- Cloverstone Bridge

### Level 2

Total reputation required: 5

Unlocked:

- carrots

### Level 3

Total reputation required: 12

Unlocked:

- plots 5 and 6 become available for purchase

### Level 4

Total reputation required: 22

Unlocked:

- strawberries

### Level 5

Total reputation required: 35

Unlocked:

- plots 7 and 8 become available for purchase

### Level 6

Total reputation required: 50

Unlocked:

- plots 9 through 12 become available for purchase

Reputation level must be derived consistently from total reputation.

Unlocks must persist.

Unlock rewards must not repeat.

---

## Plot Purchase Costs

Recommended plot costs:

- plot 5: 25 coins
- plot 6: 25 coins
- plot 7: 50 coins
- plot 8: 50 coins
- plots 9 through 12: 100 coins each

A plot can be purchased only when:

- its reputation requirement is met
- the player has enough coins
- the plot has not already been purchased

Purchased plots remain unlocked permanently.

---

# CLOVERSTONE BRIDGE

## Community Objective

The primary long-term objective is:

> Restore Cloverstone Bridge.

The bridge requires 100 restoration points.

The player contributes harvested crops to gain restoration points.

The bridge is the completion objective for the first release.

---

## Contribution Options

Approved contributions:

### Wheat Contribution

- cost: 5 wheat
- restoration gain: 5 points

### Carrot Contribution

- cost: 3 carrots
- restoration gain: 8 points

### Strawberry Contribution

- cost: 3 strawberries
- restoration gain: 12 points

A contribution is allowed only when the player owns the required crops.

Contributions must:

- consume the required crops exactly once
- add the correct restoration points
- update the bridge visual
- save immediately

Bridge progress must not exceed 100.

---

## Bridge Visual Milestones

The bridge has five visual states:

1. 0 to 24 points: damaged
2. 25 to 49 points: first repairs
3. 50 to 74 points: halfway restored
4. 75 to 99 points: nearly complete
5. 100 points: fully restored

Use static art states.

Animation is optional and must not delay core functionality.

---

## Completion State

When bridge progress reaches 100:

- show a completion panel
- display a thank-you message from the villagers
- award a completion badge or visual marker
- save the completed state
- prevent duplicate completion rewards
- allow continued farming
- allow continued order completion
- keep the bridge visible as restored

Suggested completion message:

> Cloverstone Bridge is restored. The valley is connected again, and your farm has become part of the community’s future.

The game does not end or lock after completion.

---

# USER INTERFACE

## Orientation

The first release uses landscape orientation.

The layout should prioritize:

- readable farm plots
- clear top-level resources
- large touch targets
- immediate navigation
- minimal panel depth

---

## Main Farm Screen

The main farm screen includes:

### Top Bar

- coin count
- reputation level or progress
- Settings button

### Main Area

- 12-plot farm grid
- simple farm background
- visible locked plot states
- growing and ready crop states

### Bottom Navigation

- Farm
- Store
- Town Board
- Bridge

### Seed Selector

When needed, show:

- wheat
- carrot
- strawberry
- cancel or clear selection

Locked crops remain visible but disabled.

---

## Feedback

The player must receive clear feedback for:

- seed purchased
- insufficient coins
- seed unavailable
- plot locked
- crop planted
- crop still growing
- crop ready
- crop harvested
- order requirements missing
- order completed
- reputation gained
- content unlocked
- bridge contribution completed
- bridge restored
- progress reset

Feedback may use:

- toast messages
- button state changes
- small animations
- sound effects
- visual highlights

Feedback must not block normal play unnecessarily.

---

## Accessibility and Readability

The first release should:

- use readable text sizes
- avoid low-contrast text
- avoid relying only on color
- use icons plus labels where practical
- provide visible disabled and locked states
- use large touch targets
- avoid hover-dependent interactions
- avoid tiny countdown text
- keep navigation consistent

---

# AUDIO

## Required Audio

The first release should include:

- button click
- planting sound
- harvest sound
- order completion sound
- bridge completion sound
- one looping background track

Placeholder audio is acceptable.

---

## Audio Settings

Settings must include:

- music on or off
- sound effects on or off

Volume sliders are not required.

Audio preferences must persist.

---

# SETTINGS

Required settings:

- music on or off
- sound effects on or off
- skip or disable tutorial when applicable
- reset progress

Reset progress must:

- require confirmation
- delete or replace the current save
- create a clean new game
- return the player to the first-run state

---

# SAVE AND PERSISTENCE

## Saved Data

The game must save:

- coins
- reputation
- seed quantities
- crop inventory
- crop plot state
- crop planted timestamps
- crop ready timestamps
- unlocked crops
- purchased plots
- active orders
- bridge progress
- bridge completion state
- tutorial progress
- audio settings
- save version

---

## Save Timing

Save immediately after:

- planting
- harvesting
- buying seeds
- buying a plot
- completing an order
- gaining reputation
- unlocking content
- contributing to the bridge
- completing the bridge
- changing settings
- completing or skipping a tutorial step

Also save when the application pauses or loses focus when practical.

The game must not save every frame.

---

## Save Recovery

If no save exists:

- create a new game

If the save is malformed or incomplete:

- preserve the original file when practical
- recover with safe defaults
- avoid crashing
- communicate the failure in the debugger
- start a valid playable state if recovery is not possible

Advanced migration is not required beyond basic save-version support.

---

# VISUAL DIRECTION

## Art Style

The first release uses a simple, friendly, readable 2D style.

Preferred characteristics:

- soft colors
- rounded UI panels
- clear silhouettes
- simple top-down farm elements
- limited detail
- consistent scale
- clean icons
- calm presentation

Placeholder art is acceptable.

The game does not require polished production art to be considered functionally complete.

---

## Required Visual Assets

Minimum visual assets:

- farm background
- empty soil plot
- locked plot
- wheat seeded or early state
- wheat growing state
- wheat ready state
- carrot seeded or early state
- carrot growing state
- carrot ready state
- strawberry seeded or early state
- strawberry growing state
- strawberry ready state
- wheat icon
- carrot icon
- strawberry icon
- coin icon
- reputation icon
- Mara portrait
- Rowan portrait
- Elsie portrait
- five bridge states
- completion badge
- standard UI buttons and panels

Assets may be simple shapes or temporary illustrations.

---

# CONTENT REQUIREMENTS

The first release contains:

- 3 crops
- 12 plots
- 3 villagers
- 6 order templates
- 6 reputation levels
- 1 seed store
- 1 Town Board
- 1 community restoration project
- 1 completion state
- 1 short tutorial
- 1 save slot

Do not expand these counts during the first implementation unless explicitly approved.

---

# HARD EXCLUSIONS

The following are not part of the first release:

- character movement
- player avatar creation
- animals
- barns
- crafting machines
- recipes
- tools
- watering
- fertilizer
- crop failure
- weeds
- soil quality
- decorations
- terrain editing
- free-form placement
- buildings
- multiple maps
- explorable town
- villager movement
- villager schedules
- relationship meters
- dialogue trees
- romance
- weather
- seasons
- day and night cycle
- festivals
- achievements beyond the bridge completion marker
- daily rewards
- login streaks
- notifications
- cloud saves
- multiple save slots
- multiplayer
- social requests
- leaderboards
- advertisements
- rewarded ads
- in-app purchases
- premium currency
- analytics
- accounts
- backend services
- remote configuration
- downloadable content
- procedural map generation
- multiple farms
- multiple bridge-style projects
- localization framework
- advanced anti-cheat

Do not create placeholder systems for excluded features.

---

# MONETIZATION

The first release contains no monetization.

Do not implement:

- ads
- rewarded video
- interstitials
- banners
- in-app purchases
- premium currency
- subscriptions
- paid boosters

Monetization may be evaluated after the core game is proven fun and stable.

---

# ANALYTICS AND ONLINE SERVICES

The first release is fully offline.

Do not implement:

- accounts
- login
- cloud sync
- remote analytics
- telemetry
- leaderboards
- social sharing
- remote content
- API calls

Local debug logging is acceptable.

---

# FAILURE PREVENTION

The game must prevent permanent dead-ends.

Potential dead-end scenarios include:

- zero coins
- zero seeds
- no harvested crops
- all active orders requiring unavailable crops
- progression blocked by impossible orders

The approved starting economy should avoid these situations.

If testing reveals a real dead-end risk, the product must add one minimal recovery mechanism before release.

Possible recovery mechanisms include:

- one free wheat seed when the player has no seeds, no crops, and insufficient coins
- one guaranteed basic wheat order
- a small one-time recovery grant

Do not implement a recovery mechanism unless the risk is confirmed or explicitly approved.

---

# PRODUCT ACCEPTANCE CRITERIA

The first release is product-complete when all of the following are true:

## New Game

- A new player starts with the approved resources.
- The game opens without errors.
- The player can understand the first action.
- The tutorial can be completed or skipped.

## Farming

- The player can select a seed.
- The player can plant an unlocked crop.
- One seed is consumed.
- Crops grow using real elapsed time.
- Crops continue growing while the game is closed.
- Ready crops can be harvested.
- Harvested crops enter inventory.
- Plots return to empty after harvest.

## Store

- The player can buy unlocked seeds.
- Purchases validate coin balance.
- Locked crops cannot be purchased.
- Invalid purchases do not modify state.

## Orders

- Three active orders are available.
- Orders use only unlocked crops.
- At least one accessible order is available.
- Delivery validates inventory.
- Delivery consumes crops exactly once.
- Rewards are granted exactly once.
- Completed orders are replaced.
- Active orders persist after restart.

## Progression

- Reputation is earned from orders.
- Reputation levels are calculated correctly.
- Carrots unlock at Level 2.
- Additional plots become available at Level 3.
- Strawberries unlock at Level 4.
- Later plots unlock at Levels 5 and 6.
- Purchased plots remain unlocked.

## Bridge

- The player can make valid crop contributions.
- Invalid contributions do not consume crops.
- Bridge progress updates correctly.
- Visual milestones update.
- The bridge can reach 100 points.
- Completion is shown once.
- Completion persists.
- The player can continue playing afterward.

## Persistence

- Progress survives application restart.
- Crop timers survive restart.
- Orders survive restart.
- Settings survive restart.
- Reset progress creates a clean new game.
- Missing or malformed save data does not permanently break the game.

## Mobile

- The Android build launches.
- Touch input works.
- Text remains readable.
- UI fits the supported landscape resolution.
- Safe areas do not hide required controls.
- No editor-only dependency prevents the build.

---

# RELEASE DEFINITION

Cloverstone Valley: First Harvest is ready for release when:

- all product acceptance criteria pass
- the full core loop is playable
- the bridge can be completed
- progress saves reliably
- there are no known blockers
- there are no related debugger errors
- there is no permanent dead-end through normal play
- the Android build runs on at least one physical device
- all unfinished features are removed or clearly excluded

The release does not require production-quality art.

It does require complete and reliable behavior.

---

# FUTURE EXPANSION

Future versions may consider:

- animals
- crafting
- additional crops
- additional community projects
- seasonal content
- more villagers
- decorations
- achievements
- optional monetization
- cloud saves
- multiple farms
- expanded story content

These ideas are not approved for the first release.

Do not implement them unless this document is updated.
