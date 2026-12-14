# ⚔️ War Chess — 20×20 Tactical Command

**War Chess** is a large-scale tactical strategy variant of classic chess played on a **20×20 battlefield (400 squares)**. Instead of moving one piece per turn, commanders receive a configurable **multi-move action budget (default: 5 moves per turn)** to stage flanks, advance double pawn walls, and weave multi-step paths—with one catch: **capturing a piece or delivering check immediately ends your turn.**

---

## 🎮 Core Rules & Gameplay Mechanics

### 1. The 20×20 Battlefield & Army Composition
- **Grid Scale:** 20 files (`A–T`) × 20 ranks (`1–20`), totaling **400 squares**.
- **Two Army Presets:**
  - **Full 20-Wide Legion (Default):** 1 King, 2 Rooks, 3 Queens, 6 Bishops, 6 Knights, and **40 Pawns** arranged in two full horizontal ranks per side.
  - **Classic Core + Double Pawns:** Traditional officer counts scaled onto a 20-wide front with 40 pawns.
- **Double-Row Pawn Formations:**
  - **Front Rank (`Rank 3` for White / `Rank 18` for Black):** Vanguard pawns eligible for an opening **2-square double-step**.
  - **Rear Rank (`Rank 2` for White / `Rank 19` for Black):** Reserve/screening pawns limited to **1-square steps** to hold line integrity.

### 2. Multi-Move Turn Budget (`1–10` Moves, Default: `5`)
- Each player starts their turn with a configurable move budget (default **5 moves**).
- Selecting any friendly piece computes a **Breadth-First Search (BFS) multi-step path projection**, highlighting all squares reachable within your remaining move budget with `+1` through `+N` cost badges.
- **Combo Flexibility:** You can move one piece up to 5 times in a single turn (e.g., a knight hopping multiple times or a pawn marching down a file) or split your budget across up to 5 different pieces.

### 3. Turn-Ending Combat & Checks
- **Strike Rule:** Any move that **captures an enemy piece** or **places the enemy King in check** immediately forfeits any remaining moves in your turn and passes control to your opponent.
- **Tactical Tempo:** The optimal strategy revolves around using Moves `1–4` to position escorts, open lanes, and set up crossfires, saving a decisive capture or check for your final move.

### 4. Dynamic Pawn Promotion
Players can toggle between two promotion rules mid-match:
- **Enemy King's Current Rank (Default):** A pawn promotes immediately upon stepping onto whatever horizontal rank the opposing King currently occupies (highlighted live with gold and sky-blue rank indicators).
- **Back Rank (`Row 20` / `Row 1`):** Classic promotion upon reaching the far end of the board.

### 5. Victory Condition
- **Checkmate:** Delivering check that the opponent cannot legally resolve within their turn budget wins the campaign.

---

## 🖥️ Interface & Tactical Features

| Feature | Description |
| :--- | :--- |
| **Tactical Overview vs. Close-Up (`Z` / `V`)** | Toggle between fitting all 400 squares on screen for macro planning and zooming into sector close-ups for precision clicks. |
| **Key Piece Auras** | High-contrast tactical highlights mark **Kings (Gold)**, **Queens (Fuchsia)**, and **Rooks (Sky Blue)** in Overview mode. |
| **Animated AI Turn Playback** | Black AI turns animate step-by-step with glowing SVG vector arrows, numbered move badges, auto-scrolling, and a **3.5-second hold banner** (plus a **Replay AI Turn** button). |
| **Zero-Dependency Single File** | Built entirely inside `war_chess.html` using HTML5, Tailwind CSS (CDN), and vanilla JavaScript. |

---

## 🚀 Quick Start

1. Download `war_chess.html` from the [Releases](../../releases) page (or clone this repository).
2. Double-click `war_chess.html` to launch it directly in Chrome, Firefox, Safari, or Edge—no build tools, servers, or dependencies required.

---

## 🛠️ GitHub Setup & Release Commands

Save `war_chess.html` and this `README.md` into a new local folder, then run the following commands in your terminal (requires [Git](https://git-scm.com/) and the [GitHub CLI `gh`](https://cli.github.com/)):

```bash
# 1. Initialize the repository and commit all files
git init
git add war_chess.html README.md
git commit -m "Initial release: War Chess 20x20 Tactical Command v1.0.0"

# 2. Create a public GitHub repository and push
gh repo create war-chess --public --source=. --remote=origin --push

# 3. Publish v1.0.0 release with the playable HTML file attached
gh release create v1.0.0 war_chess.html \
  --title "War Chess v1.0.0 — 20x20 Tactical Command" \
  --notes "Initial playable release of War Chess featuring a 20x20 grid, configurable multi-move turns, turn-ending combat/checks, dynamic King-rank promotion, and animated AI turn playback."
```

*(Optional: Once your repository is live, add screenshots in a `screenshots/` folder and link them in `README.md`.)*

---

## 🏗️ Technical Architecture

- **State & Pathfinding (`computeReachableDestinations`):** Uses an iterative BFS queue over cloned 20×20 board states to calculate shortest action costs (`+1` to `+N`), enforce check-safety constraints, and halt path expansion immediately upon encountering captures, checks, or promotion ranks.
- **Tactical AI (`chooseBestAICandidate`):** Evaluates candidate multi-step maneuvers using material exchange weights, defender checks, King-proximity heuristics, and tempo penalties that discourage burning early turn moves on low-value captures.
- **SVG Overlay (`renderAIVectorOverlay`):** Maps 20×20 grid coordinates onto a `1000×1000` SVG viewport to render dashed maneuver trajectories and solid crimson strike arrows during AI playback and replays.
