<div align="center">

# Chess Game

**A two-player chess game in C++ with a graphical interface**

![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SFML](https://img.shields.io/badge/SFML-3.0-8CC445?style=flat-square)
![OOP](https://img.shields.io/badge/Paradigm-Object--Oriented-1f8a70?style=flat-square)

[Overview](#overview) · [Features](#features) · [OOP Design](#object-oriented-design) · [Project Structure](#project-structure) · [Build and Run](#build-and-run) · [Team](#team)

</div>

---

## Overview

This project is a complete two-player chess game written in C++ using object-oriented programming. White and Black take turns on a standard 8×8 board, and every piece follows its official movement rules. The game detects check, checkmate, stalemate and draws, and it includes a graphical interface built with SFML.

The design centres on one abstract `Piece` class, six derived piece classes, a `Board` that owns the pieces, and a `GameConditions` class that applies the rules of the game.

## Features

- Standard starting position with White moving first and players alternating turns
- Correct movement for all six pieces: pawn, rook, knight, bishop, queen and king
- Special moves: castling, en passant and pawn promotion
- Illegal moves rejected, including any move that leaves your own king in check
- Check, checkmate and stalemate detection
- Draw detection: insufficient material and threefold repetition
- Graphical board with piece images, move highlighting and a status bar

## Object-Oriented Design

| Concept | How it is used |
|---|---|
| **Encapsulation** | Board state, turn tracking and special-move flags are private. Pieces and the board are accessed only through public methods. |
| **Inheritance** | `Pawn`, `Rook`, `Knight`, `Bishop`, `Queen` and `King` all inherit publicly from the base class `Piece`. |
| **Polymorphism** | Move generation and piece symbols are virtual functions. The board works with `Piece*` pointers and the correct piece rules run at runtime. |
| **Abstraction** | `Piece` is an abstract class. Complex operations such as `movePiece()` and `is_checkmate()` hide their details behind one call. |
| **Composition** | `Board` creates, stores and destroys all `Piece` objects. |
| **Aggregation** | `GameConditions` references the `Board` without owning it, which keeps the two classes loosely coupled. |

## Project Structure

| File | Purpose |
|---|---|
| `piece.h` / `piece.cpp` | Abstract base class for all pieces |
| `pawn`, `rook`, `knight`, `bishop`, `queen`, `king` | One class per piece with its own movement rules |
| `board.h` / `board.cpp` | Board setup, move execution, special moves and repetition tracking |
| `GameConditions.h` / `GameConditions.cpp` | Check, checkmate, stalemate and draw rules |
| `ChessGUI.h` / `ChessGUI.cpp` | Graphical interface using SFML |
| `AllHeaderFiles.h` | Single header that includes all project headers |
| `main.cpp` | Program entry point |
| `assets/pieces/` | Piece and board square images |

## Build and Run

### Quick start (Windows)

Run `chess.exe` from the repository folder. The SFML `.dll` files and the `assets` folder must stay next to it.

### Build from source

**Requirements:** a C++17 compiler (such as g++) and the SFML 3 library.

```bash
g++ -std=c++17 *.cpp -o chess -I<path-to-SFML>/include -L<path-to-SFML>/lib -lsfml-graphics -lsfml-window -lsfml-system
```

Replace `<path-to-SFML>` with the folder where SFML is installed, then run `chess` from the repository root so the `assets` folder is found.

## How to Play

1. White moves first. Select a piece, and the legal destination squares are highlighted.
2. Select a highlighted square to move.
3. The status bar shows whose turn it is and announces check, checkmate and draws.
4. A pawn reaching the last rank is promoted.

## Team

| Member | Contribution |
|---|---|
| Muhammad Ali Javed | Piece class hierarchy and move validation |
| Abdul Subhan | Board, move execution and game loop |
| Muhammad Usman | Game conditions: check, checkmate, stalemate and draws |

## Known Limitations

- Two-player local play only, with no computer opponent.
- No save or load of games, and no move-history export.

---

<div align="center"><sub>Chess Game · C++ · SFML</sub></div>