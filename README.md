# Tic-Tac-Toe in Python

A two-player Tic-Tac-Toe game developed as a functions homework project for **CSE111 — Programming Language II**.

[Open the Jupyter notebook](notebook/Tic_Tac_Toe.ipynb)

## About the Project

The game uses a 3 × 3 nested list to represent the board. Two players take turns placing `X` and `O` by entering positions from `1` to `9`.

The solution focuses on designing the five functions required by the assignment:

- `checkHorizontal()`
- `checkVertical()`
- `checkDiagonal()`
- `checkBoard()`
- `placeCharacterOnBoard(position)`

These functions validate moves and determine whether a player has won horizontally, vertically, or diagonally.

## Main Features

- Two-player console gameplay
- Numbered 3 × 3 board
- Alternating `X` and `O` turns
- Input-range validation
- Occupied-cell validation
- Horizontal, vertical, and diagonal win detection
- Draw detection after all valid moves are used
- Clear board display between turns in Jupyter/Google Colab

## Project Structure

```text
CSE111-Tic-Tac-Toe/
│
├── README.md
├── .gitignore
│
├── notebook/
│   └── Tic_Tac_Toe.ipynb
│
└── docs/
    └── CSE111_Functions_Homework_Instructions.pdf
```

## Why the Notebook Version Is Included

The project was originally created in Google Colab and uses `IPython.display.clear_output()` to refresh the board between turns. For that reason, the `.ipynb` file is the primary version in this repository.


## How to Run

### Google Colab

1. Open `notebook/Tic_Tac_Toe.ipynb`.
2. Upload it to Google Colab or select **Open in Colab**.
3. Run the code cell.
4. Enter a board position from `1` to `9` when prompted.

### Jupyter Notebook

Install Jupyter if necessary:

```bash
pip install notebook
```

Then run:

```bash
jupyter notebook
```

Open `notebook/Tic_Tac_Toe.ipynb` and execute the cell.

## Board Positions

```text
-------------
| 1 | 2 | 3 |
-------------
| 4 | 5 | 6 |
-------------
| 7 | 8 | 9 |
-------------
```

A player selects a position by entering its corresponding number.

## Course Information

- **Course:** CSE111 — Programming Language II
- **Institution:** BRAC University

## Academic Note

This repository preserves a previously completed coursework submission. The original assignment instructions are included in the `docs/` folder for context.
