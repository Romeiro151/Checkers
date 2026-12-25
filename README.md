# Checkers

A game of Checkers for two players in **Java**, with a graphical board. It was my first programming project.

## Features

- Pieces are moved by clicking on the board, and the selected piece is highlighted.
- When a capture is possible, it is mandatory.
- The size of the board and the number of pieces can be chosen.
- Games can be saved to a text file and loaded later.
- The **Random** button plays a random valid move.

## Rules in this version

- White starts. Pieces move one square diagonally forward.
- A piece captures by jumping over an opponent's piece to the empty square behind it.
- The game ends when a player has no pieces or cannot move.

## How it works

The board is a two-dimensional array, where `0` is an empty square, `1` is a black piece and `2` is a white piece. The rules are separate from the interface:

| File | Content |
| :--- | :--- |
| `Lógica.java` | Board, turns, valid moves, captures and end of the game |
| `View.java` | Window, mouse clicks, buttons, saving and loading |

## Running the game

The interface uses `guitoo`, a teaching library from ISCTE that is not included in this repository. To run the game, add the library and the images `black.png` and `white.png` to a Java project, and start `View.java`.

## Known limitations

- There are no kings, and pieces never move backwards.
- Each turn has a single capture, even if the piece could capture again.

## What this project taught

- The fundamentals of programming: conditions, loops, functions and arrays.
- How to separate the rules of a game from its interface.
- How to read and write files.
