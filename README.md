# Chess Board Renderer

A Python/Pygame prototype that renders a chessboard and its starting pieces. The project explores object-oriented modeling and a desktop graphics event loop.

> **Status:** Rendering prototype. Mouse handlers are placeholders; moving pieces, legal-move validation, turns, check/checkmate, and an AI opponent are not implemented.

## What the code demonstrates

- A board composed of `Square` objects and initialized with both sets of pieces.
- A shared `Piece` class with subclasses for the six chess piece types.
- Separate board state, rendering, and application-loop modules.
- Local image assets for drawing pieces with Pygame.

## Run locally

Requires Python 3, Pygame, and a desktop display. From the repository root:

```bash
python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install pygame
python src/main.py
```

Keep the working directory at the repository root: image paths are relative to `assets/`. The window displays the initial board; close the window to exit. Dependencies are not pinned, and these instructions have not been runtime-verified across platforms.

## Code map

| File | Responsibility |
| --- | --- |
| [`src/main.py`](src/main.py) | Window creation, event loop, and shutdown |
| [`src/game.py`](src/game.py) | Board and piece rendering |
| [`src/board.py`](src/board.py) | Board allocation and initial piece placement |
| [`src/piece.py`](src/piece.py) | Piece classes and image paths |
| [`src/square.py`](src/square.py) | Square representation |
| [`src/const.py`](src/const.py) | Display and board dimensions |

## Current limitations

The initial placement code assigns pawn-row coordinates to several back-rank `Square` objects; rendering currently uses array positions, but those stored coordinates need correction before adding movement logic. There is no automated test suite or packaged release in the current repository.

Potential next steps are correcting board coordinates, adding selection and movement, then testing move legality and game-state transitions.

## Attribution and reuse

No license or image/sound attribution file is currently included. Asset provenance and reuse terms should be established before redistribution.

