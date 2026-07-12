# CELL RUSH — Snake3D Therapeutic Protocol

**By Antonio Modest Tambornino · 6/20/2026**

---

## What It Is

Cell Rush is a 3D isometric browser game that puts you in command of real artificial therapeutic agents — the same classes of agents being developed in cutting-edge cancer medicine. Your snake-shaped vehicle navigates a living cancer cell grid, triggering grammar-based special attacks by typing directional sequences that the game's built-in PLY command engine parses in real time.

The game runs entirely in a single HTML file. No installation required.

---

## Therapeutic Agents

Three real-world agent classes are represented in the gameplay:

**DNA Nanobot** (Harvard/Wyss Institute, 2018) — Programmable DNA origami structures that detect cancer surface markers and deliver targeted molecular payloads. In-game: triggers the `NANOBOT_SCAN` action.

**CAR-T Cell** (FDA-approved as Kymriah, 2017) — Chimeric antigen receptor T-cells: a patient's own immune cells re-engineered to recognise and destroy tumour cells. In-game: triggers `CAR-T EXPAND` and `CAR-T EXPAND 2`.

**Oncolytic Virus** (T-VEC, FDA 2015) — Genetically modified viruses that selectively infect and lyse cancer cells while stimulating immune response. In-game: triggers `VIRUS_BURST`.

---

## Cancer Cell Biology

The grid contains five cell states with realistic behaviour:

| State | Colour | Behaviour |
|-------|--------|-----------|
| Healthy | Cyan | Dormant, safe to pass through |
| Dormant | Yellow | Inactive tumour precursor |
| Active | Red | Divides and spreads each cycle |
| Resistant | Dark red | Mutated; resists first-pass treatment |
| Necrotic | Grey | Destroyed; becomes empty space |

Active cells undergo mitosis — they spread to adjacent grid squares over time. Resistant cells require multiple hits or a `VIRUS_BURST` to eliminate.

---

## PLY Command Engine

The game contains a JavaScript implementation of Python PLY (Lex-Yacc) concepts:

- **Lexer** (`T_RULES`): maps N/S/E/W keys to tokens `T_N`, `T_S`, `T_E`, `T_W`
- **Token buffer**: a shift register that accumulates recent directional input
- **Grammar productions** (`GRAMMAR`): 14 rules with patterns, actions, labels, and cooldowns
- **Shift-reduce parser**: checks the buffer tail against all grammar patterns each frame

Type directional sequences deliberately to invoke special abilities:

| Sequence | Action | Effect |
|----------|--------|--------|
| `N N N` | BURST NORTH | Speed burst, +1 segment |
| `S S S` | BURST SOUTH | Speed burst south |
| `E E E` | BURST EAST | Speed burst east |
| `W W W` | BURST WEST | Speed burst west |
| `N N W W` | STEALTH | Immune cells ignore you briefly |
| `E E S N` | NANOBOT_SCAN | Reveals resistant cells |
| `N N E E` | CAR-T EXPAND | Clone burst, +6 segments |
| `S S W W` | CAR-T EXPAND 2 | Secondary expansion |
| `N W S E` | VIRUS_BURST | Viral wave clears 3×3 zone |

---

## Visuals

- **Snake head**: rendered as an isometric car with directional headlights (yellow) and taillights (red), neon underglow, cabin, and four wheels
- **Snake body**: scaled-down car segments, fading in opacity toward the tail
- **Cancer cells**: Tetris pieces — 7 canonical shapes (I, O, T, S, Z, J, L) with bevel highlights, centre pip, and bold outline. Piece type is deterministic by grid position so cells never flicker
- **Immune cells**: grey garbage Tetris blocks with danger spikes

---

## Controls

| Input | Action |
|-------|--------|
| Arrow keys / WASD | Move the snake |
| N / S / E / W | Feed direction tokens into the PLY engine |
| Mobile swipe | Direction input |
| Touch buttons | On-screen D-pad |

The PLY log panel on the right shows recent token sequences and any matched grammar rules.

---

## Installation (PWA)

The game is installable as a Progressive Web App from any modern browser:

- **Chrome / Edge (Android & Desktop)**: open the file, tap the install banner or browser menu → *Install*
- **iOS Safari**: tap Share → *Add to Home Screen*
- **Firefox**: use the address bar install icon

Once installed, Cell Rush runs offline with no browser chrome.

---

## Running Locally

No server required. Double-click `CellRush.html` or open it in any browser.

---

## Credits

Created by **Antonio Modest Tambornino**. Therapeutic agent research draws on published work from the Wyss Institute at Harvard, the Fred Hutchinson Cancer Center, and Amgen/BioVex.

---

*Scan the QR code (CellRush_QR.svg) to play online.*
