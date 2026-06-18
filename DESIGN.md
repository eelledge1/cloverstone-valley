# DESIGN.md

## 1. Document Purpose

This document defines the approved user experience, interface behavior, visual direction, interaction rules, responsive layout, accessibility requirements, and presentation standards for **Cloverstone Valley: First Harvest**.

It is the source of truth for:

- screen layout
- navigation
- touch interactions
- farm presentation
- panel behavior
- visual hierarchy
- button states
- crop states
- order-card layout
- bridge presentation
- tutorial behavior
- feedback messages
- animation
- audio feedback
- placeholder art
- responsive behavior
- mobile safe-area handling
- accessibility and readability

All implementation must also follow:

1. `AGENTS.md`
2. `PRODUCT.md`
3. `ARCHITECTURE.md`
4. this `DESIGN.md`
5. `TASKS.md`
6. `TESTING.md`

If a visual choice is not defined here, choose the simplest option that is readable, touch-friendly, consistent, and fast to implement.

Do not add decorative complexity that delays core functionality.

---

## 2. Experience Principles

Cloverstone Valley should feel:

- calm
- welcoming
- readable
- predictable
- responsive
- low-pressure
- rewarding
- easy to resume
- visually coherent

The interface should help the player answer these questions immediately:

1. What can I do now?
2. What is ready?
3. What do I need next?
4. What progress did I make?
5. What is locked and why?
6. What will happen if I tap this?

The interface should never make the player guess whether an action succeeded.

---

## 3. Design Priorities

Use this priority order when tradeoffs appear:

1. functional correctness
2. touch usability
3. readability
4. clear state communication
5. responsive layout
6. consistency
7. visual polish
8. decorative detail

A less decorative screen that is clear and reliable is better than a visually complex screen that is difficult to understand.

---

## 4. Target Platform and Orientation

Primary target:

```text
Android phone
Landscape orientation
Touch input
Offline play
```

Secondary test target:

```text
Windows desktop
Mouse input for development
```

The Windows build should preserve the same interaction model as mobile.

Do not create desktop-only hover behavior.

Do not require keyboard shortcuts.

---

## 5. Reference Resolution

Use a landscape reference resolution of:

```text
1920 x 1080
```

Recommended Godot project settings:

```text
Display > Window > Size > Viewport Width: 1920
Display > Window > Size > Viewport Height: 1080
Display > Window > Stretch > Mode: canvas_items
Display > Window > Stretch > Aspect: expand
Display > Window > Handheld > Orientation: landscape
```

The UI must remain usable at common 16:9 and wider phone aspect ratios.

Support at minimum:

- 1280 x 720
- 1600 x 900
- 1920 x 1080
- 2340 x 1080
- 2400 x 1080

Do not rely on exact pixel placement.

Use anchors, containers, margins, and minimum sizes.

---

## 6. Safe Area

The interface must respect mobile display cutouts and rounded corners.

The root scene should calculate safe-area margins and apply them to the main layout.

Required rules:

- top resource text must not touch a camera cutout
- bottom navigation must not overlap gesture areas
- modal close buttons must stay inside the safe area
- no required control may sit in the outermost 24 reference pixels
- overlays must cover the full viewport but place interactive content inside the safe area

Use a `MarginContainer` around the main interactive layout.

Fallback safe margins:

```text
Left: 32
Right: 32
Top: 24
Bottom: 24
```

Actual device safe-area values should replace these when available.

---

## 7. Layout Grid

Use a simple spacing system based on 8 reference pixels.

Approved spacing values:

```text
4: very tight internal spacing
8: small spacing
12: compact card spacing
16: standard spacing
24: section spacing
32: major spacing
48: large separation
64: overlay and edge spacing
```

Avoid arbitrary margins such as 13, 19, or 27 unless required by an asset.

---

## 8. Touch Targets

Minimum interactive size:

```text
96 x 96 reference pixels
```

Preferred primary button height:

```text
88 to 104 reference pixels
```

Minimum spacing between separate touch targets:

```text
12 reference pixels
```

Farm plots may be larger.

Small icons must not be the only tap target.

The entire visible button or card action region should respond to touch.

---

## 9. Typography

Use one readable sans-serif font family for all UI.

Preferred fallback:

- Noto Sans
- Atkinson Hyperlegible
- Open Sans
- another clearly licensed readable sans-serif font

Do not use decorative script fonts for functional text.

Recommended type scale at 1920 x 1080:

```text
Display title: 52
Screen title: 42
Section title: 34
Card title: 30
Primary body: 26
Secondary body: 22
Button label: 26
Small label: 20
Countdown: 22
Toast text: 24
```

Text must remain readable after scaling to 1280 x 720.

Avoid text below 18 reference pixels.

Use bold or semibold weight for:

- screen titles
- resource counts
- order rewards
- primary buttons
- completion headings

Use regular weight for body text.

---

## 10. Text Rules

Keep language brief and direct.

Prefer:

```text
Not enough coins
Ready to harvest
Carrots unlock at Reputation Level 2
You need 2 more wheat
```

Avoid:

```text
Unfortunately, you currently do not possess a sufficient number of coins to complete this transaction.
```

Use sentence case.

Do not use all caps for long labels.

Do not use punctuation-heavy error messages.

---

## 11. Color Direction

The game should use a calm natural palette.

Suggested base palette:

```text
Background sky or distance: soft blue-gray
Grass: muted warm green
Soil: medium warm brown
Primary panel: warm cream
Secondary panel: light parchment
Primary action: deep green
Secondary action: muted teal
Coin accent: warm gold
Reputation accent: soft blue
Ready accent: warm yellow-green
Locked state: gray-brown
Error: muted brick red
Success: medium green
Overlay: dark translucent neutral
```

Exact colors may change during art production.

The implementation must preserve contrast and state distinction.

Do not rely only on color to communicate:

- locked
- ready
- disabled
- selected
- completed
- error

Use icons, labels, borders, overlays, and shape changes as needed.

---

## 12. Design Tokens

Create a small set of reusable theme values.

Suggested constants:

```text
Corner radius: 18
Card corner radius: 16
Button corner radius: 14
Panel border width: 3
Selected border width: 5
Disabled opacity: 0.55
Overlay opacity: 0.65
Standard shadow offset: 0, 6
Standard shadow blur: 12
```

Godot themes should centralize common button, panel, label, and progress-bar styles.

Do not duplicate custom StyleBoxes across many scenes when one Theme resource can provide the same result.

---

## 13. Main Visual Hierarchy

The player should see information in this order:

1. active gameplay area
2. ready crops or actionable state
3. coins and reputation
4. primary navigation
5. secondary status information
6. decorative background

The background must never compete with crop plots or UI text.

---

## 14. Screen Structure

The game contains four primary screens:

1. Farm
2. Store
3. Town Board
4. Bridge

The game also contains overlays:

- Settings
- Tutorial
- Completion
- Confirmation
- Toast feedback

Only one primary screen is visible at a time.

Overlays appear above the active primary screen.

---

## 15. Top Bar

The top bar is persistent across all primary screens.

Recommended layout:

```text
[Game title or small logo] [Coins] [Reputation] [Spacer] [Settings]
```

The title may be omitted on smaller screens if space is limited.

Required content:

- coin icon
- coin count
- reputation icon
- reputation level
- optional reputation progress text
- Settings button

Preferred representation:

```text
Coins: icon + numeric count
Reputation: icon + "Level 2" + progress bar or "7 / 12"
```

Do not show too many metrics.

Bridge progress belongs on the Bridge screen.

Seed counts belong in the Farm or Store.

---

## 16. Bottom Navigation

The bottom navigation is persistent.

Required tabs:

- Farm
- Store
- Town Board
- Bridge

Each tab uses:

- icon
- text label
- selected state
- large touch area

Selected tab:

- stronger background
- thicker border or underline
- brighter icon
- bold label

Unselected tab:

- neutral background
- readable icon
- readable label

Do not disable navigation during normal gameplay.

Navigation should switch screens immediately.

Do not animate navigation longer than 200 milliseconds.

---

## 17. Farm Screen Layout

The Farm screen is the default screen.

Recommended structure:

```text
FarmScreen
├── FarmHeader
│   ├── ScreenTitle
│   └── OptionalStatusText
├── MainFarmArea
│   ├── FarmBoard
│   └── OptionalFarmDecoration
└── SeedSelector
```

The farm grid is the dominant visual element.

The seed selector remains visible or appears when the player taps an empty plot.

For faster play, the preferred first-release behavior is:

- show the seed selector at the bottom of the Farm screen
- allow persistent seed selection
- allow rapid planting across several empty plots

---

## 18. Farm Board

Use a 4-column by 3-row grid.

```text
4 columns
3 rows
12 total plots
```

Landscape layout provides enough space for large touch targets.

The grid should occupy roughly 65 to 75 percent of the Farm screen’s available vertical space.

Use equal plot sizes.

Recommended minimum plot size:

```text
180 x 180 reference pixels
```

Recommended gap:

```text
20 to 28 reference pixels
```

If the available width becomes limited, reduce the plot size but preserve touch usability.

Do not allow the grid to scroll in the first release.

All 12 plots should remain visible.

---

## 19. Plot Visual Anatomy

Each plot should visually contain:

- soil base
- crop art
- lock overlay when locked
- countdown or status label
- ready indicator
- optional purchase cost
- optional selected feedback

Suggested hierarchy:

```text
CropPlot
├── Soil
├── CropVisual
├── StateOverlay
├── ReadyBadge
├── TimerLabel
├── LockIcon
└── CostLabel
```

The plot border and overlay should communicate state before the player reads text.

---

## 20. Plot States

### Locked Plot

Visual treatment:

- darkened soil
- lock icon
- reduced saturation
- border in locked-state color
- cost or requirement label

Tap behavior:

- if reputation is insufficient, show required reputation level
- if reputation is sufficient but coins are insufficient, show coin cost and shortage
- if purchase is available, show or execute purchase according to `DESIGN.md` interaction rule below

Preferred purchase interaction:

1. tap locked plot
2. show compact confirmation dialog
3. show plot cost
4. confirm purchase
5. unlock plot
6. refresh Farm screen

Do not purchase immediately on first tap.

---

### Empty Plot

Visual treatment:

- clean soil
- normal border
- no crop
- subtle plus or planting cue when no crop is selected
- selected crop preview may appear on press

Tap behavior:

- if a crop is selected and seeds exist, plant immediately
- if no crop is selected, focus or pulse the seed selector
- if selected crop has zero seeds, show no-seeds message

---

### Growing Plot

Visual treatment:

- crop growing sprite
- countdown label
- progress ring or progress bar optional
- no Ready badge

Tap behavior:

- show crop name and remaining time
- do not open a modal unless needed
- use a toast or small inline label

Countdown format:

```text
Under 60 seconds: 42s
Under 60 minutes: 4m 12s
60 minutes or more: 1h 20m
```

The current release’s approved crop times are short, but the format should remain robust.

---

### Ready Plot

Visual treatment:

- mature crop sprite
- bright Ready badge
- subtle pulse or scale animation
- high-contrast border
- no countdown

Tap behavior:

- harvest immediately
- show crop gain feedback
- return plot to empty
- save

Ready state must remain recognizable without animation.

---

## 21. Seed Selector

The seed selector contains one button per crop:

- Wheat
- Carrot
- Strawberry
- Clear selection

Each crop button displays:

- crop icon
- crop name
- owned seed count
- selected state
- lock state

Preferred button label:

```text
Wheat
Seeds: 4
```

Selected crop:

- thick border
- checkmark
- slightly raised or brightened background

Locked crop:

- lock icon
- unlock level
- disabled interaction

Zero-seed crop:

- remains selectable only if the design wants to direct the player to the Store
- preferred behavior: disabled plant selection with a Store shortcut or clear message

Recommended first-release behavior:

- tapping a zero-seed unlocked crop shows `No wheat seeds. Visit the Store.`
- do not auto-navigate without player intent

---

## 22. Seed Selection Persistence

Seed selection is temporary and not saved.

After planting:

- keep the crop selected
- update the displayed seed count
- clear selection automatically when seed count reaches zero
- allow manual clear through the selector

This supports rapid planting.

---

## 23. Farm Feedback

On planting:

- short soil or scale animation
- crop early-state sprite appears
- seed count updates
- optional `Planted wheat` toast
- plant SFX

On harvest:

- crop sprite lifts or scales
- small `+2 Wheat` floating label
- crop disappears
- inventory updates
- harvest SFX

Do not require a confirmation to plant or harvest.

---

## 24. Store Screen Layout

Recommended structure:

```text
StorePanel
├── ScreenHeader
│   ├── Title: Seed Store
│   └── CoinCount
├── CropCardGrid
│   ├── WheatCard
│   ├── CarrotCard
│   └── StrawberryCard
└── OptionalHelpText
```

Use one row of three cards in landscape mode.

If the cards cannot fit at the smallest supported resolution, use a horizontal scrolling container.

Preferred behavior is no scrolling at common phone sizes.

---

## 25. Crop Store Card

Each card displays:

- crop icon
- crop name
- growth time
- harvest quantity
- seed price
- owned seed count
- lock status
- Buy button

Recommended content order:

```text
Crop icon
Crop name
Grow time
Harvest amount
Cost
Owned seeds
Buy button
```

Example:

```text
Wheat
Grows in 20s
Harvest: 2
Cost: 2 coins
Owned: 5
[Buy 1]
```

Optional only when implementation remains simple:

```text
[Buy 1] [Buy 5]
```

Do not add Buy 5 unless Buy 1 is already complete and stable.

---

## 26. Store Card States

### Available

- full color
- Buy button enabled when affordable
- current seed count visible

### Insufficient Coins

- Buy button disabled
- price remains visible
- button label may remain `Buy`
- tapping disabled control is not required
- panel may show `Need 2 more coins`

### Locked

- darkened card
- lock icon
- Buy button hidden or disabled
- unlock text shown

Example:

```text
Unlocks at Reputation Level 2
```

Do not hide locked crops completely.

Visibility supports anticipation and progression.

---

## 27. Store Purchase Feedback

Successful purchase:

- coin count decreases immediately
- seed count increases immediately
- short button press animation
- optional `Bought 1 wheat seed` toast
- purchase SFX or standard click

Failed purchase:

- no state change
- short error toast
- optional subtle horizontal shake on Buy button
- error SFX only if not irritating

Do not show a confirmation for buying one seed.

---

## 28. Town Board Screen Layout

Recommended structure:

```text
TownBoardPanel
├── ScreenHeader
│   ├── Title: Town Board
│   └── Subtitle: Help the valley and earn reputation
└── OrderCards
    ├── OrderCard1
    ├── OrderCard2
    └── OrderCard3
```

Use three cards in one horizontal row.

If the smallest supported layout is too narrow, allow horizontal scrolling.

Cards should remain large enough to show requirements clearly.

---

## 29. Order Card Anatomy

Each order card displays:

- villager portrait
- villager name
- request phrase
- required crop rows
- current owned quantities
- coin reward
- reputation reward
- Deliver button

Suggested structure:

```text
OrderCard
├── VillagerHeader
│   ├── Portrait
│   ├── Name
│   └── RequestText
├── Requirements
│   ├── RequirementRow
│   └── RequirementRow
├── Rewards
│   ├── CoinReward
│   └── ReputationReward
└── DeliverButton
```

---

## 30. Requirement Row

Each requirement row displays:

- crop icon
- crop name
- owned quantity
- required quantity
- met or unmet indicator

Example:

```text
[Wheat icon] Wheat  3 / 4
```

When met:

- checkmark
- success styling
- still readable without relying on green alone

When unmet:

- missing amount shown
- no checkmark

Do not show only `4 Wheat`.

The player should see current progress.

---

## 31. Order Delivery States

### Ready to Deliver

- Deliver button enabled
- positive emphasis
- all requirements visibly complete

### Not Ready

- Deliver button disabled
- missing requirements remain visible

### Delivery Success

- card briefly shows completion feedback
- rewards animate or update
- card is replaced
- order-complete SFX
- optional toast such as `Order completed: +12 coins, +1 reputation`

Replacement should occur quickly.

Do not leave a completed card permanently visible.

---

## 32. Villager Presentation

Villager portraits are static.

Portrait style should be consistent:

- head-and-shoulders crop
- simple background shape
- friendly readable silhouette
- no detailed animation required

Each villager should have a distinct primary visual cue:

```text
Mara: bakery or wheat cue
Rowan: gardening or leaf cue
Elsie: inn or serving cue
```

Do not rely on portrait color alone to distinguish villagers.

Their names remain visible.

---

## 33. Bridge Screen Layout

Recommended structure:

```text
BridgePanel
├── ScreenHeader
│   ├── Title: Restore Cloverstone Bridge
│   └── ProgressText
├── BridgeVisual
├── ProgressBar
├── MilestoneText
└── ContributionCards
    ├── WheatContribution
    ├── CarrotContribution
    └── StrawberryContribution
```

The bridge visual is the main focal point.

Contribution controls sit below or beside it depending on available width.

Preferred landscape arrangement:

```text
Left 55 percent: bridge visual and progress
Right 45 percent: contribution cards
```

At smaller widths, stack vertically if needed.

---

## 34. Bridge Progress Presentation

Display:

- current points
- required points
- progress bar
- current milestone label
- current bridge visual state

Example:

```text
Restoration: 42 / 100
First repairs underway
```

Milestone labels:

```text
0 to 24: The bridge is badly damaged
25 to 49: First repairs underway
50 to 74: Halfway restored
75 to 99: Nearly complete
100: Cloverstone Bridge restored
```

The progress bar should animate quickly to the new value.

Maximum animation duration:

```text
400 milliseconds
```

---

## 35. Contribution Cards

Each card displays:

- crop icon
- crop name
- quantity required
- points awarded
- owned quantity
- Contribute button
- lock state where relevant

Example:

```text
Wheat
Use 5
Gain 5 bridge points
Owned: 8
[Contribute]
```

The button is enabled only when:

- the crop is unlocked
- the player owns enough
- the bridge is not complete

---

## 36. Bridge Completion Presentation

When the bridge reaches 100 points:

1. save completion state
2. update bridge art
3. show completion overlay
4. play completion SFX
5. show villager thank-you message
6. show completion badge or marker
7. allow player to dismiss overlay
8. return to normal play

Completion overlay content:

```text
Cloverstone Bridge Restored

The valley is connected again, and your farm has become part of the community’s future.

[Continue]
```

The bridge screen remains usable after completion.

Contribution buttons become disabled or hidden.

Preferred final label:

```text
Restoration Complete
```

---

## 37. Settings Overlay

Settings appears as a modal panel.

Required controls:

- Music toggle
- Sound Effects toggle
- Skip Tutorial, when tutorial is active
- Reset Progress
- Close

Recommended width:

```text
600 to 760 reference pixels
```

The background behind Settings is dimmed.

Tapping outside the panel may close it, except when a confirmation is active.

---

## 38. Toggle Design

Use labeled toggles.

Example:

```text
Music                  On
Sound Effects          On
```

The state must be understandable without color.

Use:

- text label
- switch position
- On or Off text

Apply the audio change immediately.

Save immediately.

---

## 39. Reset Progress Flow

Reset is destructive.

Required interaction:

1. player taps `Reset Progress`
2. confirmation dialog opens
3. dialog explains that all progress will be erased
4. player selects `Cancel` or `Reset`
5. only explicit Reset confirms deletion
6. game creates clean new state
7. player returns to first-run experience

Confirmation copy:

```text
Reset all progress?

This will erase your farm, coins, crops, orders, reputation, and bridge progress. This cannot be undone.

[Cancel] [Reset]
```

Use destructive styling on the final Reset button.

Do not place Reset beside Close without visual separation.

---

## 40. Tutorial Overlay

The tutorial is a short guided sequence.

It should not become a complex framework.

Required elements:

- instruction card
- optional pointer or highlight
- dimmed non-target areas
- Skip button
- Next button only when the step is informational
- gameplay action advances action-based steps

The overlay must not completely obscure the target control.

---

## 41. Tutorial Steps

### Step 0: Welcome

Text:

```text
Welcome to Cloverstone Valley.

Your farm can help restore the community.
```

Action:

```text
Continue
```

---

### Step 1: Select Wheat

Text:

```text
Start with wheat. Select the wheat seed below.
```

Target:

- Wheat seed button

Advance:

- successful wheat selection

---

### Step 2: Plant Wheat

Text:

```text
Tap an empty plot to plant wheat.
```

Target:

- first empty plot

Advance:

- successful wheat planting

---

### Step 3: Crop Timer

Text:

```text
Crops continue growing while the game is closed.
```

Target:

- planted wheat plot

Advance:

- Continue button

---

### Step 4: Harvest

Text:

```text
Your wheat is ready. Tap the plot to harvest it.
```

Target:

- ready wheat plot

Advance:

- successful harvest

The tutorial crop may use a shortened timer.

---

### Step 5: Town Board

Text:

```text
Villagers post requests on the Town Board.
```

Target:

- Town Board navigation tab

Advance:

- Town Board opened

---

### Step 6: Complete Order

Text:

```text
Deliver crops to earn coins and reputation.
```

Target:

- introductory order

Advance:

- successful order completion

The introductory order must be completable with tutorial resources.

---

### Step 7: Bridge

Text:

```text
Use harvested crops to help restore Cloverstone Bridge.
```

Target:

- Bridge navigation tab

Advance:

- Bridge opened

---

### Step 8: Finish

Text:

```text
Keep farming, helping villagers, and restoring the bridge.
```

Action:

```text
Start Playing
```

Advance:

- mark tutorial complete

---

## 42. Tutorial Skip

Skip is always available from the tutorial instruction card or Settings.

Skip confirmation is not required.

On skip:

- mark tutorial skipped
- remove tutorial input blocking
- preserve current valid game state
- do not grant unearned resources
- save

---

## 43. Toast Messages

Use toasts for brief feedback.

Toast placement:

```text
Upper center below Top Bar
```

Alternative:

```text
Lower center above Bottom Navigation
```

Choose one placement and use it consistently.

Toast duration:

```text
1.5 to 2.5 seconds
```

Error toasts may remain up to 3 seconds.

Only one toast should dominate at a time.

A short queue is acceptable.

Do not stack many overlapping toasts.

---

## 44. Approved Toast Copy

### Farming

```text
Planted wheat
No wheat seeds
This plot is locked
Ready in 14 seconds
Harvested 2 wheat
```

### Store

```text
Bought 1 wheat seed
Not enough coins
Carrots unlock at Reputation Level 2
```

### Orders

```text
You need 2 more wheat
Order completed
+12 coins
+1 reputation
```

Rewards may be combined:

```text
Order completed: +12 coins, +1 reputation
```

### Bridge

```text
Contributed 5 wheat
Bridge progress +5
Not enough carrots
Cloverstone Bridge restored
```

### Save and Recovery

Normal save success should not show a toast.

Recovery may show:

```text
Save data was repaired
```

Only show this when useful to the player.

---

## 45. Confirmation Dialogs

Use confirmation dialogs only for:

- buying a locked plot
- resetting progress
- potentially quitting on desktop, if required

Do not confirm:

- planting
- harvesting
- buying one seed
- completing an order
- bridge contribution

Excess confirmation slows the core loop.

---

## 46. Loading and Startup

The game is small and should load quickly.

Startup presentation:

1. optional simple branded splash
2. load Main scene
3. initialize game
4. show Farm screen

If initialization takes more than a visible moment, show:

```text
Loading Cloverstone Valley...
```

Do not create a complex loading screen.

Do not show empty panels before game state is ready.

---

## 47. Pause and Resume

When the app resumes:

- update crop readiness
- refresh visible countdowns
- refresh resources
- refresh order readiness
- retain the previously active screen when practical

If the active screen cannot be preserved safely, return to Farm.

Do not show a full-screen offline earnings dialog.

The current release does not have passive coin income.

Ready crops should simply appear ready.

---

## 48. Animation Principles

Animations should:

- confirm actions
- draw attention to ready crops
- show progress
- remain brief
- never block input unnecessarily

Animations should not:

- delay repeated planting
- hide important information
- create motion overload
- run continuously across the whole screen
- be required to understand state

---

## 49. Animation Durations

Recommended durations:

```text
Button press: 80 to 120 ms
Panel fade: 120 to 180 ms
Tab switch: 120 to 180 ms
Plant feedback: 180 to 250 ms
Harvest feedback: 250 to 400 ms
Card completion: 250 to 400 ms
Progress bar change: 250 to 400 ms
Completion overlay entrance: 300 to 500 ms
Ready crop pulse cycle: 900 to 1400 ms
```

Do not exceed 500 milliseconds for normal interaction transitions.

---

## 50. Ready Crop Animation

Preferred animation:

- scale from 1.0 to 1.05 and back
- subtle glow or border change
- Ready badge remains visible

Do not use rapid flashing.

Do not animate all ready plots in perfect synchronization if that creates visual noise.

A small phase offset is optional.

---

## 51. Harvest Animation

Recommended sequence:

1. crop scales up slightly
2. crop moves upward a small amount
3. `+Quantity Crop` text appears
4. crop fades out
5. empty soil state appears

Total duration:

```text
300 to 400 ms
```

The game state should update immediately.

The animation is presentation only.

---

## 52. Audio Feedback

Required sounds:

- standard button click
- planting
- harvesting
- order completion
- bridge contribution
- bridge completion
- optional soft error

Audio should be:

- brief
- gentle
- non-intrusive
- consistent in volume

Do not use loud arcade-style sounds.

Background music should loop smoothly.

Music must not restart on every screen navigation.

---

## 53. Placeholder Art Strategy

Placeholder art is acceptable and expected.

The placeholder set should remain consistent.

Preferred placeholder style:

- flat vector-like shapes
- clean outlines
- limited palette
- simple shading
- readable at small sizes

Do not mix:

- pixel art
- painted art
- photorealistic art
- highly detailed 3D renders

Use one visual language.

---

## 54. Crop Asset States

Each crop requires at minimum:

- growing state
- ready state
- inventory icon

Optional:

- seeded or sprout state

For the first release, the growing state may represent the entire growth period.

Required filenames:

```text
wheat_growing.png
wheat_ready.png
wheat_icon.png

carrot_growing.png
carrot_ready.png
carrot_icon.png

strawberry_growing.png
strawberry_ready.png
strawberry_icon.png
```

Use transparent backgrounds for crop sprites.

---

## 55. Plot Assets

Required:

```text
plot_empty.png
plot_locked.png
plot_selected_overlay.png
ready_badge.png
lock_icon.png
```

These may be composed through Godot styles instead of unique images when practical.

The lock state must remain readable even if the texture fails to load.

Text and icon fallback should exist.

---

## 56. Bridge Assets

Required bridge states:

```text
bridge_0_damaged.png
bridge_1_first_repairs.png
bridge_2_halfway.png
bridge_3_nearly_complete.png
bridge_4_restored.png
```

All bridge images must use:

- same dimensions
- same camera angle
- same bridge position
- same background composition

Only the restoration state should change.

This prevents visible jumping between milestone images.

---

## 57. Villager Assets

Required:

```text
mara_portrait.png
rowan_portrait.png
elsie_portrait.png
```

Portrait dimensions should match.

Recommended aspect ratio:

```text
1:1
```

Recommended import size:

```text
512 x 512
```

The UI may display them at smaller sizes.

---

## 58. Iconography

Required icons:

- coin
- reputation
- wheat
- carrot
- strawberry
- Farm tab
- Store tab
- Town Board tab
- Bridge tab
- Settings
- lock
- checkmark
- close
- music
- sound effects

Icons should:

- use similar stroke weight
- remain readable at small size
- have transparent backgrounds
- not contain text

---

## 59. Panel and Button Styling

Primary panel:

- warm light background
- dark readable text
- soft border
- modest shadow
- rounded corners

Primary action button:

- strong green or teal
- high-contrast light text
- clear pressed state
- clear disabled state

Secondary button:

- lighter neutral fill
- dark text
- visible border

Destructive button:

- muted red
- high-contrast text
- only for Reset confirmation

Locked or disabled:

- reduced saturation
- lower contrast
- visible disabled icon or label
- no hover-only explanation

---

## 60. Button States

Every button must support:

- normal
- pressed
- disabled
- focused, for desktop accessibility when practical

Selected navigation and seed buttons also support:

- selected

Pressed state should visibly change scale, color, or depth.

Disabled buttons must not appear active.

---

## 61. Progress Bars

Use progress bars for:

- reputation progress, optional
- bridge restoration

Bridge progress bar is required.

Progress bars must include text.

Example:

```text
42 / 100
```

Do not rely on bar fill alone.

---

## 62. Empty and Error States

### Town Board Temporary Empty State

If orders are still loading or regenerating:

```text
Preparing new requests...
```

This should be brief.

The final game should maintain three active orders.

### Missing Asset Fallback

If an asset is missing:

- preserve layout
- show placeholder texture
- log a clear error
- do not crash

### Save Recovery

If the save cannot be recovered:

- create a valid new game
- show a simple recovery message
- keep the game playable

---

## 63. Accessibility

The first release must support practical visual accessibility.

Required:

- readable text
- strong contrast
- text labels with icons
- clear selected states
- clear disabled states
- no color-only communication
- large touch targets
- no hover-only information
- no rapid flashing
- no forced precision dragging
- no timed order expiration
- no required audio cues

Audio may reinforce state but never be the only signal.

---

## 64. Color-Blind Safety

Use at least two signals for important state.

Examples:

Ready crop:

- bright border
- Ready badge
- mature crop art
- optional pulse

Requirement met:

- checkmark
- owned count
- styling change

Locked crop:

- lock icon
- text
- reduced saturation

Error:

- message text
- icon
- red accent

---

## 65. Reduced Motion Consideration

A formal reduced-motion setting is not required for the first release.

Still avoid:

- large camera movement
- screen shake
- flashing
- fast repeated pulses
- long parallax motion
- mandatory animated backgrounds

Animations should remain subtle and optional to understanding.

---

## 66. Input Rules

Supported normal input:

- tap
- mouse click

Not required:

- drag
- swipe
- pinch
- multi-touch gestures
- keyboard typing
- long press
- double tap

Use one-tap actions wherever possible.

---

## 67. Back Button Behavior

On Android Back:

1. close active confirmation dialog
2. close Settings or another overlay
3. if a primary panel other than Farm is active, return to Farm
4. if Farm is active, allow normal platform exit behavior or show a simple quit confirmation if required

Do not exit immediately while an overlay is open.

---

## 68. Screen-Specific Acceptance Criteria

### Farm

```text
[ ] All 12 plots are visible.
[ ] Locked, empty, growing, and ready states are distinct.
[ ] Countdown text is readable.
[ ] Ready plots are obvious.
[ ] Seed counts are visible.
[ ] Selected seed is obvious.
[ ] Plant and harvest use one tap.
[ ] Locked plot purchase requires confirmation.
[ ] UI fits the smallest supported resolution.
```

### Store

```text
[ ] All three crops are visible.
[ ] Locked crops remain visible.
[ ] Cost, grow time, and owned seeds are readable.
[ ] Buy state changes correctly with coin balance.
[ ] Successful purchase updates immediately.
[ ] Failed purchase provides clear feedback.
```

### Town Board

```text
[ ] Three orders are shown.
[ ] Villager identity is clear.
[ ] Requirements show owned and required amounts.
[ ] Rewards are readable.
[ ] Deliver state is obvious.
[ ] Completed orders are replaced.
[ ] Cards remain usable at small landscape sizes.
```

### Bridge

```text
[ ] Bridge image is the main focus.
[ ] Progress is shown as text and bar.
[ ] Contribution costs and gains are clear.
[ ] Unavailable contributions are disabled.
[ ] Milestone art updates correctly.
[ ] Completion overlay appears once.
[ ] Continued play remains available.
```

### Settings

```text
[ ] Music and SFX states are clear.
[ ] Changes apply immediately.
[ ] Reset is visually separated.
[ ] Reset requires confirmation.
[ ] Close is always available.
```

### Tutorial

```text
[ ] Instructions are short.
[ ] Target controls remain visible.
[ ] Action steps advance only after success.
[ ] Skip is available.
[ ] Tutorial progress survives restart.
```

---

## 69. Responsive Acceptance Criteria

At every supported resolution:

```text
[ ] Top Bar remains inside the safe area.
[ ] Bottom Navigation remains inside the safe area.
[ ] Text does not overlap icons.
[ ] Buttons do not clip labels.
[ ] Farm plots remain tappable.
[ ] Primary panels remain visible without unintended overflow.
[ ] Modal buttons remain reachable.
[ ] No required control is hidden behind a cutout.
[ ] No horizontal scrolling is required on Farm.
```

Horizontal scrolling is permitted only for card collections when unavoidable at the smallest width.

---

## 70. Visual QA Checklist

Before marking UI work complete:

```text
[ ] Spacing uses the approved scale.
[ ] Text uses the approved hierarchy.
[ ] Touch targets meet minimum size.
[ ] Disabled states are visible.
[ ] Selected states are visible.
[ ] Locked states explain requirements.
[ ] Icons and labels align.
[ ] No text is clipped.
[ ] No panel extends outside the safe area.
[ ] Placeholder assets use one consistent style.
[ ] Animations are brief.
[ ] UI remains understandable without sound.
[ ] UI remains understandable without animation.
[ ] Error messages use plain language.
```

---

## 71. Implementation Guidance for OpenCode

When changing UI:

1. read this document
2. inspect the existing scene tree
3. preserve existing node names when scripts depend on them
4. use containers and anchors
5. avoid hard-coded screen coordinates
6. test at 1920 x 1080
7. test at 1280 x 720
8. test one wide mobile resolution
9. test mouse and touch-equivalent input
10. check for clipped text
11. check disabled and locked states
12. check the Godot debugger
13. update `TASKS.md`
14. stop after the current task

Do not redesign unrelated screens while implementing one component.

---

## 72. Final Design Principle

The correct visual design for Cloverstone Valley is not the most detailed design.

It is the design that makes the player’s next useful action obvious, makes progress satisfying, and keeps every interaction readable and reliable on a phone.

When uncertain:

- simplify the layout
- enlarge the touch target
- shorten the text
- strengthen the state cue
- remove decoration that competes with gameplay
