# CLAUDE.md — Eleven Card Game

## Project Overview

**Eleven** is a browser-based solitaire card game where players select cards from a diamond-shaped pyramid layout that sum to exactly 11. It features 7 rounds of escalating difficulty with a cumulative scoring system.

- **Language**: German UI (`lang="de"` in HTML)
- **Stack**: Vanilla HTML5, CSS3, JavaScript (ES6+) — zero dependencies, no build step
- **Deployment**: Open `index.html` directly in a browser; no server required

---

## Repository Structure

```
eleven-card-demo/
├── index.html         # Game markup (62 lines) — layout, overlays, UI elements
├── elevengame.js      # All game logic (864 lines) — state, rules, animations, input
└── style.css          # All styling (536 lines) — design system, animations, responsive layout
```

There is no `package.json`, build configuration, bundler, transpiler, or test framework.

---

## Running the Game

```bash
# Simply open in a browser
open index.html         # macOS
xdg-open index.html     # Linux
start index.html        # Windows
```

No `npm install`, no build commands, no server required.

---

## Architecture

All game logic lives inside a single `DOMContentLoaded` listener in `elevengame.js`. There is no module system. The code is organized by function group within that single scope:

1. **DOM references** — `$` helper wrapping `querySelector`
2. **Configuration constants** — round timing, scoring, layout
3. **State variables** — `stock`, `wasteStack`, `currentRound`, `roundScore`, etc.
4. **Utility functions** — general helpers
5. **UI helpers** — DOM updates, HUD refresh
6. **Selection logic** — card selection, match validation
7. **Animation helpers** — card flight, particles, popups, glow effects
8. **Input handlers** — pointer/touch event binding
9. **Scoring logic** — point calculations, streak management
10. **Win/lose logic** — round end handling, overlay control
11. **Round orchestration** — deal, reset, transition between rounds
12. **Timer logic** — countdown, time-bar rendering
13. **Generator logic** — biased stock generation

---

## Game Rules & Mechanics

### Card Layout
- 3 diamond-shaped peaks, each containing 9 cards
- Diamond row structure per peak: `[1, 2, 3, 2, 1]` (overlapping pyramids)
- Cards are **covered** when any child cards in the pyramid are still on the board
- Ace = 1, numbered cards = face value (2–10)

### Core Gameplay
- Select open (uncovered) field cards and/or the top waste card that **sum to exactly 11**
- Sum = 11 → cards removed, points awarded
- Sum > 11 → -5 point penalty + shake animation
- Sum < 11 → no action, selection preserved

### Stock & Waste
- 24-card stock generated per round (biased toward complementary values)
- Drawing from stock manually resets the streak
- Using the waste card triggers an automatic draw from stock
- Stock exhausted with no valid moves → round loss

### Progression
| Round | Time (s) | Multiplier |
|-------|----------|------------|
| 1     | 90       | 1.0×       |
| 2     | 85       | 1.3×       |
| 3     | 80       | 1.6×       |
| 4     | 75       | 1.9×       |
| 5     | 70       | 2.2×       |
| 6     | 65       | 2.5×       |
| 7     | 60       | 2.8×       |

### Scoring
| Event                   | Points          |
|-------------------------|-----------------|
| Valid match (base)      | 10              |
| Per field card matched  | +2 each         |
| Streak bonus            | +2 × streak     |
| Peak cleared            | +50             |
| Round win               | +100            |
| Time bonus              | 5 × seconds left|
| Stock bonus             | 10 × cards left |
| Wrong combo penalty     | −5 (no mult.)   |

All bonuses (except penalties) are multiplied by the current round multiplier.

---

## Key State Variables

```javascript
let stock = []                   // Card values remaining in deck
let wasteStack = []              // DOM nodes of played cards (LIFO)
let currentRound = 1
let roundScore = 0
let totalScore = 0
let streak = 0                   // Consecutive valid matches
let clearedPeaks = new Set()     // Which diamonds have been fully cleared
let roundHistory = []            // Per-round result objects
let roundEnding = false          // Guard: prevents duplicate end-round logic
let roundTransitionInProgress = false  // Guard: prevents input during transitions
```

---

## CSS Design System

```css
--card-w: 64px
--card-h: 92px
--card-radius: 12px
--ui-radius: 10px
--accent: #ffdd57   /* gold */
--pos: #2ecc71      /* green — valid action */
--neg: #e74c3c      /* red — invalid/penalty */
```

### Key CSS Animations
| Name          | Purpose                          |
|---------------|----------------------------------|
| `dealFromDeck`| Card arrival pop                 |
| `flipCard`    | Card flip on deal                |
| `shake`       | Invalid/covered card feedback    |
| `glowGreen`   | Valid match highlight            |
| `glowRed`     | Penalty/invalid highlight        |
| `shrinkOut`   | Card removal transition          |
| `popFloat`    | Floating score popup             |
| `sparklePop`  | Peak clear particle effect       |
| `timePulse`   | Time bar pulse when low          |

---

## Naming Conventions

- **Variables/functions**: camelCase (`generateBiasedStock`, `wasteStack`)
- **DOM element refs**: `El` suffix (`deckEl`, `wasteEl`, `timeBarEl`)
- **Booleans**: `is`/`has` prefix (`isCovered`, `hasShownAnyRoundSummary`)
- **Constants**: ALL_CAPS (`MAX_ROUNDS`, `WRONG_COMBO_PENALTY`, `PEAK_CLEAR_BONUS`)

---

## Important Patterns

### Race Condition Guards
Always check `roundEnding` and `roundTransitionInProgress` before mutating game state. These flags prevent double-triggering of round-end logic when animations and timers overlap.

```javascript
if (roundEnding || roundTransitionInProgress) return;
```

### One-time Event Listeners
Use `{ once: true }` when binding transient listeners (e.g., animation end callbacks) to avoid leaks.

### DOM Null Safety
Always check node existence before manipulating: `el?.classList.add(...)` or explicit `if (el)` guards.

### Input Handling
Uses the PointerEvents API with a Touch fallback for cross-device compatibility. `touch-action: manipulation` is set in CSS to eliminate 300ms tap delay on mobile.

### Biased Stock Generation
`generateBiasedStock()` creates stock cards weighted toward values that complement current field card values, making 11-combinations more likely but not guaranteed.

---

## Modifying the Game

### Adding a New Round
Update `MAX_ROUNDS` constant and extend the timing/multiplier arrays in the round configuration section.

### Changing Scoring
All scoring constants are at the top of `elevengame.js` as named constants. Do not hardcode point values inline.

### Adding Animations
1. Define the `@keyframes` in `style.css`
2. Create a helper function in the animation helpers section of `elevengame.js`
3. Apply via `element.classList.add(...)` with cleanup via `animationend`

### Changing Card Layout
The diamond structure is defined in `createDiamond()`. The coverage/overlap logic is in `updateCoverageState()`. Both must be updated together if the layout changes.

---

## What Not To Do

- Do not introduce a build system, bundler, or npm dependencies — this project is intentionally zero-dependency
- Do not split `elevengame.js` into modules without updating `index.html` to use `type="module"` on the script tag
- Do not add a backend or server — this is a pure client-side app
- Do not add a test framework without also adding `package.json` and documenting the test command
- Do not use `innerHTML` for user-generated content (XSS risk); use `textContent` or DOM APIs
- Do not remove the `roundEnding`/`roundTransitionInProgress` guards — they prevent real bugs

---

## No Tests, No CI

There are currently no automated tests and no CI/CD pipeline. Manual browser testing is the current verification approach. If tests are added, document the command here.
