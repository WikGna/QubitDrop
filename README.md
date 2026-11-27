# QubitDrop

A two-player, pass-and-play browser game: Connect Four with quantum-gate cards.

Open `game.html` in any modern browser — no install, no build, no server.

---

## How to open / play

```bash
open game.html        # macOS
start game.html       # Windows
xdg-open game.html    # Linux
```

Or drag `game.html` into a browser window. Two players share one device; a handoff screen appears between turns.

Language: use the **PL / EN** button on the start screen (and in-game) to switch Polish ↔ English.

---

## Rules (brief)

**Goal:** get **4 qubits** of your color in a line — vertical, horizontal, or diagonal — on a 7×6 board.

**Turn flow**
1. From turn 2 onward, draw a gate card (the first turn of each player has no card).
2. Place a token in a column (gravity applies), **or** play NOT / CNOT instead of placing.
3. After placing, you may play a bonus **H** card, or skip / discard as allowed.

**Gate cards**

| Card | Effect |
|------|--------|
| **X · NOT** | Flip a token (`\|0⟩` ↔ `\|1⟩`) instead of placing. On entangled ● control — flip both; on the partner — only that one. |
| **⊕ · CNOT** | Pick control, then a neighbor — the target copies the control state. Pair stays entangled (● = control). |
| **H · Hadamard** | After your drop: add a bonus qubit in superposition (column → 50/50 measurement on the Bloch sphere), or skip. |

**Metaphor, not a simulator:** token ≈ qubit, X flips, CNOT copies state, H is a 50/50 bonus qubit.

---

## Authors

- Lena Poniatowska
- Marcel Jarkiewicz
- Wiktor Gnaczynski
- Wojciech Kopacki

---

## Technical notes

- Single self-contained HTML file (inline CSS/JS; fonts from Google Fonts CDN)
- Automated self-tests run on load and log to the browser console
