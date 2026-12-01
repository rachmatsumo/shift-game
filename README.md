# SHIFT: The Twilight Weaver

<p align="center">
  <img src="assets/og-image.jpg" alt="SHIFT: The Twilight Weaver - Cover & Gameplay Banner" width="100%" />
</p>

<p align="center">
  <a href="https://shift.webkuy.com"><img src="https://img.shields.io/badge/%E2%96%B6%20PLAY%20NOW-shift.webkuy.com-ffd166?style=for-the-badge&labelColor=090614" alt="Play SHIFT in your browser" /></a>
  <a href="https://itch.io/jam/game-off-2026"><img src="https://img.shields.io/badge/Game%20Off-2026-7c5cff?style=for-the-badge&labelColor=090614" alt="GitHub Game Off 2026" /></a>
</p>

<p align="center"><b><a href="https://shift.webkuy.com">&#127918; Play directly in your browser: shift.webkuy.com</a></b> (desktop &amp; mobile landscape, no installation required)</p>

A handcrafted 2D puzzle-platformer created for **[GitHub Game Off 2026](https://itch.io/jam/game-off-2026)** (Theme: **SHIFT**).

> **Author & Creator:** [github.com/rachmatsumo](https://github.com/rachmatsumo)  
> **Repository:** [github.com/rachmatsumo/shift-game](https://github.com/rachmatsumo/shift-game)  
> **Category:** 2D Puzzle-Platformer / HTML5 Web Game  
> **Languages:** English & Indonesian (in-game toggle)  
> **License:** MIT  

---

## 📸 Screenshots

<table>
  <tr>
    <td width="50%"><a href="https://shift.webkuy.com"><img src="docs/title.png" alt="Title screen" /></a><br /><sub><b>Title Screen</b> — a world split between Day and Night</sub></td>
    <td width="50%"><a href="https://shift.webkuy.com"><img src="docs/gameplay-night.png" alt="Night realm gameplay" /></a><br /><sub><b>Night Realm</b> — low gravity, slowed time, collect crystal shards</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://shift.webkuy.com"><img src="docs/boss-chase.png" alt="Boss chase" /></a><br /><sub><b>Boss Chase</b> — run and SHIFT before the colossus catches you</sub></td>
    <td width="50%"><a href="https://shift.webkuy.com"><img src="docs/level-select.png" alt="Level select" /></a><br /><sub><b>50 Handcrafted Levels</b> — with a boss encounter every 5th stage</sub></td>
  </tr>
</table>

> Screenshots are captured automatically with `NODE_PATH=$(npm root -g) node tools/screenshots.js` (Puppeteer + Chrome).

---

## 📖 Game Description

**SHIFT: The Twilight Weaver** is an atmospheric 2D puzzle-platformer that explores the theme **SHIFT** through the duality of reality, gravity, and perspective.

You play as **The Twilight Weaver**, a hooded wanderer with a glowing silk scarf traversing 50 mysterious puzzle stages. Here, reality is split into two overlapping dimensions: the **Day Realm** and the **Night Realm**. Deadly spikes by day become safe crystal bridges by night, and bottomless chasms can be crossed using the Night Realm's low gravity to glide across the void.

### ✨ Key Features
1. **Reality Shift Mechanic**: Press `SHIFT` (or the on-screen touch button on mobile) to swap realms instantaneously—inverting hazards, opening hidden paths, and sliding runic blocks.
2. **Duality of Physics & Time**:
   - **Day Realm:** Standard gravity with crisp, brisk movement for navigating dynamic platforms.
   - **Night Realm:** Low gravity, high floaty jumps, and a graceful slowing of time.
3. **Movable Runic Tracks**: Interactive purple runic blocks that slide along tracks whenever you shift realms, rewarding timing and spatial planning.
4. **50 Handcrafted Levels & Star Shards**: Gather every glowing crystal shard in a stage to unlock the Runic Gate to the next realm.
5. **Boss Chases Every 5 Levels**: Nine looming bosses (Levels 5–45) pursue you from the left with living void tendrils and rhythmic attacks (*stalk, rear back & roar telegraph, then lunge*). **Level 50 features the final boss, The Primordial Shadow**: 150 columns long, 4 required shards, and a relentless accelerating chase to the end.
   - *Fair play:* Levels unlocked with the `U` practice shortcut are marked as practice runs and excluded from leaderboard records.
6. **5-Chapter Narrative & Philosophy Comic**: Illustrated story panels depicting the origin of the fractured cosmos and the deeper meaning of shifting perspective.
7. **Local Hall of Fame & Gamer Profile**: Persistent browser-based leaderboard (`localStorage`) with All-Time and Per-Level tabs, customizable gamer name, avatar, and country badge.
8. **Modern Mobile & PWA Experience**: Responsive landscape layout, adaptive virtual thumb controls, swipe gestures for level pagination, and offline PWA support.

---

## 🌟 Philosophy & Concept ("What does it mean to SHIFT?")

*Sometimes, the way past a dead end isn't forcing your way through—it's shifting your perspective and letting yourself float for a moment.*

1. **Shift of Reality & Perspective:**  
   An impassable wall or lethal hazard in one realm is merely an illusion in the other. When facing an impasse, you don't always need more force—you need a different vantage point.
2. **Shift of Gravity & Time:**  
   - **Day:** Represents action, weight, momentum, and moving forward decisively.  
   - **Night:** Represents reflection, weightlessness (*low gravity*), and slowing down.  
   Both are essential: you need the weight of Day to stride ahead, and the lightness of Night to rise higher.
3. **The Shift Key:**  
   A familiar keyboard key normally used to capitalize letters becomes the lever that splits reality itself.

---

## 🎮 Controls

### Desktop Keyboard
- `A` / `D` or `◀` / `▶` : Move Left / Right
- `SPACE` / `W` / `▲` : Jump
- `SHIFT` or `E` / `K` : **SHIFT** (Swap Realm / Slide Runic Blocks)
- `P` or `ESC` : Pause Game
- `R` : Quick Restart Level
- `X` : Quit to Main Menu (while paused)
- `L` : Open Level Select
- `H` : Open Story & Philosophy Comic (Lore)
- `B` : Open Leaderboard
- `T` : Toggle Language (English / Indonesian)
- `F` : Toggle Fullscreen
- `M` : Mute / Unmute Audio
- `▲` / `▼` + `ENTER` / `SPACE` : Navigate Main Menu & Pause Menu

### Mobile & Touch Devices (PWA Ready)
- **Auto-Adaptive UI:** Touch controls appear automatically on touch devices and stay hidden on desktop.
- **Left Thumb:** Horizontal movement D-Pad (`◀` / `▶`).
- **Right Thumb:** Glowing `JUMP` and `SHIFT` action buttons.
- **Touch Gestures & Top Bar:**
  - **Horizontal Swipe (Level Select):** Swipe left/right to switch level pages.
  - **Swipe Back:** Swipe from the left edge or use the device Back button to return to the previous menu.
  - **Quick Utility Icons:** One-tap Pause, Home, Restart, Fullscreen, and Audio Mute.

---

## 🏆 Leaderboard System (`src/leaderboard.js`)

The Hall of Fame runs locally in the browser via [src/leaderboard.js](file:///var/www/html/shift-game/src/leaderboard.js):
- **Persistent Records:** Tracks player name, avatar, country, highest level reached, cumulative/per-level clear time, death count, and total stars in `localStorage`.
- **Multi-Tab View:** Switch between **All-Time** rankings and **Per-Level** best records.
- **Instant Access:** Press `B` on the main menu or select *Leaderboard*.

---

## 🛠 Tech Stack
- **Zero Runtime Dependencies:** 100% Vanilla ES6 JavaScript + HTML5 Canvas 2D API (`1920x1080` base resolution with dynamic scaling).
- **Hybrid Audio Engine:** Procedural Web Audio API synthesizer for responsive SFX paired with bundled atmospheric MP3 soundtracks in `assets/audio/` for Day Realm, Night Realm, and Boss Chase stages.
- **PWA & Offline Capable:** Service Worker caching (`sw.js`), Web App Manifest (`manifest.json`), and landscape orientation prompt.
- **Headless Level Solver:** `node tools/verify-levels.js` (or `tools/verify-parallel.sh` across all CPU cores) runs the real game physics headless to prove every single level is **100% solvable**, including simulated boss chases. Without `FAST=1`, the solver also checks that no level can be cheesed without shifting (`noshift=CHEAT`) and computes tight shift budgets.

---

## 🤖 AI Disclosure
In accordance with the [itch.io Quality Guidelines](https://itch.io/docs/creators/quality-guidelines), this project transparently discloses its use of Generative AI tools:
- **Visual Assets (AI-Assisted):** Background illustrations (*Day/Night Forest & Ruins*), the 5 narrative comic panels (`comic_1..5.jpg`), and the boss artwork (`boss_colossus.png`) were created with Generative AI assistance and post-processed (alpha matting, color grading, and animation calibration) for in-game integration.
- **Game Design, Code & Levels (Handcrafted):** The entire game engine, duality physics, 50 solver-verified level layouts, UI/HUD, touch controls, and procedural Web Audio SFX were designed and built from scratch.

---

## 📦 Project Structure & Release Hygiene

The repository is configured with [.gitignore](file:///var/www/html/shift-game/.gitignore) to keep releases clean (`*.zip`, `dist/`, `build/`, OS artifacts, and temporary logs are excluded from Git history).

```
├── index.html              # Main HTML5 entry point
├── manifest.json           # PWA configuration & app metadata
├── sw.js                   # Service worker for offline caching
├── assets/                 # Visual & audio assets
│   ├── og-image.jpg        # Open Graph & banner artwork (1200x630)
│   ├── itch-cover.jpg      # itch.io cover image (630x500)
│   ├── boss_colossus.png   # Transparent HD boss sprite
│   ├── comic_1..5.jpg      # 5-chapter story & philosophy panels
│   ├── audio/              # Atmospheric MP3 background tracks
│   ├── icon-192 / 512.png  # PWA icons
│   └── favicon.svg         # Browser favicon
├── docs/                   # Up-to-date gameplay screenshots
├── src/                    # Game source code (Vanilla ES6)
│   ├── game.js             # Platformer engine, renderer, boss & touch controls
│   ├── levels.js           # 50 handcrafted level maps & boss definitions
│   ├── audio.js            # Hybrid Web Audio SFX + BGM controller
│   ├── profile.js          # Local player profile & avatar customization
│   ├── leaderboard.js      # All-time & per-level Hall of Fame
│   └── i18n.js             # Bilingual localization (English / Indonesian)
└── tools/                  # Headless level solver & asset utilities
```

### Pre-Release Verification
Before committing or packaging a new release:
```bash
# 1. Verify levels are solvable
FAST=1 node tools/verify-levels.js 1 2 5 10 50

# 2. Check repository cleanliness
git status
```
