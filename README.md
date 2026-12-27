# Tic-Tac-Toe

A two-player Tic-Tac-Toe game that runs in the browser, built with plain HTML, CSS and JavaScript. There are no dependencies and there is no build step.

![Tic-Tac-Toe board showing a win for O](screenshot.png)

## Features

- Two players take turns on the same device
- Wins are detected across all rows, columns and diagonals
- The winner is announced and the board locks when a game is won
- Played squares can't be clicked again
- **Reset Game** clears the board at any time, and **New Game** starts another round after a win
- The board scales with the size of the browser window

## Getting started

Clone the repository:

```bash
git clone https://github.com/sarenya-samapika/Tic-Tac-Toe.git
cd Tic-Tac-Toe
```

Then open `index.html` in any modern browser.

## How to play

1. **O** goes first. Click any empty square to place your mark.
2. **X** goes next, and the turns keep alternating.
3. The first player to get three in a row, horizontally, vertically or diagonally, wins.
4. Click **New Game** to play again.

If the board fills up with no winner, the game is a draw. Click **Reset Game** to start over.

## Project structure

```
Tic-Tac-Toe/
├── index.html      # Page markup: board, buttons and winner message
├── style.css       # Layout and styling
├── app.js          # Game logic
├── screenshot.png  # Image used in this README
└── README.md
```

## How it works

The board is nine buttons, numbered 0 to 8 from the top left:

```
0 | 1 | 2
3 | 4 | 5
6 | 7 | 8
```

`app.js` stores the eight winning lines as sets of these numbers. After every move, `checkWin()` looks at each line, and if all three squares hold the same mark, `showWinner()` displays the result and disables the board. `resetGame()` clears the squares and gives the first turn back to O.

## Possible improvements

- [ ] Show a message when the game ends in a draw
- [ ] Show whose turn it is
- [ ] Highlight the winning line
- [ ] Keep score across rounds
- [ ] Add a single-player mode against the computer

## Contributing

Suggestions and fixes are welcome. Open an issue, or fork the repository and send a pull request.

## Author

[sarenya-samapika](https://github.com/sarenya-samapika)