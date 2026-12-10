# VOXFALL — Block Puzzle Game

A modern, visually stunning web remake of the classic **Bloxorz** puzzle game, built with Three.js.

## 🎮 How to Play

- **Goal**: Roll the block so it stands upright on the glowing green goal tile
- **Controls**: 
  - `W/A/S/D` or `Arrow Keys` to roll the block
  - `Z` to undo last move  
  - `R` to restart level
  - `Space` / `Enter` to press the highlighted button (Begin, Next Level, Try Again)
  - Touch (iPad, phone, tablet): on-screen D-pad, or swipe diagonally on the board in the direction you want to roll
- **Tile Types**:
  - **Dark blue** — Normal tiles
  - **Green glow** — Goal (stand the block upright here to win!)
  - **Red glow** — Fragile tiles (break if block stands upright on them)
  - **Yellow glow** — Switch tiles (toggle bridge tiles on/off)
  - **Magenta with an X** — Heavy switch (only triggers when the block stands upright on it)
  - **Blue/purple** — Bridge tiles (activated by switches)

## 🚀 Getting Started

### Option 1: Just open the file
Simply double-click `index.html` in your browser. That's it! No build step needed.

### Option 2: Local server (recommended)

Using Python:
```bash
cd voxfall
python3 -m http.server 8080
# Open http://localhost:8080
```

Using Node.js:
```bash
npx serve .
# Open the URL it prints
```

## 📁 Project Structure

```
voxfall/
├── index.html    # Complete game (single file)
└── README.md     # This file
```

## 🎨 Features

- **20 handcrafted puzzle levels** with progressive difficulty, each verified solvable by a solver (par = fewest possible moves)
- **Cyberpunk/neon aesthetic** with Three.js 3D rendering
- **Particle effects**, shadows, fog, and dynamic lighting
- **Procedural sound effects** via Web Audio API
- **Undo system** — never lose progress
- **Level select** with unlock progression (saved to localStorage)
- **Star rating** based on par moves
- **Mobile-responsive** with touch D-pad
- **Zero dependencies** beyond Three.js CDN

## 🛠 Tech Stack

- Three.js r128 (CDN)
- Web Audio API
- Pure HTML/CSS/JS — no build tools needed
